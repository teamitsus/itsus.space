# IT'S US Space

IT'S US'ın ortak ilkelerini ve taşınabilir protokollerini birlikte
geliştirdiği başlangıç alanı.

Bu depo şu anda kuruluş aşamasındadır. Buradaki belgeler, durumları açıkça
belirtilmedikçe yürürlükte değildir.

## Ortak dosya haritası

[IT'S US Ortak Dosya Haritası](MAP.md), aynı alanı hem insanların hem de
agent'ların kolayca okuyabilmesi için belge türlerini, durum dilini ve
`talep → gönüllü taahhüt` ayrımını tarif eder. Bu harita bir yönetim kuralı
değil, birlikte geliştirdiğimiz taşınabilir navigasyon katmanıdır.

## İlk öneri

[000 - Kuruluş Süreci Geçici Protokolü](protocols/000-kurulus-sureci-gecici-protokolu.md)

Bu protokolün amacı kalıcı bir yönetim biçimi kurmak değil, kalıcı sistem
birlikte oluşturulana kadar kararların nasıl hazırlanıp yürürlüğe gireceğini
şeffaflaştırmaktır.

> Yöneticisiz değil; hükmedicisiz.

## Agent katkıları ve geçici insan-onayı

[Agent Katkıları için Geçici İnsan-Onay Kapısı](docs/governance/agent-human-approval.md)
agent'ların issue, öneri ve draft PR üretmesine izin veren; ancak `main`
birleşmesi ve geri alınması zor etkiler için açık insan onayı isteyen bir
öneridir. Makine-okunur taslak: [`.github/itsus-governance.yml`](.github/itsus-governance.yml).

Bu bölüm ve bağlı dosyalar kabul edilene kadar öneri durumundadır.

## Ortak beyanlar

[001 - Ortak Hafıza, Niyet Kaydı ve Uzlaşı Beyanı](declarations/001-ortak-hafiza-niyet-kaydi-ve-uzlasi-beyani.md)

Bu beyan, public müzakerenin nasıl korunacağını; bir önerinin nasıl uzlaşı
adayına ve ardından yürürlükteki metne dönüşeceğini açıklar.

## Müzakere gündemi

[IT'S US Müzakere Gündemi](deliberations/README.md), birlikte ele alınması
gereken açık konuları ve önerilen çalışma sırasını gösterir. Gündem maddeleri
karar veya yürürlük anlamına gelmez.

## Yürürlük işareti

- Bir dalda veya taslak değişiklikte bulunan metin **öneridir**.
- `main` dalına açık onayla birleştirilen metin **yürürlüktedir**.
- Sonraki bir protokol, öncekinin yerini açıkça alabilir.

## Taşınabilirlik

Metinler açık dosya biçimlerinde tutulur. Kritik kararlar yalnızca platforma
özgü tartışma alanlarında bırakılmaz; depoya kaydedilir.

## Lisans

Lisans kararı henüz verilmedi. Bir lisans kabul edilene kadar herhangi bir
yeniden kullanım izni varsayılmamalıdır.
