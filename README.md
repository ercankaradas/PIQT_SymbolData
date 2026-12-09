# PIQT SymbolData

MatriksIQ'daki bar verisini dosyaya yedekler ve canlıda tek bir yerden sorgulanabilir hâle getirir. Başka bir program (ör. Python) yerel soket üzerinden istediği sembol ve periyodun barlarını çekebilir.

İki dosyadan oluşur:

| Dosya | Tür | Görevi |
|---|---|---|
| `PIQT_SymbolData.mtxiq` | Strateji | Backtest optimizasyonunda barları CSV'ye yazar. Canlıda tüm CSV'leri belleğe alır, taramadan gelen barları ekler ve sorgulara cevap verir. |
| `PIQT_SymbolData_Exp.mtxiq` | Tarama | Sembollerin yeni barlarını CSV'ye yazar ve aynı barları stratejiye iletir. |

## Hızlı başlangıç

1. İki `.mtxiq` dosyasını indirip MatriksIQ'ya ekleyin (dosyaya tıklayın, sonra **Download raw file** düğmesine basın).
2. **Backtest optimizasyonu:** Stratejiyi, verisini istediğiniz **semboller ve periyotlar** için backtest optimizasyonuyla çalıştırın. (Normal backtest tek sembol ve tek periyotla çalışır. Optimizasyonda birden çok sembol ve periyot seçilebilir.) Geçmiş veriler CSV dosyalarına yazılır ve böylece yedeklenmiş olur.
3. **Canlı:** Aynı stratejiyi sembolden bağımsız çalıştırın (sembol seçimi önemli değildir, varsayılan kalabilir). Strateji, dosyalardaki **tüm** sembol ve periyotları okur. Debug'da şu satır görünmelidir: `PIQT yüklendi: N seri, M bar ...`
4. **Tarama:** Taramayı sembol listesi ve periyotla çalıştırın (dakikada bir önerilir). Yeni gelen barlar hem stratejideki veriye hem CSV dosyasına birleştirilir.

Sonrasında istemciler `127.0.0.1:9501` üzerinden veri sorgulayabilir ([Sorgu soketi](#sorgu-soketi-9501)).

## Dosya yapısı

```
<Matriks klasörü>\AlgoPIQT\SymbolData\<SEMBOL>\<SEMBOL><PERIYOT>.csv
```

Periyot adı dosya adındaki gibidir: `Min1`, `Min5`, `Min15`, `Day` vb.

CSV biçimi (`;` ayraçlı, ondalık nokta, yerel saat):

```
Date;Time;Open;High;Low;Close;WClose;Volume
07.12.2026;17:57;137.6;137.6;137.5;137.6;137.5815;18489
```

Eski, virgüllü ondalık biçimi de okunur. Dosya adında periyot sayısı yoksa (`Min`), sayı bar zamanlarından hesaplanır.

## Sorgu soketi (9501)

Yalnızca `127.0.0.1`. Metin tabanlı, her istek tek satır, satır sonu `\n`. Bağlanıp isteği gönderin, cevabı okuyun.

### Bar isteği

```
GET;SEMBOL;PERIYOT;adet;baslangicTicks
```

- `adet`: son kaç bar (`0` = hepsi)
- `baslangicTicks`: bu zamandan (dahil) sonrası (`0` = sınırsız)

### Cevap

```
OK;n
SEMBOL;PERIYOT;ticks;Open;High;Low;Close;WClose;Volume    ← n satır
...
END
```

Hata durumunda tek satır: `ERR;mesaj`. Sembol veya periyot yüklü değilse `OK;0` ve ardından `END` döner.

`ticks`, .NET `DateTime.Ticks` değeridir (0001-01-01'den beri geçen 100 nanosaniyelik birim). Python'da: `datetime(1,1,1) + timedelta(microseconds=ticks // 10)`.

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

# sembol ve periyodu kendi kullandığınız değerlerle değiştirin
barlar = piqt_get("SEMBOL", "Min1", adet=500)
```

## Notlar

- Soketler yalnızca `127.0.0.1`'de dinler, kimlik doğrulama yoktur.
- Tüm CSV'ler belleğe alınır (bar başına yaklaşık 56 bayt). Çok sayıda sembol ve periyotta RAM kullanımına dikkat edin.
