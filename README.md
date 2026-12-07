# TTG Staj Projesi

Bu depo, staj sürecinde verilen görevlerin çözümlerini içerir.

Proje üç bölümden oluşuyor, üçü de tamamlandı: **Python temelleri**,
**Flask + SQLite REST API** ve **React + Ant Design frontend**.

## Klasör Yapısı

```
python_basics/   -> Görev 2-7: sayı filtreleme, faktöriyel, regex'ler, tire ekleme
backend/         -> Görev 8-15, 21: Flask + SQLite REST API
frontend/        -> Görev 16-22: React + Vite + Ant Design
fastapi_backend/ -> Görev 23: Ayni API'nin FastAPI ile yeniden yazilmis hali
go_backend/      -> Görev 24: Ayni API'nin Go ile yeniden yazilmis hali
```

## Python Görevleri Nasıl Çalıştırılır

```bash
cd python_basics
python 02_sayi_filtreleme.py
python 03_faktoriyel.py
python 04_parola_dogrulama.py
python 05_parola_regex.py
python 06_isim_regex.py
python 07_tire_ekleme.py
```

### Görevlerin İçeriği

| Dosya | Görev |
|---|---|
| `02_sayi_filtreleme.py` | 2000-3200 arasında 7'ye bölünen, 5'in katı olmayan sayıları bulur |
| `03_faktoriyel.py` | Faktöriyeli hem döngü hem recursive ile hesaplar |
| `04_parola_dogrulama.py` | Parola kurallarını manuel mantıkla kontrol eder |
| `05_parola_regex.py` | Aynı kontrolü tek bir regex ile yapar |
| `06_isim_regex.py` | İsim + göbek adı (opsiyonel) + SOYİSİM formatını regex ile doğrular |
| `07_tire_ekleme.py` | Ardışık iki tek rakamın arasına `-` ekler |

## Backend (Flask + SQLite) Nasıl Çalıştırılır

```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac/Linux

pip install -r requirements.txt
python app.py
```

Sunucu `http://127.0.0.1:5000` adresinde çalışır. İlk çalıştırmada
`movies.db` dosyası otomatik oluşturulur.

### Endpoint'ler

| Method | Endpoint | Açıklama |
|---|---|---|
| GET | `/` | Tüm filmleri (id, year, title) year'a göre artan sıralı döndürür |
| GET | `/movies?year=1983` | Belirli yıla ait filmleri döndürür |
| POST | `/movies` | Yeni film ekler (body: `year`, `title`) |
| PUT | `/movies` | Mevcut filmi günceller (body: `id`, `year`, `title`) |
| DELETE | `/movies?year=2023` | Query param ile o yıldaki filmleri siler |
| DELETE | `/movies/2023` | Path param ile o yıldaki filmleri siler |
| GET | `/search?title=matrix` | Title alanında LIKE ile arama yapar |

Silme endpoint'leri, silinen filmlerin isimlerini de (`deleted_titles`)
cevapla birlikte döner. `flask-cors` ile React uygulamasının farklı
porttan (5173) istek atabilmesi sağlandı.

### Postman ile Test

`backend/postman_collection.json` dosyası Postman'e **File > Import** ile
eklenip her endpoint tek tek test edilebilir.

### Notlar

- Tüm SQL sorguları parametreli (`?` placeholder) yazıldı, SQL injection
  riski yok.
- Eksik/geçersiz istekler (boş alan, olmayan kayıt, yanlış tip) uygun HTTP
  status kodlarıyla (400/404) ve açıklayıcı JSON mesajıyla dönüyor.
- `venv/`, `movies.db`, `__pycache__/` gibi dosyalar `.gitignore` ile
  hariç tutuldu, GitHub'a yüklenmedi.

## Frontend (React + Vite + Ant Design) Nasıl Çalıştırılır

Backend'in ayrı bir terminalde çalışıyor olması gerekir (yukarıdaki
adımlarla `http://127.0.0.1:5000` üzerinde ayakta olmalı).

```bash
cd frontend
npm install
npm run dev
```

Uygulama `http://localhost:5173` adresinde açılır.

### Özellikler

| Özellik | Açıklama |
|---|---|
| DatePicker | Yıl seçimi için Ant Design DatePicker bileşeni kullanıldı |
| Yükle | Sayfa boş açılır, "Yükle" butonuna basınca `GET /` ile filmler çekilir |
| Arama | Ant Design Search Input ile `GET /search?title=X` (SQL LIKE) üzerinden arama yapılır |
| Ekle | Modal içinde form doldurulup `POST /movies` ile yeni film kaydedilir |
| Güncelle | Mevcut film bilgileri formda gösterilip `PUT /movies` ile güncellenir |
| Dışa Aktar | Tablo verisi CSV veya Excel (.xlsx) olarak indirilebilir |

### Notlar

- API çağrıları `src/api.js` içinde tek bir yerden yönetiliyor (axios).
- Hatalı işlemlerde (`try/catch` benzeri `.catch(...)`) kullanıcıya Ant
  Design `message` bileşeniyle bilgilendirme yapılıyor, sayfa çökmüyor.
- `node_modules/` ve `dist/` `.gitignore` ile hariç tutuldu, GitHub'a
  yüklenmedi — `npm install` ile herkes kendi ortamını kurabilir.


## Ek Çalışmalar

Aynı Movies API, iki farklı teknolojiyle yeniden yazıldı. Her ikisi de
Flask sürümüyle birebir aynı endpoint yapısını kullanıyor, bu sayede
React frontend'i sadece `baseURL` değiştirilerek her üçüyle de
çalışacak şekilde tasarlandı.
 
### FastAPI (Görev 23)
 
Aynı REST API'nin FastAPI ile yeniden yazılmış hali `fastapi_backend/`
klasöründe. Çalıştırmak için:

```bash
cd fastapi_backend
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
 
Sunucu `http://127.0.0.1:8000` adresinde çalışır.
 
Otomatik oluşan dokümantasyon (Swagger UI): `http://127.0.0.1:8000/docs`
— her endpoint buradan "Try it out" ile Postman'e gerek kalmadan test
edilebilir.

### Go (Görev 24)
 
Aynı REST API'nin Go (yalnızca standart kütüphane kullanılarak)
yeniden yazılmış hali `go_backend/` klasöründe. Çalıştırmak için:
 
```bash
cd go_backend
go run main.go
```
 
Sunucu `http://127.0.0.1:8002` adresinde çalışır ve başlangıçta 5 örnek
film (`seedData`) ile otomatik doluyor, ekstra veri eklemeye gerek kalmadan
test edilebilir.

Derleyip `.exe` olarak da çalıştırılabilir:
```bash
go build -o movies-api.exe main.go
.\movies-api.exe
```

Her iki backend de Postman ile uçtan uca test edildi (GET, POST, PUT,
DELETE, hata durumları). 

## Genel Notlar

- Tüm Python scriptleri ve backend endpoint'leri Postman ile ayrı ayrı
  test edildi.
- Frontend, backend ile birlikte çalıştırılıp tüm özellikler (yükleme,
  arama, ekleme, güncelleme, dışa aktarma) uçtan uca test edildi.
- FastAPI ve Go backend'leri Postman ile ayrı ayrı test edildi; endpoint 
  yapıları Flask sürümüyle birebir aynı olduğu için React frontend'i baseURL 
  değiştirilerek bunlarla da çalışacak şekilde tasarlandı.













  SLAYT 01 — Otomotiv montajında kameralı kalite kontrolü
--------------------------------------------------------------------------

Literatür taraması ve pilot önerisi

Lastik, panel aralığı ve parça montajı

Temsili görsel

SLAYT 02 — Hat sonunda hangi kusurları görebiliriz?
--------------------------------------------------------------------------

Kapsam
Bitmiş araçta üç örnek kalite kontrolü

Takılı lastik
Lastiğin ebat veya model bilgisi araç siparişiyle uyuşuyor mu?

Kapı birleşimi
Panel açıklığı ve yüzey hizası tolerans içinde mi?

Kapak veya çıta
Parça var mı, doğru yerde mi ve tam oturmuş mu?

SLAYT 03 — İncelenen 9 kaynak
--------------------------------------------------------------------------

Literatür taraması
Her kaynak için kurulum, yöntem, sonuç ve projeye aktarılabilecek fikirler

1. Rio-Torto · dijital parça listesi

2. Staněk · araç üzerinde jant kontrolü

3. Lam · lastik yanak yazısı

4. LEONI · lastik ve jant istasyonları

5. Kholkhujaev · panel aralığı ve hiza

6. Lu · küçük parça montajı

7. Nazeri · çok açılı cıvata kontrolü

8. Dufek · kapı ön montajı

9. Unblink3D · 3B konnektör kontrolü

SLAYT 04 — Hybrid Quality Inspection for the Automotive Industry: Replacing the Paper-Based Conformity List through Semi-Supervised Object Detection and Simulated Data
--------------------------------------------------------------------------

1. Rio-Torto ve ekibi
Kâğıt kontrol listesi yerine araç başına dijital parça listesi

Aracı tanı
Barkodu oku ve fabrika kaydını aç

Parçaları bul
Görüntüden parçayı ve tipini belirle

Listeyle karşılaştır
Beklenen ile görüleni eşleştir

Operatöre göster
Şüpheli sonucu doğrulat ve kaydet

Ne yaptılar?
PSA Mangualde için, araçtaki seçeneklere göre değişen kâğıt kontrol listesini dijitalleştirdiler. Operatör, işaretlenen parçaları giyilebilir cihazdan görüp sonucu doğrulayabiliyor.

Kamera düzeni
Önerilen istasyonda araç birkaç sabit açıdan görüntüleniyor. Gerçek görüntü deneyi için üretim hattında elde edilen araç videoları kullanıldı.

Rio-Torto ve ark., 2022 · Applied Sciences  |  Şekil 2 ve §3.1 · Sistem mimarisi
Bağlantı — https://www.mdpi.com/2076-3417/12/11/5687

SLAYT 05 — Parçayı bulmak ve tipini tanımak
--------------------------------------------------------------------------

1. Rio-Torto ve ekibi
Aynı parçanın farklı donanım seçenekleri iki aşamada ayrılıyor

Konum
Detectron2 önce genel parça sınıfını ve görüntüdeki kutusunu buluyor. Örneğin dış aynanın nerede olduğunu tespit ediyor.

Varyant
Bulunan parça, görsel bir katalogdaki örneklerle karşılaştırılıyor. CBIR denen görüntü benzerliği araması, uygun parça kodunu seçiyor.

Sentetik veri
kSim9 ile 49 araç konfigürasyonu üretildi. 1.960 etiketli eğitim ve 490 doğrulama görüntüsü elde edildi. Veri 53 genel sınıf ve 150 parça kodu içeriyor.

Gerçek hatta uyarlama
Önce sentetik görüntülerle eğitim yaptılar. CUT ile bu görüntüleri gerçek hattın görünümüne yaklaştırdılar. Güvenli model tahminlerini gerçek kareler için geçici etiket olarak kullandılar.

Rio-Torto ve ark., 2022 · Applied Sciences  |  §3.2–3.3.4 · Veri ve eğitim
Bağlantı — https://www.mdpi.com/2076-3417/12/11/5687

SLAYT 06 — Simülasyondan gerçek hatta geçiş
--------------------------------------------------------------------------

1. Rio-Torto ve ekibi
10 gerçek araçtan alınan 100 görüntüyle araç başına parça listesi karşılaştırıldı

Tablo
Deney koşulu | Araç bazında F1
Güncellenmiş sentetik veriyle temel model | 0,455
Görüntüleri hatta benzetme (CUT) | 0,513
CUT + gerçek karelerde geçici etiket + katalog uyarlama | 0,565
Sabit kamera senaryosu ve sonuç düzeltme · simüle edilmiş düzen | 0,601

F1, yanlış ve kaçırılan tespitleri birlikte özetler. Sabit kamera düzeni önerisini kendi hattımızda ölçmemiz gerekir.

Rio-Torto ve ark., 2022 · Applied Sciences  |  Tablo 4 · Seçili satırlar
Bağlantı — https://www.mdpi.com/2076-3417/12/11/5687

SLAYT 07 — Real-Time Wheel Detection and Rim Classification in Automotive Production
--------------------------------------------------------------------------

2. Staněk ve ekibi
Škoda üretim hattında dört jantın tipini ve çapını kontrol etme

Makaledeki Şekil 2. Konveyörün iki yanındaki kameralar.
Görseldeki etiketler — Camera A, Camera B

Kurulum
Mladá Boleslav’daki Škoda hattına iki Logitech BRIO 4K Stream Edition yerleştirildi. Biri sağ, diğeri sol tarafı görüyor.

Çekim koşulları
Konveyör yaklaşık 11,5 cm/sn ilerliyor. Çalışma vardiyalarında Full HD, saniyede bir kare alındı. Alan birden fazla kaynakla aydınlatılıyor.

Toplanan veri
Kullanılamayan kayıtlar çıkarıldığında iki kameradan toplam yaklaşık 34 saat görüntü kaldı. Operatörler ve nesneler tekerleği örtebiliyor.

Staněk ve ark., 2023 · IEEE ICIP  |  §3.1 ve Şekil 2 · Kamera düzeneği
Bağlantı — https://arxiv.org/html/2304.06560

SLAYT 08 — Tekerleği bulma, jantı tanıma ve ölçme
--------------------------------------------------------------------------

2. Staněk ve ekibi
Parça tespiti, jant sınıflandırması ve çap ölçümü ayrı işlemler

Makaledeki Şekil 3. İki kameradan art arda gelen kareler.

Tespit
CVAT ile araç ve tekerlek kutuları işaretlendi. CWD1500 verisiyle önceden eğitilmiş YOLOv5s, 50 eğitim turu boyunca uyarlandı.

Sınıflandırma
WHEEL22, 3.300 jant görüntüsü içeriyor. EfficientNet ile 21 jant tipi ve bir örtülme sınıfı ayrıldı. Aynı araç farklı veri kümelerine bölünmedi.

Boyut ve takip
RB600 ile jant ve bijonlar bulundu. İncelenen araçlardaki 112 mm bijon dairesi çap için ölçek oldu. Ardışık kareler aynı tekerleğe bağlandı.

Staněk ve ark., 2023 · IEEE ICIP  |  §3.1–3.5 ve Şekil 3
Bağlantı — https://arxiv.org/html/2304.06560

SLAYT 09 — Tek kare ve araç bazında jant sonuçları
--------------------------------------------------------------------------

2. Staněk ve ekibi

Tablo
Test edilen işlem | Sonuç | Deney kapsamı
Tekerleği bulma | 0,993 mAP@0,5 | CWD1500 test verisi, YOLOv5s
Jant tipini sınıflandırma | %98,72 doğruluk | WHEEL22 test görüntüleri, EfficientNet
Kareleri birleştirerek jant tipini seçme | %100 doğruluk | 500 araç içeren 10 saatlik test videosu
İki kameradan birer kareyi işleme | 0,4 sn ortalama | Tüm işlem akışı, RTX 2070

Bizim için temel fikir, dört konumu araçla ilişkilendirmek ve birkaç kareyi birlikte kullanmak. Lastik tipi için ayrıca yanak kodu okunmalı.

Staněk ve ark., 2023 · IEEE ICIP  |  Tablo 1 ve §3.3–3.5
Bağlantı — https://arxiv.org/html/2304.06560

SLAYT 10 — A vision-based weigh-in-motion approach for vehicle load tracking and identification
--------------------------------------------------------------------------

3. Lam ve ekibi
Hareketli aracın lastiğinden ebat çıkarma ve araç yükünü tahmin etme

Makaledeki Şekil 3. Ağırlık tahmini için tekerleğe bakan kamera.
Görseldeki etiketler — Pre-calculation zone, Tire image, Weight estimation camera

İki kamera
Saha testinde iPhone 8 lastiği yaklaşık 1 m’den görüntüledi. Araç 5 km/sa hızdaydı. Yukarıdaki ikinci kamera aracı takip etti.

Eğitim verisi
600 fotoğrafta lastik, jant ve yanak yazısı etiketlendi. 420 görüntü eğitim, 180 görüntü doğrulama için ayrıldı.

Model
YOLOv8, önceden öğrenilmiş ağırlıklarla bu üç sınıfa uyarlandı. Eğitim için 840 ek örnek parlaklık, gürültü ve bulanıklıkla oluşturuldu.

Lam ve ark., 2025 · Computer-Aided Civil and Infrastructure Engineering  |  §2.1–2.2, Şekil 3 ve Tablo 1
Bağlantı — https://onlinelibrary.wiley.com/doi/full/10.1111/mice.13461

SLAYT 11 — Kabartmalı lastik yazısı nasıl okunuyor?
--------------------------------------------------------------------------

3. Lam ve ekibi
Yazı bölgesini bulma ve karakterleri OCR’a hazırlama

Şekil 9. Kavisli yazının düzleştirilmesi.
(a) Curved form
(b) Straight form
KUMHO | 225/60 R17 99V

Şekil 10. Eşikleme ve gürültü temizliği.
Görseldeki işlem adları — Image binarization → Morphology operation
Görseldeki yazı — 225/60 R17 99V | KUMHO

Görüntüyü düzleştir
Yanağın kavisini düzelterek harf ve rakamları aynı satıra yaklaştırıyorlar.

Yazıyı ayır
Otsu yöntemi ile açık ve koyu bölgeler ayrılıyor. Küçük, bağlantısız gürültü parçaları siliniyor.

Metne çevir
Açık kaynak OCR temizlenmiş görüntüyü harf ve rakamlara çeviriyor. Ebat, yük ve hız bilgisi koddan ayrıştırılabiliyor.

Lam ve ark., 2025 · Computer-Aided Civil and Infrastructure Engineering  |  §2.2.2, Şekil 9–10
Bağlantı — https://onlinelibrary.wiley.com/doi/full/10.1111/mice.13461

SLAYT 12 — 225/60 R17 kodunun görüntüden okunması
--------------------------------------------------------------------------

3. Lam ve ekibi

Makaledeki Şekil 11. Yanak yazısının karakter tanıma sonucu.
Görseldeki OCR çıktısı — "KUMHO" ve "225/60 R17 99V"

Gösterilen sonuç
Örnek görüntüde 225/60 R17 ebatı çıkarıldı. Makale, lastik ve yazı bölgesi tespiti için doğrulama eğrileri de veriyor.

Eksik ölçüm
Lastik kodunu eksiksiz okuma yüzdesi ve yanlış montajı yakalama oranı ayrı olarak raporlanmıyor. Çalışmanın amacı araç yükü tahmini.

Bizim için
Pilot, okunan kodu araç ve tekerlek konumu için beklenen kodla karşılaştırabilir. Okuma başarısı ile yanlış lastik yakalama başarısını ayrı ölçebiliriz.

Lam ve ark., 2025 · Computer-Aided Civil and Infrastructure Engineering  |  §2.2.1–2.2.2, Şekil 7 ve 11
Bağlantı — https://onlinelibrary.wiley.com/doi/full/10.1111/mice.13461

SLAYT 13 — Smart cameras target automotive inspection
--------------------------------------------------------------------------

4. LEONI saha uygulaması
Lastik ve jantlar araca takılmadan önce çap, desen ve sıra kontrolü

Üstten çap ölçümü
Cognex In-Sight 5300 (1.600 × 1.200), kubbe aydınlatması ve renk filtresi. Görüntüdeki gölgeyi azaltıp lastiğin iç çapını ölçtüler.

Yandan desen kontrolü
Cognex In-Sight 5100 (640 × 480) ve iki yandan aydınlatma. PatMax, diş desenini hat kontrol cihazının seçtiği desenle karşılaştırdı.

Çekim ve karar
Lastik fotoseli kestiğinde iki kamera çekim aldı. PLC, beklenen tip bilgisini sağladı. Uyuşmazlıkta operatöre alarm gösterildi.

Görüntü yöntemi
Akıllı kamera yazılımı desen eşleştirme ve görüntü kuralları kullanıyor. Operatör yeni tipleri tanıtabiliyor ve eşikleri ayarlayabiliyor.

James Reed, 2014 · Vision Systems Design · LEONI saha yazısı  |  Diameter and tread · Şekil 1–2
Bağlantı — https://www.vision-systems.com/cameras-accessories/article/16737325/smart-cameras-target-automotive-inspection

SLAYT 14 — Dokuz istasyonda üç doğrulama adımı
--------------------------------------------------------------------------

4. LEONI saha uygulaması

Tablo
İstasyon sayısı | Ne kontrol edildi? | Karar için kullanılan özellik
4 | Tek başına lastik | İç çap ve diş deseni
3 | Tek başına jant | Jant rengi ve görsel özellikleri
2 | Jant ve lastik takımı | Çap, desen, dört ana tekerlek ve bir yedek sırası

Yazı bir saha uygulamasını gösteriyor. Doğruluk ve yanlış alarm oranı yayınlanmamış. Bizim için değerli örnek, görüntü kararını beklenen parça tipiyle bağlamak.

James Reed, 2014 · Vision Systems Design · LEONI saha yazısı  |  Moving targets ve Checks and balances
Bağlantı — https://www.vision-systems.com/cameras-accessories/article/16737325/smart-cameras-target-automotive-inspection

SLAYT 15 — Non-Contact Articulated Robot-Integrated Gap and Flushness Measurement System for Automobile Assembly
--------------------------------------------------------------------------

5. Kholkhujaev ve ekibi
Boyalı gövdede panel aralığı ve yüzey hizası ölçümü

Makaledeki Şekil 3. Robotlu ölçümün Ar-Ge laboratuvarındaki görüntüsü.

Ölçülen iki değer
Gap, iki panel kenarı arasındaki açıklık. Flushness, bir yüzeyin diğerine göre içeri veya dışarı ne kadar taşması.

Donanım
Robot kolunda 405 nm çizgi lazeri ve Basler ace acA2500-14uc kamera var. Kamera 2.590 × 1.942 piksel ve 8 mm lens kullanıyor.

Ortam
Boyalı gövde ölçüm noktasında duruyor. Ölçüm laboratuvarında ortam ışığı kapatılarak yansıma ve boya renginin etkisi azaltılıyor.

Kholkhujaev ve ark., 2022 · IEEE Access  |  §II ve Şekil 3 · Ölçüm donanımı · CC BY 4.0
Bağlantı — https://qualityengineering.polito.it/content/download/782/4340/file/2022_Kholkhujaev_IEEE_gap_flushness.pdf

SLAYT 16 — Lazer çizgisinden milimetre hesabı
--------------------------------------------------------------------------

5. Kholkhujaev ve ekibi
Geometri tabanlı görüntü işleme ve kalibrasyon

Makaledeki Şekil 6. Lazer görüntüsünden ölçü sonucuna işlem sırası.
Görseldeki işlem sırası
1. Taking an image on specified distance
2. Extraction of Ultraviolet light from RGB
3. Grayscale conversion
4. Center of mass algorithm
5. CoM k-means clustering
6. Circle Fit algorithm
7. Pixel to mm conversion
8. Result

Çizgiyi ayır
Kamera lazer düzlemine göre 60° konumda. Mor lazer çizgisi renkli görüntüden ayrılıyor ve gri tonlu görüntüye dönüştürülüyor.

Panel kenarlarını bul
Çizginin merkez noktaları çıkarılıyor. Noktalar iki panele ayrılıp kenar biçimi daire uydurma ile hesaplanıyor.

Kalibre et ve ölç
Piksel farkı, kalibrasyonla milimetreye çevriliyor. Sistem aralık ile yüzey farkını iki ayrı sayı olarak veriyor.

Kholkhujaev ve ark., 2022 · IEEE Access  |  §II–IV ve Şekil 6 · CC BY 4.0
Bağlantı — https://qualityengineering.polito.it/content/download/782/4340/file/2022_Kholkhujaev_IEEE_gap_flushness.pdf

SLAYT 17 — Aralık ve hiza ölçümünün doğrulanması
--------------------------------------------------------------------------

5. Kholkhujaev ve ekibi

Makaledeki Şekil 21. Gerçek boyalı gövdedeki ölçüm noktaları.
Görseldeki ölçüm noktaları — (a) 1–8, (b) 9–11, (c) 12–15

Ölçüm belirsizliği
Genişletilmiş belirsizlik panel aralığında 0,221 mm, yüzey seviye farkında 0,177 mm. Ölçüm sonucunun etrafındaki belirsizlik payıdır.

Nasıl doğruladılar?
Kalibrasyon ve tekrarlı ölçümle sistemi karakterize ettiler. Gerçek gövde üzerinde seçili noktaları incelediler.

Bizim için
Önce tek panel birleşiminde referans ölçümle karşılaştırma yapabiliriz. Kabul kararı için kendi ürün toleranslarımızı kullanırız.

Kholkhujaev ve ark., 2022 · IEEE Access  |  §V–VI ve Şekil 21 · CC BY 4.0
Bağlantı — https://qualityengineering.polito.it/content/download/782/4340/file/2022_Kholkhujaev_IEEE_gap_flushness.pdf

SLAYT 18 — Application of the Improved YOLOv12 Model in the Task of Error and Missing Installation Prevention for Small Components in Automobile Final Assembly Workshops
--------------------------------------------------------------------------

6. Lu ve ekibi
Otomobil son montajında küçük parça ve montaj hatası tespiti

Makaledeki Şekil 1. YOLOv12-SO modeli ve karar akışı.
Model şemasındaki etiketler
Training Optimization (Mosaic & Copy-Paste)
Conv, C3k2, Concat, upsample, A2C2f, CBAM
P2, P3, P4, P5 → Detect Head → Focal Loss
Missing | Wrong | Correct

Sorun
Konnektör, conta ve klips gibi parçalar, kapı veya ön konsol görüntüsünde çok az yer kaplıyor. Kablolar ve üst üste gelen parçalar tespiti zorlaştırıyor.

Model
YOLOv12’ye küçük ayrıntılar için yüksek çözünürlüklü P2 katmanı ve ilgili görüntü bölgelerine ağırlık veren CBAM eklendi.

Karar
Sistem bulduğu parçanın tipini, konumunu ve gerekiyorsa açısını montaj şartnamesinde tanımlanan değerlerle karşılaştırıyor.

Lu ve ark., 2025 · IEEE AIPMV  |  §I–III, s. 185–187
Bağlantı — https://doi.org/10.1109/AIPMV67185.2025.11290704

SLAYT 19 — Model neyle ve nasıl eğitildi?
--------------------------------------------------------------------------

6. Lu ve ekibi

Veri
Son montaj atölyesinden 4.863 görüntü (2.448 × 2.048). 12.842 nesne işaretlendi. Nesnelerin %33’ü küçük parça olarak sınıflandırıldı.

Veri ayrımı
3.891 eğitim, 486 doğrulama ve 486 test görüntüsü. Kamera marka ve modeli makalede belirtilmiyor.

Eğitim ayarları
Girdi 640 × 640 piksele ölçeklendi. RTX 4060 üzerinde 150 eğitim turu ve 32 örneklik gruplar kullanıldı.

Zor örnekler
Mosaic ve Copy-Paste ile eğitimde örnekler çeşitlendirildi. Focal Loss, modelin zor örneklere daha fazla ağırlık vermesini sağladı.

Lu ve ark., 2025 · IEEE AIPMV  |  §III–IV, s. 187–188
Bağlantı — https://doi.org/10.1109/AIPMV67185.2025.11290704

SLAYT 20 — Test skoru ve vardiya başına yanlış alarm
--------------------------------------------------------------------------

6. Lu ve ekibi

Makaledeki özgün Tablo I. Model varyantlarının test karşılaştırması.
TABLE I. PERFORMANCE COMPARISON OF THE MODELS
Model | GFLOPs | FPS | Precision/% | Recall/% | mAP50/%
YOLOv8n (baseline) | 5.9 | 62 | 93.55 | 93.38 | 94.43
YOLOv12n | 6.3 | 68 | 95.36 | 94.14 | 96.07
YOLOv12n-P2 | 6.3 | 63 | 95.87 | 94.47 | 98.93
YOLOv12n-CBAM | 6.3 | 62 | 97.93 | 94.59 | 97.76
YOLOv12n-AugFL | 6.3 | 67 | 95.89 | 98.65 | 98.45
YOLOv12n-SO | 6.3 | 61 | 98.17 | 99.07 | 98.83

Model testi
YOLOv12n-SO: %98,83 mAP@0,5, %99,07 yakalama oranı (recall) ve 61 kare/sn model hızı. YOLOv8n temel modelinde mAP@0,5 %94,43.

Sahadaki sonuç
Yazarlar, günde 600 araç üreten hattaki vardiya başına yanlış alarmın 5,8’den 1,9’a düştüğünü bildiriyor.

Bizim için
Parça başına görüş bölgesi, tip, beklenen konum ve açı kuralı tanımlayabiliriz. Pilot ölçümünde model skoru ve operatör alarmı ayrı izlenir.

Lu ve ark., 2025 · IEEE AIPMV  |  Tablo I ve §V, s. 189 · Kullanıcı PDF’sinden tablo kesiti
Bağlantı — https://doi.org/10.1109/AIPMV67185.2025.11290704

SLAYT 21 — A Multi-Camera Vision-Based Approach for Fine-Grained Assembly Quality Control
--------------------------------------------------------------------------

7. Nazeri ve ekibi
Cıvatanın görünür oturma durumunu üç açıdan tespit etme

Makaledeki Şekil 1. Üst, orta ve alt kamera yerleşimi.
Görseldeki kamera yükseklikleri — 2,75 m, 1,95 m ve 1,00 m
Görseldeki yatay mesafe — yaklaşık 1,45 m

Kamera yerleri
Üst kamera yakın çerçeveye yukarıdan, orta kamera arka çerçeveye, alt kamera yakın çerçeveye önden bakıyor.

Veri
1.200 çekimden farklı ışık, örtülme ve birkaç mm’lik açıklık içeren 600 etiketli kare seçildi. Veri %70 / %15 / %15 ayrıldı.

Model
YOLOv8l modeli 50 tur eğitildi. Araştırmacılar COCO ağırlıklarıyla başlatmayı ve sıfırdan eğitimi de karşılaştırdı.

Nazeri ve ark., 2025 · EUSIPCO  |  §III ve Şekil 1 · CC BY 4.0
Bağlantı — https://arxiv.org/html/2509.23815v1

SLAYT 22 — Görülmeyen kamera açısında başarı düşüyor
--------------------------------------------------------------------------

7. Nazeri ve ekibi

Tablo
Eğitim ve test koşulu | mAP@0,5 | Model süresi
Üç açı birlikte · önceden eğitilmiş YOLOv8l | 0,995 | 9,0 ms
Üç açı birlikte · sıfırdan eğitim | 0,967 | 8,8 ms
Üst açıyla eğitim ve üst açıyla test | 0,959 | –
Üst açıyla eğitim ve orta açıyla test | 0,005 | –

Her hedef açıdan eğitim ve bağımsız test görüntüsü toplayabiliriz. Üretimden alınan ek örnekler nitel olarak değerlendirildi. 9 ms yalnızca model süresidir.

Nazeri ve ark., 2025 · EUSIPCO  |  Tablo I–III · Seçili test satırları
Bağlantı — https://arxiv.org/html/2509.23815v1

SLAYT 23 — Industrial Computer Vision for Automotive Quality Control
--------------------------------------------------------------------------

8. Dufek ve ekibi
Škoda kapı ön montajında çalışan endüstriyel kontrol

Parça gelir
İstasyonda çekim tetiklenir

Yerel işlem
Kamera görüntüsü hazırlanır

Bölge kontrolü
Sinir ağı seçilen bölgeleri inceler

Sonucu kaydet
Uygun / uygunsuz kararı operatöre gider

Kamera ve ışık
AXIS F9114 ve F2115 (Full HD, 2 MP) ile AMV MTXF ve HILI aydınlatma. Yerleşim, yansımayı, gölgeleri ve operatörün görüşü kapatmasını azaltacak şekilde seçildi.

Kontrol kapsamı
Kapıda 8 bölge, 17 olası kusur ve 47 durum tanımlandı. Eksik parça ve yanlış konum gibi durumlar kapı araç gövdesine takılmadan önce kontrol edildi.

Dufek ve ark., 2025 · Neural Network World  |  §3–4 ve Şekil 3 · İstasyon mimarisinden özet
Bağlantı — https://nnw.cz/doi/2025/NNW.2025.35.003.pdf

SLAYT 24 — Kapı istasyonunda eğitim ve hat sonuçları
--------------------------------------------------------------------------

8. Dufek ve ekibi

Eğitim
En az 1.000 görüntü içinde en az 100 kontrollü kusurlu durum. Sinir ağı etiketli bölge görüntüleriyle eğitildi. Model ailesi adı belirtilmedi.

Bağımsız doğrulama
En az 1.000 ek görüntü içinde en az 50 kusurlu örnek. Farklı donanım ve renk seçenekleri ile bağımsız kusur örnekleri kullanıldı.

Saha kullanımı
ML1’de yılda yaklaşık 5 milyon parça ve 3.000 tespit edilen kusur. ML2’de yaklaşık 2,5 milyon parça ve 1.200 tespit edilen kusur.

Başarı nasıl okunmalı?
Yazarlar pilotta %99,99’a yaklaşan genel doğruluk bildiriyor. Parça sayısı denetim hacmidir. Bizim pilotta kusur başına yakalama ve yanlış alarm ayrıca ölçülmeli.

Dufek ve ark., 2025 · Neural Network World  |  §4.4, §5.1 ve §5.4
Bağlantı — https://nnw.cz/doi/2025/NNW.2025.35.003.pdf

SLAYT 25 — Case Study – Seat Harness Electrical Connector Inspection
--------------------------------------------------------------------------

9. Unblink3D vaka yazısı
Koltuk döşenmeden önce klips ve konnektör oturmasını kontrol etme

Vaka yazısındaki araç koltuğu konnektörü.

Ne arıyor?
Tam oturmayan elektrik konnektörü, açık veya eksik klips. Çekim koltuk döşenmeden önce yapılıyor.

Donanım
Dört işbirlikçi Fanuc robot ve dört yapılandırılmış ışıklı 3B kamera. Işıktan parçanın üç boyutlu yüzey noktaları elde ediliyor.

Karar
ScanXtream, ölçülen noktaları önceden tanımlanan doğru konumla karşılaştırıyor. SPCWorks sonuçları kalite ekibine gösteriyor.

Unblink3D, 2021 · Tedarikçi vaka yazısı  |  The Solution · Tedarikçi görseli
Bağlantı — https://unblink3d.com/2021/08/16/case-study-seat-harness-electrical-connector-inspection/

SLAYT 26 — Tam oturma kontrolü neden erkene alınmış?
--------------------------------------------------------------------------

9. Unblink3D vaka yazısı

Önce ölç
Koltuk döşemesi takıldığında bağlantı görünmez oluyor. Kameralar konnektöre erişimin olduğu istasyonda konumu ölçüyor.

Kararı ilet
Tolerans dışı örnek işaretleniyor. Operatör kapatma işleminden önce bağlantıyı yeniden oturtabiliyor.

Raporlanan sonuç
Tedarikçi, üretim hızı düşmeden bütün koltukların denetlendiğini bildiriyor. Kusur yakalama doğruluğu ve yanlış alarm sayısı paylaşılmıyor.

Bizim için
Görünür parçayı hat sonunda, üstü kapanan parçayı montaj sırasında denetleyebiliriz. Her iki kontrolü aynı araç kalite kaydında birleştirebiliriz.

Unblink3D, 2021 · Tedarikçi vaka yazısı  |  The Solution ve The Results
Bağlantı — https://unblink3d.com/2021/08/16/case-study-seat-harness-electrical-connector-inspection/

SLAYT 27 — Beklenen donanımı görüntüyle doğrulama
--------------------------------------------------------------------------

Bulgular ve uygulama önerisi
Araç kimliği ve parça konumu, her kamera gözlemini doğru üretim kaydına bağlar

Araç kimliği
VIN veya hat kaydı

Beklenen donanım
Araç ve konum bazında

Kontrol bölgesi
Tekerlek, kapı, trim

Tespit veya ölçüm
OCR, 2B ya da 3B

Araç raporu
Karar ve kamera karesi

Operatör ekranındaki örnek
Sağ ön lastik
Beklenen 225/45 R18
Okunan 225/50 R18
Uygunsuz

Rio-Torto ve arkadaşları · Araç kaydı ve parça listesi
Bağlantı — https://www.mdpi.com/2076-3417/12/11/5687

SLAYT 28 — Her kusur için ölçülecek özellik
--------------------------------------------------------------------------

Bulgular ve uygulama önerisi
Gözlemi, o araca veya ölçüm noktasına ait referansla karşılaştırırız

Tablo
Kontrol | Görüntüden alınan bilgi | Karşılaştırma ve dayanak
Takılı lastik | Yanak yazısından ebat, yük/hız kodu. Gerektiğinde marka ve model. | O araç ve tekerlek konumu için beklenen lastik. Staněk, Lam ve LEONI.
Kapı aralığı ve hizası | Kalibre lazer profili ile aralık ve yüzey seviye farkı. | Ölçüm noktası başına teknik tolerans. Kholkhujaev.
Kapak ve çıta | Beklenen bölgede varlık ve konum. Gerekirse 3B oturma farkı. | Parça tipi ve montaj konumu. Lu ve Unblink3D.

Dayanaklar Staněk, Lam, LEONI, Kholkhujaev, Lu ve Unblink3D

SLAYT 29 — Kontrol noktası kusurun görünürlüğüne bağlı
--------------------------------------------------------------------------

Bulgular ve uygulama önerisi
Her istasyon sonucu aynı araç kimliğiyle kalite kaydına yazabilir

Parça takıldıktan hemen sonra
Örtülecek klips ve konnektör
Kapanmadan önce varlık ve oturma

Kalibre ölçüm istasyonu
Kapı, kaput veya bagaj kapağı
Belirli noktalarda panel aralığı ve hiza

Hat sonu
Takılı lastik ve jant
Görünen kapak, amblem ve çıta

Dayanaklar Dufek, Kholkhujaev, Staněk ve Unblink3D

SLAYT 30 — İlk pilot takılı lastik doğrulaması
--------------------------------------------------------------------------

İlk uygulama
Bir araç ailesi ve üretim kaydında tanımlı birkaç lastik seçeneği

Araç bilgisi
VIN veya hat kimliğinden konuma göre beklenen lastiği al.

Görüntü alımı
İki yandan tekerlekleri bul. Yakın çekim ve kontrollü ışığı karşılaştır.

Eşleştirme
OCR kodunu aynı araç ve tekerlek konumu için beklenen kodla karşılaştır.

Operatör kararı
Uygun, uygunsuz veya yeniden çekim durumunu görüntüyle birlikte göster.

Dayanaklar Rio-Torto, Staněk, Lam, LEONI ve Dufek

SLAYT 31 — Pilotun başarısını hat ölçütleriyle sınayalım
--------------------------------------------------------------------------

İlk uygulama
Operatör kontrolüyle paralel çalıştırıp kararları araç bazında karşılaştırırız

Hata yakalama
Kontrollü yanlış lastik örneklerinin ne kadarı bulundu?

Yanlış alarm
Doğru lastiklerin kaçına uygunsuzluk uyarısı geldi?

Yeniden çekim
Kaç kontrolde kod okunamadı veya görüntü yetersiz kaldı?

Uçtan uca süre
Tetikten operatör ekranındaki karara kadar geçen süre ne?
Testte normal, kontrollü hatalı ve okunamayan örnekleri ayrı takip ederiz.

Önerilen pilot değerlendirmesi

SLAYT 32 — Pilotu başlatmak için iki bilgiyi doğrulayalım
--------------------------------------------------------------------------

İlk uygulama

Üretim kaydı
Araç ve tekerlek konumu için beklenen lastik koduna erişim

Hat geometrisi
İki yanda görüş mesafesi, araç konumu ve kullanılabilir çevrim süresi

SLAYT 33 — Kaynakça (1–5)
--------------------------------------------------------------------------

1. Hybrid Quality Inspection for the Automotive Industry: Replacing the Paper-Based Conformity List through Semi-Supervised Object Detection and Simulated Data
I. Rio-Torto, A. T. Campaniço, P. Pinho, V. Filipe ve L. F. Teixeira (2022). Applied Sciences, 12(11), 5687.
10.3390/app12115687
Bağlantı — https://www.mdpi.com/2076-3417/12/11/5687

2. Real-Time Wheel Detection and Rim Classification in Automotive Production
R. Staněk, T. Kerepecký, A. Novozámský, F. Šroubek, B. Zitová ve J. Flusser (2023). IEEE ICIP, s. 1410–1414.
Tam metin · arXiv
Bağlantı — https://arxiv.org/html/2304.06560

3. A vision-based weigh-in-motion approach for vehicle load tracking and identification
P. T. Lam, J. Lee, Y. Lee, X. T. Nguyen, V. Vy, K. Han ve H. Yoon (2025). Computer-Aided Civil and Infrastructure Engineering, 40(11), s. 1466–1489.
10.1111/mice.13461
Bağlantı — https://onlinelibrary.wiley.com/doi/full/10.1111/mice.13461

4. Smart cameras target automotive inspection
J. Reed (2014). Vision Systems Design, 4 Haziran. LEONI saha uygulaması.
Vision Systems Design
Bağlantı — https://www.vision-systems.com/cameras-accessories/article/16737325/smart-cameras-target-automotive-inspection

5. Non-Contact Articulated Robot-Integrated Gap and Flushness Measurement System for Automobile Assembly
J. Kholkhujaev, G. Maculotti, G. Genta, M. Galetto ve J. Inoyatkhodjaev (2022). IEEE Access, 10, s. 86528–86541.
10.1109/ACCESS.2022.3199066
Bağlantı — https://qualityengineering.polito.it/content/download/782/4340/file/2022_Kholkhujaev_IEEE_gap_flushness.pdf

SLAYT 34 — Kaynakça (6–9)
--------------------------------------------------------------------------

6. Application of the Improved YOLOv12 Model in the Task of Error and Missing Installation Prevention for Small Components in Automobile Final Assembly Workshops
Y. Lu, S. Xiong, S. Zhu, X. Ding, Q. An ve H. Liu (2025). IEEE AIPMV, s. 185–189.
IEEE Xplore · DOI
Bağlantı — https://doi.org/10.1109/AIPMV67185.2025.11290704

7. A Multi-Camera Vision-Based Approach for Fine-Grained Assembly Quality Control
A. Nazeri, S. Mishra, A. Wagner, M. Ruskowski, D. Stricker ve J. Rambach (2025). EUSIPCO.
Tam metin · EUSIPCO
Bağlantı — https://eusipco2025.org/wp-content/uploads/pdfs/0001287.pdf

8. Industrial Computer Vision for Automotive Quality Control
M. Dufek, M. Hriško, J. Svoboda ve S. Novotný (2025). Neural Network World, 35(3), s. 37–57.
10.14311/NNW.2025.35.003
Bağlantı — https://nnw.cz/doi/2025/NNW.2025.35.003.pdf

9. Case Study – Seat Harness Electrical Connector Inspection
Unblink3D (2021). Tedarikçi vaka yazısı, 16 Ağustos.
unblink3d.com
Bağlantı — https://unblink3d.com/2021/08/16/case-study-seat-harness-electrical-connector-inspection/
