**Türkçe** · [English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Nederlands](README.nl.md) · [Dansk](README.da.md) · [Norsk](README.nb.md) · [Svenska](README.sv.md) · [Suomi](README.fi.md) · [Ελληνικά](README.el.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [中文](README.zh.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [Tagalog](README.tl.md) · [မြန်မာ](README.my.md) · [ខ្មែរ](README.km.md) · [ລາວ](README.lo.md) · [Kiswahili](README.sw.md)

# voxcpm2-turkce-ses-tasarimi

> **Yapay zeka ajanı (Codex, Claude Code, Gemini, Cursor) mı kullanıyorsunuz?** Ona şu cümleyi verin: "`AGENTS_HIZLI.md` dosyasını sonuna kadar oku, önce `scripts\tani.ps1` çalıştır, ilerlemeni `DURUM.md` dosyasında tut; bir şeyi silmeden ya da taşımadan, sistem Python'unu ya da PATH'i değiştirmeden veya kalite ayarını düşürmeden önce bana sor." Ajan bu bilgisayarı teşhis eder, kontrol listesi yazar ve her kararda size sorar.

**4 GB ekran kartında VoxCPM2 ile Türkçe ses tasarımı.** Sesi İngilizce tarif edin, model yaratsın, beğendiğiniz çeşidi
seçin, sonra o sesle istediğiniz Türkçe metni okutun. Tek komutluk kurulum, GTX 1050 Ti'ye (4 GB) sığdırılmış yamalı
[audio.cpp](https://github.com/0xShug0/audio.cpp) motoru, küçük bir yerel web arayüzü ve on dört hazır yapay ses içerir: yedi Türkçe ses ve İngilizce, Fransızca, Almanca,
İspanyolca, Rusça, Çince, Japonca yedi yerli anlatıcı.

- Uygulama 30 dilde okur, arayüzü de 30 dildir.
- Hazır gelen 14 ses: 7 Türkçe, ayrıca İngilizce, Fransızca, Almanca, İspanyolca, Rusça, Çince ve Japonca birer ses.
- Web arayüzü (v0.2.0): her çeşit kartında iki ses, ham tasarım sesi ve sürekli duyacağın ses; ses menülü okuma listesi;
  sesi yeniden adlandırma, gizleme, silme; okuttuğun metinler için taslaklar. Ayrıntı: "Kullanım" altında "Web arayüzü".

[4 GB'a nasıl sığdı](docs/4gb.md) · [Ubuntu / Linux](docs/linux.md) · [macOS](docs/mac.md) · [Yapay zekâ ajanı için kurulum](AGENTS.md) · [Sorumlu kullanım](ETHICS.md)

> Hazır sesler yapaydır, bir metin tarifinden tasarlanmıştır. Klonlama bölümü yalnız kendi sesiniz ya da sahibinin açık
> izniyle kullanılır; arayüz izin onayı ister. İzinsiz taklit, dolandırıcılık ve yanıltma yasaktır. Ürettiğiniz sesi
> yapay zekâ ürünü olarak etiketleyin. Bkz. [ETHICS.md](ETHICS.md).
>
> Motor sese filigran gömmez; yalnız ses klonlama çıktısı (`klon_synthetic.wav`) dosyanın içinde "yapay zekâ üretimi" etiketi taşır, diğer çıktılarda etiket yoktur.

## 30 dil

Bir Kapadokya tanıtım videosunu 8 dilde ürettik: Türkçe, İngilizce, Fransızca, Almanca, İspanyolca, Rusça, Çince ve
Japonca. Her dilin kendi **yerli anlatıcısı** var; hepsi VoxCPM2 ile İngilizce bir tariften tasarlandı. Hepsi 4 GB'lık
GTX 1050 Ti'de, tamamen yerelde, aynı sabit kaliteyle (16 adım, cfg 2.0) üretildi. Yedi yabancı dil anlatıcısı istemi,
tasarım metni, tohumu ve referans kaydıyla burada.

| Kod | Dil | Ses | Dinle | Video |
|---|---|---|---|---|
| `tr` | Türkçe | `hazir/belgesel_hanim` (ve 6 ses daha) | [örnek](hazir_sesler/belgesel_hanim/ornek_okuma.mp3) | |
| `en` | İngilizce | `hazir/anlatici_en` | [örnek](hazir_sesler/anlatici_en/ornek_okuma.mp3) | [video](https://x.com/i/status/2113791986763440439) |
| `fr` | Fransızca | `hazir/anlatici_fr` | [örnek](hazir_sesler/anlatici_fr/ornek_okuma.mp3) | [video](https://x.com/i/status/2113790681575804962) |
| `de` | Almanca | `hazir/anlatici_de` | [örnek](hazir_sesler/anlatici_de/ornek_okuma.mp3) | [video](https://x.com/i/status/2113791351645262249) |
| `es` | İspanyolca | `hazir/anlatici_es` | [örnek](hazir_sesler/anlatici_es/ornek_okuma.mp3) | [video](https://x.com/i/status/2113807365611122705) |
| `ru` | Rusça | `hazir/anlatici_ru` | [örnek](hazir_sesler/anlatici_ru/ornek_okuma.mp3) | [video](https://x.com/i/status/2113801574136848884) |
| `zh` | Çince (Mandarin) | `hazir/anlatici_zh` | [örnek](hazir_sesler/anlatici_zh/ornek_okuma.mp3) | [video](https://x.com/i/status/2113802229606121794) |
| `ja` | Japonca | `hazir/anlatici_ja` | [örnek](hazir_sesler/anlatici_ja/ornek_okuma.mp3) | [video](https://x.com/i/status/2113800742100176923) |

```powershell
# dil metinden otomatik tanınır (kararsızsa sesin kartı); --dil isteğe bağlı
.venv\Scripts\python.exe -m ses_tasarim.oku --ses hazir/anlatici_fr --metin @hazir_sesler/anlatici_fr/ornek_okuma_metni.txt --cikti cikti\fr
.venv\Scripts\python.exe -m ses_tasarim.oku --ses hazir/anlatici_ja --metin @metin_ja.txt --cikti cikti\ja
# başka dilde ses tasarla: istem İngilizce, tasarım metni o dilde
.venv\Scripts\python.exe -m ses_tasarim.tasarla --ad anlatici_es_yeni --dil es --cesit 3 --tarif "A deep-voiced Spanish man ..." --metin @texto.txt
```

**Neden cümle cümle.** VoxCPM2 tek seferde uzun üretimde (yaklaşık 30 saniye üstü) kararlı değildir: ritim hızlanır,
ses kayabilir. Burada sesi sabit bir referans kayıt ve tohum taşır, uzun metin satır satır (cümle cümle) okunur; tını ve
tarz ilk cümleden son cümleye aynı kalır. Türkçe dışındaki dillerde Türkçe okunuş sözlüğü uygulanmaz. VoxCPM2'nin
desteklediği 30 dilin hepsi denendi ve çalışıyor; hazır sesi olmayan diller için `--dil <kod>` kullanılır. Dil dil komutlar ve bulduğumuz çözümler:
[docs/cok_dilli.md](docs/cok_dilli.md). Bütün tasarım akışı için Claude Code becerisi:
[.claude/skills/ses-tasarimi/SKILL.md](.claude/skills/ses-tasarimi/SKILL.md).

**Başlamak için 144 örnek tarif.** 8 dilin her birinde 18 rol: belgesel anlatıcısı, haber spikeri, reklam sesi, sesli
kitap, masal anlatan nine ve dede, podcast sunucusu, öğretmen, film fragmanı, meditasyon rehberi, spor spikeri ve
dahası, kadın ve erkek. Tarif İngilizcedir, içinde konuşanın milliyeti ve yerli aksanı geçer; ses yaratılırken okutulan
metin de o dilde ve role uygun olarak hazır gelir. Birini seç, çeşitleri dinle, beğendiğini tut:
`python -m ses_tasarim.tasarla --ornek tr_masal_nine --cesit 3`, ya da arayüzde *Örnek tarif* kutusundan seç.
Tam liste: [docs/ornek_tarifler.md](docs/ornek_tarifler.md).

**Videolarını kendi tasarladığın sesle dublajla.** [DubWorld](https://github.com/alexturkey/dubworld) yerel video
dublaj programımız; bu repoyu VoxCPM2 ses motoru olarak kurar. Burada tasarladığın ses orada
`ses.voxcpm2_ses = "<ad>/<çeşit>"` ayarıyla kullanılır.

## Hızlı başlangıç (Windows, 3 adım)

1. **İndir:** kodu indirin: [voxcpm2-turkce-ses-tasarimi-main.zip](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/archive/refs/heads/main.zip).
   Kartınıza uygun hazır motor paketini 3. adımdaki kurulum kendisi indirir:
   NVIDIA → [CUDA paketi](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/releases/download/v0.3.2/voxcpm2-turkce-ses-tasarimi-motor-v0.3.2-win64-cuda12.8.zip),
   AMD / Intel → [Vulkan paketi, deneysel](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/releases/download/v0.3.2/voxcpm2-turkce-ses-tasarimi-motor-v0.3.2-win64-vulkan.zip)
   (paketi elle indirdiyseniz aşağıdaki komutun sonuna `-HazirZip <zip'in yolu>` ekleyin).
2. **Aç:** zip'i açın, `voxcpm2-turkce-ses-tasarimi-main` klasörüne girin, Gezgin'in adres çubuğuna `powershell` yazıp
   Enter'a basın.
3. **Çalıştır:** kurulumu başlatın (64-bit Python 3.10-3.13 gerekir; CUDA için NVIDIA sürücüsü ≥ 570), sonra
   **`baslat.bat`**'a çift tıklayın:
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File scripts\kur.ps1 -Kok C:\vox
   ```
   AMD / Intel: sonuna `-Vulkan` ekleyin. Arayüz http://127.0.0.1:8765/ adresinde açılır.

Motor zip'i tek başına çalışan bir uygulama değildir (içindeki exe, kurulumun yerleştirdiği modele ve DLL'lere ihtiyaç
duyar). Ayrıntı, kart listesi ve sık sorunlar: aşağıdaki "Hızlı kurulum".

## Ubuntu / Linux (NVIDIA CUDA, deneysel)

`bash scripts/kur-linux.sh` ile yamalı motoru derleyin veya `Dockerfile.linux` ile Ubuntu 24.04 / CUDA 12.8.1
ortamında çalıştırın. NVIDIA GPU ve uyumlu sürücü gerekir; doğrudan kurulum ayrıca CUDA toolkit ve Python 3.10-3.13
ister. Uzak sunucuda da arayüz yalnız yereldedir; SSH tüneli kullanılır. Gereksinimler, komutlar ve test kapsamı:
[docs/linux.md](docs/linux.md).

## Hızlı başlangıç (macOS, Apple Silicon)

Xcode Command Line Tools (`xcode-select --install`) ve [Homebrew](https://brew.sh) gerekir:
```bash
brew install cmake python@3.12
git clone https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi.git
cd voxcpm2-turkce-ses-tasarimi
bash scripts/kur.sh
```
Kurulum modeli indirir, yamalı motoru Metal ile derler (~1 dk) ve her şeyi `~/vox` altına kurar. Sonra
**`baslat.command`** dosyasına çift tıklayın. MacBook Air M4 16 GB'ta 1 sn ses ≈ 2 sn sürüyor; aynı tohum bayt bayt aynı
sesi veriyor, RAM kullanımı en fazla ~5,3 GB ve 12 dk kesintisiz okumada ısınmadan kaynaklı yavaşlama olmadı. Ayrıntılar
ve ölçümler: [docs/mac.md](docs/mac.md).

**Native Mac uygulaması (Python, Homebrew ve Terminal gerekmez):** [macos/README.md](macos/README.md). Aynı yamalı
motoru içinde taşır, modeli ilk açılışta indirir; şimdilik Xcode ile kaynaktan derlenir.

## Mac (Apple Silicon) kullanıcıları için

Apple Silicon Mac'ler için, VoxCPM2'yi Apple'ın MLX altyapısıyla çalıştıran, topluluk tarafından geliştirilmiş
bağımsız bir uyarlama da var: **[emre-koc/voxcpm2-turkce-ses-tasarimi-mlx](https://github.com/emre-koc/voxcpm2-turkce-ses-tasarimi-mlx)**.
Bu sürümü Emre Koç ([@emre-koc](https://github.com/emre-koc)) kendi reposunda geliştiriyor ve bakımını o yapıyor;
bu repoda değil. Kurulum adımları ve destek soruları için onun reposuna bakın. Projeyi Mac'e taşıdığı için Emre'ye
teşekkür ederiz!

## Nasıl çalışır

1. **Ses tasarımı.** İngilizce *ses tarifi* + ses yaratılırken okutulan, sesin dilinde *metin* + çeşit sayısı. Her çeşidin kendi
   tohumu vardır; motora `(tarif)metin` gider, her tohum için bir tasarım kaydı döner. Metin sesi tanımak için kısa
   bir örnektir: 1-3 cümle, en fazla ~30 sn (arayüz süreyi gösterir, 33 sn üstünü başlatmaz); uzun metin 2. adımda okunur.
2. **Referanslı okuma.** Tasarım kaydı motorun **iki** girişine birden verilir (`audio` ve `voice_ref`), yanında o
   kaydın metni (`reference_text`), okunacak yeni metin ve aynı tohum. Sesi tarif değil kayıt taşır; metinden metne
   kaymaz. Metin cümle cümle okunur.
3. Kalite sabittir: 16 adım, CFG 2.0. Tohum kalite ayarı değildir.
4. **Kelime zamanı, her seferinde aynı ses.** Okurken motorun kendisi her kelimenin nerede başlayıp bittiğini verir (yama 0002, ek model yok). Zamanlar `kelimeler.json`'a yazılır; satırlar kırpılır, satır arası boşluk durak ayarına eşit olur. CTC zorlamalı hizalamaya (forced alignment; CTC = %100 kabul edilir) göre doğruluk %89,66 (Türkçe, 12 ses; ayar `kelime_zamani`, varsayılan açık). Yama 0003 ile aynı tohum her koşuda bayt bayt aynı sesi verir.

Ham tasarım kaydı sesin tek seferlik bir örneğidir; sonraki hiçbir okuma onun birebir aynısı gibi duyulmaz. Sonraki her
okumada duyduğun 2. adımdır: tasarım kaydı referans, yanında çeşidin kendi tohumu. Web arayüzü bu yüzden 2. adımı
tasarımın hemen ardından yapar ve ikisini de çeşit kartında gösterir.

Motor: audio.cpp v0.7.2 + bizim yama (`patches/`); model: VoxCPM2 Q8_0 GGUF. VRAM tepe ≈ 2,8 GB; GTX 1050 Ti'de 1 sn ses
için ≈ 2 sn. Ayrıntı ve ölçümler: [docs/4gb.md](docs/4gb.md).

## Hazır sesler (`hazir_sesler/`)

On dördü de `ses.json` içindeki tariflerden tasarlandı; hiçbiri bir kayıttan klonlanmadı (klonlama ayrı ve izin onaylı
*Ses klonlama* sekmesidir).

| Ses | Kısa tarif | Dinle |
|---|---|---|
| `belgesel_hanim` | Ellili yaşlarda, derin sıcak alto; sakin belgesel anlatıcısı | [örnek](hazir_sesler/belgesel_hanim/ornek_okuma.mp3) · [referans](hazir_sesler/belgesel_hanim/referans.flac) |
| `gizemli_bilge` | Tok, güçlü, gizemli erkek anlatıcı | [örnek](hazir_sesler/gizemli_bilge/ornek_okuma.mp3) · [referans](hazir_sesler/gizemli_bilge/referans.flac) |
| `haber_spikeri` | Yetmişlerinde deneyimli haber spikeri, sakin ve otoriter | [örnek](hazir_sesler/haber_spikeri/ornek_okuma.mp3) · [referans](hazir_sesler/haber_spikeri/referans.flac) |
| `cekici_spiker` | Otuzlarında karizmatik akşam haberleri sunucusu, kadifemsi ve vurgulu | [örnek](hazir_sesler/cekici_spiker/ornek_okuma.mp3) · [referans](hazir_sesler/cekici_spiker/referans.flac) |
| `masal_cadisi` | Masal cadısı: pes, hafif genizli, sinsi tatlı | [örnek](hazir_sesler/masal_cadisi/ornek_okuma.mp3) · [referans](hazir_sesler/masal_cadisi/referans.flac) |
| `tok_anlatici` | Çok derin, tok, buyurgan erkek anlatıcı | [örnek](hazir_sesler/tok_anlatici/ornek_okuma.mp3) · [referans](hazir_sesler/tok_anlatici/referans.flac) |
| `yasli_bilge` | Yaşlı bilge, derin ve gür, hafif gizemli | [örnek](hazir_sesler/yasli_bilge/ornek_okuma.mp3) · [referans](hazir_sesler/yasli_bilge/referans.flac) |
| `anlatici_en` | Ellili yaşlarda yerli İngilizce erkek belgesel anlatıcısı; derin, sakin, sıcak | [örnek](hazir_sesler/anlatici_en/ornek_okuma.mp3) · [referans](hazir_sesler/anlatici_en/referans.flac) |
| `anlatici_fr` | Ellili yaşlarda yerli Fransızca erkek belgesel anlatıcısı; derin, sakin, sıcak | [örnek](hazir_sesler/anlatici_fr/ornek_okuma.mp3) · [referans](hazir_sesler/anlatici_fr/referans.flac) |
| `anlatici_de` | Ellili yaşlarda yerli Almanca erkek belgesel anlatıcısı; derin, sakin, sıcak | [örnek](hazir_sesler/anlatici_de/ornek_okuma.mp3) · [referans](hazir_sesler/anlatici_de/referans.flac) |
| `anlatici_es` | Ellili yaşlarda yerli İspanyolca erkek belgesel anlatıcısı; derin, sakin, sıcak | [örnek](hazir_sesler/anlatici_es/ornek_okuma.mp3) · [referans](hazir_sesler/anlatici_es/referans.flac) |
| `anlatici_ru` | Ellili yaşlarda yerli Rusça erkek belgesel anlatıcısı; derin, sakin, sıcak | [örnek](hazir_sesler/anlatici_ru/ornek_okuma.mp3) · [referans](hazir_sesler/anlatici_ru/referans.flac) |
| `anlatici_zh` | Ellili yaşlarda yerli Çince (Mandarin) erkek belgesel anlatıcısı; derin, sakin, sıcak | [örnek](hazir_sesler/anlatici_zh/ornek_okuma.mp3) · [referans](hazir_sesler/anlatici_zh/referans.flac) |
| `anlatici_ja` | Ellili yaşlarda yerli Japonca erkek belgesel anlatıcısı; derin, sakin, sıcak | [örnek](hazir_sesler/anlatici_ja/ornek_okuma.mp3) · [referans](hazir_sesler/anlatici_ja/referans.flac) |

Her klasörde: `referans.flac` (kayıpsız tasarım kaydı), `ses.json` (tarif, metin, tasarım tohumu, okuma tohumu,
tanıtım; anlatıcılarda `dil`), `ornek_okuma.mp3` (+ metni). Doğrudan kullanın: `--ses hazir/<ad>`.
Anlatıcıların referans kayıtları kısadır (5,6-10 sn); örnekleri Kapadokya metninin ilk üç cümlesidir, üretimdeki tam
okumadan kesildi.

## Hızlı kurulum, derleyici gerekmez (Windows 10/11, NVIDIA ekran kartı ≥ 4 GB)

Ön koşullar: NVIDIA sürücüsü ≥ 570 ve 64-bit Python 3.10-3.13 (`winget install Python.Python.3.12`). Başka bir şey
yok: Visual Studio da CUDA kurulumu da gerekmez. Hangi kartınız olduğundan emin değil misiniz? PowerShell'de
`nvidia-smi` yazın: kartın adını, sürücü sürümünü ve belleğini gösterir. NVIDIA kartınız yoksa aşağıdaki "AMD / Intel"
bölümüne bakın.

[Git](https://git-scm.com/download/win) ile:

```powershell
git clone https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi.git
cd voxcpm2-turkce-ses-tasarimi
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\kur.ps1 -Kok C:\vox
```

Git olmadan: bu sayfada **Code → Download ZIP**'e tıklayın, zip'i açın, çıkan `voxcpm2-turkce-ses-tasarimi-main`
klasörüne girin, Gezgin'in adres çubuğuna `powershell` yazıp Enter'a basın ve yukarıdaki son satırı çalıştırın. Git
yalnız kaynaktan derleme yolunda gerekir.

`-ExecutionPolicy Bypass` yalnız bu süreç için geçerlidir, sistem ayarı değiştirmez; her kurulum betiğinde olduğu gibi
`scripts\kur.ps1`'i çalıştırmadan önce okuyun. Tek komut, ~10 dk, ~3,7 GB indirme, hepsi sha256 doğrulamalı: model (2,95 GB), CUDA 12.8 çalışma DLL'leri taşınabilir zip
olarak (sistem kurulumu yok, PATH değişmez), Releases sayfasındaki **hazır derlenmiş motor**, iki Python paketiyle `.venv`,
`ayarlar.json` ve sonda ekran kartı kontrolü (`KONTROL_OK`). Bir hata olursa aynı komutu yeniden çalıştırın; doğrulanmış
dosyalar atlanır. Sonra web arayüzünü başlatın: repo klasöründeki **`baslat.bat`** dosyasına çift tıklayın. Arayüzü
başlatır, hazır olunca tarayıcıda **http://127.0.0.1:8765/** adresini açar; kapatmak için siyah pencereyi kapatın (ya da
orada Ctrl+C). Aynısı PowerShell'den:

```powershell
.venv\Scripts\python.exe -m ses_tasarim.arayuz
```
sonra tarayıcıda **http://127.0.0.1:8765/** adresini siz açın (bu yolla arayüz tarayıcıyı kendisi açmaz; yalnız bu
bilgisayardan erişilir).

> **Sürüm zip'indeki `audiocpp_cli.exe` çift tıklanmaz.** Komut satırı motorudur; yanında CUDA DLL'leri ve model ister,
> hepsini `kur.ps1` yerine koyar ve Python paketi sürer. Çift tıklayınca yalnız "cudart64_12.dll bulunamadı" görürsünüz.

**Desteklenen kartlar (sürüm v0.3.2):** GTX 10xx (sm_61), RTX 20xx (sm_75), RTX 30xx (sm_86), RTX 40xx (sm_89) ve
RTX 50xx (sm_120a) için yerel kod; Pascal ve sonrası başka CUDA kartlar gömülü PTX ile sürücü üzerinden çalışır (ilk açılış
yavaş). Maxwell (GTX 9xx) ve eskisi CUDA 12.8'de desteklenmez. Biz GTX 1050 Ti 4 GB'de denedik (Windows'ta Docker Desktop/WSL2 ile de, yalnız komut satırı); @mslmyilmaz5'in ölçümü (#15): RTX 3060 Ti 8 GB, Ubuntu 24.04 Docker, CUDA 12.8.1
(ayrıntı [docs/linux.md](docs/linux.md)). Başka kart deneyimlerinizi
[Discussions](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/discussions)'a yazın.

**AMD / Intel (deneysel):** ayrı bir Vulkan motoru (CUDA gerekmez) `scripts\kur.ps1 -Kok C:\vox -Vulkan` ile kurulur. Bizim NVIDIA kartta Vulkan arka ucuyla (orada CUDA'dan yavaş, aynı tohumla aynı ses; temiz bir hız karşılaştırması henüz yok) ve Intel HD Graphics 630 dahili kartta (1 saniyelik konuşma için yaklaşık 35-50 saniye hesap) denendi; AMD'de kendimiz **denemedik**: denerseniz sonucu Discussions'a yazın. Birden çok Vulkan cihazı varsa (dahili + harici) kurulum harici kartın dizinini `ayarlar.json` içine `cihaz` olarak yazar.

**Topluluk testi (AMD):** @mitraTR, v0.1.1'i Windows 11'de AMD Radeon RX 6900 XT üzerinde Vulkan ile çalıştırdı: kurulum, ses tasarımı, okuma, web arayüzü ve testler sorunsuz geçti; okuma, 1 saniyelik konuşma için yaklaşık 0,8-0,9 saniye hesap sürdü ([#6'daki rapor](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/6#issuecomment-6581393655)). Kurulumu yolunda yalnız İngilizce harfler olan kısa bir klasöre yap (ör. `C:\vox`): motor Windows'ta Türkçe harf ya da başka ASCII dışı karakter içeren yolları açamıyor. Şimdiye kadarki bütün raporlar: [test edilmiş donanım](docs/donanim_testleri.md).

**Vulkan notları:** motor v0.3.1'den beri kelime zamanları Vulkan'da da çıkıyor. İki paket var: `vulkan` AVX2'li işlemci ister (2013 sonrası çoğu Intel Core, 2015 sonrası AMD; birçok Pentium/Celeron'da yok); [`vulkan-uyumlu`](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/releases/download/v0.3.2/voxcpm2-turkce-ses-tasarimi-motor-v0.3.2-win64-vulkan-uyumlu.zip) her 64 bit x86 işlemcide çalışır, ama bir sesin ilk okuması yaklaşık 2,2 kat uzun sürer (sonraki okumalar aynı hızda). `kur.ps1 -Vulkan` işlemciyi denetleyip paketi kendisi seçer. Dahili kartta motor okuma sırasında yaklaşık 8 GB RAM kullanır. Vulkan'da ilk açılış, ekran kartı gölgelendiricileri derlendiği için birkaç dakika sürebilir; sonraki okumalar hızlanır. Ayrıntı: [docs/vulkan.md](docs/vulkan.md).

### Seçenek: motoru kaynaktan derlemek

Visual Studio 2022 Build Tools "Desktop development with C++" (C++ CMake tools dahil, ~7 GB) gerekir. Sonra:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\kur.ps1 -Kok C:\vox -Derle
```
Bu yol nvcc'yi de indirir, audio.cpp v0.7.2 kaynağını alır, `patches/0001-voxcpm2-4gb-ve-hiz.patch` yamasını uygular ve
kartınız için derler (`-Mimari native`, varsayılan; ya da ör. `-Mimari 61`), ~15-25 dk. Kökü kısa tutun (`C:\vox`): nvcc
uzun yolda düşer. Adım adım, kontrollü anlatım: [AGENTS.md](AGENTS.md).

### Sık kurulum sorunları

| Gördüğünüz | Anlamı, ne yapmalı |
|---|---|
| exe'ye çift tıklayınca `cudart64_12.dll bulunamadı` | Motor elle açılmak için değil. Yukarıdaki `kur.ps1` komutunu çalıştırın, sonra web arayüzünü başlatın. |
| `64-bit Python 3.10-3.13 bulunamadı` (desteklenen Python yok; mesaj bulduğu reddedilen sürümü de yazar, ör. 3.15) | Python 3.14 ve üstü henüz desteklenmiyor (numpy için hazır paket yok, pip derlemeye çalışır). Python 3.12 kurun (`winget install Python.Python.3.12`; daha yeni olanın yanında durabilir, kurulum betiği uygununu seçer), PowerShell'i kapatıp yenisini açın, aynı komutu yeniden çalıştırın. |
| `var olan .venv desteklenmeyen Python ... kullanıyor` (var olan `.venv` desteklenmeyen bir Python ile kurulmuş) | Kurulum betiği var olan `.venv`'i olduğu gibi kullanır ve asla silmez. Mesajda yazan `.venv` klasörünü silin, aynı komutu yeniden çalıştırın. |
| `motor ekran kartını görmedi` | NVIDIA sürücüsünü 570 ya da üstüne güncelleyin; `nvidia-smi` çalışıyor mu bakın. |
| `indirme başarısız` / `sha256 tutmadı` | Çoğunlukla yarıda kalan indirme. Aynı komutu yeniden çalıştırın; doğrulanmış dosyalar atlanır. |
| Derleme yolunda `nvcc` düşüyor | Kurulum kökünü kısa tutun (`-Kok C:\vox`). |
| Sayfa açılmıyor | Arayüzü `baslat.bat` ile başlatın ya da http://127.0.0.1:8765/ adresini siz açın. Port doluysa `ayarlar.json` içindeki `"port"` değerini değiştirin. |

Sorun mu var? [Discussions (Soru-Cevap)](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/discussions) ya da
[kurulum sorunu kaydı](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/new?template=kurulum-sorunu.yml):
ekran kartı, Windows sürümü, komut ve son satırlarıyla.

Yalnız bu repodaki belgelerde yazan komutları çalıştırın; yorumdaki komut ya da dosyadan emin değilseniz sorun. Bu projenin tek resmî adresi: <https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi>

## Disk düzeni ve kaldırma
Motor kurulumu tek kök klasörde, `<KOK>` altında durur (`-Kok` parametresi, varsayılan `C:\vox`); kendi verileriniz ve Python ortamı depo klasöründe kalır. Sistem PATH'ine, kullanıcı profiline ve registry'ye hiçbir şey yazılmaz.

| Nerede | İçinde ne var | Boyut |
|---|---|---|
| `<KOK>\motor` | motor (hazır zip açılmış ya da `-Derle` ile kaynaktan derlenmiş) | hazırda yaklaşık 0,1 GB [okudum: `AGENTS.md`] |
| `<KOK>\cuda` | motorun kullandığı CUDA DLL'leri (PATH'e konmaz) | açılmış yaklaşık 0,9 GB [okudum: `AGENTS.md`] |
| `<KOK>\model` | `voxcpm2-q8_0.gguf` | yaklaşık 2,95 GB [okudum: `AGENTS.md`] |
| `<KOK>\indirme` | indirilen zip'ler ve açma artıkları | zip'ler yaklaşık 0,7 GB [okudum: `AGENTS.md`] |
| `<KOK>\.onbellek\pip`, `<KOK>\gecici` | kurulumun pip önbelleği ve geçici dosyaları | küçük [ölçülmedi] |
| `<repo>\.venv` | Python ortamı (numpy, soundfile) | küçük [ölçülmedi] |
| `<repo>\ayarlar.json`, `<repo>\sesler\`, `<repo>\onbellek\` | SİZİN ayarlarınız, tasarladığınız sesler, ölçümler | kullandıkça büyür |

Yalnız kurulum betiğinin kendi süreci için `PIP_CACHE_DIR`, `TMP` ve `TEMP` `<KOK>` içine yönlenir; böylece pip kullanıcı profilinizi doldurmaz (kendiniz tanımladığınız `PIP_CACHE_DIR`'a dokunulmaz ve o kullanılır; `TMP` ve `TEMP` her zaman `<KOK>`'a gider). Hugging Face ve torch önbellekleri kullanılmaz (model sabit tek adres ve sha256 denetimiyle iner).

**Bir şeyi zaten indirdiniz mi?** sha256'sı doğru tam dosya atlanır, yarım indirme `.part` dosyasından sürer, kendiniz indirdiğiniz hazır motor zip'i `-HazirZip <yol>` ile verilir.

**Kaldırma:** web arayüzünü kapatın, seslerinizi saklamak istiyorsanız `sesler\`'i yedekleyin, sonra `<KOK>` klasörünü ve depo klasörünü silin; kaldırma bu kadar. Bizim silmemiz gerekmeyenler: kurulumdan ÖNCE var olan pip önbellekleri ve `winget` ile kurulan Python ya da git (`pip cache purge` ya da Windows "Uygulamalar" ile siz silersiniz).

## Kullanım

Komut satırı:
```powershell
# sesleri listele
.venv\Scripts\python.exe -m ses_tasarim.oku --liste
# hazır sesle oku (satır = cümle; boş satır ya da "|| paragraf" uzun durak, "|| 0,8" = 0,8 sn)
.venv\Scripts\python.exe -m ses_tasarim.oku --ses hazir/belgesel_hanim --metin @metin.txt --cikti cikti\deneme
# yeni ses tasarla: 3 çeşit, 3 tohum
.venv\Scripts\python.exe -m ses_tasarim.tasarla --ad deniz_feneri --cesit 3 --tarif "A calm Turkish woman ..." --metin @tanitim.txt
# 2. çeşidiyle oku
.venv\Scripts\python.exe -m ses_tasarim.oku --ses deniz_feneri/2 --metin @metin.txt --cikti cikti\deniz
# tasarla, sonra her çeşidin kalıcı sesiyle bir metin okut (her çeşit klasörüne dinleme.wav)
.venv\Scripts\python.exe -m ses_tasarim.tasarla --ad deniz_feneri --cesit 3 --tarif "A calm Turkish woman ..." --metin @tanitim.txt --dinleme @metin.txt
```
Metin kuralları: rakamı yazıyla yazın, tırnak kullanmayın (araç rakam ve tırnağı reddeder), satır başına bir cümle,
satır ≤ 2000 karakter. Satır sonu durağı: `|| bagli` 0,25 sn, `|| normal` 0,5 sn, `|| paragraf` 1 sn, `|| agir` 1,5 sn
ya da kendi süreniz `|| 0,8` (0-5 sn; işaretteki rakama izin verilir). Türkçe metindeki yabancı kelimelerin okunuşu: `ayarlar/okunus_sozlugu.tsv`.
Dil metinden otomatik tanınır (Türkçe harfler, yazı sistemi, sık sözcükler; kararsızsa sesin kartındaki `dil`; `--dil <kod>` isteğe bağlı). Türkçe dışında kesme işaretine izin verilir, Türkçe sözlük
uygulanmaz, rakam yine reddedilir. Okuma `hız kapısı: satır [...]` yazarsa o satırları dinleyin.

### Web arayüzü

Yalnız yerel (127.0.0.1): `.venv\Scripts\python.exe -m ses_tasarim.arayuz` → tarayıcıda http://127.0.0.1:8765/
adresini kendiniz açın (başka port: `--port 8800`) ya da `baslat.bat`'a çift tıklayın. Sunucuyu Ctrl+C ile kapatın.
Üç sekme: *Ses tasarla*, *Bu sesle oku*, *Ses klonlama*. Olağan yol: *Tasarla* → çeşitleri dinle → *Okuma listeme ekle* →
*Bu sesle oku* → indir. Ya da ses menüsünden hazır bir ses seçip okut.

- **Başlıkta sürüm.** Küçük, soluk `v0.3.1 · <kısa commit>` yazısı (izlenen dosyada kaydedilmemiş değişiklik varsa `+`
  eki; git yoksa yalnız sürüm). Ekran görüntüsünde ve videoda hangi sürümün kullanıldığı görünür.
- **Her çeşit kartında iki ses.** Üstte gri *Ham tasarım sesi*: bir kez üretilir, aynısı bir daha çıkmaz. Altında turuncu
  çerçevede *↻ Sürekli duyacağın ses bu*: tasarım kaydı referans verilerek çeşidin kendi tohumuyla (kartta yazılı) yapılan
  okuma. Ses sonraki her okumada böyle duyulur. Altında *Bu sesle oku* ve *Okuma listeme ekle* düğmeleri. *Tasarla*'ya bir
  kez basmak ikisini de yapar: önce her çeşidi tasarlar, sonra metnini her kalıcı sesle okur; tek ilerleme çubuğu iki
  aşamayı birlikte sayar. Çeşit klasörüne `dinleme.wav` yazılır. Bu okuma yarıda kalırsa tasarım bozulmaz, kartta not çıkar.
- **"Duymak istediğin metin" penceresi.** *Ses tasarla* formundaki *↻ Duymak istediğin metin* kutusu her kalıcı sesin
  okuyacağı metni tutar (boşsa örnek cümle okunur). Tıklayınca okuma defteri bir pencerede açılır: satır numaraları,
  satır menüsü, durak bantları. *Tamam* metni ve durakları kutuya yazar; *Vazgeç* ya da Esc hiçbir şeyi değiştirmez.
  Okuma sekmesindeki metin olduğu gibi kalır.
- **Okuma defteri.** Satır başına bir cümle. Satır numarasına tıklayınca satır menüsü açılır (yukarı/aşağı taşı, sıraya
  taşı, çoğalt, sil; Alt+↑/↓, Alt+Shift+↓ ya da numaradan sürükle; Ctrl+Z metni ve durakları birlikte geri alır). İki
  satır arasındaki ince banda tıklayınca durak seçilir (bağlı 0,25 · normal 0,5 · paragraf 1 · ağır 1,5 sn ya da dişli
  çarkla kendi süren, 0-5 sn); paragraf için Enter'a iki kez basın (1 sn), boş satırlar durak bandına çevrilir. Sonuç
  çalarken okunan satır parlar ve görünür alana gelir; satır menüsündeki *▶ Buradan dinle* o satırdan çalar. Metin ve
  durakları sayfa yenilenince kalır (tarayıcı belleği).
- **Taslaklar.** *📄 Taslaklar* düğmesi iki defterde de var (okuma sekmesi ve pencere). Hazırladığın metni durakları ile
  taslak olarak kaydedersin, tek tıkla yüklersin (Ctrl+Z geri alır), ⋯ ile üzerine kaydeder, yeniden adlandırır ya da
  silersin. Taslaklar `sesler/taslaklar.json` dosyasında durur, repoya girmez.
- **Okuma listesi ve ses menüsü.** Çeşit kartında *Okuma listeme ekle* bir ad kutusu açar: çeşide kendi adını ver, ✓ ile
  listeye girer. *Üretim adı* o seferki bütün çeşitlerde kalır. *Bu sesle oku* sekmesinde ses düğmesi (bayrak + ad) ses
  menüsünü açar: üstte *Okuma listem*, sonra bayraklı hazır sesler (önce arayüz dili). Her satırda ▶ dinle (varsa kalıcı
  ses çalar), kalp (ekle/çıkar) ve ⋯; ↑/↓ ve Enter seçer, Esc kapatır, son seçilen ses hatırlanır. Liste
  `sesler/okuma_listesi.json` dosyasında, repo dışında durur; uygulama yeniden açılınca da kalır.
- **Ses yönetimi.** ⋯ menüsünde (ses menüsü satırı ya da çeşit kartı) *Bu sesle oku*, listeye ekle/çıkar, *Yeniden
  adlandır* (boş bırakınca asıl ad döner; *Asıl ada dön*), tasarlanan seste *Sil*, hazır seste *Gizle* var; ikisi de
  önce onay sorar. Silinen ses `sesler/_cop/` altına taşınır; gizleme repodaki dosyalara dokunmaz. Ses menüsünün
  altındaki *Gizlenen ve silinen sesler (N)* bölümünde *Geri getir* var. Takma adlar ve gizlenenler
  `sesler/yerel_katman.json` dosyasında durur. Adı değişen ses altta gri kökenini gösterir (*üretim adı · çeşit N*);
  ⋯ → *Üretimine git* tasarımını açar.
- **Kısayol ve dosyalar.** Ctrl+Enter (Mac'te ⌘+Enter) açık sekmede *Tasarla*'yı ya da *Bu sesle oku*'yu başlatır.
  İlerleme çubuğu *geçen / ~toplam* gösterir; tahmin bu makinedeki önceki işlerden öğrenilir. İnen dosya ses adı ve
  saatle adlanır (`Ses_Adi_2026-11-02_0152.wav`).

**Ses klonlama (kendi sesin ya da izinli ses).** Arayüzün *Ses klonlama* sekmesinde kendi kaydınızı (wav/mp3/flac/ogg, 5-30 sn temiz konuşma önerilir; 3 sn altı reddedilir, 36 sn üstü kırpılır), kaydın birebir metnini ve okunacak metni verin. "Bu ses bana ait ya da sahibinden açık izin aldım" kutusu işaretlenmeden düğme çalışmaz. Kayıt yalnız yerel sunucuya (127.0.0.1) gider, referans kodlamasıyla birlikte geçici klasörde işlenir ve o klasör iş bitince, hata olsa da silinir; ağa hiçbir şey gönderilmez. Yalnız yapay çıktı kalır (arayüz: `sesler/_okumalar/<iş>/`, komut satırı: `--cikti`). Çıktı `klon_synthetic.wav` adıyla ve "synthetic" etiketiyle yazılır; paylaşırken yapay olduğunu belirtin. Komut satırı: `python -m ses_tasarim.klonla --kayit sesim.wav --kayit-metni @metin.txt --metin "Merhaba." --cikti cikti/klon --onay`

## Sık sorulanlar

**Model mi, motor mu? Hangisi ne?** VoxCPM2 (OpenBMB) *model*dir: metni konuşmaya çeviren 2 milyar parametreli ağ.
audio.cpp *motor*dur: modeli ekran kartında çalıştıran C++/CUDA programı (`audiocpp_cli.exe`). Bizim yama modeli değil
motoru değiştirir: VoxCPM2'yi 4 GB'a sığdırır ve aynı tohumun her seferinde aynı sesi vermesini sağlar. Bu depodaki
Python paketi yalnız metni hazırlar, motoru çağırır ve dosyaları toplar.

**Hangi kartlar?** Yukarıdaki "Desteklenen kartlar": GTX 10xx ve üstü NVIDIA, en az 4 GB VRAM, sürücü ≥ 570. Sürümde
sm_61/75/86/89/120a için yerel kod var; Pascal ve sonrası diğer kartlar gömülü PTX ile çalışır (ilk açılış yavaş).
AMD/Intel: deneysel Vulkan zip'i, `kur.ps1 -Vulkan`; Intel HD Graphics 630 dahili kartta bizim tarafımızdan denendi; @mitraTR önceki v0.1.1'i AMD RX 6900 XT'de çalıştırdı, yeni v0.3.1 paketleri AMD'de henüz denenmedi (yukarıdaki "AMD / Intel"). Yalnız CPU (`ayarlar.json` içinde `"backend": "cpu"`) çalışır ama
GTX 1050 Ti'den ~6 kat yavaştır (motor ölçümü: 48 sn ses için 535 sn / 94 sn); desteklenen yol değildir.

**Ne kadar hızlı?** GTX 1050 Ti 4 GB (i7-7700HQ) üzerinde ölçüldü: bir tasarım çeşidi (≈ 25 sn kayıt) 55 sn; okuma,
ses başına 1 sn için ≈ 2 sn hesap (gerçek zaman çarpanı 1,9-2,8); ses başına bir kerelik ~50 sn referans kodlaması
(diske önbelleklenir) ve parti başına 10-20 sn model yükleme eklenir; VRAM tepe 2,6-2,9 GB. Yeni kartlar daha hızlı;
sayılar ve yöntem: [docs/4gb.md](docs/4gb.md).

**Ses klonlayabilir mi?** Alttaki VoxCPM2 modeli bir referans kayıttan sesi taklit edebilir; klonlama bölümü bunu
kullanır. Yalnız kendi sesinizle ya da ses sahibinin açık izniyle kullanın; arayüz izin onayı ister. Ses tasarımı kayıt
gerektirmez: İngilizce ya da Çince bir metin tarifinden başlar, tasarlanan sesle okumada kullanılan "referans" modelin kendi yapay
tasarım kaydıdır. İzinsiz taklit, dolandırıcılık ve yanıltma yasaktır. Bkz. [ETHICS.md](ETHICS.md). Yayınladığınızı
yapay zekâ ürünü olarak etiketleyin.

**İyi bir ses tarifi nasıl yazılır?** İngilizce, 1-3 cümle: yaş ve cinsiyet, tını (derin/parlak, sıcak, genizden,
kısık), ton ve rol (sakin belgesel anlatıcısı, enerjik sunucu), tempo (yavaş, ölçülü) ve "clean studio recording, no
background noise". Tarif olsun, senaryo olmasın; parantez kullanmayın. 3-5 çeşit isteyip dinleyin: tohum sesi çok
değiştirir. Yaratılırken okunan metin için istediğiniz havada, sesin dilinde 1-3 doğal cümle (en fazla ~30 sn konuşma). Okumada
satır başına bir cümle; uzun cümleyi bölün, rakamı yazıyla yazın.

## Katkı

Nereden başlayacağını bilmiyorsan bu dört küçük iş iyi bir ilk adım:

- [#5](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/5) Kendi kartında dene; kartı, sürücüyü ve süreleri yaz
- [#6](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/6) AMD / Intel: deneysel Vulkan sürümünü dene
- [#7](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/7) Test setine bir cümle ekle
- [#8](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/8) Tasarladığın bir sesi tarifi ve tohumuyla paylaş

**Kartını test et, rapor yaz:** kod bilmen gerekmez, [donanım test raporu formu](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/new?template=donanim-testi.yml) yeter; Intel HD Graphics 630 (dahili) bizim tarafımızdan denendi; Intel Arc'tan henüz rapor yok, AMD'de de v0.3.1 ile henüz rapor yok.

Ortak test seti: [docs/test_seti/cumleler.txt](docs/test_seti/cumleler.txt); marka sesi rehberi:
[docs/marka_sesi_rehberi.md](docs/marka_sesi_rehberi.md); kod gönderme: [CONTRIBUTING.md](CONTRIBUTING.md).
Kurulum sorunu: [sorun formu](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/issues/new?template=kurulum-sorunu.yml); soru ve sonuçlar: [Discussions](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/discussions).
Katılan herkes [Davranış Kuralları](CODE_OF_CONDUCT.md)'na uyar: nazik olun, geri bildirimi işe yöneltin.

## Katkıda bulunanlar

- [@alexturkey](https://github.com/alexturkey): bakıcı; kod, hazır sesler, belgeler
- [@cayir21](https://github.com/cayir21): macOS (Apple Silicon) Metal desteği, [#10](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/pull/10)
- [@grogureis](https://github.com/grogureis): CPU arka ucunda çok cümleli okumada cümle sonu (EOS) düzeltmesi, [#14](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/pull/14)
- [@mslmyilmaz5](https://github.com/mslmyilmaz5): deneysel Ubuntu/Linux CUDA kurulumu ve Docker desteği, [#15](https://github.com/alexturkey/voxcpm2-turkce-ses-tasarimi/pull/15)

Adınız da burada yer alabilir: kendi kartınızdaki test sonucu, test setine bir cümle, tasarladığınız bir ses, açık bir
hata bildirimi ya da bir PR, hepsi katkıdır. Deneyip geri yazan herkese teşekkürler.

## Lisans ve teşekkür

Kod ve hazır sesler: Apache-2.0, Copyright 2026 Ali Haydar Ozturk. VoxCPM2 (OpenBMB, Apache-2.0), audio.cpp (ShugoAI LLC,
Apache-2.0) ve audio.cpp GGUF dönüşümü üzerine kuruludur. Tam liste: [THIRD_PARTY.md](THIRD_PARTY.md).
OpenBMB, ModelBest ya da audio.cpp projesiyle bağlantısı yoktur.
