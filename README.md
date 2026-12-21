# strix-prompter

Müşterinin ham belgelerini, **Strix** (otonom AI pentest aracı) için denetlenmiş ve
versiyonlanmış bir talimat dosyasına (`--instruction-file`) çeviren Claude Code sistemi.
Claude yalnızca prompt yazar ve denetler; **Strix taramasını başlatmaz.**

## Nasıl çalışır?

Baş Claude (`STRIXPROMPTRULE.md`) iki alt ajanı yönetir:

1. **strix-prompter**: müşteri klasörünü okur, prompt'u yazar, tarama modu ve skill önerir.
2. **strix-reviewer**: prompt'u denetler ve `APPROVE` ya da `REJECT` kararı verir.

`REJECT` gelirse prompt en çok 2 kez düzeltilir. `APPROVE` gelince Claude sana bir özet kart
ve çalıştıracağın `strix` komutunu gösterir. Taramayı sen başlatırsın.

## Denetçinin otomatik reddettiği durumlar

- Prompt'ta Türkçe kelime ya da ASCII dışı karakter varsa. Strix'e giden her şey İngilizcedir.
- Prompt'ta müşteri belgelerinde olmayan bir host, endpoint, kısıt, hesap ya da risk varsa.
- Kapsam dışı bir hedef ya da yasak prompt'tan düşmüşse veya yumuşatılmışsa.
- Prompt'ta düz metin parola, API key ya da token varsa.

## Kullanım

1. `musteriler/_sablon-musteri/` klasörünü `musteriler/<musteri-adi>/` olarak kopyala.
2. Müşterinin ham belgelerini (RoE, yazışma dökümü, API dokümanı) `ham-dokumanlar/` içine koy.
   Belgeler Türkçe olabilir.
3. `kapsam.md`'yi yalnızca müşteri belgelerindeki bilgiyle doldur. Dikey alanı
   `fintech-api`, `eticaret` ya da `b2b-saas` olur. Parolayı düz yazma; `$STRIX_<ROL>_PASS`
   biçiminde ortam değişkeni adı yaz.
4. Bu klasörde Claude Code'u aç ve çalıştır:

```bash
claude "Follow STRIXPROMPTRULE.md and produce a Strix prompt for <musteri-adi>."
```

Onaydan sonra kart şu biçimde bir komut verir:

```bash
strix -n -t <hedef> --instruction-file musteriler/<musteri-adi>/promptlar/prompt_v1.md --scan-mode <mod> --skills <skill-listesi>
```

## Strix hakkında doğrulanmış bilgiler

Kaynak: `usestrix/strix` deposu, `strix/interface/cli_args.py` ve `strix/skills/`.

- `--scan-mode`: `quick` hızlı CI/CD kontrolü, `standard` rutin test, `deep` kapsamlı inceleme
  içindir. Varsayılan değer `deep` olduğu için mod her zaman açıkça verilir.
- `--skills`: virgülle ayrılmış skill adları alır; ajan başına en çok 5 skill yüklenir.
  Bilinmeyen bir ad taramayı durdurur.
- `-t/--target` birden fazla kez verilebilir; `-n` etkileşimsiz moddur.

## Klasörler

| Yol | İçerik |
|---|---|
| `STRIXPROMPTRULE.md` | Baş Claude'un (orkestratör) kuralları |
| `.claude/agents/` | Yazıcı ve denetçi alt ajanları |
| `.claude/skills/strix-prompt-standartlari/` | Prompt şablonu ve yazım kuralları |
| `.claude/skills/dikey-*/` | Sektöre göre tercih edilecek gerçek Strix skill'leri |
| `musteriler/_sablon-musteri/` | Yeni müşteri için boş şablon |

Gerçek müşteri klasörleri `.gitignore` ile git dışında tutulur; yalnızca şablon izlenir.

## Skill'ler hakkında

`strix-prompt-standartlari` ve `dikey-*` skill'leri bu repoya ait Claude Code skill'leridir;
Strix'in parçası değildir. Dikey skill'lerdeki her madde, Strix deposundaki adı verilen skill
dosyasından alınmıştır (örnek: `business_logic` skill'inin Banking/Fintech bölümü).

## Geliştirmek için

- **Yeni sektör:** `.claude/skills/dikey-<sektor>/SKILL.md` ekle. Maddeleri yalnızca
  `strix/skills/` altındaki gerçek skill dosyalarından al. Ardından `strix-prompter.md`'deki
  dikey listesine ekle.
- **Prompt biçimi:** yalnızca `.claude/skills/strix-prompt-standartlari/SKILL.md` dosyasını düzenle.
- **Denetim:** yeni bir risk görürsen `strix-reviewer.md` kontrol listesine madde ekle.
- **Strix güncellenirse:** skill adlarını ve CLI bayraklarını Strix deposuyla yeniden karşılaştır.
- README dışındaki dosyalar İngilizce ve yalnızca ASCII kalmalıdır.

> Yalnızca sahibi olunan ya da yazılı izin alınan hedefler test edilir.
