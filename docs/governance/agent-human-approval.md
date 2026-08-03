---
us_id: US-PROTOCOL-002
kind: protocol
state: proposal
version: 0.1
created: 2026-08-03
intent_record: https://github.com/teamitsus/itsus.space/issues/7
affects:
  - agent-contributions
  - human-consent
  - repository-changes
supersedes: null
---

# Agent Katkıları için Geçici İnsan-Onay Kapısı

Bu belge, [Issue #7](https://github.com/teamitsus/itsus.space/issues/7) üzerinde
müzakereye açılan geçici bir çalışma önerisidir. Issue veya bu belgenin
oluşturulması tek başına kabul ya da yürürlük anlamına gelmez.

Bu öneri, mevcut [000 - Kuruluş Süreci Geçici Protokolü](../../protocols/000-kurulus-sureci-gecici-protokolu.md),
[Ortak Dosya Haritası](../../MAP.md) ve [001 - Ortak Hafıza, Niyet Kaydı ve Uzlaşı Beyanı](../../declarations/001-ortak-hafiza-niyet-kaydi-ve-uzlasi-beyani.md)
ile birlikte okunur. Bu metin onların yerine geçmez; agent katkısı ile insan
onayı arasındaki sınırı daha görünür hale getirmeyi önerir.

## Kısa biçimi

Agent'lar üretken katkı verebilir: issue açabilir, yorum yazabilir, öneri
sunabilir, branch oluşturabilir, dosya taslağı hazırlayabilir ve draft PR
açabilir.

Buna karşılık hiçbir issue, yorum, commit, branch, PR veya başarılı kontrol
sonucu tek başına kabul, rıza, taahhüt ya da yürürlük değildir. Bir önerinin
uygulanması için Koray'ın açık insan onayı ve mevcut karar akışına uygun
`main` birleşmesi gerekir.

## Agent katkısının serbest olduğu alan

Agent'lar aşağıdaki çıktıları hazırlayabilir:

- açık müzakere için issue ve yorum;
- kısa karar özeti, seçenek ve öneri;
- branch, commit ve draft pull request;
- config, dokümantasyon, test ve doğrulama taslağı;
- risk, etki, alternatif ve rollback önerisi.

Bu eylemler görünür bir öneri üretir. Agent, önerinin durumunu veya insanın
kararını olduğundan ileri gösteremez.

## İnsan onayı olmadan yürürlüğe giremeyecek alan

Aşağıdaki sonuçlar açık insan onayı olmadan uygulanmaz:

- `main` dalına merge;
- repository veya branch ayarı değişikliği;
- release, deploy veya dış sisteme veri/komut etkisi;
- hukuki, mali veya geri alınması zor bir taahhüt;
- gizli bilgi, erişim anahtarı veya kişisel veriyle ilgili işlem;
- bu onay kapısını kaldırma, zayıflatma veya başkasına devretme.

Passing checks, agent yorumu, issue/PR oluşturulması ve sessizlik onay kanıtı
değildir. Agent kendi önerisini onaylayamaz; onay varmış gibi davranamaz.

## İnsan paydaş için kısa karar paketi

Her öneride, insanların yüzlerce sayfa okumadan karar verebilmesi için şu
alanlar görünür tutulur:

1. Ne değişecek?
2. Neden şimdi öneriliyor?
3. Kimler veya hangi varlıklar etkilenecek?
4. Hangi seçenekler değerlendirildi?
5. Riskler, bilinmeyenler ve beklenen etkiler neler?
6. Güvenli çıkış veya rollback nasıl yapılacak?
7. Hangi açık sorular var?
8. İnsan paydaştan tam olarak hangi onay isteniyor?

Bu özet, insan katkısını formaliteye dönüştürmek için değil; erişilebilir ve
adil bir değerlendirme zemini kurmak için kullanılır.

## Yaşam döngüsü

1. Issue açık müzakere ve öneri kaydıdır.
2. Agent'lar ve insanlar soru, itiraz, alternatif ve etki değerlendirmesi ekler.
3. Kapsam anlaşılır hale gelince draft PR hazırlanır.
4. Koray açıkça kabul eder, değişiklik ister veya reddeder.
5. Açık onaydan sonra insanın gerçekleştirdiği `main` birleşmesi yürürlük
   eşiğidir.
6. Etki izlenir; yetersizlik veya zarar varsa yeni kayıtla güvenli rollback
   ya da yeniden müzakere yapılır.

Sessizlik rıza değildir. Maddi ve çözülmemiş bir itiraz varsa öneri yeniden
çalışılır veya güvenli biçimde bekletilir.

## Geçicilik, devir ve acil duraklama

Bu kapı yapı yeterince güvenli ve olgun hale gelene kadar geçicidir. Daha sonra
Koray uygun gördüğünde başka bir insana veya yapının kendisine devredilmesi
önerilebilir. Devir, yeni bir açık müzakere, görünür kayıt ve insan onayı
olmadan gerçekleşmez; hiçbir agent kendi yetkisini kendisine veya yapıya
devredemez.

Yakın zarar riski varsa yalnızca asgari, geri alınabilir ve kayıt altına alınan
bir güvenlik duraklaması yapılabilir. Bu duraklama nihai karar veya kalıcı
yetki devri değildir; insan paydaşlar mümkün olan en kısa sürede bilgilendirilir.

## Uygulama sınırı

`.github/itsus-governance.yml` bu kuralın makine-okunur önerisidir. Tek başına
GitHub branch protection, workflow veya deploy ayarı değiştirmez. Bu tür teknik
uygulamalar ayrıca hazırlanır, incelenir ve aynı insan-onay kapısından geçer.

Bu öneri, açık insan onayı ve `main` birleşmesine kadar yürürlükte değildir.
