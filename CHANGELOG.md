# Sürüm notları / Release notes

## Yayımlanmamış / Unreleased

**TR**
- Web arayüzü başlığındaki sürüm artık son sürümle aynı (v0.3.2; v0.3.1 kalmıştı).
- `kur.ps1` bir hatayla durunca artık sıradaki adımları yazar (yeniden çalıştırma, `tani.ps1 -Hata`, sık hatalar, issue); hata iletisinin kendisi değişmedi.
- CI: rapor modu bitti; `.github/workflows/denetim.yml` içindeki bir kontrol kalırsa koşu artık kırmızı olur.
- Kurulum betikleri artık yalnız 64-bit Python 3.10-3.13 kabul eder. `kur.ps1` `PythonBul` önce `py -3.12`, `-3.13`, `-3.11`, `-3.10` dener, sonra `py -3`, `python`, `python3`; 3.14+ (numpy için hazır paket yok, pip derlemeye çalışıp `Unknown compiler(s)` ile düşüyordu), 3.9 ve 32-bit elenir, hata bulunan ama reddedilen sürümü yazar. Birden çok Python kuruluysa `py -3` 3.15 verse bile 3.12 seçilir.
- Var olan `.venv` aralık dışı bir Python ile kurulmuşsa betik artık ~3 GB indirmeden ÖNCE açık hatayla durur (klasör yolu ve "silip yeniden çalıştırın" adımı; `.venv` asla otomatik silinmez). Aynı denetim `kur.sh` ve `kur-linux.sh`'de. Test: `tests/test_python_surum.py`. README ve README.tr sorun giderme tablosu, `AGENTS.md` sorun giderme bölümü güncellendi (öteki dil README'leri sonraki çeviri turunda).
- Bakım turu (kit sürümü 2): `scripts/denetim.py --hizli` (tek komut, GPU ve ağ yok; kapılar: gizlilik + gizli Unicode, yama bekçisi, dil eşliği, PR kapısı sınaması, kalite sabiti, PowerShell kodlaması, yer tutucu) ve `scripts/on_kontrol.ps1`; `--tam` birim testlerini de koşar. `.github/workflows/denetim.yml` aynı komutu PR'larda rapor modunda koşar (eylemler tam SHA'ya sabit, yalnız `contents: read`); Dependabot'a `github-actions` girdisi geri geldi.
- `scripts/kur.ps1 -Kuru`: kuru çalışma. Hiçbir şey indirmez, yazmaz, klasör açmaz; disk, sürücü, Python ve `.venv` sorunlarını tek listede `HATA:` / `UYARI:` diye basar (çıkış 0 hazır, 1 yalnız Python sorunu, 3 disk ya da sürücü yetmiyor). `-Kuru` verilmeyen çalıştırmada kod yolu değişmedi.
- `scripts/tani.ps1`: yerel teşhis raporu (ağsız, hiçbir şey göndermez, kişisel ad ve yolu gizler; `-KartSatiri` tek satır, `-Hata "<ileti>"` hata kodunu ve ilk adımı bulur). Yeni: kararlı hata kodları `docs/hata_imzalari.json` + `docs/SIK_HATALAR.md` (`SES-E-...`, kodla testle bağlı).
- Yeni belgeler: `PRIVACY.md` (betiklerin kullandığı tek tek ağ adresleri, telemetri yok), `SUPPORT.md`, `AGENTS_HIZLI.md` (ajan hızlı kartı, testle betiğe bağlı), `llms.txt`, `GEMINI.md`, `.github/copilot-instructions.md`, `.aider.conf.yml`, `.github/release.yml`; `CLAUDE.md` artık yalnız `AGENTS.md`'ye bağlar. `SECURITY.md` (7 gün hedefi, desteklenen sürümler, ajan istem enjeksiyonu paragrafı), `CONTRIBUTING.md` (ilk PR 5 adım, kabul/ret, kanıt etiketleri, tek dil yeter, no-reply e-posta) ve PR şablonu genişletildi.
- Issue seçici artık boş issue'ya izin vermez (`blank_issues_enabled: false`); dört form ve Discussions bağlantıları yerinde. Kalite ayarları, varsayılan komut satırı ve kullanıcı davranışı değişmedi.
- Not: `kur.ps1`'de kısaltılmış `-K` artık belirsiz (`-Kok` ve `-Kuru`); tam adı `-Kok` yazın. Yeni disk düzeni bölümünün öteki dil README'lerine çevirisi sonraki çeviri turunda.
- Ajan karşılama (kit KL-23): `AGENTS_HIZLI.md` ve `AGENTS.md` tepesinde "önce bunu yap" bloğu (önce `scripts\tani.ps1`, git dışı `DURUM.md` defteri, ASLA/ÖNCE SOR listeleri, aynı hata iki kez dur); `tani.ps1`'e salt okur SAPMA bölümü; README'lere "ajanınıza verin" cümlesi (30 dil); `AGENTS.md` uzun satırları bölündü. Kalite ve üretim davranışı değişmedi.

**EN**
- The version in the web UI header now matches the latest release (v0.3.2; it still said v0.3.1).
- When `kur.ps1` stops on an error it now prints the next steps (re-run, `tani.ps1 -Hata`, common errors, issues); the error message itself is unchanged.
- CI: the report-only period is over; a failing check in `.github/workflows/denetim.yml` now fails the run.
- The installers now accept only 64-bit Python 3.10-3.13. `kur.ps1` `PythonBul` tries `py -3.12`, `-3.13`, `-3.11`, `-3.10` first, then `py -3`, `python`, `python3`; 3.14+ (no numpy wheels, pip fell back to a source build and failed with `Unknown compiler(s)`), 3.9 and 32-bit are skipped and the error names the rejected version it found. With several Pythons installed, 3.12 is picked even when `py -3` reports 3.15.
- An existing `.venv` built with an unsupported Python now stops the installer with a clear error BEFORE the ~3 GB downloads (folder path and a "delete it and re-run" step; the `.venv` is never deleted automatically). Same check in `kur.sh` and `kur-linux.sh`. Test: `tests/test_python_surum.py`. The troubleshooting tables in README and README.tr and the troubleshooting section of `AGENTS.md` are updated (the other README languages follow in the next translation pass).
- Maintenance round (kit version 2): `scripts/denetim.py --hizli` (one command, no GPU or network; gates: privacy + hidden Unicode, patch guard, translation parity, PR-gate self-test, quality constants, PowerShell encoding, placeholders) and `scripts/on_kontrol.ps1`; `--tam` also runs the unit tests. `.github/workflows/denetim.yml` runs the same command on pull requests in report mode (actions pinned to full SHAs, `contents: read` only); the Dependabot `github-actions` entry is back.
- `scripts/kur.ps1 -Kuru`: dry run. It downloads nothing, writes nothing and creates no folder; disk, driver, Python and `.venv` problems are printed in one list of `HATA:` / `UYARI:` lines (exit 0 ready, 1 Python problem only, 3 disk or driver not enough). The code path without `-Kuru` is unchanged.
- `scripts/tani.ps1`: local diagnostic report (offline, sends nothing, hides personal names and paths; `-KartSatiri` prints one line, `-Hata "<message>"` finds the error code and its first step). New: stable error codes in `docs/hata_imzalari.json` + `docs/SIK_HATALAR.md` (`SES-E-...`, tied to the code by a test).
- New documents: `PRIVACY.md` (every network address the scripts use, no telemetry), `SUPPORT.md`, `AGENTS_HIZLI.md` (agent quick card, tied to the scripts by tests), `llms.txt`, `GEMINI.md`, `.github/copilot-instructions.md`, `.aider.conf.yml`, `.github/release.yml`; `CLAUDE.md` now only points to `AGENTS.md`. `SECURITY.md` (7-day goal, supported versions, agent prompt-injection paragraph), `CONTRIBUTING.md` (first PR in 5 steps, accept/decline, evidence labels, one language is enough, no-reply e-mail) and the PR template were extended.
- The issue chooser no longer allows blank issues (`blank_issues_enabled: false`); the four forms and the Discussions links stay. Quality settings, the default command line and user-facing behaviour are unchanged.
- Note: the abbreviated `-K` of `kur.ps1` is now ambiguous (`-Kok` and `-Kuru`); write `-Kok` in full. The translation of the new disk layout section into the other README languages comes in the next translation round.
- Agent onboarding (kit KL-23): a do-this-first block at the top of `AGENTS_HIZLI.md` and `AGENTS.md` (run `scripts\tani.ps1` first, git-ignored `DURUM.md` notebook, NEVER / ASK lists, same error twice stop); a read-only DEVIATIONS section in `tani.ps1`; a one-sentence "give this to your agent" block in every README (30 languages); long `AGENTS.md` lines split. Quality and run behaviour unchanged.

## v0.3.2 — 2026-11-09

**TR**
- motor.log artık tam vektör dökümü yazmıyor (#18, teşekkürler @akifcankilic): `prefill_embeddings`, `next_encoder_embed`
  ve 170-220. adım dökümleri yalnız `VOXCPM2_PROBE_FULL_TRACE=1` ile açılır. Ölçüm (GTX 1050 Ti, CUDA, 3 cümle, kelime
  zamanı açık): motor.log 42,3 MB → 0,75 MB; `okuma.wav` ve kelime zamanları bayt bayt aynı (FULL_TRACE 0 / 1 ve
  v0.3.0 motoru, md5). Yama 0002'nin bağlam satırı buna göre güncellendi (yoksa kaynaktan kurulum dururdu).
- Kaynaktan kurulumda eski yamalı kaynak artık sessizce derlenmiyor: yamalar uygulanınca `motor/src/.yama_imzasi`
  (üç yamanın sha256'sı) yazılır; var olan kaynakta imza yoksa ya da tutmuyorsa kurulum açık hatayla durur
  (`kur.ps1`, `kur.sh`, `kur-linux.sh`, `macos/scripts/motoru_derle.sh`; otomatik silme yok). Test: `tests/test_yama_imzasi.py`.
  Kaynaktan derleyenler bir kez "motor/src klasörünü silip yeniden çalıştır" uyarısı görür.
- `scripts/derle.ps1 -Islemci native` (varsayılan, `kur.ps1 -Derle` bunu kullanır) v0.3.1'den beri cmake'te
  "Unknown argument -" ile düşüyordu (tek öğeli bayrak listesi harf harf geçiyordu); düzeltildi.
- CUDA motoru v0.3.2 artık AVX2 tabanlı (`derle.ps1 -Islemci avx2`; Intel Haswell 2013+, AMD 2015+); önceki sürüm
  derleyen bilgisayarın işlemcisine göre derlenmişti. Vulkan motoru da v0.3.2 (aynı düzeltme; avx2 ve uyumlu paket).
- `kur.ps1 -Vulkan -Adim kontrol` tek başına çalışınca var olan CUDA `ayarlar.json`'una Vulkan cihaz numarası
  (`cihaz`) yazıyordu; CUDA'da bu numara başka karta düşer. Artık yalnız `backend` `vulkan` ise yazılır, değilse uyarı.
- README'ler (30 dil): Vulkan bölümündeki eski "Not" paragrafı (topluluk testiyle aynı bilgi) kaldırıldı, ad her yerde
  @mitraTR; SSS ve donanım raporu cümleleri güncel (Intel HD Graphics 630'da denendi, v0.3.1 AMD'de henüz denenmedi,
  Intel Arc raporu yok); desteklenen kart başlığı CUDA v0.3.0, başlık sürüm örneği v0.3.1. `docs/donanim_testleri.md`
  Intel HD Graphics 630 satırı; `AGENTS.md` CUDA sürüm adı.

**EN**
- motor.log no longer gets full vector dumps (#18, thanks @akifcankilic): `prefill_embeddings`, `next_encoder_embed`
  and the step 170-220 dumps are written only with `VOXCPM2_PROBE_FULL_TRACE=1`. Measured (GTX 1050 Ti, CUDA, 3 sentences,
  word timing on): motor.log 42.3 MB → 0.75 MB; `okuma.wav` and the word timings are byte-identical (FULL_TRACE 0 / 1 and
  the v0.3.0 engine, md5). The context line of patch 0002 was updated to match (otherwise building from source stopped).
- Building from source no longer silently builds an old patched source: after the patches apply, `motor/src/.yama_imzasi`
  (sha256 of the three patches) is written; an existing source with a missing or different signature stops the install
  with a clear error (`kur.ps1`, `kur.sh`, `kur-linux.sh`, `macos/scripts/motoru_derle.sh`; nothing is deleted automatically).
  Test: `tests/test_yama_imzasi.py`. If you build from source you will see "delete motor/src and run again" once.
- `scripts/derle.ps1 -Islemci native` (the default, used by `kur.ps1 -Derle`) failed in cmake with "Unknown argument -"
  since v0.3.1 (a one-item flag list was passed character by character); fixed.
- The CUDA engine v0.3.2 is now built for AVX2 (`derle.ps1 -Islemci avx2`; Intel Haswell 2013+, AMD 2015+); the previous
  release was built for the build machine's own CPU. The Vulkan engine is v0.3.2 too (same fix; avx2 and compatible packages).
- `kur.ps1 -Vulkan -Adim kontrol` on its own wrote a Vulkan device index (`cihaz`) into an existing CUDA `ayarlar.json`,
  where that index points to another card. It is now written only when `backend` is `vulkan`; otherwise a note is shown.
- READMEs (30 languages): the old "Note" paragraph in the Vulkan section (same facts as the community test) was removed,
  the name is @mitraTR everywhere; the FAQ and hardware-report sentences are current (tested on Intel HD Graphics 630,
  v0.3.1 not yet tried on AMD, no Intel Arc report); supported-GPU heading says CUDA v0.3.0, header version example
  v0.3.1. `docs/donanim_testleri.md` gets an Intel HD Graphics 630 row; `AGENTS.md` names the CUDA release.

## v0.3.1 — 2026-11-05

**TR**
- Vulkan motoru v0.3.1 (yamalar 0001 + 0002: 4 GB + kelime zamanı; 0003 yalnız CUDA çekirdeği olduğu için Vulkan'da yok):
  Vulkan'da da kelime zamanı çıkar. İki paket: `vulkan` (AVX2'li işlemci, Haswell 2013+) ve `vulkan-uyumlu` (AVX'siz,
  her x86-64 işlemci; sesin ilk okuması ~2,2 kat uzun sürer, GTX 1050 Ti'de 243,9 / 109,5 sn; önbellekten sonraki
  okumalar aynı hızda, 57,8 / 57,8 sn). Uyumlu paket Intel SDE ile Sandy Bridge ve Merom (AVX yok) taklidinde gerçek
  okumayla denendi; AVX2 paketi Sandy Bridge taklidinde beklendiği gibi durdu (BMI2 komutu `shlx`).
  `scripts/derle.ps1 -Islemci native|avx2|tasinabilir`; `scripts/release_zip.ps1 -Islemci avx2|uyumlu` derleme
  bayraklarını ve derlemenin yazdığı damgayı (`islemci.txt`: seçenek + exe sha256) denetler.
- `scripts/kur.ps1 -Vulkan` paketi işlemciye göre kendisi seçer (`-Islemci oto`, varsayılan; `avx2` / `uyumlu` elle seçer,
  deneme yapılmaz). AVX2 paketi yalnız AVX2 değil FMA, F16C ve BMI2 komutları da kullanır (exe taraması); bunlardan biri
  eksikse uyumlu paket iner. Denetim iki katman: `ses_tasarim/islemci.py` numpy'nin işlemci tespitini okur (okunamazsa
  uyumlu); seçilen AVX2 exe'si yerleştirilmeden önce geçici klasörde bir kez `--list-devices` ile çalıştırılır ve "ok"
  dışındaki her sonuçta (ör. geçersiz komut 0xC000001D) uyumlu paket kurulur; Windows hata kutusu açılmaz. Bu yüzden
  Vulkan kurulumunda Python adımı motordan önce gelir. `-HazirZip` ile `oto`da paket zip'in sha256'sından anlaşılır; AVX2
  zip'i denemeyi geçmezse kurulu motora dokunulmaz ve uyumlu zip istenir. Test: `tests/test_islemci.py`.
- Vulkan, düşük iş kümesi sınırlı kartlar (ör. Intel HD 630, maxComputeWorkGroupCount 65536): AudioVAE çözücü dilimi
  kart sınırına göre otomatik 5 sn (diğer kartlarda 10 sn kalır). Önceden Intel'de 30 sn tasarım ve uzun tek satırlı okuma
  (ölçülen: 13,9 sn'lik satır) `GGML_ASSERT ... maxComputeWorkGroupCount` ile çöküyordu. Dilim boyu sesi değiştirmez (ölçüldü: 10/5 sn
  bayt bayt aynı; çözücü nedensel, bağlam 32 kare >= alıcı alan 20). `ses_tasarim/vulkan_sinir.py`,
  `tests/test_vulkan_dilim.py`.
- Kelime zamanı tek satırlık okumada çıkmıyordu ("sonda kaydı yok"; v0.3.0 dahil, CUDA ve Vulkan): motor tek istekte
  toplu çözme satırını yazmadığı için kayıt kapanmıyordu. Düzeltildi, test eklendi.
- `docs/vulkan.md`: dahili kartta RAM ihtiyacı (ölçüm: okumada 8,0 GB, tasarımda 6,5 GB).
- Windows Vulkan'da VRAM ölçümü süreç açmadan (#17): motor sürecinin ayrılmış GPU belleği Windows PDH arayüzüyle
  (`pdh.dll`) doğrudan okunur, ölçüm başına PowerShell açılmaz; aralık 0,5 sn. PDH açılamazsa ya da okuma art arda 3
  kez düşerse eski PowerShell yolu (2 sn) devralır; değer yoksa (ör. dahili kart, paylaşımlı bellek) "VRAM ölçülemedi"
  aynen kalır. Ölçüm (aynı metin ve tohum, okuma süresince sistemin meşgul işlemci süresi, izleme kapalıya göre fark):
  GTX 1050 Ti Vulkan (2'şer koşu) PDH +3,6 sn (+%9; iki PDH koşusu 41,2 / 45,7 sn, fark koşular arası oynama düzeyinde), PowerShell +17,1 sn (+%43, 22-25 PowerShell); Intel HD 630 Vulkan
  PDH +1,7 sn (+%1), PowerShell +112,2 sn (+%62, 160 PowerShell). VRAM tepe iki yolda aynı (GTX 1050 Ti 2812 MB),
  süre farkı ölçüm gürültüsü içinde. Test: `tests/test_vram_ve_yol.py`.
- VRAM ölçümü Windows Vulkan'da (@mitraTR, #16): AMD/Intel kartta tepe VRAM artık ölçülüyor. Motor sürecinin ayrılmış
  GPU belleği Windows GPU performans sayaçlarından süreç numarasıyla (PID) okunur, bütün bağdaştırıcılar toplanır; dahili +
  harici kartlı makinede de motorun kendi kullanımı çıkar. CUDA `nvidia-smi`, macOS `ioreg` ile ölçmeye devam eder;
  ölçüm alınamazsa değer `null` kalır, özet VRAM kısmını göstermez, komut satırı "VRAM ölçülemedi" der. Ölçüm (@mitraTR):
  AMD Radeon RX 6900 XT, Windows 11, Vulkan, arayüzden 24,5 sn ses, üretim 27,6 sn, tepe VRAM 2839 MB, tohum 42.
  Windows Vulkan'da ölçüm aralığı 2 sn (her ölçüm bir PowerShell açar); CUDA ve macOS 0,5 sn kalır. Ölçüm (GTX 1050 Ti,
  Vulkan, aynı metin ve tohum): 0,5 sn'de meşgul işlemci +%94, 2 sn'de +%30; üretim süresi +%1, VRAM tepe aynı (2810 MB).
  Test: `tests/test_vram_ve_yol.py`.
- README'ler (30 dil), Vulkan notları: kelime zamanı Vulkan'da da çıkar; iki paket ve uyumlu paketin bağlantısı, kurulumun
  paketi kendisi seçtiği, dahili kartta ~8 GB RAM; Intel HD Graphics 630'da denendi; ilk açılış gölgelendirici
  derlemesiyle birkaç dakika sürebilir. Hızlı başlangıç bağlantıları güncel sürüme (CUDA v0.3.0, Vulkan v0.3.1).
  `docs/vulkan.md`: paketler, seçim, çözücü dilimi, kendin derle, SDE ile uyumlu paket denemesi, sık hatalar.
  `AGENTS.md`: Vulkan alt sınırı 1.2 (1.3 yazıyordu), olmayan `kur.ps1 -Derle -Vulkan` yolu çıkarıldı.

**EN**
- Vulkan engine v0.3.1 (patches 0001 + 0002: 4 GB + word timing; 0003 is CUDA kernels only, not in the Vulkan build):
  word timing now works on Vulkan too. Two packages: `vulkan` (AVX2 CPU, Haswell 2013+) and `vulkan-uyumlu`
  (compatible, no AVX, any x86-64 CPU; a voice's first reading takes ~2.2x as long, 243.9 / 109.5 s on a GTX 1050 Ti;
  later readings use the cached reference and run at the same speed, 57.8 / 57.8 s). The compatible package was tested
  with real readings under Intel SDE emulating Sandy Bridge and Merom (no AVX); the AVX2 package stopped under the
  Sandy Bridge emulation, as expected (BMI2 instruction `shlx`). `scripts/derle.ps1 -Islemci native|avx2|tasinabilir`;
  `scripts/release_zip.ps1 -Islemci avx2|uyumlu` checks the build flags and the stamp the build writes (`islemci.txt`:
  option + exe sha256).
- `scripts/kur.ps1 -Vulkan` picks the package from the CPU (`-Islemci oto`, default; `avx2` / `uyumlu` choose by hand,
  without a test run). The AVX2 package also uses FMA, F16C and BMI2 instructions (exe scan); if any is missing the
  compatible package is installed. Two layers: `ses_tasarim/islemci.py` reads numpy's CPU detection (unreadable:
  compatible); the chosen AVX2 exe then runs `--list-devices` once from a temp folder before it is installed, and any
  result other than "ok" (e.g. illegal instruction 0xC000001D) installs the compatible package; no Windows error dialog
  opens. The Python step therefore runs before the engine step in the Vulkan install. With `-HazirZip` and `oto` the
  package is recognised from the zip's sha256; if the AVX2 zip fails the test run, the installed engine is left as it
  was and the compatible zip is asked for. Test: `tests/test_islemci.py`.
- Vulkan on cards with a low compute dispatch limit (e.g. Intel HD 630, maxComputeWorkGroupCount 65536): the AudioVAE
  decode chunk is chosen from the card limit, 5 s automatically (other cards keep 10 s). Before, a 30 s voice design and
  a long single-line reading (measured: a 13.9 s line) crashed on Intel with `GGML_ASSERT ... maxComputeWorkGroupCount`. The chunk
  length does not change the audio (measured: 10/5 s byte-identical; the decoder is causal, 32-frame context >= 20-frame
  receptive field). `ses_tasarim/vulkan_sinir.py`, `tests/test_vulkan_dilim.py`.
- Word timing was missing for single-line readings ("no probe trace"; including v0.3.0, CUDA and Vulkan): the engine
  does not log the batch-decode line for a single request, so the record never closed. Fixed, test added.
- `docs/vulkan.md`: RAM needed with integrated graphics (measured: 8.0 GB while reading, 6.5 GB while designing).
- VRAM reading on Windows Vulkan without starting processes (#17): the engine's dedicated GPU memory is read directly
  through the Windows PDH API (`pdh.dll`), no PowerShell per reading; interval 0.5 s. If PDH cannot be opened, or
  reading fails 3 times in a row, the old PowerShell path (2 s) takes over; with no value (e.g. integrated GPU, shared
  memory) "VRAM not measured" stays as before. Measured (same text and seed, busy CPU time of the whole system during the
  reading, difference to monitoring off): GTX 1050 Ti Vulkan (2 runs each) PDH +3.6 s (+9%; the two PDH runs were 41.2 / 45.7 s, the difference is at the
  level of run-to-run spread), PowerShell +17.1 s (+43%,
  22-25 PowerShell starts); Intel HD 630 Vulkan PDH +1.7 s (+1%), PowerShell +112.2 s (+62%, 160 starts). Same peak
  VRAM on both paths (GTX 1050 Ti 2812 MB), time difference within noise. Test: `tests/test_vram_ve_yol.py`.
- VRAM reading on Windows Vulkan (@mitraTR, #16): peak VRAM is now measured on AMD/Intel cards. Dedicated GPU memory of
  the engine process is read from Windows GPU performance counters by process id (PID) and summed over all adapters, so
  machines with integrated + discrete GPUs report the engine's own use. CUDA keeps `nvidia-smi`, macOS keeps `ioreg`;
  when no reading is available the value stays `null`, the summary leaves VRAM out and the CLI says it was not measured.
  Measurement (@mitraTR): AMD Radeon RX 6900 XT, Windows 11, Vulkan, 24.5 s of speech from the web UI, 27.6 s to
  generate, peak VRAM 2839 MB, seed 42. On Windows Vulkan the polling interval is 2 s (each reading starts PowerShell);
  CUDA and macOS stay at 0.5 s. Measured on a GTX 1050 Ti with Vulkan, same text and seed: busy CPU +94% at 0.5 s and
  +30% at 2 s; generation time +1%, same peak VRAM (2810 MB). Test: `tests/test_vram_ve_yol.py`.
- READMEs (30 languages), Vulkan notes: word timings work on Vulkan too; the two packages with a link to the compatible
  one, the installer picking the package, ~8 GB RAM on integrated graphics; tested on Intel HD Graphics 630; the first
  start can take a few minutes while shaders compile. Quick-start links point to the current releases (CUDA v0.3.0,
  Vulkan v0.3.1). `docs/vulkan.md`: packages, choice, decoder chunk, building, checking the compatible build with SDE,
  common errors. `AGENTS.md`: Vulkan minimum is 1.2 (it said 1.3); the non-existent `kur.ps1 -Derle -Vulkan` path removed.

## v0.3.0 — 2026-11-04

**TR**
- Kelime zamanı (motor içi): okumada her kelimenin başlangıç/bitiş saniyesi motorun kendi dikkat sinyalinden çıkar
  (yama 0002, ek model indirmesi yok), ses enerjisiyle ince ayarlanır; `kelimeler.json` yazılır. Satırlar işitilebilir
  kenardan kırpılır, satır arası boşluk durak ayarına eşit olur. Kenar, çekirdek kenarın ±160 ms çevresindeki adaylar
  arasından 9 ipucunu (enerji eğimi, tını değişimi, harf sayısından süre, dikkatin kelimeden kelimeye geçişi…) tartan küçük
  bir birleştiriciyle seçilir; ağırlıklar bütün seslere aynıdır. Ayar `kelime_zamani` (varsayılan açık); çözülemezse okuma
  eskisi gibi sürer. Kaba kenarda motorun dikkat sinyaline güven artırıldı (sonda ağırlığı 1 → 3); kelimenin sonuna doğru
  başlayan susma artık kelimenin önüne değil arkasına konur (önce "balkona çıktım ve" içinde "çıktım" 0,8 sn geç
  başlıyordu); satır kuralı: kelimenin içinde uzun susma olmaz, satırın ilk/son kelimesi susmada başlar/biter, kırpma da
  satır sonundaki nefesi/tıkı atar. Doğruluk (CTC zorlamalı hizalama = %100, 12 ses, 22 okuma, 6223 kenar, ses dışarıda
  bırakılarak): %89,66; ortalama kenar hatası 37,7 ms, ortanca 24 ms; 0,5 sn'den büyük kayma 3 (geliştirmede 18'den indi), en büyük
  0,68 sn. Test: `tests/test_kelime_zamani.py`.
- Aynı tohum aynı ses: yama 0003, ggml CUDA softmax/group_norm paylaşımlı bellek yarışını kapatır (upstream audio.cpp
  #837). Önceden okumanın 2. satırdan sonrası koşudan koşuya farklıydı; şimdi bayt bayt aynı (GTX 1050 Ti, 3 satır x 2
  koşu). Süre ve kalite ayarı değişmedi. Kurulum betikleri yamaları sırayla uygular.
- Ses tasarla: örnek metin sınırı 20 sn → 30 sn (33 sn üstü reddedilir); tasarım kaydı okumada referans olur, motor
  36 sn'ye kadar alır. README'ler (30 dil) ve arayüz ipucu (30 dil) "1-3 cümle" diyor.
- AMD ilk topluluk testi (@mitraTR, #6): Windows 11 + AMD Radeon RX 6900 XT + Vulkan (v0.1.1) ile kurulum, tasarım,
  okuma, arayüz ve testler çalıştı; okuma 1 sn konuşma için ~0,8-0,9 sn. README'lere (30 dil) topluluk testi notu.
- Türkçe harfli yol: motor Windows'ta yalnız ASCII yolları açabiliyor. `kur.ps1` ASCII olmayan `-Kok` yolunda indirmeye
  başlamadan anlaşılır mesajla durur (repo klasörü ASCII değilse uyarır); motor bu yüzden düşerse hata mesajına
  hangi yolun sorun olduğu ve `C:\vox` önerisi eklenir. Test: `tests/test_vram_ve_yol.py`.
- VRAM ölçümü: tepe VRAM yalnız NVIDIA (`nvidia-smi`) ve macOS'ta ölçülür. AMD/Intel'de artık yanıltıcı `0 MB` yazılmaz:
  `ozet.json`'da `vram_tepe_mb: null`, arayüz özeti (30 dil) ve komut satırı VRAM kısmını göstermez ya da
  "ölçülemedi" der; `nvidia-smi` yoksa ölçüm döngüsü boşuna süreç açmaz. Test: `tests/test_vram_ve_yol.py`.
- Gönüllü donanım testi: yeni issue formu *Donanım test raporu* (kart, sürücü, işletim sistemi, backend, kurulum
  çıktısı, süreler, sorunlar), [test edilmiş donanım listesi](docs/donanim_testleri.md), README'lerde ve
  CONTRIBUTING'de "Kartını test et, rapor yaz" bağlantısı. Intel kartından rapor hâlâ aranıyor.

**EN**
- Word timing from inside the engine: reading now gives each word's start/end time from the engine's own attention
  signal (patch 0002, no extra model download), refined with audio energy; written to `kelimeler.json`. Lines are trimmed
  at their audible edges so the gap between lines equals the pause setting. Each edge is picked among candidates within
  ±160 ms of the core edge by a small combiner of 9 cues (energy slope, timbre change, letter-count duration, attention
  hand-over between words…); the weights are shared by all voices. Setting `kelime_zamani` (on by default); if timing
  cannot be resolved, reading continues as before. The coarse edge now trusts the engine's attention more (probe weight
  1 → 3); a pause that starts late in a word is placed after that word, not before it (previously "çıktım" in "balkona
  çıktım ve" started 0.8 s late); line rule: no long silence inside a word, so a line's first/last word starts/ends at the
  silence and trimming drops a trailing breath or click. Accuracy (CTC forced alignment = 100%, 12 voices, 22 readings,
  6223 edges, leave-one-voice-out): 89.66%; mean edge error 37.7 ms, median 24 ms; shifts above 0.5 s: 3 (down from 18 during
  development), largest 0.68 s. Test: `tests/test_kelime_zamani.py`.
- Same seed, same audio: patch 0003 closes a shared-memory race in the ggml CUDA softmax/group_norm reduction (upstream
  audio.cpp #837). Lines 2+ of a reading used to differ between runs; now byte-identical (GTX 1050 Ti, 3 lines x 2 runs).
  Time and quality settings unchanged. Install scripts apply the patches in order.
- Design voice: the sample text limit goes from 20 s to 30 s (above 33 s it is rejected); the design recording becomes
  the reference for reading, and the engine accepts up to 36 s. READMEs (30 languages) and the UI hint (30 languages) now say
  "1-3 sentences".
- First AMD community test (@mitraTR, #6): Windows 11 + AMD Radeon RX 6900 XT + Vulkan (v0.1.1) ran install, design,
  reading, the UI and the tests; reading took ~0.8-0.9 s per 1 s of speech. Community test note in all 30 READMEs.
- Non-ASCII paths: on Windows the engine only opens ASCII-only paths. `kur.ps1` now stops with a clear message on a
  non-ASCII `-Kok` before downloading anything (and warns about a non-ASCII repo folder); if the engine fails for this
  reason, the error names the offending path and suggests `C:\vox`. Test: `tests/test_vram_ve_yol.py`.
- VRAM reading: peak VRAM is measured only on NVIDIA (`nvidia-smi`) and macOS. On AMD/Intel the misleading `0 MB` is
  gone: `ozet.json` stores `vram_tepe_mb: null`, the UI summary (30 languages) and the CLI leave the VRAM part out or say
  it was not measured; without `nvidia-smi` the watcher stops polling. Test: `tests/test_vram_ve_yol.py`.
- Volunteer hardware testing: new *Hardware test report* issue form (GPU, driver, OS, backend, installer output,
  timings, problems), a [tested hardware list](docs/donanim_testleri.md), and a "Test your GPU, write a report" link in
  the READMEs and CONTRIBUTING. An Intel GPU report is still wanted.

## v0.2.0 — 2026-11-02

**TR**
- Çeşit kartında *Okuma listeme ekle* → ad → ✓/Enter artık tek mesaj yazar (*Okuma listesine eklendi*) ve 3 sn sonra
  satır boşalır. Eskiden ad kaydının *Ad değişti* yazısı ikinci yazının "önceki durumu" sayılıyordu: 3 sn sonra geri
  gelip kalıyor, sonraki eklemede yine dönüyordu. Kısa bilgi artık başka bir kısa bilgiyi geri getirmez. Durum satırı
  boşken de yerini korur (tek satır, uzun yazı `…` ile kısalır, hata yazısı açılır), kartlar 26 px aşağı kaymaz.
  Ölçüm: tr, de, ar × 767×794 ve 390, işlemden önce / hemen sonra / 4 sn / 8 sn kartın yeri ve boyu aynı.
- *Ses tasarla* formu (*Üretim adı*, çeşit sayısı, örnek tarif, tarif, *Örnek cümle*, *Duymak istediğin metin*) sayfa
  yenilenince kaybolmaz: okuma metniyle aynı kapıdan tarayıcının yerel belleğine yazılır. Test: `tests/test_arayuz_bilgi.py`,
  `tests/test_arayuz_okuma.py`.
- Menü açıldığı zeminde kalır: *Duymak istediğin metin* penceresindeki *Taslaklar* menüsü pencerenin sağından
  15-18 px, çeşit kartındaki ⋯ menüsü karttan 31-48 px dışarı çıkıyordu; menü artık açıldığı pencerenin ya da kartın
  kutusuna sığar (genişliği o kutuya bağlı, kutu açılıp uzarsa yukarı alınır; sağdan sola dillerde aynı). Pencerenin
  düğmeleri aynı dilde: *Tamam* vurgulu, *Vazgeç* çerçeveli; odak halkası yalnız klavyeyle çıkar. `tasarla`/`oku`
  `--help` artık `--dil` için 30 dili söyler (kod zaten kabul ediyordu). Ölçüm: 30 dil × 12 durum × 767×794/768/390,
  taşma 0. Test: `tests/test_arayuz_tasma.py`, `tests/test_cli_kodlama.py`.
- Taşma düzeltmeleri (kart zemindir, her şey onun içinde kalır; 30 dil × 3 boyut (767×794 gerçek kullanım boyutu, 768×824, 390) × 12 durum taraması:
  normal, ad kutusu, ⋯ menüsü ve içinde yeniden adlandırma, ses listesi, alt menü, taslaklar, satır menüsü, hata yazısı,
  *Duymak istediğin metin* penceresi ve içindeki taslak menüsü; 1080 ölçüm, 0 taşma): çeşit kartında *Okuma listeme ekle*
  ad kutusu açılınca *Vazgeç* artık kartın 22 px dışına çıkmaz; uzun dillerde (Yunanca, Svahili) *Okuma listeme ekle*
  düğmesi çerçeveye sığmazsa kendi içinde iki satıra iner; ⋯ menüsünde *Yeniden adlandır* kutusu açılınca menü
  genişlese de görünür alanda kalır (Almanca, Rusça, Felemenkçe, Yunanca'da sağdan dışarı çıkıyordu). *Ses tasarla*
  formu 767×794'te 30 dilin hepsinde kaydırmasız: boş metin kutusunda uzun ipucu artık kaydırma çubuğu çizmez,
  Myanmar dilinde satır yüksekliği sabitlendi (form 42 px uzuyordu). Test: `tests/test_arayuz_tasma.py`.
- *Örnek tarif* seçicisinde aynı adlar tekrar gibi görünmez: 18 rol 8 dilde aynı adla geliyordu (Türkçe arayüzde
  *Belgesel anlatıcısı, erkek* 8 kez). Arayüz dili dışındaki seçenek artık dilini taşır (*Belgesel anlatıcısı, erkek ·
  Deutsch*); kapalı seçicide de seçilen örneğin dili görünür. Test: `tests/test_arayuz_ornek_secici.py`.
- *Duymak istediğin metin* kutusunun ipucu 30 dilde aynı anlamda: tıklayınca satır satır yazılır, beklemeler ayarlanır,
  boşsa örnek cümle okunur (28 dil eski *her satır bir cümle* metnindeydi; her dilde okuma ipucuyla aynı kökte yazıldı).
- Komut satırı: çıktı dosyaya ya da boruya yönlendirilince Windows'ta `UnicodeEncodeError` (cp1254) artık yok
  (`tasarla` son satırındaki →, `ornekler --dil zh --tam`); beş CLI çıktısı UTF-8. Test: `tests/test_cli_kodlama.py`.
- *Duymak istediğin metin* kutusuna tıklayınca *Bu sesle oku*'nun defteri (satır numarası, satır menüsü, bekleme bantları)
  bir pencerede açılır; *Tamam* metni ve beklemeleri kutuya yazar, *Vazgeç*/Esc dokunmaz, okuma sekmesindeki metin ve
  bantlar aynen kalır. **Taslaklar:** defterin iki yerinde (okuma sekmesi ve bu pencere) *📄 Taslaklar* düğmesi;
  hazırladığın metni beklemeleriyle kaydedersin, tek tıkla yüklersin (Ctrl+Z geri alır), ⋯ ile üzerine kaydet,
  yeniden adlandır, sil. Kayıt `sesler/taslaklar.json` (git dışı). Ses tasarla formu 767×794 pencerede kaydırmasız sığar.
  Test: `tests/test_taslaklar.py`.
- İki ses tek kartta: tasarımın ham kaydı bir kez çıkar, aynısı bir daha gelmez; sürekli duyacağın ses, o kaydın referans
  olarak verildiği, çeşidin kendi tohumuyla yapılan okumadır. *Ses tasarla* formunda yeni çerçeve *↻ Duymak istediğin metin*
  (satır = cümle, boş satır = paragraf beklemesi; boşsa örnek cümle okunur): *Tasarla*'ya bir kez basınca her çeşit önce
  tasarlanır, sonra bu metni kalıcı sesiyle okur (bütün okumalar tek motor oturumunda, tasarımdan sonra model bir kez daha
  yüklenir; ilerleme iki aşamayı tek çubukta sayar). Çeşit kartı büyüdü: üstte gri *Ham tasarım sesi*, altında turuncu çerçevede *↻ Sürekli duyacağın ses bu*
  (tohum yazılı) oynatıcısı ve *Bu sesle oku* / *Okuma listeme ekle* düğmeleri. Ses menüsündeki ▶ de artık kalıcı sesi
  çalar. Çeşit klasörüne `dinleme.wav`, kartına `dinleme`, `dinleme_metni`, `dinleme_sn` yazılır; okuma yarım kalırsa
  ya da okuma motoru durursa tasarım bozulmaz, kartta not çıkar; yazdığın metin kartta saklanır, üretim
  yeniden açılınca kutuya döner. Komut satırında `--dinleme`. Eski kartlar eskisi gibi görünür. 30 dilde.
  Test: `tests/test_tasarim_dinleme.py`.
- Okunan satır: sonuç çalarken o an okunan cümlenin numarası ve satırı defterde parlar, satır görünür alana kayar (boş satırlar
  atlanır; metin sonradan değiştiyse aynı cümle aranır). Satır menüsünde en üstte *▶ Buradan dinle* (sonuçta o satır varsa,
  30 dilde). Sunucu ses dosyasında tek aralık (`Range`) isteğini karşılar: oynatıcıda ileri/geri atlama artık çalışır;
  dil dosyaları `Cache-Control: no-cache` ile gelir (güncellemeden sonra eski yazı kalmaz).
- Ctrl+Enter (Mac'te ⌘+Enter): *Ses tasarla* sekmesinde *Tasarla*'yı, okuma sekmesinde *Bu sesle oku*'yu başlatır
  (düğme pasifken ya da menü açıkken hiçbir şey yapmaz; defterin Enter ve Alt kısayolları aynı kalır; odak yerinde kalır).
- Okuma metni ve bekleme bantları sayfa yenilenince kaybolmaz: tarayıcının yerel belleğinde durur (yazarken 400 ms
  seyreltilerek, sayfadan çıkarken hemen; açılış bitmeden hiçbir şey yazılmaz). Seçili ses zaten hatırlanıyordu.
- İnen okumanın adı artık hep `okuma.wav` değil: ses adı + okuma zamanı (ör. `Zeynep_Belgesel_Anlatıcı_2026-11-02_0152.wav`).
  Harfler (Türkçe, Arapça…) kalır; dosya adında yasak işaretler ve boşluk `_` olur. Test: `tests/test_arayuz_okuma.py`.
- Başlıkta küçük, soluk sürüm yazısı: `v0.2.0 · <kısa commit>` (izlenen dosyada kaydedilmemiş değişiklik varsa
  `+` eki; git yoksa yalnız sürüm). Videoda ve ekran görüntüsünde hangi sürümün kullanıldığı görünür. Tek kaynak
  `ses_tasarim/__init__.py` (`__version__` 0.2.0); git sunucu açılışında bir kez, penceresiz sorulur.
- İlerleme çubuğu *Bu sesle oku*'da da var (Tasarla ile aynı parça, düğmenin yanında). Çubuk baştan bir süre tahminiyle
  akar (*geçen / ~toplam*), gerçek ilerlemenin altına inmez, geri gitmez, bitmeden %97'yi geçmez. Tahmin bu makinenin
  ölçümlerinden öğrenilir: süre = açılış + karakter × sn/karakter (tasarla ve okuma ayrı, okumada sesin kendi katsayısı),
  her bitişte üstel ortalamayla güncellenir, aykırı ölçüm atlanır. Kayıt `onbellek/sure_olcumu.json` (repoya girmez).
  Test: `tests/test_sure_tahmini.py`.
- Sade ses akışı: *Sesin adı* etiketi *Üretim adı* oldu (30 dilde, her dilin kendi doğal karşılığıyla); çeşit kartında
  *Okuma listeme ekle* iki düğmenin yerinde ad kutusu açar (✓ önce adı sonra listeyi yazar, *Vazgeç* hiçbir şey yazmaz,
  kart yerinden ve boyundan oynamaz). *Hazır sesler* sekmesi kalktı: hazır sesler okuma sekmesindeki ses menüsünde
  bayraklı durur, tanıtımı satırın ipucunda. Ses menüsü yalnız *Okuma listem* + *Hazır sesler*; tasarlanan çeşit listeye
  eklenince görünür. Her satırda ▶ dinle (tek ortak çalar; ikinci basış durdurur, menü kapanınca susar, Boşluk tuşu da
  çalar), kalp ve ⋯ hep görünür. Adı değiştirilmiş çeşit menüde iki satır: üstte kendi adı, altta gri köken
  (*üretim adı · çeşit N*); ⋯ alt menüde *Üretimine git* (Ses tasarla o üretimle açılır, kart vurgulanır). Ses listesindeki
  ⋯ alt menü olarak açılır, liste açık kalır; menüler kullanıcının gerçekten gördüğü alanda açılır.
- Okuma listesi: *Ses tasarla* çeşit kartında ve *Hazır sesler* kartında *Bu sesle oku*'nun yanında *Okuma listeme ekle*
  düğmesi. Basınca ses (kendi referansı ve tohumuyla) listeye girer, düğme dolu kalple *Listede* olur ve kısa bir
  *Okuma listesine eklendi* satırı çıkar; tekrar basınca çıkar. Liste tektir (iki sekmeden eklenen aynı yerde) ve
  kullanıcının ses klasöründe `sesler/okuma_listesi.json` dosyasında durur (repoya girmez); uygulama yeniden açılınca da
  kalır. `GET /api/sesler` cevabında `okuma_listesi`, değiştirmek için `POST /api/okuma_listesi {kimlik, ekle}`
  (eklemede yalnız var olan ses kimliği; aynı Host/JSON/boyut kuralları).
- *Bu sesle oku* sekmesinde uzun düz ses listesi kalktı: tek satırlık ses düğmesi (bayrak + ad). Basınca satır ve bekleme
  menüsüyle aynı menü hemen altında açılır: başlıkta seçili ses, en üstte *Okuma listem* (kalpli sesler), çizgi, bayraklı
  hazır sesler (önce arayüz dili), çizgi, tasarlanan sesler (*ad · çeşit N*). Seçili ses vurgulu; satırdaki kalp (üstüne
  gelince görünür) listeye ekler/çıkarır; ↑/↓ ve Enter ile seçilir, Esc ya da dışarı tıklama kapatır. Son seçilen ses
  hatırlanır.
- *Hazır sesler* sekmesi: üstte yalnız hazır sesi olan dillerin bayrakları ve ses sayıları (*Tümü 14*, 🇹🇷 7, diğerleri 1);
  bayrağa basınca o dilin sesleri görünür, seçim hatırlanır. Her kartta *Bu sesle oku* (okuma sekmesini o ses seçili açar)
  ve *Okuma listeme ekle*. Yeni yazılar 30 dilde; sağdan sola dillerde Latin ad ve tanıtım doğru yönde.
  Testler: `tests/test_okuma_listesi.py`, `tests/test_arayuz_ses_menusu.py`.
- Hazır seslerin görünen adları anlamlı ve Türkçe harfli: *Zeynep Belgesel Anlatıcı*, *Enerjik Spiker*, *Usta Haber
  Spikeri*, *Masal Cadısı*, *Tok Sesli Anlatıcı*, *Yaşlı Bilge*, *Gizemli Bilge*; yabancı dildekiler *Fransızca Belgesel
  Anlatıcı* kalıbında. Yalnız `gorunen_ad` değişti; klasör adı ve kimlik (`hazir/belgesel_hanim` vb.) aynı, komut satırı ve
  okuma listesi etkilenmez.
- Ses yönetimi: *Bu sesle oku* ses menüsünde her satırın ⋯ düğmesi (üstüne gelince görünür), *Ses tasarla* çeşit kartı ve
  *Hazır sesler* kartındaki ⋯ aynı menüyü açar: *Bu sesle oku*, okuma listesine ekle/çıkar, *Yeniden adlandır* (menüde
  kutu, Enter ya da ✓; boş bırakınca asıl ad döner; *Asıl ada dön*), tasarlanan seste *Sil*, hazır seste *Gizle*. Silme
  ve gizleme önce onay sorar. Silinen ses `sesler/_cop/` altına taşınır, gizlenen hazır ses repodaki dosyaya yazılmaz;
  takma adlar ve gizlenenler `sesler/yerel_katman.json` dosyasında durur (repoya girmez). Ses menüsünün altındaki
  *Gizlenen ve silinen sesler (N)* bölümünden *Geri getir*. `GET /api/sesler` cevabında `gizli` ve `cop`;
  `POST /api/ses_yonet {kimlik, islem, ad?, cop?}` (`islem`: ad, gizle, goster, sil, geri; aynı Host/JSON/boyut
  kuralları). 30 dilde. Test: `tests/test_ses_yonetimi.py`.
- Ses tasarla: okutulan metin kutusu artık *Örnek cümle (sesi tanımak için, 1-2 cümle)*; kutu 3 satır, altında dile göre
  canlı süre çubuğu (~N sn / en fazla 20 sn, aşınca kırmızı). Tahmini 22 sn'yi (%10 pay) aşan metinle Tasarla başlamaz,
  sunucu da `tasarim_uzun` hatasıyla reddeder; *Okuma sekmesine taşı* düğmesi tam metni cümle cümle okuma kutusuna koyar,
  tasarımda ilk 1-2 cümle kalır. Hız: hazır seslerin kaydından ölçülen karakter/saniye (tr, en, de, fr, es, ru, ja, zh),
  ölçülmeyen dillerde varsayılan. 30 dilde metin; `POST /api/sure`. Test: `tests/test_tasarim_suresi.py`.
- Okuma kutusunda satır menüsü: satır numarasına tıklayınca (ya da Alt+Enter) yukarı/aşağı taşı, sıraya taşı, çoğalt,
  sil. Klavye: Alt+↑/↓ taşır, Alt+Shift+↓ çoğaltır; numaradan sürükleyip bırakmak da olur. Ctrl+Z metni ve durakları
  birlikte geri alır. Sağdan sola dillerde (Arapça, İbranice) de çalışır; ekran okuyucu rolleri ve hareket azaltma
  ayarı gözetilir.
- Cümleler arası durak bandı: iki satır arasındaki ince banda tıklayınca durak süresi seçilir (bağlı 0,25 · normal 0,5 ·
  paragraf 1 · ağır 1,5 sn). Dişli çarkla kendi süren (0-5 sn); en çok 6 özel süre tarayıcıda saklanır, kalple favori en
  üstte; özel süre silinmeden önce sorulur, metinde kullanıldığı yerler varsayılana döner. Bant cümleyle birlikte taşınır
  ve çoğalır. Elle yazılan `|| x` işareti banda taşınır; geçersiz işarette (0-5 sn dışı, yarım, bilinmeyen ad) satır
  kırmızı olur ve okuma gönderilmez.
- Arayüzde boş satır artık anlam taşımaz: paragraf = 1 sn ve üstü bant. Enter'a iki kez basmak, yapıştırma ve sayfa
  açılışı boş satırı 1 sn'lik paragraf bandına çevirir. Komut satırında boş satır eskisi gibi paragraf durağıdır.
- Okuma metninde özel durak süresi: satır sonunda `|| 0,8` ya da `|| 1.2s` (0-5 sn); işaretteki rakam "okunamayan
  işaret" sayılmaz. Test: `tests/test_bos_satir.py`.
- Arayüz metinleri 30 dilde yerli kullanıma göre yeniden gözden geçirildi (160 düzeltme: hitap ve terim tutarlılığı,
  Arapça ve İbranicede sayı uyumu). Test: `tests/test_arayuz_dilleri.py`, `tests/test_arayuz_satir.py` (davranış
  testleri node ister, yoksa atlanır).
- Ses tasarla: *Tasarla* yanında kronometre ve ilerleme çubuğu; çeşit sayısı en fazla 50; metin kutularında yazım
  denetimi (kırmızı dalgalı çizgi) kapalı; form değişince eski hata yazısı silinir.
- Linux kurulum betiğinde indirme işlevi adlandırılmış değişkenlerle yazıldı (davranış aynı).
- Deneysel Ubuntu/Linux (NVIDIA CUDA) kurulumu: `scripts/kur-linux.sh` yamalı motoru kaynaktan derler (sabit URL ve
  sha256, sudo çalıştırmaz), isteğe bağlı `Dockerfile.linux`; belge `docs/linux.md`. Linux'ta ayar kontrolü Windows'a özgü
  `cudart64_12.dll` dosyasını istiyordu, düzeltildi (Windows'ta kontrol aynen sürer). Katkı: @mslmyilmaz5 (Müslim Yılmaz), #15. Aynı Docker yolu GTX 1050 Ti 4 GB'de de denendi (Windows 10, Docker Desktop/WSL2, `CUDA_ARCHITECTURES=61`): komut satırı okuma ve tasarım çalışır, tepe VRAM 2849 MiB, aynı girdiyle iki okuma bit bit aynı; arayüz Windows tarayıcısından açılmaz, Windows'ta arayüz için `scripts\kur.ps1` kullanın. Ölçüm ve komutlar `docs/linux.md`.
- Arayüz yerleşimi sadeleşti: dört sekme (Ses tasarla, Bu sesle oku, Ses klonlama, Hazır sesler), geniş ekranda sayfa
  kaymaz, kaydırma yalnız listelerde. Ses tasarla iki sütun: solda ad, çeşit, örnek tarif, tarif ve metin; sağda
  *Üretimler*: her Tasarla basışı bir üretimdir, seçince form o üretimin bilgileriyle dolar ve çeşitleri dinlenir;
  her çeşitte *Bu sesle oku* düğmesi okuma sekmesine o sesle geçer. Dil seçimi tek düğmede açılır menü. Örnek tarifler
  önce arayüz dilinde sıralanır. Okunacak metin kutusu çizgili ve satır numaralı (uzun cümle sarılsa da tek numara).
- Okumada boş satır paragraf durağı sayılır (1 sn); satır sonundaki açık `||` işareti önce gelir. Test: `tests/test_bos_satir.py`.
- Arayüz 30 dilde (VoxCPM2'nin desteklediği dillerin tamamı): üstte bayrak seçici, gece/gündüz düğmesi; seçim tarayıcıda
  saklanır, Arapça ve İbranice sağdan sola. Sunucu hata ve durumları kodla gönderir, arayüz seçili dilde yazar. Çeviriler
  `ses_tasarim/arayuz_dilleri/<kod>.json`, her dil o ülkenin yazılım alışkanlığına göre gözden geçirildi; bayraklar
  flag-icons (MIT). Ses adı Tayca, Hintçe, Birmanca gibi yazılarda bozulmadan klasör adı olur. Test: `tests/test_arayuz_dilleri.py`.
- Örnek ses tarifleri: 8 dilde 18 rol, toplam 144 örnek (belgesel, haber, reklam, sesli kitap, masal, podcast, öğretmen,
  fragman, meditasyon, spor; kadın ve erkek). Tarif İngilizce, içinde milliyet ve yerli aksan; ses yaratılırken okutulan
  metin rolün türüne göre o dilde hazır. `python -m ses_tasarim.ornekler`, `tasarla --ornek <id>`, arayüzde *Örnek
  tarif* kutusu (144 tarif dil başlıklarıyla gruplu), `GET /api/ornekler`, belge `docs/ornek_tarifler.md`, testler `tests/test_ornekler.py`.
  Henüz ölçülmedi: her örnek tek tek tasarlanıp dinlenmedi.
- README ve AGENTS: video dublajı için DubWorld yönlendirmesi (tasarlanan ses orada `ses.voxcpm2_ses` ile kullanılır).
- Ara dosyalar artık birikmiyor: motorun çalışma dosyaları (`motor.log` satır başına yaklaşık 3 MB, PCM dökümleri)
  `_motor_is` klasöründe tutulur ve iş başarıyla bitince silinir; `tasarla` `_calisma/tasarim_*`, `oku` `<çıktı>/_motor`
  bırakmaz. Motor hata verir ya da bir satır yarım kalırsa dosyalar inceleme için kalır; `SES_TASARIM_ARA_DOSYA_TUT=1`
  her zaman saklar. macOS uygulaması zaten böyle çalışıyordu. Test: `tests/test_ara_dosya.py`.
- Çok dilli okuma ve tasarım: `--dil` (tr, en, fr, de, es, ru, zh, ja denendi). Tr dışındaki dillerde Türkçe okunuş
  sözlüğü uygulanmaz, kesme işareti kalır; dil metinden otomatik tanınır (`okunus.detect`); kararsız kalınca tasarımda örnek tarifin dili, okumada sesin kartındaki dil (`dil`) kullanılır; tasarlanan sesin dili kartına yazılır; arayüzde dil kutusu yok; sunucu eski istemcinin `dil` alanını yok sayar; `--dil` isteğe bağlı.
- Yedi yerli anlatıcı hazır ses olarak eklendi: `hazir_sesler/anlatici_{en,fr,de,es,ru,zh,ja}` (istem, tasarım metni,
  tohum, referans, Kapadokya metninden kısa örnek okuma).
- `oku`: cümle cümle hız kapısı (`supheli_satirlar`): harf/sn değeri ortancadan çok sapan satırlar yazdırılır.
- Claude Code becerisi `.claude/skills/ses-tasarimi/SKILL.md`: tarif → çeşitler → referanslı dinletme → seçim → cümle
  cümle okuma. Belge `docs/cok_dilli.md`, çevrimdışı testler `tests/`.
- macOS (Apple Silicon, Metal) desteği: `scripts/kur.sh` (aynı sabit model ve kaynak, sha256 kontrolü, yama, ~1 dk Metal
  derlemesi, `.venv`, `ayarlar.json` `"backend": "metal"`, GPU kontrolü) ve çift tıkla başlatan `baslat.command`. Yamada
  değişiklik gerekmedi. `motor.py` macOS'ta GPU belleğini `ioreg` ile ölçer (arayüzdeki "VRAM tepe"). MacBook Air M4
  16 GB ölçümleri (1 sn ses ≈ 2 sn, aynı tohum bayt bayt aynı, ~5,3 GB RAM, 12 dk'da ısınmadan kaynaklı yavaşlama yok):
  `docs/mac.md`. Katkı: @cayir21, #10.
- `oku`: komut satırında göreli `--cikti` yolu (ör. `cikti/deneme`) referans yolunu ikiliyor, motor "could not open WAV
  input" ile düşüyordu; yol artık mutlak yapılıyor (her platformda; arayüz etkilenmiyordu).
- `macos/`: native SwiftUI Mac uygulaması (Apple Silicon, macOS 14+). Web arayüzündeki üç bölüm; yamalı motor uygulamanın
  içinde, model ilk açılışta indirilir (sha256, duraklat/sürdür). Klonlama izin kapısı korunur. `hazir_sesler/` ve
  `ayarlar/okunus_sozlugu.tsv` repodan kullanılır, `ses.json` kartları iki sürüm arasında taşınabilir. Ayrıntılar:
  `macos/README.md`.
- `baslat.bat`: arayüzü çift tıkla başlatır, hazır olunca tarayıcıda açar; kurulum yoksa kurulum komutunu gösterir.
- README TR/EN: Vulkan kurulum komutundaki bozuk `C:\vox` düzeltildi (AGENTS.md de); Git'siz kurulum (Download ZIP),
  "hangi kartım var" kontrolü, sık kurulum sorunları tablosu, "Katkıda bulunanlar" bölümü.
- Issue formları: hata bildirimi ve özellik önerisi; Discussions (Q&A, Ideas, Show and tell) ve güvenlik yönlendirmesi.
- Davranış kuralları: `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1, Türkçe özet; bildirim GitHub özel bildirim yolu).
- `SECURITY.md`: sabit yanıt süresi kaldırıldı; bildirimlere en kısa sürede bakılır.
- README TR/EN: en üstte "Hızlı başlangıç (3 adım)": kod zip'i ve CUDA / Vulkan motor paketlerinin doğrudan bağlantıları.
- Ses klonlama politikası (README, ETHICS, AGENTS, marka sesi rehberi): klonlama yalnız kendi sesiniz ya da sahibinin
  açık izniyle; arayüz izin onayı ister; yasak kullanımlar, sorumluluk ve kötüye kullanım bildirimi.
- Arayüze "3. Ses klonlama" bölümü (`ses_tasarim/klonla.py`, CLI `python -m ses_tasarim.klonla`): kendi sesiniz ya da
  izinli ses (wav/mp3/flac/ogg, 5-30 sn önerilir, 36 sn üstü kırpılır) + kaydın birebir metni + okunacak metin + tohum;
  izin onay kutusu işaretlenmeden düğme kapalı, sunucu da onaysız isteği reddeder. Kayıt ve referans kodlaması yalnız
  geçici klasörde işlenir, iş bitince silinir; çıktı `klon_synthetic.wav` (WAV INFO "synthetic" etiketi) ve
  "Yapay üretilmiş sestir" notu. Kalite sabit: 16 adım, cfg 2.0.
- Klonlama metin ve teknik düzeltmeleri: "gerçek kişi değil" gibi eski cümleler (hazır ses notları, arayüz örnek
  metni, README, issue/PR şablonları, CONTRIBUTING, THIRD_PARTY) yeni çizgiye göre yeniden yazıldı; motor hata ya
  da Ctrl+C'de kapatılır, geçici klasör hata yolunda da silinir (kilitliyse yeniden denenir); komut satırı
  `--onay` yoksa kaydı okumadan reddeder, hata mesajları ve `--help` TR/EN; arayüz 3 sn altı ve 30-36 sn uyarısı.
- CPU arka ucunda (`ayarlar.json` içinde `"backend": "cpu"`) çok cümleli okumada cümle sonu (EOS) tespiti
  düzeltildi, uzun metin kesilmeden okunur; blok kaymasına karşı `decoder_seen` koruması. Katkı: @grogureis, #14.

**EN**
- Variant card *Add to my reading list* → name → ✓/Enter now shows one message (*Added to the reading list*) and the
  line clears after 3 s. The name save's *Name changed* notice used to be kept as the "previous state" of the second
  one, so it came back after 3 s and stayed, and returned on the next add. A notice no longer brings back another
  notice. The status line keeps its place when empty (one line, long text ends in `…`, an error expands), so the cards
  no longer drop 26 px. Measured: tr, de, ar × 767×794 and 390, card position and height equal before / right after /
  4 s / 8 s.
- The *Design a voice* form (*Generation name*, variant count, example prompt, prompt, *Sample sentence*, *Text you
  want to hear*) survives a page reload: saved to browser storage through the same gate as the reading text. Tests:
  `tests/test_arayuz_bilgi.py`, `tests/test_arayuz_okuma.py`.
- Menus stay on the surface they open from: the *Drafts* menu in the *Text you want to hear* dialog stuck 15-18 px
  out of the dialog and the variant card's ⋯ menu 31-48 px out of the card; a menu now fits the dialog or card it opens
  from (its width follows that box, it moves up if an opened box makes it taller; same in right-to-left languages). The
  dialog buttons share one style: *OK* highlighted, *Cancel* outlined; the focus ring shows for keyboard focus only.
  `tasarla`/`oku` `--help` now names all 30 languages for `--dil` (the code already accepted them). Checked: 30 languages
  × 12 states × 767×794/768/390, 0 overflows. Test: `tests/test_arayuz_tasma.py`, `tests/test_cli_kodlama.py`.
- Overflow fixes (the card is the ground, everything stays inside it; scanned 30 languages × 3 sizes (767×794 real-use size, 768×824, 390) × 12 states:
  normal, name box, ⋯ menu and its rename box, voice list, submenu, drafts, line menu, error text, the *Text you want to
  hear* dialog and its drafts menu; 1080 checks, 0 overflows): with the *Add to my reading list* name box open, *Cancel*
  no longer sticks 22 px out of the variant card; in long languages (Greek, Swahili) the *Add to my reading list* button
  wraps inside its frame instead of overflowing; opening the *Rename* box in the ⋯ menu keeps the widened menu inside the
  visible area (it ran off the right edge in German, Russian, Dutch, Greek). The *Design a voice* form fits 767×794
  without scrolling in all 30 languages: a long placeholder in an empty text box no longer draws a scrollbar, and
  Burmese gets a fixed line height (the form was 42 px too tall). Test: `tests/test_arayuz_tasma.py`.
- The *Example prompt* picker no longer looks duplicated: the 18 roles share names across 8 languages (in the Turkish UI
  *Documentary narrator, male* showed 8 times). Options outside the UI language now carry their language
  (*Documentary narrator, male · Deutsch*), also visible in the closed picker. Test: `tests/test_arayuz_ornek_secici.py`.
- The *Text you want to hear* placeholder means the same in all 30 languages: click to write line by line and set the
  pauses; left empty, the sample sentence is read (28 languages still had the old *one sentence per line* text).
- Command line: redirecting output to a file or pipe no longer raises `UnicodeEncodeError` (cp1254) on Windows (the →
  in the last `tasarla` line, `ornekler --dil zh --tam`); all five CLIs write UTF-8. Test: `tests/test_cli_kodlama.py`.
- Clicking the *Text you want to hear* box opens the *Read with this voice* notebook (line numbers, line menu, pause
  bands) in a dialog; *OK* writes the text and pauses back, *Cancel*/Esc changes nothing, and the reading tab keeps its
  own text and bands. **Drafts:** a *📄 Drafts* button in both notebook places; save a prepared text with its pauses,
  load it with one click (Ctrl+Z undoes), and use ⋯ to overwrite, rename or delete. Stored in `sesler/taslaklar.json`
  (outside git). The design form fits a 767×794 window without scrolling. Test: `tests/test_taslaklar.py`.
- Two voices on one card: the raw design recording comes out once and never the same again; the voice you keep hearing
  is a reading with that recording as reference and the variant's own seed. The *Design a voice* form has a new frame
  *↻ Text you want to hear* (line = sentence, blank line = paragraph pause; empty reads the sample sentence): one press of
  *Design* designs every variant and then reads this text with its lasting voice (all readings in one engine session,
  the model loads once more after the design; the progress bar counts both phases). The variant card grows: a grey *Raw design voice* on top, below it an
  orange frame *↻ This is the voice you'll keep hearing* (with the seed), its player and the *Read with this voice* /
  *Add to my reading list* buttons. The ▶ in the voice menu now plays the lasting voice too. The variant folder gets
  `dinleme.wav`, the card `dinleme`, `dinleme_metni`, `dinleme_sn`; a failed or crashed reading never fails the design,
  the card shows a note; the text as typed is kept and comes back when the production is reopened. CLI: `--dinleme`. Older cards look as before. 30 languages. Test: `tests/test_tasarim_dinleme.py`.
- The line being read: while the result plays, its number and line glow in the notebook and scroll into view (blank lines
  are skipped; if the text was edited the same sentence is looked up). The line menu starts with *▶ Listen from here* when
  the result has that line (30 languages). The server answers single byte `Range` requests for files, so seeking in the
  player works now; language files are sent with `Cache-Control: no-cache` (no stale strings after an update).
- Ctrl+Enter (⌘+Enter on Mac) starts *Design* on the design tab and *Read with this voice* on the reading tab (nothing
  happens while the button is disabled or a menu is open; the notebook's Enter and Alt shortcuts are unchanged; focus stays put).
- The reading text and its pause bands survive a page reload: kept in the browser's local storage (debounced 400 ms
  while typing, at once when the page is left; nothing is written before loading finishes). The chosen voice was already remembered.
- The downloaded reading is no longer always `okuma.wav`: voice name + reading time (e.g.
  `Zeynep_Belgesel_Anlatıcı_2026-11-02_0152.wav`). Letters stay; characters forbidden in file names and spaces become `_`.
- A small, faint version in the header: `v0.2.0 · <short commit>` (`+` when tracked files have uncommitted changes;
  version only without git), so videos and screenshots show which version was used. Single source
  `ses_tasarim/__init__.py` (`__version__` 0.2.0); git is asked once at server start, without a window.
- A progress bar in *Read with this voice* too (same part as Design, next to the button). It starts from a duration
  estimate (*elapsed / ~total*), never drops below real progress, never goes back, stays under 97 % until done. The estimate
  is learned on this machine: duration = start-up + characters × s/char (design and reading apart, a per-voice factor for
  reading), updated with an exponential average after every job, outliers skipped. Stored in `onbellek/sure_olcumu.json`
  (not in the repo). Test: `tests/test_sure_tahmini.py`.
- Simpler voice flow: the *Voice name* label is now *Generation name* (30 languages, each in its own natural wording); on a
  variant card *Add to my reading list* opens a name box in place of the two buttons (✓ saves the name, then the list;
  *Cancel* writes nothing; the card keeps its place and size). The *Bundled voices* tab is gone: bundled voices live in the
  reading tab's voice menu with flags, their description in the row tooltip. The voice menu shows only *My reading list*
  and *Bundled voices*; a designed variant appears once it is added to the list. Each row has ▶ listen (one shared player;
  a second press stops, closing the menu stops it, Space plays too), the heart and ⋯, always visible. A renamed variant
  takes two lines: its own name above a grey origin (*generation name · variant N*); the ⋯ submenu has *Go to generation*
  (opens Design a voice on that generation and highlights the card). The ⋯ in the voice list opens as a submenu and the
  list stays open; menus open inside the area the user can actually see.
- Reading list: an *Add to my reading list* button next to *Read with this voice* on each variant card (*Design a voice*)
  and on each bundled-voice card. The voice (with its own reference and seed) joins the list, the button turns into a
  filled heart *In my list* and a short *Added to the reading list* line appears; press again to remove. There is one list
  for both tabs, stored in the user's voice folder as `sesler/okuma_listesi.json` (never in the repository), so it
  survives restarts. `GET /api/sesler` returns `okuma_listesi`; `POST /api/okuma_listesi {kimlik, ekle}` changes it
  (adding accepts existing voice ids only; same Host/JSON/size rules).
- *Read with this voice*: the long plain voice list is gone. A one-line voice button (flag + name) opens the same popup
  menu as the line and pause menus, right below it: the selected voice in the header, *My reading list* (hearted voices)
  on top, a divider, bundled voices with flags (interface language first), a divider, designed voices (*name · variant N*).
  The selected voice is highlighted; the heart on each row (visible on hover) adds or removes it; ↑/↓ and Enter choose,
  Esc or a click outside closes. The last chosen voice is remembered.
- *Bundled voices* tab: a row of flags with voice counts, only for languages that have bundled voices (*All 14*, 🇹🇷 7,
  the others 1); a flag filters the cards and the choice is remembered. Each card has *Read with this voice* (opens the
  reading tab with that voice selected) and *Add to my reading list*. New strings in all 30 languages; Latin names and
  descriptions keep their direction in right-to-left languages. Tests: `tests/test_okuma_listesi.py`,
  `tests/test_arayuz_ses_menusu.py`.
- Bundled voices have meaningful Turkish display names: *Zeynep Belgesel Anlatıcı*, *Enerjik Spiker*, *Usta Haber
  Spikeri*, *Masal Cadısı*, *Tok Sesli Anlatıcı*, *Yaşlı Bilge*, *Gizemli Bilge*; the other languages follow *Fransızca
  Belgesel Anlatıcı* (French documentary narrator). Only `gorunen_ad` changed; folder names and ids (`hazir/belgesel_hanim`
  etc.) are the same, so the command line and the reading list are unaffected.
- Voice management: a ⋯ button on each row of the voice menu in *Read with this voice* (visible on hover), on each
  variant card in *Design a voice* and on each bundled-voice card opens the same menu: *Read with this voice*, add to or
  remove from the reading list, *Rename* (a box in the menu, Enter or ✓; leaving it empty restores the original name;
  *Back to original name*), *Delete* for designed voices, *Hide* for bundled ones. Deleting and hiding ask first. A
  deleted voice moves to `sesler/_cop/`; hiding a bundled voice never writes its repository files. Custom names and
  hidden voices live in `sesler/yerel_katman.json` (never in the repository). *Hidden and deleted voices (N)* at the
  bottom of the voice menu has *Restore*. `GET /api/sesler` returns `gizli` and `cop`;
  `POST /api/ses_yonet {kimlik, islem, ad?, cop?}` (`islem`: ad, gizle, goster, sil, geri; same Host/JSON/size rules).
  All 30 languages. Test: `tests/test_ses_yonetimi.py`.
- Design a voice: the design text box is now *Sample sentence (to get to know the voice, 1-2 sentences)*; 3 lines high,
  with a live per-language length bar below it (~N s / max 20 s, red when over). With an estimate above 22 s (10 %
  margin) Design does not start and the server rejects it with `tasarim_uzun`; *Move to reading tab* puts the full text
  into the reading box one sentence per line and keeps the first 1-2 sentences in the design box. Rates are characters
  per second measured on the bundled voices (tr, en, de, fr, es, ru, ja, zh), a default elsewhere. Strings in all 30
  languages; `POST /api/sure`. Test: `tests/test_tasarim_suresi.py`.
- Line menu in the reading box: click a line number (or Alt+Enter) to move up/down, move to a position, duplicate or
  delete. Keyboard: Alt+↑/↓ moves, Alt+Shift+↓ duplicates; dragging by the number works too. Ctrl+Z undoes text and
  pauses together. Works in right-to-left languages (Arabic, Hebrew); screen reader roles and reduced motion are respected.
- Pause band between sentences: click the thin band between two lines to pick the pause (bagli 0.25 · normal 0.5 ·
  paragraf 1 · agir 1.5 s). The gear adds your own length (0-5 s); up to 6 custom lengths are kept in the browser, the
  heart pins favourites to the top; deleting a custom length asks first and its uses in the text revert to the default.
  The band moves and duplicates with its sentence. A typed `|| x` marker is moved into the band; an invalid marker
  (outside 0-5 s, incomplete, unknown name) turns the line red and the reading is not sent.
- In the UI a blank line no longer carries meaning: a paragraph is a band of 1 s or more. Pressing Enter twice, pasting
  and opening the page turn blank lines into a 1 s paragraph band. On the command line a blank line is still a paragraph pause.
- Custom pause length in reading text: `|| 0,8` or `|| 1.2s` at the end of a line (0-5 s); the digits in the marker do
  not count as an unreadable mark. Test: `tests/test_bos_satir.py`.
- UI strings in all 30 languages reviewed again for native usage (160 fixes: consistent forms of address and terms,
  number agreement in Arabic and Hebrew). Tests: `tests/test_arayuz_dilleri.py`, `tests/test_arayuz_satir.py`
  (behaviour tests need node and are skipped without it).
- Design a voice: a stopwatch and progress bar next to *Design*; up to 50 variants; spell check (red wavy underline)
  off in text boxes; an old error message clears when the form changes.
- Linux installer: the download function uses named variables (same behaviour).
- Experimental Ubuntu/Linux (NVIDIA CUDA) install: `scripts/kur-linux.sh` builds the patched engine from source (pinned URLs
  and sha256, never runs sudo), optional `Dockerfile.linux`; guide `docs/linux.md`. On Linux the settings check wrongly
  required the Windows-only `cudart64_12.dll`; fixed (the Windows check is unchanged). Contributed by @mslmyilmaz5
  (Müslim Yılmaz), #15. The same Docker path was also tried on a GTX 1050 Ti 4 GB (Windows 10, Docker Desktop/WSL2, `CUDA_ARCHITECTURES=61`): CLI reading and design work, peak VRAM 2849 MiB, two readings of the same input are bit-identical; the web UI does not open from a Windows browser, so use `scripts\kur.ps1` for the UI on Windows. Measurements and commands in `docs/linux.md`.
- Simpler UI layout: four tabs (Design a voice, Read with this voice, Voice cloning, Bundled voices); on wide screens
  the page does not scroll, only the lists do. Design is two columns: name, variants, example, description and text on
  the left; *Generations* on the right: each Design click is one generation, selecting it refills the form and lists
  its variants; every variant has a *Read with this voice* button that opens the reading tab with that voice. Language
  picker is a single dropdown button. Example descriptions list the UI language first. The reading text box is ruled
  and line-numbered (a wrapped long sentence keeps one number).
- Reading: a blank line now means a paragraph pause (1 s); an explicit `||` marker at the end of a line wins. Test:
  `tests/test_bos_satir.py`.
- Interface in 30 languages (every language VoxCPM2 supports): flag picker and light/dark toggle at the top; the choice is
  remembered in the browser, Arabic and Hebrew are right-to-left. The server sends coded errors and states, the page
  writes them in the selected language. Translations in `ses_tasarim/arayuz_dilleri/<code>.json`, each reviewed for
  local software conventions; flags from flag-icons (MIT). Voice names in Thai, Hindi, Burmese etc. stay intact as
  folder names. Test: `tests/test_arayuz_dilleri.py`.
- Example voice prompts: 18 roles in 8 languages, 144 in total (documentary, news, commercial, audiobook, fairy tale,
  podcast, teacher, trailer, meditation, sports; female and male). The prompt is English with nationality and native
  accent; the design text comes in that language, matched to the role. `python -m ses_tasarim.ornekler`,
  `tasarla --ornek <id>`, an *Example prompt* picker in the web UI (filtered by language), `GET /api/ornekler`,
  `docs/ornek_tarifler.md`, tests in `tests/test_ornekler.py`. Not measured yet: not every example was designed and heard.
- README and AGENTS: pointer to DubWorld for video dubbing (a voice designed here is used there via `ses.voxcpm2_ses`).
- Scratch files no longer pile up: engine work files (`motor.log`, about 3 MB per line, PCM dumps) live in `_motor_is`
  and are deleted after a successful run; `tasarla` leaves no `_calisma/tasarim_*`, `oku` no `<output>/_motor`. On an
  engine error or an unfinished line they are kept for inspection; `SES_TASARIM_ARA_DOSYA_TUT=1` always keeps them.
  The macOS app already worked this way. Test: `tests/test_ara_dosya.py`.
- Multilingual reading and design: `--dil` (tested: tr, en, fr, de, es, ru, zh, ja). Outside Turkish the Turkish
  dictionary is skipped and apostrophes are kept; the language is detected from the text (`okunus.detect`); when unsure,
  design falls back to the example's language and reading to the voice card's (`dil`); no language box in the web UI.
- Seven native narrators bundled: `hazir_sesler/anlatici_{en,fr,de,es,ru,zh,ja}` (prompt, design text, seed,
  reference, short sample from our Cappadocia script).
- `oku`: sentence speed gate (`supheli_satirlar`): lines whose characters per second is far from the median are printed.
- Claude Code skill `.claude/skills/ses-tasarimi/SKILL.md`: describe → variants → reference-based audition → pick →
  sentence-by-sentence reading. Docs `docs/cok_dilli.md`, offline tests `tests/`.
- macOS (Apple Silicon, Metal) support: `scripts/kur.sh` (same pinned model and source, sha256 checks, patch, ~1 min Metal
  build, `.venv`, `ayarlar.json` with `"backend": "metal"`, GPU check) and a double-click `baslat.command`. The patch needed
  no change. `motor.py` measures GPU memory with `ioreg` on macOS (the UI's "VRAM tepe"). MacBook Air M4 16 GB
  measurements (~2 s per 1 s of audio, same seed byte-identical, ~5.3 GB RAM, no thermal slowdown over 12 min): `docs/mac.md`. Contributed by @cayir21, #10.
- `oku`: a relative `--cikti` path on the command line (e.g. `cikti/deneme`) doubled the reference path and the engine
  failed with "could not open WAV input"; the path is now made absolute (all platforms; the web UI was not affected).
- `macos/`: native SwiftUI Mac app (Apple Silicon, macOS 14+) with the web UI's three sections; the patched engine is
  inside the app, the model is downloaded on first launch (sha256, pause/resume). The cloning consent gate is kept.
  Uses the repo's `hazir_sesler/` and `ayarlar/okunus_sozlugu.tsv`; `ses.json` cards move between both versions.
  Details: `macos/README.md`.
- `baslat.bat`: double-click to start the web UI; it opens the browser when ready and shows the install command if
  nothing is installed yet.
- README TR/EN: fixed the broken `C:\vox` in the Vulkan install command (AGENTS.md too); install without Git (Download
  ZIP), a "which GPU do I have" check, a common install problems table, a "Contributors" section.
- Issue forms: bug report and feature request; links to Discussions (Q&A, Ideas, Show and tell) and the security policy.
- Code of Conduct: `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1, Turkish summary; reports via GitHub private reporting).
- `SECURITY.md`: removed the fixed reply time; reports are looked at as soon as we can.
- README TR/EN: a 3-step "Quick start" at the top with direct links to the code zip and the CUDA / Vulkan engine packages.
- Voice cloning policy (README, ETHICS, AGENTS, brand voice guide): cloning only with your own voice or the owner's
  explicit permission; the UI asks you to confirm it; prohibited uses, responsibility and misuse reporting.
- New "3. Voice cloning" section in the UI (`ses_tasarim/klonla.py`, CLI `python -m ses_tasarim.klonla`): your own or a
  consented voice (wav/mp3/flac/ogg, 5-30 s advised, trimmed at 36 s) + its exact transcript + text to read + seed; the
  button stays disabled until the consent box is ticked and the server rejects requests without consent. The recording
  and its reference encoding live only in a temp folder that is deleted when the job ends; output is
  `klon_synthetic.wav` (WAV INFO "synthetic" tag) with an "AI-generated" note. Fixed quality: 16 steps, cfg 2.0.
- Cloning wording and hardening: old "not a real person" lines (bundled voice notes, UI sample text, README,
  issue/PR templates, CONTRIBUTING, THIRD_PARTY) rewritten for the new policy; the engine is killed on error or
  Ctrl+C and the temp folder is deleted on the failure path too (retried if locked); the CLI refuses without
  `--onay` before reading the recording, errors and `--help` are TR/EN; UI warns under 3 s and for 30-36 s.
- CPU backend (`"backend": "cpu"` in `ayarlar.json`): end-of-sentence (EOS) detection fixed for multi-sentence
  reading, long text is no longer cut; `decoder_seen` guard against block drift. Contributed by @grogureis, #14.

## v0.1.1 — 2026-10-23

**TR**
- Derlemesiz kurulum: `scripts\kur.ps1 -Kok C:\vox` artık Visual Studio istemez; modeli, CUDA 12.8 çalışma DLL'lerini,
  Releases'taki hazır motoru, `.venv`'i ve `ayarlar.json`'ı kurar, sonda ekran kartını kontrol eder (`KONTROL_OK`).
  Derleme ikinci yol: `-Derle` (`-Mimari native` varsayılan).
- Hazır motor artık çok mimarili: GTX 10xx (sm_61), RTX 20xx (sm_75), RTX 30xx (sm_86), RTX 40xx (sm_89), RTX 50xx
  (sm_120a) için yerel kod + compute_89 PTX. v0.1.0 yalnız sm_61 yerel kod + compute_61 PTX taşıyordu (RTX kartlarda
  sürücü JIT'iyle çalışıyordu, ilk açılış yavaştı). Zip boyutu: 123 MB (v0.1.0: 20 MB); derleme süresi 8 işte
  55 dk (tek mimari: 12 dk).
- Sürüm zip'indeki `audiocpp_cli.exe` çift tıklanmaz; README.txt ilk satırı bunu söyler. İlk kullanıcı hatası
  ("cudart64_12.dll bulunamadı") belgede ve sorun giderme tablosunda.
- README TR/EN: hızlı kurulum en üstte, desteklenen kartlar, arayüz adresinin elle açıldığı, sık sorulanlar.
  AGENTS.md: iki yol (A hazır, B derleme), adım tablosu, yeni sürüm çıkarma bölümü.
- `.github/ISSUE_TEMPLATE`: kurulum sorunu formu (kart, Windows, sürücü, komut, hata çıktısı) ve Discussions bağlantısı.
- kur.ps1 düzeltmeleri: `-Adim` virgül ayrımı, Windows `tar.exe`, `git apply` çıktısı, UTF-8 log; derle.ps1 vswhere
  uyarısı giderildi; arayüz dolu portta sessizce ikinci sunucu açmıyor, iş hatalarında iz veriyor.
- Model indirme adresi Hugging Face commit'ine sabitlendi (`661a224e…`): `main` üzerindeki dosya 2026-10-19'da
  değişti (2 955 007 488 bayt, sha256 `8df1faf2…`, v0.9.2 spec); sabitlenmeden v0.1.0 kurulumu `sha256 tutmadı` veriyordu.
- Deneysel Vulkan motoru (AMD/Intel/NVIDIA, CUDA gerekmez): ayrı zip `…-win64-vulkan.zip`, kurulum `kur.ps1 -Vulkan`.
  Yalnız NVIDIA GTX 1050 Ti üzerinde Vulkan arka ucuyla denendi; AMD/Intel'de denenmedi, sonuç bekliyoruz.
  Ölçüm (GTX 1050 Ti, Vulkan, aynı 16 adım / cfg 2.0): tasarım çeşidi 108 sn (ilk çalıştırma 216 sn, gölgelendirici
  derlemesi dahil; CUDA 55 sn), okuma 1 sn ses için 6-13 sn hesap (CUDA ≈ 2 sn), VRAM tepe 2,8 GB; aynı tohum iki kez
  bit-bit aynı wav verdi. Uyarı: bu ölçüm sırasında disk başka bir işle doluydu (CUDA 55 sn boş diskte ölçüldü);
  temiz karşılaştırma bekliyor. Motor varsayılan olarak `Vulkan:0` cihazını seçer; birden çok Vulkan cihazı varsa (ör. dahili
  Intel + NVIDIA) `kur.ps1 -Vulkan` `[GPU]` satırını bulup `ayarlar.json` içine `cihaz` dizinini yazar (`--device`).
  Dahili Intel HD 630 üzerinde tasarım `maxComputeWorkGroupCount` hatasıyla durdu. Zip 18,6 MB. Derleme:
  `derle.ps1 -Vulkan` (Vulkan SDK ya da `-VulkanSdk <klasör>`: glslc, başlıklar, vulkan-1.lib).

**EN**
- No-compiler install: `scripts\kur.ps1 -Kok C:\vox` no longer needs Visual Studio; it fetches the model, the CUDA 12.8
  runtime DLLs, the prebuilt engine from Releases, creates `.venv`, writes `ayarlar.json` and checks the GPU
  (`KONTROL_OK`). Building from source is the second path: `-Derle` (`-Mimari native` by default).
- The prebuilt engine is now multi-architecture: native code for GTX 10xx (sm_61), RTX 20xx (sm_75), RTX 30xx (sm_86),
  RTX 40xx (sm_89), RTX 50xx (sm_120a) plus compute_89 PTX. v0.1.0 carried only sm_61 code + compute_61 PTX (RTX cards
  ran it through the driver JIT, slow first start). Zip size 123 MB (v0.1.0: 20 MB); build time 55 min
  on 8 jobs (single architecture: 12 min).
- The `audiocpp_cli.exe` in the zip is not meant to be double-clicked; README.txt says so in its first line. The first
  user report ("cudart64_12.dll not found") is covered in the docs and the troubleshooting table.
- README TR/EN: quick install first, supported GPUs, how to open the UI, FAQ. AGENTS.md: two paths (A prebuilt,
  B build), step table, release how-to.
- `.github/ISSUE_TEMPLATE`: install-problem form (GPU, Windows, driver, command, error output) and a Discussions link.
- kur.ps1 fixes: comma-separated `-Adim`, Windows `tar.exe`, `git apply` output, UTF-8 log; derle.ps1 vswhere warning
  gone; the UI refuses a busy port instead of silently sharing it and returns a traceback on job errors.
- Model download pinned to a Hugging Face commit (`661a224e…`): the file on `main` was replaced on 2026-10-19
  (2 955 007 488 bytes, sha256 `8df1faf2…`, v0.9.2 spec); without the pin the v0.1.0 installer failed with `sha256 tutmadı`.
- Experimental Vulkan engine (AMD/Intel/NVIDIA, no CUDA): separate zip `…-win64-vulkan.zip`, install with
  `kur.ps1 -Vulkan`. Verified only on an NVIDIA GTX 1050 Ti through the Vulkan backend; untested on AMD/Intel, reports
  welcome. Measured (GTX 1050 Ti, Vulkan, same 16 steps / cfg 2.0): one design variant 108 s (first run 216 s including
  shader compilation; CUDA 55 s), reading 6-13 s of compute per 1 s of speech (CUDA ≈ 2 s), peak VRAM 2.8 GB; the same
  seed produced bit-identical wavs twice. Caveat: the disk was busy with another job during this measurement (the CUDA
  55 s was measured on an idle disk); a clean comparison is pending. The engine defaults to device `Vulkan:0`; with several Vulkan devices (e.g.
  integrated Intel + NVIDIA) `kur.ps1 -Vulkan` picks the `[GPU]` line and writes its index as `cihaz` into `ayarlar.json`
  (`--device`). On the integrated Intel HD 630 a design stopped with a `maxComputeWorkGroupCount` assert. Zip 18.6 MB.
  Build: `derle.ps1 -Vulkan` (Vulkan SDK or `-VulkanSdk <folder>`: glslc, headers, vulkan-1.lib).

## v0.1.0 — 2026-10-22

İlk sürüm / first release: VoxCPM2 Turkish voice design on a 4 GB GPU, patched audio.cpp v0.7.2 engine, 7 bundled
synthetic voices, local web UI, one-command installer (build from source), prebuilt sm_61 engine zip.
