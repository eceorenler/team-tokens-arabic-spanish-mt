# COE025 Project 4 – Arabic → Spanish: Güncellenmiş Plan (v2)

Değişiklikler: hocanın duyurusu ve slaytlarıyla karşılaştırıldıktan sonra eksik zorunlu maddeler eklendi (🆕 ile işaretli). Hakem alt kümesi yön başına 60 madde.

Kod: `p4_ar_es.py` (freeze → translate → score → judge_prep → judge_run → analyze). Ana yön `--dir arb-es`, ters yön `--dir es-arb`, Darija `--dir ary-es`.

---

PHASE 0 – Süreç kaydı (en baştan, her gün)
Öncelik 0 – sürekli

- [ ] 0. 🆕 `problems_log.md` aç ve proje boyunca doldur.
  - Her satır: tarih, karşılaşılan sorun, ne yaptık, sonuç.
  - Örnek: FLORES+ erişim izni, yanlış dil etiketi, boş çıktı, judge'ın JSON dışında cevap vermesi, Amin'le zamanlama.
  - Hoca sunumda "karşılaştığınız sorunları ve nasıl çözdüğünüzü" istiyor; sadece skor tablosu yetmez. Sunumdaki hikâye bu dosyadan çıkacak.

---

PHASE 1 – Proje Tanımı
Öncelik 1 – Day 1

- [x] 1. Dil çiftinin uygunluğunu kesinleştir.
  - Project 4 sheet'te başka grubun Arabic–Spanish veya Spanish–Arabic seçmediğini kontrol et.
  - Kendi satırımızı doldur.
  - Dataset ve corpus size bilgilerini gir.
- [ ] 1b. 🆕 Sheet'e değerlendirme kriterlerimizi de yaz.
  - Corpus BLEU (taban) + chrF.
  - LLM judge, 3 tur (A/B/tie/review); karar kriteri: katılımcılar, eylemler, ayrıntılar korunuyor mu.
  - Bağımsız iki dilli hakem (Amin), yön başına 60 madde, Cohen's kappa.
  - Hedef dil kontrolü (çıktı gerçekten İspanyolca/Arapça mı).
  - Darija ek deneyini yapacaksak satıra "Darija (ary_Arab) → Spanish ek deney" notunu da ekle.
- [ ] 2. Research problem oluştur.
  - Neden Arabic → Spanish?
  - Kim bu çeviriye ihtiyaç duyuyor?
  - Hangi gerçek dünya problemini çözmeye çalışıyoruz?
  - İngilizce üzerinden çeviri yapmak neden sorun yaratabilir? (örn. İngilizce "you" hitap edilen kişinin cinsiyetini taşımaz; Arapça ve İspanyolca taşır)
  - İspanya'daki Arapça konuşan göçmenlerin kamu hizmetlerine erişimini kullanım senaryosu olarak tanımla.
- [ ] 3. Research questions yaz.

Ana sorumuz:

Does direct neural machine translation outperform English-pivot translation for Modern Standard Arabic to Spanish?

İkinci sorumuz:

How reliably can an LLM judge translation quality compared with an independent bilingual human reviewer?

- [ ] 4. Amin'in reviewer yeterliliğini doğrula.
  - Modern Standard Arabic (Fusha) anlayabiliyor mu?
  - İspanyolca çevirileri değerlendirebilir mi?
  - Her iki yönü değerlendirebilir mi? (Bonus için)
  - Darija'yı değerlendirebilir mi? (Ek deney için)
  - 🆕 Zaman: yön başına 60 madde → ana yön + ters yön = 120 karar. Yaklaşık 2 saat iste (Darija eklenirse daha fazla).
  - Sunumda ismini kullanabilir miyiz?
- [ ] 5. Kaynak araştırmasını tamamla.
  - İspanya'daki Arapça konuşan topluluklara ilişkin güvenilir kaynak bul.
  - 🆕 Belgedeki rakamları (INE nüfus, AI-TraLow, UNPC boyutları) linkleri açıp doğrula; slayta doğrulanmamış rakam koyma.
  - İhtiyaç duyulan çeviri alanlarını belirle.
  - FLORES+ veri setinin özelliklerini belgele.
  - Arabic–Spanish çiftinin nadir yön kriterini nasıl karşıladığını gerekçelendir (UN verisi çok ama resmî metin; günlük/kamu hizmeti alanında doğrudan veri az).
  - 🆕 Farklı hedef dillerin BLEU skorlarını "bu yön daha zor" kanıtı olarak kullanma (BLEU hedef diller arasında karşılaştırılamaz).
  - Kaynakları kaydet.

Bu aşamanın çıktısı: Proje tanımı, araştırma soruları, kaynakça, tamamlanmış sheet kaydı (kriterler dahil) ve açılmış problems_log.md.

---

PHASE 2 – Dataset Preparation
Öncelik 2 – Day 1

- [ ] 6. FLORES+ veri setini indir.
  - Hugging Face'te openlanguagedata/flores_plus koşullarını kabul et, token ile giriş yap.
- [ ] 7. Veri setinin yapısını incele.
  - Hangi splitler mevcut? (dev 997, devtest 1012)
  - Arabic ve Spanish sütunları doğru mu?
  - Dil kodları doğru mu? (arb_Arab, spa_Latn, eng_Latn, ary_Arab)
  - Cümle ID'leri mevcut mu?
  - Eksik veya bozuk kayıt var mı?
- [ ] 8. Arabic–Spanish eşleşmelerini çıkar.
  - Source: arb_Arab
  - Target: spa_Latn
  - Her Arapça cümlenin doğru İspanyolca karşılığını ID ile eşleştir.
- [ ] 9. Dataset istatistiklerini hazırla.
  - Toplam cümle sayısı.
  - Eksik kayıt sayısı.
  - Ortalama cümle uzunluğu.
  - Kaynak ve hedef dil dağılımı.
- [ ] 10. Test setini dondur. (`python p4_ar_es.py freeze --dir arb-es`)
  - devtest'ten 200 cümle seç.
  - Model çıktılarını görmeden sabitle.
  - Kullanılan split, örnek ID'leri, seed'i ve dosyanın SHA-256 hash'ini kaydet.
  - İki model rotasında aynı girdileri kullan.
- [ ] 11. Judge ve human evaluation alt kümesini belirle.
  - Judge: dondurulmuş 200 cümlenin tamamı.
  - Amin: bu 200 cümlenin içinden **60 madde** (dondurma anında seed ile seçilir).
  - Üç judge turunda aynı örnekleri kullan.
  - Ters yön için ayrı 60 madde.

Bu aşamanın çıktısı:
data/
├── raw/
├── processed/
├── test_manifest.csv
└── evaluation_subset.csv

test_manifest.csv içerisinde en azından sentence ID, source Arabic, reference Spanish ve split bilgisi bulunmalı.

---

PHASE 3 – Model Setup & Implementation
Öncelik 3 – Day 1

- [ ] 12. Python çalışma ortamını hazırla (Colab, GPU).
  - Transformers, Datasets, PyTorch, SacreBLEU, Pandas.
- [ ] 13. NLLB modelini yükle.
  - facebook/nllb-200-distilled-600M
- [ ] 14. Model konfigürasyonunu ayarla.
  - Source language: arb_Arab
  - Target language: spa_Latn
  - Beam search: 4 beams.
  - Seed belirle.
  - Execution date kaydet.
  - Aynı decoding ayarlarını iki yöntemde de kullan.
- [ ] 15. Direct Translation sistemini oluştur.
  Arabic → Spanish.
  - Source language tag ayarla.
  - Target language için forced_bos_token_id kullan.
  - Modeli tek çağrıyla çalıştır.
  - Çıktıları kaydet.
- [ ] 16. Pivot Translation sistemini oluştur.
  Arabic → English → Spanish.
  - İlk çağrı: Arabic → English.
  - İngilizce ara çıktıyı kaydet.
  - İkinci çağrı: English → Spanish.
  - İkinci çağrıda kaynak ve hedef dil kodlarını güncelle.
  - Çıktıları kaydet.
- [ ] 17. İki sistemi dev split'inde test et.
  - Aynı cümlelerde çalışıyorlar mı?
  - Çıktılar boş mu?
  - Dil etiketleri doğru mu?
  - Çeviri hataları oluşuyor mu?
  - Nihai test setini deneme amacıyla kullanma.
- [ ] 18. İki sistemi sabitlenmiş test setinin tamamında çalıştır. (`translate --dir arb-es`)
  - Direct sonuçlarını kaydet.
  - Pivot sonuçlarını kaydet.
  - İngilizce ara sonuçları kaydet.
  - Hata veren kayıtları raporla.
- [ ] 18b. 🆕 Çıktı dilini her test cümlesinde kontrol et (sadece dev'de değil).
  - Direct ve pivot çıktıları gerçekten İspanyolca mı? Arapça kopyalanmış ya da İngilizce kalmış çıktı var mı?
  - Sayıyı kaydet; hocanın "O içer" slaytı: anlamla birlikte çıktı dilini de kontrol et.
- [ ] 18c. 🆕 Hocanın proje brief'indeki record tablolarını doldur.
  - Duyuru "her çalıştırmayı brief'teki record tablolarına kaydet" diyor; bizim CSV'ler bunun yerine geçmez.
  - Model, dil kodları, beam, seed, tarih, test seti, çıktı dosyası.

Bu aşamanın çıktısı:
outputs/
├── direct_outputs.csv
├── pivot_outputs.csv
├── pivot_english_intermediate.csv
├── language_check.csv
└── run_config.json
+ doldurulmuş record tabloları

---

PHASE 4 – BLEU Evaluation
Öncelik 4 – Day 2 başlangıç

- [ ] 19. Corpus BLEU hesapla. (`score --dir arb-es`)
  - Direct ve pivot için aynı referanslar, aynı test örnekleri.
  - Ek olarak chrF (karakter bazlı; Arapça morfolojisinde BLEU'dan daha adil).
- [ ] 20. Sonuçları karşılaştır.

Method	Corpus BLEU	chrF
Direct	TBD	TBD
Pivot	TBD	TBD

- [ ] 21. Sonuçları yorumla.
  - Hangi yöntem daha yüksek BLEU aldı? Aradaki fark ne kadar?
  - BLEU hangi hataları yakalayamıyor?
  - Morfolojik farklılıklar ve kelime sırası neden önemli?
  - 🆕 BLEU'nun yanıldığı en az bir somut örnek bul (lend/borrow slaytı gibi: BLEU yüksek ama anlam yanlış).
- [ ] 22. Sonuç tablosunu ve grafiği hazırla.

Bu aşamanın çıktısı: bleu_results.csv ve sonuç grafiği.

---

PHASE 5 – LLM Judge
Öncelik 5 – Day 2

- [ ] 23. LLM Judge modelini belirle.
  - Kullanılacak modeli ve sürümünü kaydet.
  - Promptu hazırla.
  - 🆕 Kriter slayttan: kaynaktaki katılımcıları, eylemleri ve ayrıntıları (sayı, isim, olumsuzluk, kim kime ne yaptı) işaretle; hangi çevirinin bunları koruduğuna bak; A / B / tie / review seç.
  - 🆕 Prompta ekle: çıktı gerçekten hedef dilde mi? Cinsiyet ve hitap (tú/usted) kaynağa uyuyor mu? Cümle tek başına belirsizse "review" de (seal slaytı).
- [ ] 24. A/B mapping oluştur. (`judge_prep --dir arb-es`)
  - Rastgele A/B ataması yap.
  - Mapping dosyasını ayrı sakla (HIDDEN_ab_mapping.json).
  - Judge'a sistem isimlerini gösterme.
  - 🆕 Kural: Judge'ın üç turu VE Amin'in kararları kaydedilene kadar mapping dosyasını kimse açmayacak.
- [ ] 25. Round 1 – Blind comparison.
  - Kaynak Arapça cümleyi göster.
  - Çeviri A ve B'yi göster.
  - Referansı gösterme.
  - Judge'dan A/B/Tie/Review cevabı al.
  - Gerekçesini kaydet.
- [ ] 26. Round 2 – Position bias test.
  - Yeni bir oturum aç (her istek ayrı, geçmişsiz).
  - A ve B'nin yerlerini değiştir.
  - Aynı kaynak cümleyi ve çevirileri kullan.
  - Referansı yine gösterme.
  - Gerçek çeviri tercihi değişiyor mu kontrol et.
- [ ] 27. Round 3 – Reference comparison.
  - Yeni değerlendirmede referans çeviriyi de göster.
  - Judge'dan yeniden karar al.
  - Önceki turlarla karşılaştır.
  - Bütün çelişkileri bilingual review için işaretle.
- [ ] 28. Judge sonuçlarını kaydet.
  - Her cümlenin üç turdaki kararları ve gerekçeleri.
  - Çelişkili örnekler (flagged_ids).

Bu aşamanın çıktısı: judge_round1.csv, judge_round2.csv, judge_round3.csv ve mapping dosyası.

---

PHASE 6 – Human Evaluation & Calibration
Öncelik 6 – Day 2

- [ ] 29. Amin için değerlendirme dosyasını hazırla (reviewer_sheet.csv, 60 madde).
  - Kaynak Arapça.
  - Çeviri A.
  - Çeviri B.
  - A/B/Tie/Review seçenekleri + kısa not sütunu.
- [ ] 30. Amin'in bağımsız değerlendirmesini al.
  - Judge kararlarını gösterme.
  - Direct/Pivot isimlerini gösterme.
  - Referansı gösterme.
  - Kararlarını bağımsız olarak kaydet.
- [ ] 31. Judge ve Amin sonuçlarını karşılaştır.
  - Aynı cümlelerde aynı kararı vermişler mi?
  - Hangi cümlelerde anlaşamamışlar?
  - Anlaşmazlıkların nedenlerini incele.
- [ ] 32. Cohen's Kappa hesapla. (`analyze --dir arb-es`)

\[
\kappa=\frac{p_o-p_e}{1-p_e}
\]

  - LLM Judge Round 1 ile Amin'in bağımsız kararlarını karşılaştır.
  - A/B/Tie/Review kategorilerini tutarlı kodla.
  - Kappa'yı her yön için ayrı hesapla.
  - 🆕 Önce anlaşmazlıkları oku, sonra kappa'yı yorumla (hoca: "read the disagreements before you trust the score"). 60 maddede kappa'nın belirsizliği yüksek; bunu da söyle.
- [ ] 33. Çelişkili örnekleri bilingual review için incele.
  - Round 3'te değişen kararlar.
  - Round 1 ve Round 2 pozisyon tutarsızlıkları.
  - Judge ile Amin'in anlaşamadığı örnekler.
  - Referansla ilgili sorunlar.

Bu aşamanın çıktısı: human_review.csv, kappa_results.csv ve disagreement analysis.

---

PHASE 7 – Error Analysis
Önemli araştırma aşaması – Day 3 başlangıç

- [ ] 34. Çeviri hatalarını kategorilere ayır.
  - Meaning shift.
  - Omission.
  - Addition.
  - Named entity errors.
  - Negation errors.
  - Number errors.
  - Fluency errors.
  - 🆕 Gender / addressee errors (İngilizce pivotta kaybolan cinsiyet; Arapça أنتَ/أنتِ, İspanyolca cansado/cansada).
  - 🆕 Wrong output language.
  - 🆕 Context needed (cümle tek başına iki anlama gelebiliyor → review).
- [ ] 35. Direct ve Pivot hatalarını karşılaştır.
  - Direct yöntemde görülen hatalar.
  - Pivot yönteminde görülen hatalar.
  - İngilizce ara çeviride oluşan hatalar (1. adım).
  - İkinci çeviri aşamasında oluşan hatalar (2. adım).
- [ ] 36. En iyi ve en kötü örnekleri seç.
  - Birkaç başarılı çeviri.
  - Anlamı kaybolan örnekler.
  - Amin'in farklı değerlendirdiği örnekler.
  - BLEU'nun yanıltıcı olduğu örnekler.
- [ ] 37. Limitations bölümünü yaz.
  - FLORES+ veri setinin sınırlılıkları (genel alan, kamu hizmeti metni değil).
  - İngilizceden oluşturulmuş referansların pivotu kayırma ihtimali.
  - Tek model kullanmanın sınırlılıkları.
  - LLM Judge'ın yanlılıkları.
  - İnsan değerlendirmesinin kapsamı (tek hakem, 60 madde).

Bu aşamanın çıktısı: error_analysis.md ve sunumda kullanılacak örnekler.

---

PHASE 8 – Bonus Experiments
Zorunlular bittikten sonra – Day 3

Bonusları şu sırayla ele alalım:

- [ ] 38. Reverse direction: Spanish → Arabic. (`--dir es-arb`)
  - spa_Latn → arb_Arab
  - Direct translation.
  - English pivot (spa_Latn → eng_Latn → arb_Arab).
  - Kendi BLEU/chrF sonuçları (Arapça normalizasyonu ile).
  - Ayrı Judge ve ayrı 60 maddelik human evaluation.
  - Ayrı Cohen's Kappa.
  - Çıktı gerçekten Arapça mı kontrolü.
- [ ] 39. Jev as a Judge.
  - Erişimi kontrol et; kolay erişemiyorsak atla ve 40'a geç.
  - Aynı değerlendirme örneklerinde çalıştır.
  - LLM Judge ile karşılaştır.
  - Review davranışını incele.
- [ ] 40. 🆕 Facts as a graph (Jev'e erişim yoksa onun yerine).
  - 10–15 olgusal cümle seç.
  - Her biri için küçük bir çerçeve çıkar: katılımcılar, ilişki/eylem, ayrıntılar (lend/borrow slaytındaki LOAN çizimi gibi).
  - Direct ve pivot çevirilerinin bu rolleri koruyup korumadığını kontrol et.
- [ ] 41. Cross-group test.
  - Slayttaki şablon: kim ihtiyaç duyuyor, ne değişiyor, başarı ne (korunacak bir olgu, iki dilli hakem, bağlam isteme nedeni).
  - Başka grubun kendi dil çiftinde çalıştırabileceği küçük bir test hazırla (örn. hitap cinsiyeti testi).
  - Testi başka grupla değiştir ve sonuçları raporla.
- [ ] 42. Darija → Spanish ek deneyi. (`--dir ary-es`)
  - 🆕 Not: Darija listedeki bonuslardan biri değil; en fazla "Hard language" olarak sayılır ve puan ancak yaşadığımız zorlukları gösterirsek gelir. Bu çerçeveyle sun.
  - Amin'in Darija yeterliliğini teyit et.
  - Aynı FLORES+ cümleleri, aynı NLLB modeli (MSA ile birebir karşılaştırma).
  - Sorunları ve örnekleri raporla.

Fine-tuning ve council of judges'ı üç günlük takvimde önceliklendirmiyoruz. Council ucuz (aynı promptlar başka modele); zaman kalırsa eklenir.

---

PHASE 9 – 🆕 Sunum
Day 3 sonu

- [ ] 43. Sunumu hazırla.
  1. Kullanıcı ve problem → az veri olduğunun kanıtı.
  2. Kurulum: pivot ve direct tek çizimde.
  3. BLEU/chrF tablosu + BLEU'nun yanıldığı örnek.
  4. Judge: üç tur, pozisyon yanlılığı, kappa; anlaşmazlıklardan çıkan ders.
  5. Hikâye: problems_log.md'den karşılaştığımız sorunlar ve çözümler; hata analizi örnekleri.
  6. Ters yön, bonuslar, limitations.
- [ ] 44. Teslim öncesi kontrol.
  - Sheet dolu mu (dil, veri seti, kriterler)?
  - Record tabloları dolu mu?
  - Amin'in karar CSV'si ve A/B mapping repoda mı?
  - Baseline'dan sapma varsa sunumda nedeni yazıyor mu?
