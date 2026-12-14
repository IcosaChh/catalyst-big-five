# CATALYST — Metinden İnsan ve Marka Kişiliği

> **Şu an:** A2 — Klasik model: çoğunluk temel çizgisi ve TF-IDF _(A1deki bazı derinliklere ayrıyeten çalışılacak)_
>
> Takvim, tempo ve faz saatleri: [SCHEDULE.md](SCHEDULE.md) (yerel, repoda bulunmuyor)

> **Kapsam (tek cümle):** Haziran 2027'ye kadar, esnaf markalarının kişiliğini Türkçe metinlerden ölçen ve 1-2 esnafla denenmiş bir araştırma prototipi.
>
> Bu cümleye hizmet etmeyen her şey bekler ve [IDEAS.md](IDEAS.md)'ye yazılır. Derinlik hattı bu kontrolden muaftır: Kapsamdaki işi *anlamak* için yapılır.

## Proje tanımı

| Konu | Karar |
|---|---|
| **Ana soru ve amaç** | Metinden kişilik okunabilir mi? Önce insanlarda, sonra markalarda. Amaç: öğrenmek + portföy + esnafa marka analizi hizmetinin ilk kanıtı. |
| **Bölüm A** | İnsan kişiliği: Bir metni yazan kişinin Big Five özelliklerini tahmin etmek. Yöntemleri öğrenme ve kıyaslama aşaması. |
| **Bölüm B** | Marka kişiliği: Esnafın kendi metinlerinden ("yansıtılan") ve müşteri yorumlarından ("algılanan") marka kişiliği çıkarmak, farkı ölçmek. Etiketler: topluluk anketi (insan) + LLM. |
| **Kariyer hedefi** | "T-şekli": ML Engineer alanında **derin**, AI Engineer alanında **orta**. Uzun vadede model eğitmek ve LLM'lerin içini anlamak. Bootcamp yok. |
| **Dil** | A: İngilizce. B: Türkçe. Notebook'lar ve rapor İngilizce. |
| **Veri** | A: Essays (Pennebaker & King 1999, ~2.467 deneme). B: Kendi topladığımız veri (marka metinleri + yorumlar + anket), SQLite'ta. |
| **Yöntem** | Merdiven: TF-IDF + lojistik regresyon → Transformer ince ayarı → LLM (açık model + API). Kıyas tablosu: doğruluk + maliyet + gecikme + verinin nereye gittiği (KVKK). |
| **Teslimatlar** | Notebook'lar + esnaf "marka raporu" demosu (FastAPI + Docker, Hugging Face Spaces) + İngilizce rapor ve Türkçe özet |
| **Çalışma şekli** | Kodu sen yazarsın, Claude öğretir (bkz. CLAUDE.md). Colab, API anahtarları yalnızca `.env`'de. Topluluk iç projesi. Bölüm B'de görev paylaşımı için bkz. B1. |
| **Başarı beklentisi** | A: özellik başına ~%55–65 doğruluk. B: kesin sonuç değil, "işe yarıyor mu?" sinyali. %90 görürsen veri sızıntısı vardır. |

## Değişmez kurallar

1. **Test seti kilitlidir.** Her bölümde bir kez ayrılır ve yalnızca o bölümün final adımında açılır. Ayar yaparken yalnızca doğrulama (validation) seti kullanılır.
2. **Veri GitHub'a yüklenmez.** Hazır veri setleri kaynağından indirilir. Topladığımız veri `data/` klasöründe kalır ve asla push edilmez.
3. **Kişisel veri en aza indirilir.** Anket için açık rıza alınır. Yorumlardaki isimler ve kişisel bilgiler silinir. Kişisel veri anonimleştirilmeden bir API'ye gönderilmez.
4. **Veri yasal yollarla toplanır.** Kullanım şartlarını ihlal eden kazıma (scraping) yapılmaz.
5. **Tekrarlanabilirlik.** Her notebook'ta sabit `random_seed = 42`.
6. **Her görevden sonra commit.** Mesaj kalıbı: Fiil + ne değişti ("Add TF-IDF baseline").
7. **Her model en basit temel çizgiyle kıyaslanır:** "Hep çoğunluk sınıfını söyle" modeli.
8. **Demo klinik ya da kesin bir araç değildir.** Girilen metinler saklanmaz. Esnaf adları izinsiz yayınlanmaz.
9. **Aynı anda tek aktif proje.** Yeni fikirler [IDEAS.md](IDEAS.md)'ye yazılır ve yalnızca bir bölüm bittiğinde gözden geçirilir.
10. **Haftalık kapsam kontrolü.** Her Pazar 10 dakika: "Bu hafta kapsama hizmet etmeyen ne yaptım?" İki hafta üst üste "çok şey" ise kapsam kayıyor. Derinlik işleri bu sayıma girmez.
11. **Final haftaları hafiftir.** Final haftası ve ondan önceki hafta yeni faza başlanmaz, kilitli test açılmaz, esnaf görüşmesi yapılmaz. Yalnızca matematik okuması ve küçük tekrarlar.

## Derinlik hattı

Her fazda kullanılan kavram önce sıfırdan (NumPy ile ya da elle) yazılır, sonra kütüphaneyle karşılaştırılır. Ayrı bir proje değil: Fazların görev listesinde **"Derinlik:"** önekiyle yer alır.

**Sürekli: Matematik okuması** (hafif haftalarda ve fazlar arasında):
- 3Blue1Brown, *Essence of Linear Algebra* ve *Essence of Calculus*
- *Mathematics for Machine Learning* (Deisenroth ve ark., ücretsiz): gerektikçe ilgili bölümler
- Olasılık ve istatistik: rastgele değişkenler, dağılımlar, Bayes teoremi, çıkarımsal istatistiğe giriş

---

## Faz 0 — Kurulum ve Python temeli ✓

Git ve GitHub, Hugging Face hesabı, Colab, Python temeli (`00_python_basics.ipynb`), pandas temeli.

---

# Bölüm A — İnsan kişiliği (İngilizce)

## A1 — Veriyi tanıma ve bölme

Notebook: `01_data_exploration.ipynb`
- [x] Essays veri setini notebook içinde indir
- [x] Keşif: kaç deneme var, ortalama kaç kelime, her özellikte yüksek/düşük dengesi, özellikler arası korelasyon
- [x] En az 2 grafik (metin uzunluğu dağılımı, etiket dengesi)
- [x] Veriyi **%70 eğitim / %15 doğrulama / %15 test** olarak böl (seed 42) ve bölme indekslerini kaydet
- [ ] Etiketlerin nasıl ikiye bölündüğünü araştır ("yüksek/düşük" ayrımı ne kadar bilgi kaybettiriyor?) _(kaynak doğrulaması A5'te)_
- [x] Derinlik: NumPy temeli. Dizi oluşturma, şekil (shape), vektör işlemleri, broadcasting
- [x] Derinlik: Ortalama, varyans ve korelasyonu NumPy ile **formülünden** hesapla, pandas sonucuyla karşılaştır

**Bitti kriteri:** Bölme dosyası kaydedildi, sonraki tüm notebook'lar aynı bölmeyi kullanacak.

## A2 — Basamak 1: Klasik model

Notebook: `02_baseline_tfidf.ipynb`
- [ ] Çoğunluk sınıfı temel çizgisi
- [ ] TF-IDF + lojistik regresyon, 5 özellik için
- [ ] Değerlendirme kavramları: train/validation ayrımı, accuracy, macro F1, overfitting
- [ ] Her özellik için en etkili 15 kelime. Bunlar psikoloji literatürüyle tutarlı mı?
- [ ] Derinlik (matematik): Türev, zincir kuralı, vektör ve matris çarpımı. Yalnızca lojistik regresyonu anlamaya yetecek kadar
- [ ] Derinlik: **Lojistik regresyonu NumPy ile sıfırdan yaz.** Sigmoid, log-loss, gradyan, gradient descent döngüsü. Tek bir Big Five özelliği için yeterli
- [ ] Derinlik: Kendi modelinin sonucunu scikit-learn'ün `LogisticRegression` sonucuyla karşılaştır. Fark varsa nedenini açıkla (düzenlileştirme, optimizasyon yöntemi)
- [ ] Derinlik: Kendi modeline L1 ve L2 düzenlileştirme (Lasso/Ridge) ekle, katsayılara etkisini gözlemle
- [ ] Değerlendirmeyi genişlet: confusion matrix, precision/recall, ROC-AUC
- [ ] K-fold cross validation ile sonuçların ne kadar kararlı olduğunu ölç
- [ ] Ön işleme: feature scaling; stemming ve lemmatization'ın TF-IDF sonucuna etkisini karşılaştır
- [ ] PCA ile TF-IDF vektörlerini 2 boyuta indirip görselleştir
- [ ] (İsteğe bağlı) scikit-learn ile bir ağaç modeli (random forest veya gradient boosting) ekle ve lojistik regresyonla kıyasla

**Bitti kriteri:** 5 özellik × 2 model sonuç tablosu (confusion matrix, ROC-AUC ve K-fold sonuçlarıyla) ve kelime analizi yorumu. Sıfırdan yazılan model scikit-learn ile kıyaslandı ve fark açıklandı.

## A3 — Basamak 2: Transformer ince ayarı

Notebook: `03_finetune_transformer.ipynb` (tek notebook, hiperparametre avı yok)
- [ ] Derinlik (ön koşul): Nesne yönelimli programlama (OOP) temeli. Sınıf, `__init__`, metot, kalıtım. PyTorch'taki `nn.Module` bir sınıf olduğu için gerekli
- [ ] Derinlik: PyTorch temeli. Tensor, `autograd`, `nn.Module`, optimizer
- [ ] Derinlik: Küçük bir sinir ağını **eğitim döngüsünü elle yazarak** eğit (`Trainer` kullanmadan). İleri geçiş, kayıp, `backward()`, `step()`, `zero_grad()`. A2'deki TF-IDF vektörleri girdi olarak kullanılabilir
- [ ] Derinlik: Attention kavramı. Basit bir benzetmeyle anlat, küçük bir attention hesabını NumPy ile yap
- [ ] Hugging Face `transformers` temelleri: tokenizer, model, Trainer
- [ ] `distilroberta-base` üzerine tek model, 5 çıkışlı sınıflandırma (multi-label)
- [ ] Uzun metinler için kesme (truncation)
- [ ] Doğrulama setinde A2 ile kıyasla
- [ ] `Trainer`'ın, kendi yazdığın eğitim döngüsünün hangi kısımlarını otomatikleştirdiğini açıkla

**Bitti kriteri:** Sonuç tablosuna yeni satır eklendi. `Trainer` ile elle yazılan döngü arasındaki fark açıklanabiliyor.

## A4 — Basamak 3: LLM ile tahmin ve LLM'i etiketleyici olarak sınamak

Notebook: `04_llm_zero_shot.ipynb`
- [ ] Açık bir 7-8B instruct modelini Colab'de 4-bit yükle
- [ ] Bir API modeli ekle (anahtar `.env`'de)
- [ ] Structured output: Modelden 5 özellik için JSON cevap al, bozuk cevapları say
- [ ] Kıyas tablosuna **maliyet, gecikme, verinin nereye gittiği** sütunlarını ekle
- [ ] LLM'in etiketleri gerçek etiketlerle ne kadar uyuşuyor? (Bu, Bölüm B'deki LLM etiketlemesinin provası.)
- [ ] Derinlik: Embedding kavramı. Birkaç metnin embedding'ini al, kosinüs benzerliklerini hesapla, sonucu yorumla

**Bitti kriteri:** Üç basamağın doğrulama sonuçları, maliyet ve gecikmeyle tek tabloda.

## A5 — Final test ve kısa vaka raporu

- [ ] **Kilitli test seti ilk ve tek kez açılır.** Final sonuçlar alınır.
- [ ] Kısa İngilizce vaka raporu (`reports_public/part_a.md`): "Metinden kişilik için hangi yaklaşım yeterince iyi ve en ucuz?" Sınırlar ve etik dahil.

**Bitti kriteri:** Bölüm A'nın sonuç tablosu ve 1-2 sayfalık rapor GitHub'da.

---

# Bölüm B — Marka kişiliği (Türkçe)

## B1 — Literatür ve araştırma tasarımı

- [ ] Aaker (1997) marka kişiliği boyutlarını öğren. Türkçe uyarlaması var mı, araştır.
- [ ] Kendilik uyumu kuramı (Sirgy 1982) ve kısa Big Five ölçeği (BFI-10) hakkında oku
- [ ] LLM ile etiketleme literatürüne bak
- [ ] Araştırma sorularını yaz:
  - **S1:** LLM etiketleri, insanların marka kişiliği algısıyla ne kadar uyuşuyor?
  - **S2:** Markanın yansıttığı kişilik (kendi metinleri) ile algılanan kişilik (müşteri yorumları) arasında fark var mı?
  - **S3 (isteğe bağlı):** İnsanlar kendi kişiliklerine benzeyen markaları mı tercih ediyor? S1 ve S2 bitmeden başlanmaz.
- [ ] **10** yerel esnaf markası seç (kafe, kuaför, butik vb.). Gerekirse B4'ten sonra artır.
- [ ] Anket ve onam formu taslağı. Üniversitede etik kurul onayı gerekip gerekmediğini öğren.
- [ ] Topluluktan 1-2 ekip arkadaşını projeye al ve görev paylaşımını aşağıdaki tabloya göre yaz:

| Faz | Sen | Ekip arkadaşları |
|---|---|---|
| B1 | Araştırma soruları, Aaker ve LLM etiketleme literatürü, marka listesine son onay | Anket ve onam formu taslağı, etik kurul araştırması, esnafla ilk temas |
| B2 | SQLite şeması, veri sözlüğü, temizleme kodu | Marka metinlerini ve yorumları yasal yollarla toplama, anketi yürütme |
| B3 | LLM etiketleme ve uyum ölçümü | Anket puanlarının derlenmesi |
| B4 | Tüm modeller ve analizler | (İsteğe bağlı) sonuçların yorumuna katkı |
| B5 | Demo, FastAPI ve Docker | Esnaf pilotunu yürütme ve geri bildirimi yazma (sen en az bir görüşmeye katılırsın) |
| B6 | İngilizce rapor, README | Türkçe özet |

**Risk:** Ekip arkadaşları henüz bulunmadı. **B1 sonunda hâlâ ekip yoksa** Bölüm B küçültülür: marka sayısı azaltılır, anket kısaltılır. B'nin tamamını tek başına yapmaya geri dönülmez.

**Bitti kriteri:** Tek sayfalık araştırma tasarımı belgesi, marka listesi ve yazılı görev paylaşımı.

## B2 — Veri toplama

- [ ] Her marka için kendi metinleri: menü, web sitesi, sosyal medya açıklamaları
- [ ] Her marka için müşteri yorumları (yasal yoldan, anonimleştirilmiş)
- [ ] Topluluk anketi: markaların kişilik puanları + katılımcının BFI-10'u + marka tercihleri
- [ ] Derinlik: Toplanan veriyi **SQLite** veritabanında tut (marka, metin, yorum, anket tabloları)
- [ ] Veri sözlüğü: SQLite şemasına göre, hangi tablo ve sütun ne anlama geliyor
- [ ] Derinlik: Analiz için gereken verileri SQL ile çek. Kullanılacak yapılar: `JOIN`, `GROUP BY`, window function (örnek görev: "her markanın en son yorumu")

**Bitti kriteri:** Temizlenmiş veri `data/` içindeki SQLite veritabanında (GitHub'a gitmeden), veri sözlüğü repoda.

## B3 — İnsan ve LLM etiketleri → S1

- [ ] Anket puanlarından her marka için insan etiketi üret
- [ ] Aynı metinleri LLM'e etiketlet
- [ ] Uyumu ölç (korelasyon / uyum katsayısı). Kişiler arası uyum ne kadar, LLM bunun neresinde?

**Bitti kriteri:** S1'e sayısal bir cevap.

## B4 — Modeller ve analizler → S2, S3

- [ ] Türkçe merdiven: TF-IDF temel çizgisi, Türkçe BERT (örn. BERTurk), LLM
- [ ] Yansıtılan ve algılanan kişilik farkı (S2)
- [ ] (İsteğe bağlı) Katılımcı kişiliği ile marka tercihi uyumu (S3)
- [ ] Derinlik: Tekrar kullanılan kodu notebook'lardan `src/` klasöründeki modüllere taşı
- [ ] Derinlik: `src/` için `pytest` ile birkaç birim testi yaz
- [ ] Derinlik: Deney takibi ekle (MLflow veya Weights & Biases; hangisi olacağına birlikte karar veririz)

**Bitti kriteri:** S2 için tablo ve grafikler. S3 yapıldıysa onun için de.

## B5 — Esnaf marka raporu demosu ve pilot

- [ ] Demo: Marka metinleri ve yorumları girilir → marka kişiliği profili, yansıtılan/algılanan farkı, öneriler
- [ ] Derinlik: Model çıkarımını bir **FastAPI** uç noktası olarak yaz
- [ ] Derinlik: Uygulamayı **Docker** ile paketle ve Hugging Face Spaces'e Docker Space olarak yayınla (uyarı metni ile)
- [ ] 1-2 esnafla ücretsiz pilot: raporu göster, geri bildirimi yaz. "Bunun için para öder miydiniz?" sorusunu sor.

**Bitti kriteri:** Çalışan demo linki ve en az bir esnafın yazılı geri bildirimi.

## B6 — Rapor ve portföy

- [ ] İngilizce rapor + Türkçe özet: yöntem, S1–S3 sonuçları, sınırlar, etik
- [ ] README: proje özeti, demo linki, notebook'lar
- [ ] TÜBİTAK 2209-A (çağrı tahminen Ekim–Kasım 2027) / Teknofest için uygunluğu değerlendir

**Bitti kriteri:** README'yi okuyan biri 2 dakikada projeyi anlıyor ve demoyu deneyebiliyor.

---

## Kapsam dışı

Bekleyen fikirlerin tamamı [IDEAS.md](IDEAS.md)'de. FriendsPersona diyalog genellemesi plandan çıkarıldı.

## Kaynaklar

- Pennebaker, J. W., & King, L. A. (1999). *Linguistic styles: Language use as an individual difference.* JPSP. (Essays)
- Aaker, J. L. (1997). *Dimensions of brand personality.* Journal of Marketing Research.
- Sirgy, M. J. (1982). *Self-concept in consumer behavior: A critical review.* Journal of Consumer Research.
- Rammstedt, B., & John, O. P. (2007). *Measuring personality in one minute or less: A 10-item short version of the Big Five Inventory.* Journal of Research in Personality.
- Hugging Face NLP Course (ücretsiz): huggingface.co/learn
- Chip Huyen (2025). *AI Engineering.* O'Reilly.
- 3Blue1Brown, *Essence of Linear Algebra* ve *Essence of Calculus* (YouTube)
- Deisenroth, Faisal & Ong (2020). *Mathematics for Machine Learning.* Cambridge University Press (ücretsiz PDF)
- PyTorch resmi eğitimleri: pytorch.org/tutorials
- Andrej Karpathy, *Neural Networks: Zero to Hero* (YouTube)
- roadmap.sh/machine-learning: ayrı bir hat olarak değil, kontrol listesi olarak. İşe yarayan konular fazlara eklendi, kalanı IDEAS.md'de.
