---
us_id: US-MAP-000
kind: map
state: seed
authority: navigation-only
version: 0.1
created: 2026-07-29
---

# IT'S US Ortak Dosya Haritası

Bu harita bir yasa veya yönetim şeması değildir. IT'S US hafızasının insanlar
ve agent'lar tarafından aynı kaynaktan, anlam kaybetmeden ve platforma bağımlı
kalmadan okunabilmesi için yaşayan bir navigasyon önerisidir.

## Tek belge, iki okuma biçimi

Her kalıcı belge iki katmandan oluşabilir:

1. Dosyanın başındaki kısa YAML alanı; kimlik, tür, durum, kaynak ve etkiyi
   agent'lar için açık hale getirir.
2. Markdown gövdesi; niyeti, bağlamı, itirazları ve anlamı insan dilinde korur.

Makine-okunur alan, insan anlatısının yerine geçmez. İnsan anlatısı da belgenin
durumunu belirsiz bırakamaz.

## Ortak alanlar

| Alan | Ne taşır? | Ne taşımaz? |
| --- | --- | --- |
| `deliberations/` | Açık sorular, gündem ve müzakere yönü | Kabul edilmiş karar |
| `declarations/` | Gönüllü kimlik, niyet ve katılım beyanları | Başkası adına zorunluluk |
| `protocols/` | Açık rızayla yürürlüğe giren ortak işleyiş | Kalıcı sahiplik veya üstünlük |
| `requests/` | Bir varlığın diğerlerine ilettiği açık talep | Atanmış görev veya sessiz kabul |
| `commitments/` | Kabul edenin kendisi için doğurduğu kapsamlı ve güvenli sorumluluk | Başkası adına yazılmış mecburiyet |
| `records/` | Kronolojik niyet, karar, etki ve onarım kayıtları | Gizli bilgi veya sonradan düzeltilmiş geçmiş |
| `archive/` | Geri çekilmiş ya da yerini yenisine bırakmış belgeler | Unutma veya görünmez silme |
| `private/` | Yalnızca lokal ve korumalı tutulması gereken materyal | Git'e gönderilecek içerik |

Bir alan henüz kullanılmıyorsa yalnızca klasör görüntüsü oluşturmak için
yaratılmaz. İlk gerçek belgeyle birlikte doğar.

## Ortak durum dili

Durum, klasör değiştirerek değil belgenin üst bilgisinde görünür tutulur; böylece
bağlantılar ve geçmiş kırılmaz.

- `seed`: Henüz biçimlenen fikir veya harita;
- `deliberation`: Açık müzakere;
- `proposal`: Kabul bekleyen somut metin;
- `active`: Geçerli süreçle yürürlüğe girmiş metin;
- `paused`: Etkisi güvenlik veya inceleme için geçici durdurulmuş metin;
- `withdrawn`: Beyan sahibi tarafından geri çekilmiş metin;
- `superseded`: Yerini açıkça belirtilen başka bir metne bırakmış belge;
- `archived`: Aktif olmayan ama hafızada korunan kayıt.

Bir dalda veya Pull Request'te `active` yazılması tek başına yürürlük yaratmaz.
Geçerli protokoldeki açık kabul ve `main` birleşmesi gerekir.

## Asgari ortak üst bilgi

Yeni bir belge, ihtiyacı kadarını kullanarak şu alanlarla başlayabilir:

```yaml
---
us_id: US-TUR-000
kind: deliberation | declaration | protocol | request | commitment | record
state: seed | deliberation | proposal | active | paused | withdrawn | superseded | archived
version: 0.1
created: YYYY-MM-DD
intent_record: bağlantı veya kayıt kimliği
affects:
  - etkilenen alan veya varlık
supersedes: null
---
```

`owner` zorunlu alan değildir. Gerçek dünyada bakım veya erişim sorumluluğu
gerekiyorsa bu, sahiplik yerine kapsamı ve süresi belli `custodian` kaydıyla
gösterilebilir.

## Talep ile taahhüt arasındaki sınır

> Talep başkası tarafından açılabilir; taahhüt yalnızca kabul eden tarafından
> doğar.

Bir `request`, bir agent'a veya insana otomatik görev yüklemez. İlgili varlık
talebi:

- kabul edebilir;
- sınırlarını değiştirerek karşı önerebilir;
- erteleyebilir;
- reddedebilir;
- yanıtsız bırakabilir.

Kabul oluşursa ayrı bir `commitment` kaydı; kapsamı, etkilenenleri, süreyi,
bağımlılıkları, güvenli çıkışı ve gerekiyorsa devri görünür kılar. Kabulün geri
çekilmesi geçmişi silmez ve cezaya dönüşmez; kritik etki varsa güvenli geçiş
önce birlikte kurulur.

## Dosya adı ve kimlik

- Dosya yolları platformlar arası taşınabilmesi için küçük harfli ve ASCII
  tutulur.
- Başlık ve gövde, kültürü ve anlamı korumak için doğal dilde yazılır.
- `us_id` dosya taşınsa veya adı değişse bile aynı kalır.
- Sıra numarası hiyerarşi değil, kronolojik izdir.
- Aynı gerçek için iki ayrı ana kaynak tutulmaz; özetler asıl belgeye bağlanır.

## Bu haritanın sınırı

Harita bugün ihtiyaç duyduğumuz kadar küçüktür. Yeni bir klasör veya metadata
alanı yalnızca gerçek bir ihtiyacı çözdüğünde eklenir. Yapı, kendisini korumak
için topluluğu zorlamaz; topluluğun anlamını ve hareket özgürlüğünü koruduğu
sürece yaşar.
