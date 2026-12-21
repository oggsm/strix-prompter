# strix-prompter

Müşterinin ham belgelerini, **Strix** (otonom AI pentest aracı) için denetlenmiş ve
versiyonlanmış bir talimat dosyasına (`--instruction-file`) çeviren Claude Code sistemi.
Claude yalnızca prompt yazar ve denetler; **Strix taramasını başlatmaz.**

## Nasıl çalışır?

Baş Claude (`STRIXPROMPTRULE.md`) müşteri ham belgelerini kendisi okumaz; yalnızca iki alt
ajanı koordine eder:

1. **strix-prompter**: yalnızca müşteri klasör yolunu ve çalıştırma türünü (`new` ya da
   `retest`) alır; `kapsam.md` içindeki `Vertical:` alanını kendi bağlamında okur, prompt'u
   yazar ve `--scan-mode` / `--skills` önerisini döner.
2. **strix-reviewer**: temiz bağlamda prompt'u denetler, tam raporu
   `musteriler/<musteri-adi>/denetim-raporlari/denetim_vX.md` dosyasına yazar ve
   `VERDICT: APPROVE` ya da `VERDICT: REJECT` kararını döner.

Hiçbir sürüm üzerine yazılmaz; her yazım ve retest denemesi sürüm numarasını artırır
(`prompt_v1.md` + `denetim_v1.md`, revizyonda `prompt_v2.md` + `denetim_v2.md`).

`VERDICT: REJECT` gelirse Baş Claude bulguları özetlemeden reddedilen prompt ve
`denetim_vX.md` yolunu yeni bir `strix-prompter` çalıştırmasına geçirir. En çok 2 revizyon
turu yapılır (tek çalıştırmada en fazla 3 sürüm denetlenir). Hâlâ reddediliyorsa süreç durur,
yalnızca son `denetim_vX.md` blokajları bildirilir ve onaylı prompt ya da komut teslim edilmez.

`VERDICT: APPROVE` gelince Baş Claude yalnızca onaylanan `prompt_vX.md`'yi (gerekirse dönen CLI
bayraklarıyla birlikte) okuyarak sana Türkçe bir özet kart gösterir. Kartta şu alanlar yer alır:

- Hedef(ler) (in scope)
- Kapsam dışı / kırmızı çizgiler
- Hız sınırı / zaman penceresi
- Gerekli ortam değişkenleri (`$STRIX_*` adları; yoksa `None`)
- Manuel teyit maddeleri (`[MANUAL CONFIRMATION REQUIRED]`; yoksa `None`)
- Tarama modu (`--scan-mode`)
- Skill listesi (`--skills`, doğrulanmış Strix skill adları, en fazla 5)
- Prompt dosyası (`musteriler/<musteri-adi>/promptlar/prompt_vX.md`)
- Denetim dosyası (`musteriler/<musteri-adi>/denetim-raporlari/denetim_vX.md`)
- Çalıştıracağın `strix` komutu

Taramayı her zaman sen başlatırsın; Claude `strix` ikilisini çalıştırmaz.

## Denetçinin otomatik reddettiği durumlar

- Açıklama, başlık veya talimat metninde Türkçe ifade ya da ASCII dışı karakter varsa.
  *(İstisna: müşteri belgelerindeki birebir hedef tanımlayıcıları — domain, URL yolu, query
  parametresi, JSON alanı, header, rol/enum değeri — çevrilmeden aynen korunur; örn.
  `/sepet/odeme`, `tc_no`, `Yonetici`. Tanımlayıcı ASCII dışı karakter içeriyorsa URL-encoded
  veya escaped ASCII biçimi kullanılır.)*
- Prompt'ta müşteri belgelerinde olmayan **olgusal bir hedef bilgisi** (host, endpoint, kısıt,
  hesap veya hedef özelliği) uydurulmuşsa. *(Kapsam içindeki özelliklere `dikey-*` ve Strix
  skill'lerinden gelen test metodolojisinin uygulanması buna dahil değildir.)*
- Kapsam dışı bir hedef, HTTP metodu, hız sınırı, zaman kısıtı ya da yasak prompt'tan düşmüşse
  veya yumuşatılmışsa.
- Prompt'ta veya denetim raporunda düz metin parola, API key ya da token varsa.
- `--skills` listesinde Strix deposunda doğrulanmamış/bilinmeyen bir skill adı varsa veya 5'ten
  fazla skill önerilmişse.

## Kullanım

1. `musteriler/_sablon-musteri/` klasörünü `musteriler/<musteri-adi>/` olarak kopyala.
2. Müşterinin ham belgelerini (RoE, yazışma dökümü, API dokümanı) `ham-dokumanlar/` içine koy.
   Ham belgeler Türkçe olabilir.
3. `kapsam.md`'yi yalnızca müşteri belgelerindeki bilgiyle İngilizce ve ASCII olarak doldur
   (birebir hedef tanımlayıcıları aynen kalabilir). `Vertical:` satırı exact olarak
   `Vertical: fintech-api`, `Vertical: eticaret` ya da `Vertical: b2b-saas` biçiminde
   yazılmalıdır. Parolayı düz yazma; `$STRIX_<ROL>_PASS` biçiminde ortam değişkeni adı yaz.
4. Bu klasörde Claude Code'u aç ve çalıştır (birden fazla müşteri paralel verilebilir):

```bash
claude "Follow STRIXPROMPTRULE.md and produce a Strix prompt for <musteri-adi>."