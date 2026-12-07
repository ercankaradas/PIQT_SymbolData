# PIQT SymbolData

MatriksIQ için bar verisi aktarım sistemi. İki dosyadan oluşur:

| Dosya | Tür | Görevi |
|---|---|---|
| `SymbolData` | Strateji (algo) | Backtestte barları CSV'ye yazar. Canlıda tüm CSV'leri belleğe alır, taramadan gelen barları birleştirir ve gelen sorgulara veri döner. |
| `SymbolData_Exp` | Tarama (explorer) | Sembollerin barlarını CSV'ye yazar (eksikleri tamamlar, son barı günceller) ve aynı barları stratejiye soketle iletir. |

## Nasıl çalışır

```
 Backtest ──► SymbolData ──► CSV dosyaları ◄── SymbolData_Exp (tarama, dakikada bir)
                                  │                      │
                          açılışta okunur         değişen barlar (9500)
                                  ▼                      ▼
                       SymbolData (canlı): Dictionary<"SEMBOL|PERIYOT", bar listesi>
                                  │
                          sorgu soketi (9501) ◄── istemci (GET / LIST)
```

1. **Backtest** (`LiveMode = false`): `SymbolData` eldeki tüm barları CSV'ye yazar. Dosya yoksa hepsini, varsa yalnızca eksik yeni barları ekler.
2. **Tarama**: `SymbolData_Exp` her çalışmada sembolün son barlarını okur. CSV'ye eksik barları ekler, son barı değiştiyse günceller. Yazdığı barları `127.0.0.1:9500` üzerinden stratejiye iletir. Strateji çalışmıyorsa soket sessizce atlanır, veri zaten CSV'dedir.
3. **Canlı** (`LiveMode = true`): `SymbolData` açılışta `SymbolData` klasöründeki **tüm** CSV'leri (seçili sembol ve periyottan bağımsız) paralel olarak belleğe yükler. Veri, `"SEMBOL|PERIYOT"` anahtarlı bir sözlükte, zamana göre sıralı bar listesi olarak tutulur. Taramadan gelen barlar zaman damgasına göre birleştirilir: aynı zamanlı bar güncellenir, yeni bar eklenir.

## Dosya yapısı

```
<Matriks klasörü>\AlgoPIQT\SymbolData\<SEMBOL>\<SEMBOL><PERIYOT>.csv
örn. C:\MatriksIQ\AlgoPIQT\SymbolData\GARAN\GARANMin1.csv
```

CSV biçimi (`;` ayraçlı, ondalık nokta, yerel saat):

```
Date;Time;Open;High;Low;Close;WClose;Volume
07.12.2026;17:57;137.6;137.6;137.5;137.6;137.5815;18489
```

Periyot adı dosya adındaki gibidir: `Min1`, `Min5`, `Min15`, `Day` vb. Eski, virgüllü ondalık biçimi de okunur.

## Portlar (yalnızca 127.0.0.1)

| Port | Yön | Kullanım |
|---|---|---|
| **9500** | Tarama → Strateji | Tarama bar gönderir |
| **9501** | İstemci ↔ Strateji | İstek atılır, cevap gelir |

## Sorgu soketi (9501)

Metin tabanlı, her istek tek satır, satır sonu `\n`. Bağlanıp istek gönderin, cevabı okuyun.

### Bar isteği

```
GET;SEMBOL;PERIYOT;adet;baslangicTicks
```

- `adet`: son kaç bar (`0` = hepsi)
- `baslangicTicks`: bu zamandan (dahil) sonrası (`0` = sınırsız). Zaman, .NET `DateTime.Ticks` değeridir.

### Cevap

```
OK;n
SEMBOL;PERIYOT;ticks;Open;High;Low;Close;WClose;Volume    ← n satır
...
END
```

Hata durumunda tek satır: `ERR;mesaj`. Sembol veya periyot yüklü değilse `OK;0` ve ardından `END` döner.

`ticks`, 0001-01-01'den beri geçen 100 nanosaniyelik birimdir (.NET `DateTime.Ticks`). Python'da: `datetime(1,1,1) + timedelta(microseconds=ticks // 10)`.

### Diğer komutlar

| İstek | Cevap |
|---|---|
| `LIST;SEMBOL` | `OK;n`, ardından n satır `PERIYOT;barSayisi`, `END`. Sembol için yüklü periyotları verir. |
| `PING` | `OK;0` |

### Örnek (Python)

```python
import socket
from datetime import datetime, timedelta

def piqt_get(sembol, periyot, adet=0, baslangic_ticks=0, host="127.0.0.1", port=9501):
    with socket.create_connection((host, port), timeout=10) as s:
        s.sendall(f"GET;{sembol};{periyot};{adet};{baslangic_ticks}\n".encode())
        f = s.makefile("r", encoding="utf-8")
        ilk = f.readline().strip()
        if not ilk.startswith("OK;"):
            raise RuntimeError(ilk)
        barlar = []
        for satir in f:
            satir = satir.strip()
            if satir == "END":
                break
            _, _, ticks, o, h, l, c, w, v = satir.split(";")
            zaman = datetime(1, 1, 1) + timedelta(microseconds=int(ticks) // 10)
            barlar.append((zaman, float(o), float(h), float(l), float(c), float(w), float(v)))
        return barlar

print(piqt_get("GARAN", "Min1", 500))
```

## Tarama → Strateji soketi (9500)

Taramanın kullandığı iç protokoldür. Her satır bir bardır:

```
SEMBOL;PERIYOT;ticks;Open;High;Low;Close;WClose;Volume
```

Strateji bu barı ilgili serideki aynı zamanlı barla değiştirir ya da sona ekler. Strateji sonradan başlarsa, taramanın bağlanmadan önce yazdığı barlar CSV'den tazelenir.

## Kurulum

1. İki dosyayı Matriks'e ekleyin.
2. Tarama: sembol listesi ve periyotla çalıştırın (dakikada bir önerilir). Dosya adındaki periyotta sayı yoksa (`Min`), bar zamanlarından hesaplanır (`Min1`, `Min5`...).
3. Strateji: backtestle CSV'leri oluşturun, canlıda çalıştırın. Canlıda Debug'da şu satır görünmelidir: `PIQT yüklendi: N seri, M bar ...`

## Notlar

- Soketler yalnızca `127.0.0.1`'de dinler, kimlik doğrulama yoktur.
- Strateji yeniden başlatılırsa portlar bir önceki örnekten devralınır. Eski örnek bir önceki sürümden kalmışsa Matriks'in yeniden başlatılması gerekebilir. Bu durumda Debug'da `PIQT soket hatası` görünür.
- Tüm CSV'ler belleğe alınır (bar başına yaklaşık 56 bayt). Çok sayıda sembol ve periyotta RAM kullanımına dikkat edin.
- Taramanın yalnızca gördüğü son bar penceresi kadar veri gönderebilmesi nedeniyle, tarama uzun süre kapalı kalırsa aradaki barlar eksik kalır. Bu durumda Debug'da `BOŞLUK` uyarısı çıkar. Eksik barları backtestle yeniden yazdırın.
