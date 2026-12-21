# Hexapus
 
TEKNOFEST 2027 İnsansız Su Altı Sistemleri Yarışması, İleri Kategori için geliştirdiğimiz otonom su altı aracının yazılımı.
Kullandığımız teknolojiler: ROS 2 Jazzy, ArduSub, Python, FastAPI.
 
Bu belge, **bilgisayarında hiçbir şey kurulu olmayan** birinin sıfırdan başlayıp ortamı çalışır hâle getirmesi için yazıldı.
Adımları **sırayla** ve **atlamadan** yap. Her adımın sonunda bir **✅ Kontrol** var; kontrol geçmeden sonraki adıma geçme.
 
---
 
## İçindekiler
 
0. [Bu belge nasıl okunur (mutlaka oku)](#0-bu-belge-nasıl-okunur-mutlaka-oku)
1. [Büyük resim: neyi neden kuruyoruz?](#1-büyük-resim-neyi-neden-kuruyoruz)
2. [Kurulum: işletim sistemini seç](#2-kurulum-işletim-sistemini-seç)
   - [2A. Mac](#2a-mac)
   - [2B. Windows](#2b-windows)
   - [2C. Linux (Ubuntu)](#2c-linux-ubuntu)
3. [Ortak adımlar: konteyneri aç, derle, dene (herkes)](#3-ortak-adımlar-konteyneri-aç-derle-dene-herkes)
4. [Günlük çalışma akışı](#4-günlük-çalışma-akışı)
5. [Başkasının kodunu denemek](#5-başkasının-kodunu-denemek)
6. [Hatalar ve çözümleri](#6-hatalar-ve-çözümleri)
7. [Kısa sözlük](#7-kısa-sözlük)
8. [Son kontrol listesi](#8-son-kontrol-listesi)
 
---
 
## 0. Bu belge nasıl okunur (mutlaka oku)
 
### 0.1 Hangi terminal?
 
Bu projede **birden fazla terminal** kullanacaksın. Her kod bloğunun üstünde **📍 Nereye:** satırı var. Komutu **yalnızca orada yazan terminale** yaz.
 
| Etiket | Nedir | Nasıl açılır | Satırın başı neye benzer |
|---|---|---|---|
| 🍎 **Mac Terminali** | Mac'in kendi terminali | `Cmd + Boşluk` → "Terminal" yaz → Enter | `kullanici@MacBook ~ %` |
| 🪟 **PowerShell (Yönetici)** | Windows'un yönetici terminali | Başlat'a sağ tıkla → **Terminal (Yönetici)** ya da **Windows PowerShell (Yönetici)** | `PS C:\WINDOWS\system32>` |
| 🐧 **Ubuntu (WSL) Terminali** | Windows'un içindeki Linux | Başlat → "Ubuntu" yaz → aç | `kullanici@BILGISAYAR:~$` |
| 🐧 **Linux Terminali** | Ubuntu bilgisayarın terminali | `Ctrl + Alt + T` | `kullanici@bilgisayar:~$` |
| 📦 **Konteyner Terminali** | VS Code'un içinde, konteynerin terminali | VS Code'da üst menü **Terminal → New Terminal** ya da `` Ctrl + ` `` | `ubuntu@3f2a...:/ws$` |
 
> **En önemli kural:**
> **Git komutları** (`git clone`, `git add`, `git commit`, `git push`, `git pull`) → **bilgisayarının kendi terminalinde**
> (Mac'te 🍎 Mac Terminali, Windows'ta 🐧 Ubuntu (WSL), Linux'ta 🐧 Linux Terminali).
> **ROS komutları** (`colcon build`, `ros2 run`, `ros2 topic`) → **📦 Konteyner Terminalinde**.
 
### 0.2 Komut yazma kuralları
 
- Kod bloklarını **satır satır** ya da **blok hâlinde** kopyalayıp yapıştırabilirsin. Blok olarak yapıştırmak yazıldığı yerde belirtilmişse, tek seferde yapıştır.
- Her satırdan sonra **Enter**'a bas.
- `#` işaretinden sonrası **açıklamadır**, yazmana gerek yok (yazarsan da zararı yok).
- Belgede `→` (ok) işareti gördüğün yerler **açıklamadır**, komutun parçası değildir. Örneğin "`whoami` → `ubuntu` çıkmalı" yazıyorsa sadece `whoami` yaz.
- `<...>` içindeki yerleri **kendi bilginle değiştir**. Örnek: `<adin>` yerine `hatice` yaz. `<` ve `>` işaretlerini de sil.
- Bir komut **ekrana hiçbir şey yazmadan** biterse bu genelde **başarılı** demektir. Hata olsaydı hata yazardı.
- Terminal **şifre** istediğinde yazdığın harfler **ekranda görünmez**. Bu normal. Şifreni yaz ve Enter'a bas.
- Çalışan bir programı durdurmak için: `Ctrl + C`.
- Mac'te **yapıştır**: `Cmd + V`. Windows/Linux terminalinde **yapıştır**: `Ctrl + Shift + V` ya da sağ tık.
 
### 0.3 Takıldığında
 
1. Hata mesajını **dikkatlice oku**. Genelde ne olduğunu söyler.
2. [6. Hatalar ve çözümleri](#6-hatalar-ve-çözümleri) bölümüne bak.
3. Hata mesajını internette ara.
4. Hâlâ çözülmediyse: terminalin **ekran görüntüsünü** ve **hangi adımda** olduğunu yaz, ekibe sor.
 
---
 
## 1. Büyük resim: neyi neden kuruyoruz?
 
| Araç | Ne işe yarar |
|---|---|
| **Git** | Kodun bütün geçmişini tutar. Kim, neyi, ne zaman değiştirdi görünür. Bir şey bozulursa geri dönülür. |
| **GitHub** | Git deposunun internetteki ortak kopyası. Ekip olarak kodu burada paylaşırız. |
| **Docker** | Herkesin bilgisayarında **birebir aynı** Linux + ROS 2 ortamını çalıştırır. Mac, Windows, Linux fark etmez. |
| **VS Code + Dev Containers** | Kod düzenleyicimiz. Dev Containers eklentisi sayesinde VS Code, Docker'ın içine girip orada çalışır. |
 
**Nasıl birlikte çalışıyorlar?**
 
```
Senin bilgisayarın
 ├─ ~/projeler/hexapus      ← kodun burada durur (Git deposu)
 └─ Docker konteyneri        ← aynı klasörü /ws olarak görür, derleme ve çalıştırma burada
          ↑
     VS Code (ikisini birbirine bağlar)
 
GitHub ← git push / git pull → herkesin kodu burada buluşur
```
 
- **Herkes kendi bilgisayarında kendi konteynerini** çalıştırır. Konteynerler paylaşılmaz.
- Senin kodunu başkası **yalnızca sen `git push` yaptığında** görebilir.
- Konteyneri silsen bile kodun kaybolmaz; kod bilgisayarındaki klasörde durur.
 
---
 
## 2. Kurulum: işletim sistemini seç
 
Yalnızca **kendi işletim sisteminin** bölümünü yap, sonra [3. Ortak adımlar](#3-ortak-adımlar-konteyneri-aç-derle-dene-herkes)'a geç.
 
- 🍎 Mac kullanıyorsan → [2A. Mac](#2a-mac)
- 🪟 Windows kullanıyorsan → [2B. Windows](#2b-windows)
- 🐧 Ubuntu Linux kullanıyorsan → [2C. Linux (Ubuntu)](#2c-linux-ubuntu)
 
**Başlamadan önce:**
- En az **30 GB boş disk alanı** olsun.
- İnternet bağlantın sağlam olsun (ilk kurulumda birkaç GB indirilecek).
- Bilgisayarının **yönetici şifresini** bil.
- Toplam süre: yaklaşık **1–2 saat** (çoğu indirme beklemesi).
 
---
 
### 2A. Mac
 
#### Adım A1 — İşlemcini öğren
 
1. Ekranın sol üstündeki **Apple ()** menüsüne tıkla → **Bu Mac Hakkında**.
2. Açılan pencereye bak:
   - **"Çip: Apple M1 / M2 / M3 / M4 ..."** yazıyorsa → senin Mac'in **Apple silicon**.
   - **"İşlemci: ... Intel ..."** yazıyorsa → senin Mac'in **Intel**.
3. Bunu bir yere not et, Docker kurarken lazım olacak.
 
#### Adım A2 — Git'i kur
 
📍 **Nereye:** 🍎 Mac Terminali
 
```bash
git --version
```
 
- `git version 2.xx.x` gibi bir satır çıkarsa → Git zaten kurulu, **Adım A3'e geç**.
- Çıkmazsa ya da bir pencere açılıp "komut satırı geliştirici araçlarını yüklemek ister misiniz?" diye sorarsa → **Yükle**'ye bas, bitmesini bekle (5–15 dk).
- Pencere açılmazsa şunu yaz:
 
📍 **Nereye:** 🍎 Mac Terminali
 
```bash
xcode-select --install
```
 
> "Command line tools are already installed" yazarsa sorun yok; Git zaten var.
 
✅ **Kontrol:** `git --version` komutu bir sürüm numarası yazıyor.
 
#### Adım A3 — Git'e kim olduğunu söyle
 
Bu bilgiler yazdığın her kaydın (commit) üstünde görünür. **GitHub hesabında kullandığın e-postayı** yaz.
 
📍 **Nereye:** 🍎 Mac Terminali — iki satırı **sırayla**, kendi bilgilerinle
 
```bash
git config --global user.name "<Ad Soyad>"
git config --global user.email "<github-epostan>"
```
 
Örnek: `git config --global user.name "Hatice Yilmaz"`
 
✅ **Kontrol:**
 
📍 **Nereye:** 🍎 Mac Terminali
 
```bash
git config --global --list
```
 
`user.name=...` ve `user.email=...` satırları görünmeli.
 
#### Adım A4 — VS Code'u kur
 
1. Tarayıcıda **https://code.visualstudio.com** adresine git.
2. **Download for Mac** düğmesine bas.
3. İnen `.zip` dosyasına çift tıkla. **Visual Studio Code** uygulaması çıkar.
4. Bu uygulamayı **Finder → Uygulamalar (Applications)** klasörüne sürükle.
5. Uygulamalar'dan **Visual Studio Code**'u aç. "İnternetten indirildi, açmak istiyor musun?" sorarsa **Aç**.
 
#### Adım A5 — Dev Containers eklentisini kur
 
1. VS Code'da sol kenardaki **dört kare** simgesine tıkla (Extensions). Kısayol: `Cmd + Shift + X`.
2. Üstteki arama kutusuna `Dev Containers` yaz.
3. Yayıncısı **Microsoft** olan **Dev Containers**'ı bul → **Install**.
 
✅ **Kontrol:** Eklentinin sayfasında **Install** yerine **Uninstall / Disable** düğmeleri görünüyor.
 
#### Adım A6 — Docker Desktop'ı kur
 
1. Tarayıcıda **https://www.docker.com/products/docker-desktop** adresine git.
2. **Download for Mac** → Adım A1'de not ettiğine göre seç:
   - Apple silicon ise → **Mac with Apple chip**
   - Intel ise → **Mac with Intel chip**
3. İnen `Docker.dmg` dosyasına çift tıkla.
4. Açılan pencerede **Docker** simgesini **Applications** klasörüne sürükle.
5. **Uygulamalar**'dan **Docker**'ı aç.
6. Lisans sözleşmesini **Accept** ile kabul et. Mac şifreni isterse gir.
7. "Sign in" / "Create account" ekranı gelirse **Skip** (ya da "Continue without signing in") diyebilirsin.
8. Ekranın üstündeki menü çubuğunda bir **balina 🐳** simgesi belirmeli. Simge hareket ediyorsa Docker açılıyordur; durana kadar bekle.
 
#### Adım A7 — Docker'a yeterli bellek ver
 
1. Menü çubuğundaki **balina 🐳** → **Settings** (ya da Docker penceresinde sağ üstteki ⚙️).
2. **Resources** → **Advanced** (ya da **Resources** doğrudan).
3. **Memory**'yi bilgisayarında 16 GB RAM varsa **8 GB**, 8 GB RAM varsa **4–5 GB** yap.
4. **Apply & restart**.
 
#### Adım A8 — Docker'ı dene
 
📍 **Nereye:** 🍎 Mac Terminali
 
```bash
docker run hello-world
```
 
✅ **Kontrol:** Birkaç satır indirme yazısından sonra **"Hello from Docker!"** yazısı çıkıyor.
 
#### Adım A9 — GitHub hesabı
 
1. **https://github.com** → **Sign up**. Hesabın varsa bu adımı atla.
2. E-postana gelen **doğrulama kodunu** gir. (Doğrulanmamış hesap davet kabul edemez.)
3. **Kullanıcı adını** (ör. `hatice-yilmaz`) ekip liderine (Ömer) gönder.
4. E-postana ya da GitHub bildirimlerine **davet** gelecek → **Accept invitation**. Davet gelmeden sonraki "Depoyu klonla" adımı çalışmaz.
 
#### Adım A10 — SSH anahtarı oluştur
 
GitHub, terminalden kod gönderirken şifre kabul etmiyor. Bunun yerine bilgisayarına özel bir **anahtar** kullanıyoruz. Bunu **bir kez** yapacaksın.
 
**1) Anahtarı oluştur**
 
📍 **Nereye:** 🍎 Mac Terminali
 
```bash
ssh-keygen -t ed25519 -C "<github-epostan>"
```
 
Üç soru soracak. Üçünde de **hiçbir şey yazmadan Enter'a bas**:
- `Enter file in which to save the key` → Enter
- `Enter passphrase` → Enter
- `Enter same passphrase again` → Enter
 
> "already exists. Overwrite (y/n)?" diye sorarsa daha önce anahtar oluşturmuşsun demektir. `n` yaz, Enter'a bas, doğrudan **2)**'ye geç.
 
**2) Anahtarın açık (paylaşılabilir) kısmını panoya kopyala**
 
📍 **Nereye:** 🍎 Mac Terminali
 
```bash
pbcopy < ~/.ssh/id_ed25519.pub
```
 
Bu komut ekrana bir şey yazmaz; anahtar panoya kopyalandı.
 
**3) GitHub'a ekle**
 
1. Tarayıcıda GitHub → sağ üstte profil resmin → **Settings**.
2. Soldaki menüden **SSH and GPG keys** → yeşil **New SSH key**.
3. **Title:** `MacBook` (ya da bilgisayarının adı)
4. **Key type:** `Authentication Key`
5. **Key** kutusuna tıkla → `Cmd + V`.
   Kutuda **`ssh-ed25519 AAAA...`** ile başlayan **tek bir satır** görünmeli. Terminal komutunu değil, bu satırı yapıştırmalısın.
6. **Add SSH key**. GitHub şifreni isteyebilir.
 
> ⚠️ Yalnızca sonu **`.pub`** ile biten dosyanın içeriği paylaşılır. `id_ed25519` (uzantısız) dosyası senin **gizli** anahtarındır; kimseye gönderme, hiçbir yere yapıştırma.
 
**4) Dene**
 
📍 **Nereye:** 🍎 Mac Terminali
 
```bash
ssh -T git@github.com
```
 
İlk seferde `Are you sure you want to continue connecting (yes/no)?` diye sorar → `yes` yaz, Enter.
 
✅ **Kontrol:** **"Hi <kullanici-adin>! You've successfully authenticated"** yazıyor.
 
#### Adım A11 — Depoyu klonla (bilgisayarına indir)
 
📍 **Nereye:** 🍎 Mac Terminali — **sırayla**
 
```bash
mkdir -p ~/projeler
cd ~/projeler
git clone git@github.com:omer-celik523/hexapus.git
cd hexapus
ls
```
 
✅ **Kontrol:** `ls` çıktısında `README.md`, `docker`, `src` gibi adlar görünüyor.
 
➡️ Şimdi [3. Ortak adımlar](#3-ortak-adımlar-konteyneri-aç-derle-dene-herkes)'a geç.
 
---
 
### 2B. Windows
 
Windows'ta ROS 2'yi doğrudan çalıştırmıyoruz. Önce Windows'un içine **WSL** adlı küçük bir Ubuntu Linux kuruyoruz. Bundan sonra **neredeyse her komutu bu Ubuntu'nun terminalinde** yazacaksın.
 
> Windows 10 (sürüm 22H2) ya da Windows 11 gerekir.
 
#### Adım W1 — WSL ve Ubuntu'yu kur
 
1. **Başlat** düğmesine **sağ tıkla** → **Terminal (Yönetici)** ya da **Windows PowerShell (Yönetici)**.
2. "Bu uygulamanın değişiklik yapmasına izin veriyor musunuz?" → **Evet**.
 
📍 **Nereye:** 🪟 PowerShell (Yönetici)
 
```powershell
wsl --install
```
 
3. Kurulum bitince **bilgisayarı yeniden başlat**.
4. Yeniden açılınca bir **Ubuntu** penceresi kendiliğinden açılabilir. Açılmazsa **Başlat → "Ubuntu" yaz → aç**.
5. Ubuntu senden bir **kullanıcı adı** ister: küçük harf, Türkçe karakter ve boşluk olmadan yaz (ör. `hatice`).
6. Sonra bir **şifre** ister. Yazarken görünmez, normal. **Bu şifreyi unutma**, `sudo` komutlarında soracak.
 
✅ **Kontrol:** Ubuntu penceresinde `hatice@BILGISAYAR:~$` gibi bir satır var.
 
> Ubuntu açılmıyor ve hata veriyorsa [Hatalar → Windows](#62-kurulum-hataları--windows) bölümüne bak (en sık sebep: BIOS'ta sanallaştırma kapalı).
 
#### Adım W2 — Docker Desktop'ı kur
 
1. Tarayıcıda **https://www.docker.com/products/docker-desktop** → **Download for Windows**.
2. İnen `Docker Desktop Installer.exe`'yi çalıştır.
3. Kurulumda **"Use WSL 2 instead of Hyper-V"** seçeneği **işaretli** kalsın → **OK**.
4. Kurulum bitince **Close and restart** (bilgisayar yeniden başlayabilir).
5. **Docker Desktop**'ı aç → lisansı **Accept**. Giriş ekranını **Skip** ile geçebilirsin.
6. Sağ alttaki görev çubuğunda **balina 🐳** simgesi belirmeli.
 
#### Adım W3 — Docker'ı Ubuntu'ya bağla
 
1. Docker Desktop → sağ üstte **⚙️ Settings**.
2. **Resources** → **WSL integration**.
3. **"Enable integration with my default WSL distro"** işaretli olsun.
4. Altta **Ubuntu** anahtarını **açık** yap.
5. **Apply & restart**.
6. Aynı yerde **Resources → Advanced** varsa belleği 16 GB RAM'de **8 GB**'a çıkarabilirsin. (WSL 2 modunda bu ayar görünmeyebilir; sorun değil.)
 
#### Adım W4 — Docker'ı dene
 
📍 **Nereye:** 🐧 Ubuntu (WSL) Terminali (yeni açılmış bir pencere)
 
```bash
docker run hello-world
```
 
✅ **Kontrol:** **"Hello from Docker!"** yazıyor.
 
#### Adım W5 — Git'i kur (Ubuntu'nun içine)
 
📍 **Nereye:** 🐧 Ubuntu (WSL) Terminali — **sırayla**
 
```bash
sudo apt update
sudo apt install -y git
git --version
```
 
`sudo` ilk seferde Ubuntu şifreni sorar (Adım W1'de belirlediğin şifre).
 
✅ **Kontrol:** `git version 2.xx.x` yazıyor.
 
#### Adım W6 — Git'e kim olduğunu söyle
 
📍 **Nereye:** 🐧 Ubuntu (WSL) Terminali — kendi bilgilerinle
 
```bash
git config --global user.name "<Ad Soyad>"
git config --global user.email "<github-epostan>"
git config --global --list
```
 
✅ **Kontrol:** Son komut `user.name` ve `user.email` satırlarını gösteriyor.
 
#### Adım W7 — VS Code ve eklentiler
 
1. **https://code.visualstudio.com** → **Download for Windows** → kur.
   Kurulumda **"Add to PATH"** işaretli olsun (varsayılan olarak işaretlidir).
2. VS Code'u aç → sol kenarda **dört kare** (Extensions, `Ctrl + Shift + X`).
3. Şu **iki** eklentiyi ara ve **Install** de (ikisinin de yayıncısı **Microsoft**):
   - **WSL**
   - **Dev Containers**
 
#### Adım W8 — GitHub hesabı
 
1. **https://github.com** → **Sign up** (hesabın varsa atla).
2. E-postana gelen **doğrulama kodunu** gir.
3. **Kullanıcı adını** ekip liderine (Ömer) gönder.
4. Davet gelince **Accept invitation**.
 
#### Adım W9 — SSH anahtarı oluştur
 
**1) Anahtarı oluştur**
 
📍 **Nereye:** 🐧 Ubuntu (WSL) Terminali
 
```bash
ssh-keygen -t ed25519 -C "<github-epostan>"
```
 
Üç soruda da **hiçbir şey yazmadan Enter**.
 
**2) Açık anahtarı panoya kopyala**
 
📍 **Nereye:** 🐧 Ubuntu (WSL) Terminali
 
```bash
cat ~/.ssh/id_ed25519.pub | clip.exe
```
 
> `clip.exe` çalışmazsa: `cat ~/.ssh/id_ed25519.pub` yaz, çıkan **`ssh-ed25519 AAAA...`** satırını fareyle seç, `Ctrl + Shift + C` ile kopyala.
 
**3) GitHub'a ekle**
 
GitHub → profil resmin → **Settings** → **SSH and GPG keys** → **New SSH key**:
- **Title:** `Windows-Laptop`
- **Key type:** `Authentication Key`
- **Key:** `Ctrl + V` (tek satır, `ssh-ed25519 AAAA...` ile başlamalı)
- **Add SSH key**
 
**4) Dene**
 
📍 **Nereye:** 🐧 Ubuntu (WSL) Terminali
 
```bash
ssh -T git@github.com
```
 
İlk seferde `yes` yaz.
 
✅ **Kontrol:** **"Hi <kullanici-adin>! You've successfully authenticated"**.
 
#### Adım W10 — Depoyu klonla (WSL'in içine!)
 
> ⚠️ Depoyu **`C:\` sürücüsüne (ör. Masaüstü, Belgeler) klonlama.** Mutlaka Ubuntu'nun içine klonla. Yoksa derleme çok yavaş olur ve garip hatalar çıkar.
 
📍 **Nereye:** 🐧 Ubuntu (WSL) Terminali — **sırayla**
 
```bash
mkdir -p ~/projeler
cd ~/projeler
git clone git@github.com:omer-celik523/hexapus.git
cd hexapus
ls
```
 
✅ **Kontrol:** `ls` çıktısında `README.md`, `docker`, `src` görünüyor.
 
➡️ Şimdi [3. Ortak adımlar](#3-ortak-adımlar-konteyneri-aç-derle-dene-herkes)'a geç.
 
---
 
### 2C. Linux (Ubuntu)
 
Ubuntu 22.04 ya da 24.04 için yazıldı.
 
#### Adım L1 — Temel araçlar ve Git
 
📍 **Nereye:** 🐧 Linux Terminali — **sırayla**
 
```bash
sudo apt update
sudo apt install -y git curl
git --version
```
 
✅ **Kontrol:** `git version 2.xx.x` yazıyor.
 
#### Adım L2 — Git'e kim olduğunu söyle
 
📍 **Nereye:** 🐧 Linux Terminali
 
```bash
git config --global user.name "<Ad Soyad>"
git config --global user.email "<github-epostan>"
git config --global --list
```
 
#### Adım L3 — Docker'ı kur
 
📍 **Nereye:** 🐧 Linux Terminali — **sırayla**
 
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```
 
İkinci komut, kendi kullanıcının `sudo` yazmadan Docker'ı kullanabilmesini sağlar. Etkili olması için **oturumu kapatıp yeniden aç** (ya da bilgisayarı yeniden başlat).
 
✅ **Kontrol:** Yeniden girişten sonra:
 
📍 **Nereye:** 🐧 Linux Terminali
 
```bash
docker run hello-world
```
 
**"Hello from Docker!"** yazmalı.
 
#### Adım L4 — VS Code ve eklenti
 
1. **https://code.visualstudio.com** → **.deb** (Debian, Ubuntu) dosyasını indir.
2. Kur:
 
📍 **Nereye:** 🐧 Linux Terminali
 
```bash
cd ~/Downloads
sudo apt install -y ./code_*.deb
```
 
> Türkçe sistemde indirme klasörü `~/İndirilenler` olabilir; o zaman `cd ~/İndirilenler` yaz.
 
3. VS Code'u aç → Extensions (`Ctrl + Shift + X`) → **Dev Containers** (Microsoft) → **Install**.
 
#### Adım L5 — GitHub hesabı
 
Mac'teki [Adım A9](#adım-a9--github-hesabı) ile aynı: hesap aç, e-postanı doğrula, kullanıcı adını Ömer'e gönder, daveti kabul et.
 
#### Adım L6 — SSH anahtarı
 
📍 **Nereye:** 🐧 Linux Terminali
 
```bash
ssh-keygen -t ed25519 -C "<github-epostan>"
```
 
Üç soruda **Enter**. Sonra:
 
📍 **Nereye:** 🐧 Linux Terminali
 
```bash
cat ~/.ssh/id_ed25519.pub
```
 
Çıkan **`ssh-ed25519 AAAA...`** satırını fareyle seç → `Ctrl + Shift + C`.
GitHub → **Settings → SSH and GPG keys → New SSH key** → yapıştır → **Add SSH key**.
 
📍 **Nereye:** 🐧 Linux Terminali
 
```bash
ssh -T git@github.com
```
 
İlk seferde `yes`. ✅ **"Hi <kullanici-adin>! You've successfully authenticated"**.
 
#### Adım L7 — Depoyu klonla
 
📍 **Nereye:** 🐧 Linux Terminali — **sırayla**
 
```bash
mkdir -p ~/projeler
cd ~/projeler
git clone git@github.com:omer-celik523/hexapus.git
cd hexapus
ls
```
 
➡️ Şimdi [3. Ortak adımlar](#3-ortak-adımlar-konteyneri-aç-derle-dene-herkes)'a geç.
 
---
 
## 3. Ortak adımlar: konteyneri aç, derle, dene (herkes)
 
### Adım 3.1 — Docker'ın açık olduğundan emin ol
 
- **Mac / Windows:** Docker Desktop açık olmalı, **balina 🐳** simgesi durgun (hareket etmiyor) olmalı.
- **Linux:** Docker arka planda kendiliğinden çalışır.
 
### Adım 3.2 — Depo klasörünü VS Code'da aç
 
| İşletim sistemi | 📍 Nereye | Komut |
|---|---|---|
| Mac | 🍎 Mac Terminali | `cd ~/projeler/hexapus` → `open -a "Visual Studio Code" .` |
| Windows | 🐧 Ubuntu (WSL) Terminali | `cd ~/projeler/hexapus` → `code .` |
| Linux | 🐧 Linux Terminali | `cd ~/projeler/hexapus` → `code .` |
 
> Komutun sonundaki **nokta (`.`)** "bu klasörü aç" demektir; unutma.
> Windows'ta ilk `code .` komutunda VS Code, WSL için küçük bir bileşen kurar (1–2 dk).
> Mac'te alternatif: VS Code → **File → Open Folder** → `projeler/hexapus` klasörünü seç.
 
"Bu klasördeki dosyaların yazarlarına güveniyor musun?" sorarsa → **Yes, I trust the authors**.
 
### Adım 3.3 — Konteynerin içine gir
 
1. VS Code açılınca sağ altta **"Folder contains a Dev Container configuration file. Reopen folder to develop in a container"** kutusu çıkar → **Reopen in Container**.
2. Kutu çıkmazsa: `Cmd + Shift + P` (Mac) / `Ctrl + Shift + P` (Windows/Linux) → `Reopen in Container` yaz → **Dev Containers: Reopen in Container**'ı seç.
3. **İlk sefer 10–20 dakika sürer** (ortam indirilip kuruluyor). Sağ altta **"Starting Dev Container (show log)"** yazar. İlerlemeyi görmek istersen **show log**'a tıkla. Bilgisayarı kapatma, bekle.
4. Bitince VS Code yeniden yüklenir.
 
✅ **Kontrol:** VS Code'un **sol alt köşesinde** **`Dev Container: Hexapus`** yazıyor.
 
### Adım 3.4 — Konteyner terminalini aç
 
VS Code'da üst menü **Terminal → New Terminal** (kısayol: `` Ctrl + ` ``, yani Ctrl + Tab tuşunun üstündeki tuş).
 
Ekranın altında bir terminal açılır.
 
📍 **Nereye:** 📦 Konteyner Terminali — **iki komutu ayrı ayrı**
 
```bash
whoami
```
 
```bash
pwd
```
 
✅ **Kontrol:**
- Satırın başı `ubuntu@...:/ws$` gibi.
- `whoami` → `ubuntu` yazdı.
- `pwd` → `/ws` yazdı.
 
> Satırın başında `ubuntu@...:/ws$` görmüyorsan **konteynerde değilsin**. Adım 3.3'ü kontrol et.
 
### Adım 3.5 — İlk derleme
 
📍 **Nereye:** 📦 Konteyner Terminali — **sırayla, her satırdan sonra bitmesini bekle**
 
```bash
cd /ws
colcon build --parallel-workers 1
```
 
Ekranda paket paket `Starting >>> hexapus_...` ve `Finished <<< hexapus_...` satırları akar. 1–3 dakika sürer.
 
✅ **Kontrol:** En sonda **`Summary: 11 packages finished`** yazıyor.
 
> Sarı uyarılar (`Warning`, `SetuptoolsDeprecationWarning`) zararsızdır.
> Kırmızı **`Failed`** görürsen [Hatalar → Derleme](#66-derleme-ve-ros-hataları) bölümüne bak.
 
### Adım 3.6 — Derlenen paketleri terminale tanıt
 
📍 **Nereye:** 📦 Konteyner Terminali
 
```bash
source /ws/install/setup.bash
ros2 pkg list | grep hexapus
```
 
✅ **Kontrol:** 11 satır `hexapus_...` listelendi (`hexapus_bringup`, `hexapus_control`, `hexapus_core`, ...).
 
> `source /ws/install/setup.bash` komutunu **her yeni konteyner terminalinde** yazman gerekir.
> Her seferinde yazmamak için **bir kez** şunu çalıştır:
>
> 📍 **Nereye:** 📦 Konteyner Terminali
> ```bash
> echo "source /ws/install/setup.bash" >> ~/.bashrc
> ```
> Konteyner yeniden kurulursa bu ayar silinir; o zaman bu komutu tekrar yaz.
 
### Adım 3.7 — ROS 2 haberleşmesini dene (iki terminal)
 
**Terminal 1** (zaten açık olan):
 
📍 **Nereye:** 📦 Konteyner Terminali (1)
 
```bash
ros2 run demo_nodes_py talker
```
 
`Publishing: 'Hello World: 1'`, `2`, `3`... diye akmaya başlar. **Bu terminale dokunma**, çalışmaya devam etsin.
 
**Terminal 2:** Terminal panelinin sağ üstündeki **`+`** düğmesine bas. Yeni sekme açılır (satır başı yine `ubuntu@...:/ws$` olmalı).
 
📍 **Nereye:** 📦 Konteyner Terminali (2)
 
```bash
source /ws/install/setup.bash
ros2 run demo_nodes_py listener
```
 
✅ **Kontrol:** Terminal 2'de **`I heard: [Hello World: 5]`** gibi satırlar akıyor.
 
Durdurmak için **her iki terminalde de** `Ctrl + C`.
 
🎉 **Kurulum bitti.** Artık ekipte çalışmaya hazırsın.
 
### Adım 3.8 — Bir dahaki sefere nasıl açarım?
 
Kurulumu bir kez yaptın; bundan sonra her gün sadece:
 
1. Docker Desktop'ı aç (Mac/Windows), balinanın durmasını bekle.
2. VS Code'u aç → **File → Open Recent** → `hexapus [Dev Container: Hexapus]` olanı seç.
   (Ya da Adım 3.2 + 3.3'ü tekrarla; bu sefer 1 dakika içinde açılır.)
3. Sol altta `Dev Container: Hexapus` yazdığını kontrol et.
 
---
 
## 4. Günlük çalışma akışı
 
Her yeni iş için bu sırayı **aynen** izle.
 
### Adım 4.1 — Güncel kodu al
 
📍 **Nereye:** Kendi terminalin (🍎 Mac Terminali / 🐧 Ubuntu (WSL) / 🐧 Linux Terminali) — **konteynerin değil**
 
```bash
cd ~/projeler/hexapus
git checkout main
git pull
```
 
### Adım 4.2 — Kendine yeni bir dal (branch) aç
 
Dal adı: **`<adin>/<konu>`**, küçük harf, Türkçe karakter ve boşluk olmadan.
 
📍 **Nereye:** Kendi terminalin
 
```bash
git checkout -b <adin>/<konu>
```
 
Örnek: `git checkout -b hatice/camera-node`
 
### Adım 4.3 — Kodu yaz
 
VS Code'da (konteyner açıkken) dosyaları düzenle ve kaydet (`Cmd + S` / `Ctrl + S`).
Kaydettiğin dosya **anında** hem bilgisayarında hem konteynerde güncellenir.
 
### Adım 4.4 — Derle ve dene
 
📍 **Nereye:** 📦 Konteyner Terminali
 
```bash
cd /ws
colcon build --symlink-install --packages-select <paket_adi>
source install/setup.bash
ros2 run <paket_adi> <program_adi>
```
 
Örnek: `colcon build --symlink-install --packages-select hexapus_vision`
 
- `--packages-select`: yalnızca o paketi derler, hızlıdır.
- `--symlink-install`: bundan sonra **Python** dosyalarını değiştirdiğinde yeniden derlemen gerekmez; kaydedip tekrar çalıştırman yeter. (`setup.py` ya da `package.xml` değişirse yeniden derle.)
 
### Adım 4.5 — Neyi değiştirdiğine bak
 
📍 **Nereye:** Kendi terminalin
 
```bash
git status
```
 
Listede şunlar **olmamalı**: `build/`, `install/`, `log/`, `.vscode/`, şifre/anahtar içeren dosyalar.
Görüyorsan **commit yapma**, ekibe sor.
 
### Adım 4.6 — Kaydet (commit) ve gönder (push)
 
📍 **Nereye:** Kendi terminalin — **sırayla**
 
```bash
git add .
git commit -m "<ne yaptığını kısaca yaz>"
git push -u origin <adin>/<konu>
```
 
Örnek: `git commit -m "camera_node: goruntu yayini eklendi"`
 
> İlk push'tan sonra aynı dalda tekrar göndermek için sadece `git push` yeterlidir.
 
### Adım 4.7 — Pull Request (PR) aç
 
1. Tarayıcıda **https://github.com/omer-celik523/hexapus** adresine git.
2. Üstte sarı bir kutu çıkar: **"<adin>/<konu> had recent pushes"** → **Compare & pull request**.
   (Çıkmazsa: **Pull requests** sekmesi → **New pull request** → `compare:` kısmında kendi dalını seç.)
3. Açılan formdaki şablonu doldur:
   - **Ne değişti**
   - **Nasıl test edildi**
   - **Etkilenen konular** (ör. "`/goruntu/tespit` yayınlanıyor")
4. **Create pull request**.
5. Biri inceleyip yorum yaparsa: kodu düzelt → Adım 4.4 → 4.5 → `git add .` → `git commit -m "..."` → `git push`. PR kendiliğinden güncellenir.
6. Onay gelince **Merge pull request** → **Confirm merge** (ya da inceleyen kişi yapar).
 
### Adım 4.8 — İş bitince main'e dön
 
📍 **Nereye:** Kendi terminalin
 
```bash
git checkout main
git pull
```
 
### Kurallar
 
- `main` dalına **doğrudan push yok**. Her iş = bir dal + bir PR.
- **Gün sonunda** işin yarım olsa bile dalını `git push` yap.
- Konu (topic) adlarını ve QoS ayarlarını **elle yazma**; yalnızca `hexapus_core/topics.py` ve `hexapus_core/qos.py` içinden al.
- **Şifre, anahtar, token** gibi gizli bilgileri **asla** commit'leme. Gönderilen her şey geçmişte kalır.
- Önce kendin araştır, sonra sor.
 
---
 
## 5. Başkasının kodunu denemek
 
Örnek: Hatice `hatice/camera-node` dalında PR açtı, sen denemek istiyorsun.
 
📍 **Nereye:** Kendi terminalin — **sırayla**
 
```bash
cd ~/projeler/hexapus
git fetch
git checkout hatice/camera-node
```
 
📍 **Nereye:** 📦 Konteyner Terminali
 
```bash
cd /ws
colcon build --symlink-install --packages-select hexapus_vision
source install/setup.bash
```
 
Denemen bitince kendi dalına dön:
 
📍 **Nereye:** Kendi terminalin
 
```bash
git checkout main
```
 
> `git checkout` yaparken "Your local changes would be overwritten" hatası alırsan, önce kendi değişikliklerini commit'le (Adım 4.6) ya da geçici olarak sakla: `git stash` (geri almak için `git stash pop`).
 
---
 
## 6. Hatalar ve çözümleri
 
Hatanın hangi aşamada çıktığına göre ilgili bölüme bak.
 
### 6.1 Kurulum hataları — Mac
 
| Ne görüyorsun | Ne demek | Çözüm |
|---|---|---|
| `xcode-select: note: Command line tools are already installed` | Git zaten kurulu | Hata değil, devam et |
| VS Code'da "Shell Command: Install 'code' command" sonrası `EACCES: permission denied, unlink '/usr/local/bin/code'` | `code` komutu başka bir uygulamaya ait | Önemsiz. Klasörü `open -a "Visual Studio Code" .` ile aç |
| Docker'ı açınca "Docker.app is damaged" ya da açılmıyor | Yanlış çip sürümü indirilmiş | Adım A1'e bak, doğru sürümü indirip yeniden kur |
| `zsh: command not found: docker` | Docker Desktop kurulmamış ya da hiç açılmamış | Docker Desktop'ı aç, balina durunca yeni bir terminal aç |
| `zsh: command not found: ros2` | ROS 2 Mac'te kurulu değil (olması da gerekmiyor) | Bu komutu 📦 Konteyner Terminalinde yaz |
 
### 6.2 Kurulum hataları — Windows
 
| Ne görüyorsun | Ne demek | Çözüm |
|---|---|---|
| `WslRegisterDistribution failed with error: 0x80370102` ya da "Please enable the Virtual Machine Platform" | BIOS'ta sanallaştırma kapalı | Bilgisayarı yeniden başlat, açılışta BIOS'a gir (genelde `F2`, `F10`, `Del`), **Intel VT-x / Virtualization Technology** ya da **AMD SVM** seçeneğini **Enabled** yap, kaydet. Markana göre internette "<marka> BIOS virtualization" diye ara |
| "WSL 2 requires an update to its kernel component" | WSL eski | 🪟 PowerShell (Yönetici): `wsl --update`, sonra bilgisayarı yeniden başlat |
| `wsl --install` sonrası Ubuntu açılmıyor | Ubuntu dağıtımı kurulmamış | 🪟 PowerShell (Yönetici): `wsl --install -d Ubuntu` |
| Ubuntu'da `The command 'docker' could not be found in this WSL 2 distro` | Docker, Ubuntu'ya bağlanmamış | Adım W3: Docker Desktop → Settings → Resources → WSL integration → Ubuntu **açık** → Apply & restart. Sonra Ubuntu penceresini kapatıp yeniden aç |
| Docker Desktop sürekli "Starting..." diyor | WSL takıldı | 🪟 PowerShell: `wsl --shutdown`, sonra Docker Desktop'ı yeniden aç |
| Ubuntu'da `code: command not found` | VS Code PATH'e eklenmemiş | VS Code'u yeniden kur, "Add to PATH" işaretli olsun. Sonra Ubuntu penceresini kapatıp aç |
| Derleme/konteyner **çok** yavaş | Depo `C:\` sürücüsünde (ör. `/mnt/c/...`) | Depoyu Ubuntu'nun içine (`~/projeler`) yeniden klonla (Adım W10) |
| `/usr/bin/env: 'python3\r': No such file or directory` | Dosya Windows satır sonuyla kaydedilmiş | 🐧 Ubuntu: `cd ~/projeler/hexapus && git add --renormalize . && git status` → değişen dosyaları commit'le. VS Code'un sağ altında `CRLF` yazıyorsa tıklayıp `LF` seç |
| `sudo` şifremi kabul etmiyor | Ubuntu şifresi Windows şifresinden farklı | Adım W1'de belirlediğin **Ubuntu** şifresini yaz |
 
### 6.3 Kurulum hataları — Linux
 
| Ne görüyorsun | Ne demek | Çözüm |
|---|---|---|
| `permission denied while trying to connect to the Docker daemon socket` | Kullanıcın `docker` grubunda değil ya da oturum yenilenmedi | `sudo usermod -aG docker $USER`, sonra **oturumu kapatıp aç** |
| `Cannot connect to the Docker daemon` | Docker servisi çalışmıyor | `sudo systemctl start docker` ve `sudo systemctl enable docker` |
| `.deb` kurulumunda "No such file" | Yanlış klasördesin | `ls ~/Downloads` (ya da `~/İndirilenler`) ile dosyanın yerini bul, oradan kur |
 
### 6.4 Git, GitHub ve SSH hataları
 
| Ne görüyorsun | Ne demek | Çözüm |
|---|---|---|
| GitHub'da **"Key is invalid. You must supply a key in OpenSSH public key format"** | Anahtar yerine komutu ya da yanlış dosyayı yapıştırdın | Kutuya **`ssh-ed25519 AAAA...`** ile başlayan **tek satırı** yapıştır (Adım A10 / W9 / L6, 2. kısım) |
| `git@github.com: Permission denied (publickey)` | SSH anahtarı GitHub'a eklenmemiş ya da farklı bilgisayarda oluşturulmuş | Anahtar adımını **bu bilgisayarda** tekrarla, `ssh -T git@github.com` ile dene |
| `Host key verification failed` | GitHub'a ilk bağlantı onaylanmamış | `ssh -T git@github.com` yaz, soruya `yes` de |
| `ERROR: Repository not found` | Davet kabul edilmemiş ya da depo adı yanlış | GitHub bildirimlerinden daveti kabul et. Adresi kontrol et: `git@github.com:omer-celik523/hexapus.git` |
| `Please tell me who you are` | Git kimliğin ayarlı değil | Adım A3 / W6 / L2'yi yap |
| `fatal: not a git repository` | Depo klasöründe değilsin | `cd ~/projeler/hexapus` |
| `git push` → `protected branch` ya da `Changes must be made through a pull request` | `main`'e doğrudan göndermeye çalıştın | Commit'ini bir dala taşı: `git checkout -b <adin>/<konu>` → `git push -u origin <adin>/<konu>` → PR aç. Sonra main'i düzelt: `git checkout main` → `git reset --hard origin/main` |
| `git push` → `rejected ... (fetch first)` | Dalında senden sonra başka değişiklik var | `git pull`, sonra tekrar `git push` |
| `CONFLICT (content): Merge conflict in ...` | Aynı satırı iki kişi değiştirmiş | VS Code'da dosyayı aç; **Accept Current / Accept Incoming / Accept Both** seçeneklerinden doğru olanı seç, kaydet → `git add .` → `git commit` → `git push`. Emin değilsen dosyanın sahibine sor |
| `error: Your local changes ... would be overwritten by checkout` | Kaydedilmemiş değişikliğin var | Ya commit'le (Adım 4.6) ya da `git stash` |
| Konteyner terminalinde `git push` kimlik hatası verdi | Git'i yanlış terminalde çalıştırdın | Git komutlarını **kendi terminalinde** çalıştır |
| Konteynerde `fatal: detected dubious ownership in repository at '/ws'` | Klasör sahibi farklı görünüyor | 📦 Konteyner: `git config --global --add safe.directory /ws` |
 
### 6.5 Docker ve VS Code (Dev Container) hataları
 
| Ne görüyorsun | Ne demek | Çözüm |
|---|---|---|
| `Cannot connect to the Docker daemon` / "Docker is not running" | Docker Desktop kapalı | Docker Desktop'ı aç, balina durana kadar bekle, sonra tekrar dene |
| "Reopen in Container" seçeneği yok | Dev Containers eklentisi yok ya da yanlış klasörü açtın | Eklentiyi kur. VS Code'da **`hexapus`** klasörünü açtığından emin ol (içinde `.devcontainer` klasörü olmalı) |
| Konteyner açılırken hata, log'da `Killed` ya da `exit code 137` | Docker'a yetersiz bellek | Docker Desktop → Settings → Resources → **Memory**'yi artır → Apply & restart → **Dev Containers: Rebuild Container** |
| Log'da `failed to fetch`, `timeout`, `TLS handshake` | İnternet kesildi ya da yavaş | İnterneti kontrol et, `Cmd/Ctrl + Shift + P` → **Dev Containers: Rebuild Container** |
| `no space left on device` | Disk dolu | Disk aç. Docker'ın eski dosyalarını temizle: kendi terminalinde `docker system prune` (sorarsa `y`) |
| Başkası Dockerfile'ı değiştirdi, bende yeni paket yok | Konteyner eski tariften kurulu | `git pull` sonra VS Code'da `Cmd/Ctrl + Shift + P` → **Dev Containers: Rebuild Container** |
| Sol altta `Dev Container` yazmıyor | Konteynerde değilsin | Adım 3.3'ü tekrar yap |
| Depoda `ubuntu` adlı boş bir dosya belirdi | Belgedeki `→` işaretini komutla birlikte yazdın | Dosyayı sil: 📦 Konteyner: `rm /ws/ubuntu`. Bir dahaki sefere `→` ve sonrasını yazma |
| Git listesinde `.vscode/settings.json` çıkıyor | VS Code eklentisi kişisel ayar dosyası oluşturdu | Commit'leme. `.gitignore`'da `.vscode/` olduğundan emin ol |
 
### 6.6 Derleme ve ROS hataları
 
| Ne görüyorsun | Ne demek | Çözüm |
|---|---|---|
| `colcon: command not found` ya da `ros2: command not found` | Konteynerin dışındasın | Sol altta `Dev Container: Hexapus` yazmalı. Yazıyorsa: `source /opt/ros/jazzy/setup.bash` |
| `colcon build` → `No such file or directory: '/ws/install/.../...egg-info'` ve `Failed <<< ...` | Paketler aynı anda derlenirken çakıştı | 📦 Konteyner: `cd /ws && rm -rf build install log && colcon build --parallel-workers 1` |
| `colcon build` → `Failed <<<` başka bir hatayla | Kodda hata var | Hatanın `--- stderr:` altındaki ilk satırlarını oku. Dosya adı ve satır numarası yazar |
| `Package 'hexapus_...' not found` | Derlenen paketler terminale tanıtılmadı | `source /ws/install/setup.bash` |
| `No executable found` | `setup.py`'deki `entry_points` eksik ya da paket yeniden derlenmedi | `setup.py`'de `console_scripts` satırını kontrol et → `colcon build --symlink-install --packages-select <paket>` → `source install/setup.bash` |
| `ModuleNotFoundError: No module named '...'` | Python paketi konteynerde yok | Dockerfile'a eklenmesi gerekir; ekip liderine sor. Eklendiyse **Rebuild Container** |
| Python dosyasını değiştirdim, değişiklik görünmüyor | `--symlink-install` olmadan derlenmiş | `colcon build --symlink-install --packages-select <paket>` |
| Listener talker'ı duymuyor | İkisi farklı ortamda ya da biri durmuş | İki terminalde de satır başı `ubuntu@...:/ws$` olmalı. Talker hâlâ çalışıyor mu kontrol et. `ros2 topic list` ile `/chatter` görünüyor mu bak |
| Benim bilgisayarımdaki node, arkadaşımınkini görmüyor | Bilerek böyle ayarlandı | Ayarımız (`ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST`) ROS trafiğini her bilgisayarın kendi içinde tutar. Kod paylaşımı Git ile yapılır |
| `source: ... /ws/install/setup.bash: No such file or directory` | Henüz derleme yapılmadı | Önce `cd /ws && colcon build --parallel-workers 1` |
 
---
 
## 7. Kısa sözlük
 
| Terim | Anlamı |
|---|---|
| **Depo (repository, repo)** | Kodun ve tüm geçmişinin durduğu klasör |
| **Klonlamak (clone)** | GitHub'daki depoyu bilgisayarına indirmek |
| **Commit** | Yaptığın değişikliklerin kaydı, bir "fotoğrafı" |
| **Push** | Commit'lerini GitHub'a göndermek |
| **Pull** | GitHub'daki yenilikleri bilgisayarına almak |
| **Dal (branch)** | Ana koddan ayrılmış, kendi üzerinde çalıştığın kopya |
| **main** | Ana dal; çalışan, onaylanmış kod burada durur |
| **PR (Pull Request)** | "Dalımdaki değişiklikleri main'e katalım mı?" isteği; biri inceleyip onaylar |
| **Merge** | Bir dalı diğerine katmak |
| **İmaj (image)** | Hazır paketlenmiş ortam tarifi (Dockerfile'dan üretilir) |
| **Konteyner (container)** | İmajdan çalışan, silinip yeniden kurulabilen ortam |
| **Dev Container** | VS Code'un içine girip çalıştığı konteyner |
| **ROS 2** | Robotun parçalarının (node) birbiriyle mesajlaşmasını sağlayan yazılım altyapısı |
| **Node (düğüm)** | Tek bir iş yapan ROS programı (ör. kamera düğümü) |
| **Topic (konu)** | Node'ların mesaj yayınladığı ve dinlediği kanal (ör. `/arac/durum`) |
| **Paket (package)** | Birbiriyle ilgili node'ları ve dosyaları bir arada tutan ROS klasörü |
| **colcon** | ROS paketlerini derleyen araç |
| **source** | Derlenen paketleri o anki terminale tanıtan komut |
| **SSH anahtarı** | Bilgisayarını GitHub'a şifresiz tanıtan dijital anahtar |
| **WSL** | Windows'un içinde çalışan Linux |
 
---
 
## 8. Son kontrol listesi
 
Kurulumu bitirdiğinde hepsinin yanına ✔ koyabiliyor olmalısın:
 
- [ ] `git --version` bir sürüm yazıyor
- [ ] `git config --global --list` adımı ve e-postamı gösteriyor
- [ ] `docker run hello-world` → "Hello from Docker!"
- [ ] `ssh -T git@github.com` → "Hi <kullanici-adim>! ..."
- [ ] Depo `~/projeler/hexapus` klasöründe
- [ ] VS Code sol altta `Dev Container: Hexapus` yazıyor
- [ ] Konteyner terminalinde `colcon build --parallel-workers 1` → `Summary: 11 packages finished`
- [ ] `ros2 pkg list | grep hexapus` 11 satır gösteriyor
- [ ] Listener, talker'ı duyuyor
 
Hepsi tamamsa ekip liderine **"kurulumum tamam"** yaz. Takıldığın ve bu belgede olmayan bir hata çıktıysa onu da yaz; bu belgeye ekleyelim.
 