<p align="center">
  <img src="images/logo.png" alt="Panelyze" width="96">
</p>

<h1 align="center">Panelyze</h1>

<p align="center">
  LED ekran projeleri için planlama, hesaplama ve kablolama aracı.<br>
  Pixel map'ten güce, işlemciden kabloya, 3D sahneden malzeme listesine kadar hepsi tek uygulamada.
</p>

<p align="center">
  <a href="https://github.com/ilyasozt/panelyze-desktop-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/ilyasozt/panelyze-desktop-releases?label=%C4%B0ndir&style=for-the-badge" alt="İndir">
  </a>
</p>

<p align="center">
  <img src="images/hero.png" alt="Panelyze ana ekran" width="900">
</p>

---

## ⬇️ İndirme

**[En son sürümü indir →](https://github.com/ilyasozt/panelyze-desktop-releases/releases/latest)**

Sayfadaki **Assets** bölümünden `Panelyze-Setup-x.y.z.exe` dosyasını indirip çalıştırın.

> **Windows uyarısı:** Kurulum dosyası henüz dijital olarak imzalı değil. Windows "Bilgisayarınız korundu" derse **Ek bilgi → Yine de çalıştır**'a tıklayın.

Kurulumdan sonra güncellemeler uygulamanın içinden gelir. Yeni sürüm hazır olduğunda durum çubuğunda **"Yeniden başlat"** düğmesi görünür.

---

## Neler yapabilirsiniz?

### Pixel Map
Ekranlarınızı panel panel kurun, birleştirin, kırpın ve köşe kolonları ekleyin. Resolume XML, PNG ve kaynak çıktıları alın. Diğer bütün sayfalar ekranları buradan alır.

<img src="images/pixel-map.png" alt="Pixel Map" width="800">

### Kablolama ve canvas
İşlemcinizin canvas'ını ekranın üstüne çizin, girişleri (HDMI, DisplayPort, SDI…) canvas'a yerleştirin, portları panellere boyayın ya da **Öner** ile otomatik kablolayın.
- Port başına yük, cihazın toplam piksel sınırı ve kare hızı NovaStar'ın yayımladığı formüllerle hesaplanır.
- Hesap işlemci modeline göre yapılır: VX2000 Pro, MX2000 Pro, MCTRL4K ve diğerleri için ayrı profiller var.
- Canvas dışına taşan, aşırı yüklenen ya da çok uzun kalan hatlar anında uyarı verir.

<img src="images/kablolama.png" alt="Kablolama" width="800">

### Güç
Panelleri sigorta hatlarına dağıtın. Akım, 16 A hat sayısı, socapex ve pano ihtiyacı otomatik çıkar.

### 3D Sahne
Mekân modelinizi içe aktarın (glTF, OBJ, FBX, SKP, DXF, MVR…), ekranları, truss'ları, flybar ve motorları yerleştirin.
- Asma yükleri ve ağırlıklar hesaplanır.
- İşlemci, CVT ve panoları sahneye koyun; data ve güç kablolarının güzergâhı, boyu ve adedi çıkar.
- SketchUp tarzı araçlar: çizgi, dikdörtgen, push/pull, kopyala, dizi, ayna, ölçü, kesit düzlemi.

<img src="images/3d-sahne.png" alt="3D Sahne" width="800">

### Efekt Üretici ve içerik
Ekranın çözünürlüğüne özel içerik ve test görüntüleri üretin. Videoları uygulama içinden dönüştürün. İkinci monitöre tam ekran çıkış alın.

### Malzeme, lojistik ve teklif
- Panel, işlemci, extender, kablo ve taşıyıcı listesi tek tıkla Excel'e aktarılır.
- Kasa sayısı, toplam yük ve araç doluluğu hesaplanır.
- Teknik özet ve teklif dosyası hazır biçimde çıkar.

### Cihazlar
Ağdaki NovaStar cihazlarını bulun ve durumlarını okuyun. Yazma komutları varsayılan olarak kapalıdır; her komut onay ister ve günlüğe yazılır.

---

## Hesap ve veriler

- **Veriler bilgisayarınızda.** Projeler ve envanter yerel veritabanında durur, her gün yerel yedek alınır. İnternet olmadan da çalışır (son girişten sonra 14 güne kadar).
- **Hesap ve envanter yedeği bulutta.** Yeni bir bilgisayarda giriş yaptığınızda envanteriniz geri gelir.
- **Ekip çalışması.** Team planında envanter ekiple paylaşılır. Projelerinizi istediğiniz kişilerle **Yayınla** ile paylaşırsınız; yalnız yayınlanan projeler senkronlanır.
- Yeni hesaplar yönetici onayından sonra açılır. Onaya kadar Demo sınırlarıyla kullanılabilir.

---

## Sistem gereksinimleri

| | |
|---|---|
| İşletim sistemi | Windows 10 / 11 (64 bit) |
| Ekran kartı | WebGPU ya da WebGL 2 destekleyen bir ekran kartı (3D Sahne için) |
| Disk | En az 2 GB boş alan |
| İnternet | Giriş, envanter yedeği ve güncellemeler için |

---

## Sorun bildirme

Bir hata bulursanız ya da bir öneriniz varsa bu sayfadaki **Issues** sekmesinden yazabilirsiniz.

<sub>Panelyze bağımsız bir yazılımdır. NovaStar ve diğer marka adları sahiplerine aittir; yalnızca uyumluluğu belirtmek için anılır.</sub>
