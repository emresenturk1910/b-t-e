# Bütçem: kurulum rehberi

Toplam süre: yaklaşık 30–45 dakika. Ücretsiz; kredi kartı istenmez.
İhtiyacın olan: bir Google hesabı ve bilgisayar (kurulumu bilgisayardan yapmak daha kolay).

---

## 1. Dosyaları GitHub'a yükle (≈10 dk)

1. https://github.com adresinden ücretsiz hesap aç. Kullanıcı adını not et (örnek: `ahmet34`).
2. Sağ üstte **+ → New repository**.
   - Repository name: `butcem`
   - **Public** seçili kalsın (ücretsiz planda Pages için gerekli; kodun görünür ama **verilerin görünmez**).
   - **Create repository**.
3. Açılan sayfada **uploading an existing file** bağlantısına tıkla.
4. Zip'ten çıkan klasörün **içindeki tüm dosyaları** seç ve sürükle-bırak (klasörün kendisini değil).
5. Altta **Commit changes**.
6. Üstte **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main**, klasör: **/ (root)** → **Save**
7. 1–2 dakika sonra adresin hazır olur:
   `https://KULLANICIADIN.github.io/butcem/`

## 2. Firebase projesini kur (≈15 dk)

1. https://console.firebase.google.com → **Proje oluştur** (adı: `butcem`). Google Analytics'i kapatabilirsin.
2. **Giriş yöntemi:** Sol menü **Derle (Build) → Authentication → Başlayın**
   - **Google**'ı seç → **Etkinleştir** → destek e-postanı seç → **Kaydet**.
   - Aynı sayfada **Ayarlar (Settings) → Yetkili alan adları (Authorized domains) → Alan adı ekle**:
     `KULLANICIADIN.github.io` yaz → Ekle.
3. **Veritabanı:** Sol menü **Derle → Firestore Database → Veritabanı oluştur**
   - Konum: `eur3 (europe)` veya `europe-west1`
   - **Üretim modu (production mode)** → Oluştur.
   - Üstteki **Kurallar (Rules)** sekmesine geç, oradaki her şeyi sil, `firestore.rules` dosyasının içeriğini yapıştır → **Yayınla**.

## 3. Uygulamayı Firebase'e bağla (≈5 dk)

1. Firebase'de sol üstteki **çark simgesi → Proje ayarları**.
2. Aşağıda **Uygulamalarınız** bölümünde **`</>` (Web)** simgesine tıkla.
   - Takma ad: `butcem` → **Uygulamayı kaydet** (Firebase Hosting kutusunu işaretleme).
3. Sana `firebaseConfig = { apiKey: "...", ... }` gösterilecek. Bu pencereyi açık tut.
4. GitHub'da `butcem` deposunda **config.js** dosyasına tıkla → sağ üstteki **kalem (Edit)** simgesi.
5. Her `BURAYA_YAPISTIR` yerine Firebase'deki karşılığını yapıştır (tırnaklar kalsın).
6. **Commit changes** → 1–2 dakika bekle.

## 4. Telefona ve bilgisayara yükle

**S24 Ultra:**
1. Chrome'da `https://KULLANICIADIN.github.io/butcem/` adresini aç.
2. **Google ile giriş yap**.
3. Sağ üstte **⋮ → Ana ekrana ekle → Yükle** (bazı sürümlerde "Uygulamayı yükle").
4. Ana ekranda Bütçem simgesi çıkar; tam ekran uygulama gibi açılır.
   İpucu: Simgeye basılı tutunca **Harcama ekle** kısayolu çıkar.

**Bilgisayar:**
1. Aynı adresi Chrome veya Edge'de aç, aynı Google hesabıyla giriş yap.
2. Adres çubuğunun sağındaki **yükle (monitör ve ok)** simgesine tıkla → **Yükle**.

Her iki cihazda aynı Google hesabıyla giriş yaptığın sürece kayıtlar anında senkronize olur.
İnternet yokken de harcama girebilirsin; bağlantı gelince otomatik gönderilir.

---

## Sorun giderme

| Sorun | Çözüm |
|---|---|
| "Kurulum bekleniyor" yazıyor | config.js'teki değerler girilmemiş veya GitHub henüz güncellenmemiş. 2 dk bekleyip sayfayı yenile. |
| Giriş: `auth/unauthorized-domain` | 2. adımdaki **Yetkili alan adları**na `KULLANICIADIN.github.io` ekle. |
| "Veriler yüklenemedi (permission-denied)" | Firestore **Kurallar** sekmesine `firestore.rules` içeriğini yapıştırıp **Yayınla**. |
| Sayfa 404 veriyor | Settings → Pages ayarını kontrol et; dosyalar klasör içinde değil, deponun en üstünde olmalı. |
| Güncelleme gelmiyor | Uygulamayı kapatıp iki kez aç (ilk açılışta yeni sürüm indirilir). |

## Ücretsiz sınırlar

Firebase'in ücretsiz planı günde 20.000 kayıt yazma ve 1 GB depolama veriyor. Kişisel bütçe için bu sınıra yaklaşman pek mümkün değil; ödeme yöntemi eklemediğin sürece senden hiçbir ücret alınamaz.
