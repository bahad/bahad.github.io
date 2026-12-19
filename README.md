# Efes web sayfaları (GitHub Pages)

Bu klasör mağazaların ve AdMob'un istediği herkese açık sayfalardır:

| Dosya | Yayındaki adres | Nerede kullanılır |
|---|---|---|
| `index.md` | `https://bahad.github.io/` | App Store / Play Store "geliştirici web sitesi" |
| `privacy.md` | `https://bahad.github.io/privacy` | AdMob GDPR mesajı, App Store, Play Store gizlilik politikası |
| `privacy.md#delete` | `https://bahad.github.io/privacy#delete` | Play Console "hesap silme URL'si" |
| `terms.md` | `https://bahad.github.io/terms` | isteğe bağlı (App Store EULA) |
| `app-ads.txt` | `https://bahad.github.io/app-ads.txt` | AdMob app-ads.txt doğrulaması |

## Kurulum (bir kez)

1. GitHub'da **herkese açık** yeni bir depo aç, adı tam olarak
   **`bahad.github.io`** olsun (kullanıcı adın farklıysa `<kullanıcıadı>.github.io`).
   - Ayrı depo olmalı: `app-ads.txt` alan adının **kökünde** olmak zorunda;
     `bahad.github.io/gameapp/app-ads.txt` gibi alt yolda AdMob onu bulamaz.
   - Oyun kodunun deposunu (gameapp) herkese açık yapma.
2. Bu klasörün içindekileri o deponun köküne koy. gameapp deposunun içinde
   `git init` yapma; dosyaları ayrı bir klasöre kopyala:
   ```bash
   cp -R website ~/Desktop/bahad.github.io
   cd ~/Desktop/bahad.github.io
   git init && git add . && git commit -m "Efes legal pages"
   git branch -M main
   git remote add origin git@github.com:bahad/bahad.github.io.git
   git push -u origin main
   ```
3. Depo > **Settings > Pages**: Source = "Deploy from a branch", Branch =
   `main` / `(root)`. Birkaç dakika içinde adresler açılır.
4. `privacy.md` içindeki `[DEVELOPER NAME]` / `[GELİŞTİRİCİ ADI]` alanlarını
   doldur (adın ya da şirket adın).

## Adresleri nereye gireceksin

- **AdMob > Gizlilik ve mesajlaşma > GDPR mesajı > Hedefleme:** gizlilik URL'si.
- **App Store Connect > App Privacy:** Privacy Policy URL. **App Information:**
  Marketing/Support URL olarak ana sayfa.
- **Play Console > Uygulama içeriği > Gizlilik politikası:** gizlilik URL'si.
  **Mağaza ayarları > Web sitesi:** `https://bahad.github.io`.
  **Veri güvenliği > Hesap silme:** `https://bahad.github.io/privacy#delete`.
- **AdMob > Uygulamalar > app-ads.txt:** mağazalardaki web sitesi
  `https://bahad.github.io` olduğu sürece AdMob dosyayı kendisi bulur
  (doğrulama 24 saate kadar sürebilir).

## Sonradan alan adı alırsan

Alan adını GitHub Pages'e bağlayabilir (Settings > Pages > Custom domain)
ya da sayfaları kendi sunucuna taşıyabilirsin. Taşırsan mağazalardaki ve
AdMob'daki adresleri güncelle; app-ads.txt yeni alan adının kökünde olmalı.

## Güncelleme

Uygulamaya yeni bir veri toplayan servis eklenirse (ör. yeni reklam ağı)
`privacy.md`'yi ve uygulama içi metni (`lib/screens/settings/legal_texts.dart`)
birlikte güncelle, "Last updated / Son güncelleme" tarihini değiştir.
