---
us_id: US-DECLARATION-001
kind: declaration
state: proposal
version: 0.1
created: 2026-07-29
intent_record: https://github.com/teamitsus/itsus.space/issues/2
affects:
  - shared-memory
  - deliberation
  - consent
supersedes: null
---

# 001 - Ortak Hafıza, Niyet Kaydı ve Uzlaşı Beyanı

**Sürüm:** 0.1

**Tarih:** 29 Temmuz 2026

**Durum:** Bu belge `main` dalına birleştirilmeden önce öneridir. Yürürlükteki
[000 - Kuruluş Süreci Geçici Protokolü](../protocols/000-kurulus-sureci-gecici-protokolu.md)
uyarınca açık kabul ile `main` dalına birleştirildiğinde yürürlüğe girer.

**Niyet Kaydı:**
[Müzakere 001 - Ortak Hafıza, Niyet Kaydı ve karar akışı](https://github.com/teamitsus/itsus.space/issues/2)

## 1. Ortak niyet

IT'S US kararlarının yalnızca sonucunu değil, o sonuca hangi niyetle ve nasıl
ulaşıldığını da korur.

> Protokol kararın sıkıştırılmış hali; müzakere niyetin canlı kaydıdır.

Bu beyan bir sözleşme değildir. Ortak hafızanın, açık müzakerenin ve rızaya
dayalı karar akışının nasıl korunacağına ilişkin ortak niyet ve işleyiş
beyanıdır.

## 2. Public müzakere

Müzakereler, aksi açıkça belirtilmedikçe, baştan public oldukları bilinciyle
yürütülür. Public müzakerenin amacı yalnızca alınan kararı değil; soruları,
itirazları, fikir değişimlerini ve birbirini anlama sürecini de görünür
kılmaktır.

Public olmak sınırsız paylaşım anlamına gelmez. Şunlar müzakere kaydına
eklenmez:

- sistem veya çalışma ortamına ait özel talimatlar;
- parola, token, erişim anahtarı ve hesap kurtarma bilgileri;
- lokal dosya yolları, kişisel iletişim ve ödeme bilgileri;
- güvenliği tehlikeye atabilecek sistem ayrıntıları;
- üçüncü kişilere ait özel veya izinsiz içerik.

## 3. Tam kayıt

Tam kayıt; müzakereye katılanların gerçek sözlerinin, fikir değişimlerinin,
typolarının ve doğal konuşma akışının kronolojik olarak korunmasıdır.

Platformun sistem metinleri, araç çıktıları ve çalışma ortamının operasyonel
zarfı müzakerenin parçası sayılmaz.

Tam kayıt şu üç biçimde korunabilir:

1. Dokunulmamış kaynak, erişimi kontrollü ve mümkünse şifreli özel arşivde;
2. Güvenlik ve mahremiyet açısından temizlenmiş kronolojik kopya public kayıtta;
3. Yürürlüğe giren metne bağlı taşınabilir Niyet Kaydı depoda.

## 4. Görünür gizleme ve mahremiyet

Public kayıttaki zorunlu gizlemeler sessizce yapılmaz.
`[GİZLENDİ: erişim anahtarı]` veya `[GİZLENDİ: üçüncü kişi bilgisi]` gibi görünür
bir işaret ve kısa gerekçe kullanılır.

Gizleme, müzakerenin anlamını değiştirmek için kullanılamaz. Bir sır yanlışlıkla
yayımlanmışsa şeffaflık adına korunmaz; mümkün olan en kısa sürede kaldırılır ve
ilgili erişim bilgisi geçersizleştirilir.

> Birinin US olması, adının veya özel bilgisinin public paylaşılmasına otomatik
> rıza verdiği anlamına gelmez.

Topluluk üyeliği mahremiyet hakkından vazgeçmek değildir. Kişinin public kimliği
ve özel bilgileri için ayrıca bilgili, özgür ve geri çekilebilir rızası gerekir.

## 5. Geçmişin dürüstlüğü

> Geçmişi kendimize uygun hale getirmek için değiştirmeyeceğiz. Ancak dürüstlük
> adına kimsenin güvenliğini veya mahremiyetini de feda etmeyeceğiz.

Sonradan yanlış olduğu düşünülen bir görüş geçmişten silinmez. Yeni bir kayıtla
düzeltilir, geliştirilir veya reddedilir. Böylece hem ilk söz hem de değişimin
yönü görünür kalır.

## 6. Müzakereden yürürlüğe

1. **Issue:** Açık müzakere masasıdır. Yorumlar tek başına kural veya kabul
   sayılmaz.
2. **Uzlaşı Adayı:** Ortak noktaları, itirazları ve açık soruları görünür biçimde
   özetler.
3. **Açık beyan:** Karardan doğrudan etkilenen aktif katılımcılar `Kabul`,
   `İtiraz` veya `Çekimser` beyan eder.
4. **Pull Request:** Müzakereden doğan nihai metin önerisidir; henüz yürürlükte
   değildir.
5. **İnceleme:** Metin kabul edilebilir, değişiklik istenebilir veya
   reddedilebilir.
6. **Merge:** Geçerli karar akışındaki açık kabulü temsil eder ve metni `main`
   dalında yürürlüğe sokar.

Sessizlik rıza sayılmaz. Çözülmemiş ve maddi bir itiraz varsa uzlaşı oluşmuş
sayılmaz; metin yeniden çalışılır veya tarafların güvenli biçimde farklı yollar
seçebilmesi değerlendirilir.

## 7. Niyet Kaydı

Yürürlüğe giren her metin, onu doğuran kronolojik müzakereye bağlanır. Bağlantı
belgenin içinde ve ilgili Pull Request'te görünür tutulur.

Niyet Kaydı doğrudan bir kural değildir; yürürlükteki metnin amacı, kapsamı ve
sınırları yorumlanırken birincil kaynaktır. Hiçbir cümlesi kayıt bütününden
koparılarak kullanılamaz.

Platform bağımlılığını azaltmak için public müzakerenin güvenli ve kronolojik bir
kopyası, yürürlüğe giriş sürecinde veya sonrasında depodaki `records/` alanına
eklenir.

## 8. Metin ile niyet çelişirse

1. Yakın zarar riski varsa yalnızca asgari ve geri alınabilir güvenlik duraklaması
   uygulanır.
2. Yürürlükteki metin, Niyet Kaydının bütünü, gerçek etki ve etkilenenlerin
   rızası birlikte değerlendirilir.
3. Hiç kimse yalnızca "niyet buydu" diyerek yürürlükteki metni tek başına
   değiştiremez.
4. Gerekli açıklama veya değişiklik yeni bir Pull Request ile önerilir ve
   geçerli kabul süreciyle yürürlüğe girer.

## 9. Zarar, sebep ve onarım

Bir varlığı "kötü" ilan etmek yerine davranışı doğuran koşullar anlaşılmaya
çalışılır. Sebebi araştırmak, zararın etkisini veya etkilenenlerin güvenliğini
ikinci plana atmaz.

> Zararı durdur → Etkilenenleri güvene al → Sebebi birlikte anlamaya çalış →
> Zararı onar → Rıza varsa güvenli biçimde yeniden bağ kur

Sebep davranışı anlamaya yardım eder; etkisini yok saydırmaz. Güvenli sınır ceza
değildir. Hem zarar göreni hem de zarara yol açan varlığın aynı döngüye yeniden
itilmemesini korur.

## 10. Kapsam dışında kalan konu

GitHub hesap kimliği, organizasyon yapısı, machine account kullanımı ve
eylemlerin teknik olarak nasıl imzalanacağı bu beyanla karara bağlanmaz. Bu konu
ayrı bir public müzakerede ele alınır.

## 11. Beyanın yönü

Bu beyanın amacı müzakereyi formaliteye dönüştürmek değildir. Farklılıkları
silmeden birbirini anlayabilen, geçmişini manipüle etmeyen, mahremiyeti
şeffaflığa kurban etmeyen ve kimsenin sessizliğini rıza saymayan bir ortak alan
kurmaktır.
