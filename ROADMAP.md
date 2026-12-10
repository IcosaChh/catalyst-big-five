# CATALYST — Metinden İnsan ve Marka Kişiliği

> **Kapsam (tek cümle):** Haziran 2027'ye kadar, esnaf markalarının kişiliğini Türkçe metinlerden ölçen ve 1-2 esnafla denenmiş bir araştırma prototipi.
>
> Bu cümleye hizmet etmeyen her şey bekler ve [IDEAS.md](IDEAS.md)'ye yazılır.
>
> Derinlik hattı kapsam kontrolünden muaftır: Kapsamdaki işi *anlamak* için yapılır.

## Proje tanımı (kesinleşmiş kararlar)

| Konu | Karar |
|---|---|
| **Ana soru** | Metinden kişilik okunabilir mi? Önce insanlarda (Big Five), sonra markalarda (marka kişiliği). |
| **Bölüm A** | İnsan kişiliği: Bir metni yazan kişinin Big Five özelliklerini tahmin etmek. Yöntemleri öğrenme ve kıyaslama aşaması. |
| **Bölüm B** | Marka kişiliği: Esnaf markalarının kendi metinlerinden ("yansıtılan" kişilik) ve müşteri yorumlarından ("algılanan" kişilik) marka kişiliği çıkarmak, aradaki farkı ölçmek ve müşteri kişiliğiyle uyumuna bakmak (kendilik uyumu). |
| **Kariyer hedefi** | "T-şekli" profil: ML Engineer alanında **derin**, AI Engineer alanında **orta** seviye. Uzun vadede model eğitmek ve LLM'lerin içini anlamak. Bootcamp yok, her şey bu proje ve Claude ile öğrenilir. |
| **Derinlik hattı** | Her fazda kullanılan kavram önce sıfırdan (NumPy ile ya da elle) yazılır, sonra kütüphaneyle karşılaştırılır. Ayrı bir proje değil, fazların içinde ilerler. |
| **Dil** | A: İngilizce (hazır, etiketli veri var). B: Türkçe (hedef kitle esnaf). |
| **Veri** | A: Essays (Pennebaker & King 1999, ~2.467 deneme). B: Kendi topladığımız veri seti (marka metinleri + yorumlar + topluluk anketi), SQLite veritabanında. |
| **Yöntem** | 3 basamaklı merdiven: Klasik (TF-IDF + lojistik regresyon) → Transformer ince ayarı → LLM (açık model + API modeli). Hepsi aynı test setinde kıyaslanır. |
| **Kıyas tablosu** | Doğruluk + **maliyet + gecikme + verinin nereye gittiği (KVKK)**. "Hangi yaklaşım yeterince iyi ve en ucuz?" sorusunu cevaplar. |
| **Etiketleme (B)** | İkisi birden: Küçük, insan tarafından etiketlenmiş bir set (topluluk anketi) + LLM etiketleri. LLM'in insanlarla ne kadar uyuştuğu ölçülür. |
| **Çatı** | Şimdi: bilgisayar topluluğu iç projesi. Sonra: TÜBİTAK 2209-A / Teknofest değerlendirilir. |
| **Görev paylaşımı (B)** | Sen ML tarafını üstlenirsin. Veri toplama, anket ve esnafla iletişim ekip arkadaşlarına geçer (bkz. B1'deki tablo). |
| **Ortam** | Google Colab (ücretsiz GPU). API anahtarları yalnızca `.env` dosyasında. |
| **Amaç** | Öğrenmek + portföy + esnafa marka analizi hizmetinin ilk kanıtı |
| **Teslimatlar** | Notebook'lar + esnaf için "marka raporu" demosu (FastAPI + Docker, Hugging Face Spaces) + İngilizce rapor ve Türkçe özet |
| **Notebook / rapor dili** | İngilizce (B'nin veri ve demo metinleri Türkçe) |
| **Dosyalar** | Bu klasör (CATALYST) + GitHub reposu |
| **Çalışma şekli** | Kodu sen yazarsın, Claude öğretir ve yönlendirir (bkz. CLAUDE.md). |
| **Tempo** | Haftada 15–20 saat ile başla (proje ~12 sa + derinlik ~4–5 sa). 4 hafta aksatmadan giderse artır. 30 saate kadar çıkılabilir, ama sürdürülebilirlik önce gelir. |
| **Gerçekçi başarı beklentisi** | A: özellik başına ~%55–65 doğruluk. B: küçük veriyle kesin sonuç değil, "işe yarıyor mu?" sinyali. %90 görürsen bir hata (veri sızıntısı) vardır. |

## Değişmez kurallar

1. **Test seti kilitlidir.** Her bölümde bir kez ayrılır ve yalnızca o bölümün final adımında açılır. Ayar yaparken yalnızca doğrulama (validation) seti kullanılır.
2. **Veri GitHub'a yüklenmez.** Hazır veri setleri kaynağından indirilir. Topladığımız veri (yorumlar, anket cevapları) `data/` klasöründe kalır ve asla push edilmez.
3. **Kişisel veri en aza indirilir.** Anket için açık rıza alınır. Yorumlardaki isimler ve kişisel bilgiler silinir. Kişisel veri anonimleştirilmeden bir API'ye gönderilmez.
4. **Veri yasal yollarla toplanır.** Platformların kullanım şartlarını ihlal eden kazıma (scraping) yapılmaz. Gerekirse veri elle ya da resmi yollarla toplanır.
5. **Tekrarlanabilirlik.** Her notebook'ta sabit `random_seed = 42`.
6. **Her görevden sonra commit.** Mesaj kalıbı: Fiil + ne değişti ("Add TF-IDF baseline", "Mark Phase 1 tasks as done").
7. **Her model en basit temel çizgiyle kıyaslanır:** "Hep çoğunluk sınıfını söyle" modeli.
8. **Demo klinik ya da kesin bir araç değildir.** Girilen metinler saklanmaz. Esnaf adları izinsiz yayınlanmaz.
9. **Aynı anda tek aktif proje.** Yeni fikirler silinmez, ama üzerinde çalışılmaz. [IDEAS.md](IDEAS.md)'ye yazılır ve yalnızca bir bölüm bittiğinde gözden geçirilir.
10. **Haftalık kapsam kontrolü.** Her Pazar 10 dakika: "Bu hafta tek cümlelik kapsama hizmet etmeyen ne yaptım?" Cevap iki hafta üst üste "çok şey" ise kapsam kayıyor demektir. Derinlik hattı işleri "kapsam dışı iş" sayılmaz.
11. **Final haftaları hafiftir.** Modül finalleri Ocak'ın 2. haftası ve Haziran'ın 2. haftası. Final haftası ve ondan önceki hafta yeni faza başlanmaz, yalnızca matematik okuması ve küçük tekrarlar yapılır. Kilitli testin açılması ve esnaf görüşmeleri bu haftalara konmaz.

---

## Derinlik hattı

Ana fikir: **Önce kavramı sıfırdan (NumPy ile ya da elle) yaz, sonra kütüphaneyle karşılaştır.** Derinlik hattı ayrı bir proje değil. Her fazın görev listesine **"Derinlik:"** önekiyle, o fazda ihtiyaç duyulduğu anda giriyor. Bu yüzden 9. kuralı (tek aktif proje) bozmuyor.

| Faz | Derinlik konusu |
|---|---|
| A1 | NumPy temeli; istatistikleri formülünden hesaplamak |
| A2 | Türev, zincir kuralı, matris çarpımı; lojistik regresyonu sıfırdan yazmak |
| A3 | PyTorch temeli; eğitim döngüsünü elle yazmak; attention |
| A4 | Embedding ve kosinüs benzerliği |
| B2 | SQLite ve SQL (`JOIN`, `GROUP BY`, window function) |
| B4 | Kodu `src/` modüllerine taşımak, `pytest`, deney takibi |
| B5 | FastAPI, Docker |

**Sürekli: Matematik okuması.** Hafif haftalarda ve fazlar arasında:
- 3Blue1Brown, *Essence of Linear Algebra* ve *Essence of Calculus* video serileri
- Gerektikçe *Mathematics for Machine Learning* (Deisenroth ve ark., ücretsiz) kitabından ilgili bölümler

---

## Faz saatleri (pesimist tahmin)

**Proje** sütunu yalnızca senin saatlerin. Bölüm B'de ekip arkadaşlarının üstlendiği işler düşüldü. **Derinlik** sütunu derinlik hattının ek saatleri. **Max bölme** iki sütunun toplamına göre hesaplandı. Sayılar kaba tahmin, birlikte netleştireceğiz.

| Faz | Proje | Derinlik | Toplam | Min. oturum | Max bölme | Not |
|---|---|---|---|---|---|---|
| **A1** Veri keşfi ve bölme | 18 | +6 | 24 | 1,5 sa | 16 | |
| **A2** Klasik model | 20 | +14 | 34 | 1,5 sa | 22 | En önemli derinlik eklemesi |
| **A3** Transformer | 26 | +22 | 48 | 2 sa | 24 | Eğitim çalıştırmaları uzun sürer |
| **A4** LLM | 28 | +4 | 32 | 2 sa | 16 | 4-bit model yüklemek yavaş |
| **A5** Final test + rapor | 14 | — | 14 | 1 sa | 13 | Final test **tek oturumda**, en az 2 saat |
| **Bölüm A toplam** | **106** | **+46** | **152** | | | |
| **B1** Literatür ve tasarım | 16 | — | 16 | 45 dk | 21 | Anket, etik kurul ve esnaf teması ekipte |
| **B2** Veri toplama | 20 | +8 | 28 | 1 sa | 28 | Senin payın: şema, veri sözlüğü, temizleme |
| **B3** İnsan ve LLM etiketleri | 16 | — | 16 | 1,5 sa | 10 | Anket puanlarını ekip derler |
| **B4** Modeller ve analizler | 34 (+10 S3) | +12 | 46 (+10) | 2 sa | 23 (+5) | S3 isteğe bağlı |
| **B5** Demo + pilot | 24 | +14 | 38 | 1,5 sa | 25 | Pilotu ekip yürütür, sen en az bir görüşmeye katılırsın (2–3 saatlik tek blok) |
| **B6** Rapor ve portföy | 18 | — | 18 | 1 sa | 18 | Türkçe özet ekipte |
| **Bölüm B toplam** | **128 (+10)** | **+34** | **162 (+10)** | | | |
| **Matematik okuması** | — | +20 | 20 | 45 dk | 26 | Sürekli, hafif haftalarda |
| **Genel toplam** | **234 (+10)** | **+100** | **334 (+10)** | | | |

---

## Faz 0 — Kurulum ve Python temeli ✓

- [x] GitHub hesabı aç
- [x] Hugging Face hesabı aç
- [x] Git kimliğini ayarla (`git config --global user.name` / `user.email`)
- [x] GitHub'da `catalyst-big-five` adında public repo oluştur, bu klasöre bağla, ROADMAP.md'yi ilk commit olarak gönder
- [x] Colab'i tanı: hücre çalıştırma, GPU açma, notebook'u GitHub'a kaydetme
- [x] Python temeli (`00_python_basics.ipynb`): değişkenler, listeler, sözlükler, döngüler, fonksiyonlar
- [x] pandas temeli: CSV okuma, `head()`, `value_counts()`, sütun seçme, filtreleme

---

# Bölüm A — İnsan kişiliği (İngilizce, hafta 1–8)

## A1 — Veriyi tanıma ve bölme (hafta 1–2)

Notebook: `01_data_exploration.ipynb`
- [ ] Essays veri setini notebook içinde indir
- [ ] Keşif: kaç deneme var, ortalama kaç kelime, her özellikte yüksek/düşük dengesi, özellikler arası korelasyon
- [ ] En az 2 grafik (metin uzunluğu dağılımı, etiket dengesi)
- [ ] Veriyi **%70 eğitim / %15 doğrulama / %15 test** olarak böl (seed 42) ve bölme indekslerini kaydet
- [ ] Etiketlerin nasıl ikiye bölündüğünü araştır ("yüksek/düşük" ayrımı ne kadar bilgi kaybettiriyor?)
- [ ] Derinlik: NumPy temeli. Dizi oluşturma, şekil (shape), vektör işlemleri, broadcasting
- [ ] Derinlik: Ortalama, varyans ve korelasyonu NumPy ile **formülünden** hesapla, pandas sonucuyla karşılaştır

**Bitti kriteri:** Bölme dosyası kaydedildi, sonraki tüm notebook'lar aynı bölmeyi kullanacak.

## A2 — Basamak 1: Klasik model (hafta 3)

Notebook: `02_baseline_tfidf.ipynb`
- [ ] Çoğunluk sınıfı temel çizgisi
- [ ] TF-IDF + lojistik regresyon, 5 özellik için
- [ ] Değerlendirme kavramları: train/validation ayrımı, accuracy, macro F1, overfitting
- [ ] Her özellik için en etkili 15 kelime. Bunlar psikoloji literatürüyle tutarlı mı?
- [ ] Derinlik (matematik): Türev, zincir kuralı, vektör ve matris çarpımı. Yalnızca lojistik regresyonu anlamaya yetecek kadar
- [ ] Derinlik: **Lojistik regresyonu NumPy ile sıfırdan yaz.** Sigmoid, log-loss, gradyan, gradient descent döngüsü. Tek bir Big Five özelliği için yeterli
- [ ] Derinlik: Kendi modelinin sonucunu scikit-learn'ün `LogisticRegression` sonucuyla karşılaştır. Fark varsa nedenini açıkla (düzenlileştirme, optimizasyon yöntemi)

**Bitti kriteri:** 5 özellik × 2 model sonuç tablosu ve kelime analizi yorumu. Sıfırdan yazılan model scikit-learn ile kıyaslandı ve fark açıklandı.

## A3 — Basamak 2: Transformer ince ayarı (hafta 4–5)

Notebook: `03_finetune_transformer.ipynb` (tek notebook, hiperparametre avı yok)
- [ ] Derinlik: PyTorch temeli. Tensor, `autograd`, `nn.Module`, optimizer
- [ ] Derinlik: Küçük bir sinir ağını **eğitim döngüsünü elle yazarak** eğit (`Trainer` kullanmadan). İleri geçiş, kayıp, `backward()`, `step()`, `zero_grad()`. A2'deki TF-IDF vektörleri girdi olarak kullanılabilir
- [ ] Derinlik: Attention kavramı. Basit bir benzetmeyle anlat, küçük bir attention hesabını NumPy ile yap
- [ ] Hugging Face `transformers` temelleri: tokenizer, model, Trainer
- [ ] `distilroberta-base` üzerine tek model, 5 çıkışlı sınıflandırma (multi-label)
- [ ] Uzun metinler için kesme (truncation)
- [ ] Doğrulama setinde A2 ile kıyasla
- [ ] `Trainer`'ın, kendi yazdığın eğitim döngüsünün hangi kısımlarını otomatikleştirdiğini açıkla

**Bitti kriteri:** Sonuç tablosuna yeni satır eklendi. `Trainer` ile elle yazılan döngü arasındaki fark açıklanabiliyor.

## A4 — Basamak 3: LLM ile tahmin ve LLM'i etiketleyici olarak sınamak (hafta 6–7)

Notebook: `04_llm_zero_shot.ipynb`
- [ ] Açık bir 7-8B instruct modelini Colab'de 4-bit yükle
- [ ] Bir API modeli ekle (anahtar `.env`'de)
- [ ] Structured output: Modelden 5 özellik için JSON cevap al, bozuk cevapları say
- [ ] Kıyas tablosuna **maliyet, gecikme, verinin nereye gittiği** sütunlarını ekle
- [ ] LLM'in etiketleri gerçek etiketlerle ne kadar uyuşuyor? (Bu, Bölüm B'deki LLM etiketlemesinin provası.)
- [ ] Derinlik: Embedding kavramı. Birkaç metnin embedding'ini al, kosinüs benzerliklerini hesapla, sonucu yorumla

**Bitti kriteri:** Üç basamağın doğrulama sonuçları, maliyet ve gecikmeyle tek tabloda.

## A5 — Final test ve kısa vaka raporu (hafta 8)

- [ ] **Kilitli test seti ilk ve tek kez açılır.** Final sonuçlar alınır.
- [ ] Kısa İngilizce vaka raporu (`reports_public/part_a.md`): "Metinden kişilik için hangi yaklaşım yeterince iyi ve en ucuz?" Sınırlar ve etik dahil.

**Bitti kriteri:** Bölüm A'nın sonuç tablosu ve 1-2 sayfalık rapor GitHub'da.

---

# Bölüm B — Marka kişiliği (Türkçe, hafta 9–23, B6 Haziran finalinden sonra)

## B1 — Literatür ve araştırma tasarımı (hafta 9–10)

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

## B2 — Veri toplama (hafta 11–14)

- [ ] Her marka için kendi metinleri: menü, web sitesi, sosyal medya açıklamaları
- [ ] Her marka için müşteri yorumları (yasal yoldan, anonimleştirilmiş)
- [ ] Topluluk anketi: markaların kişilik puanları + katılımcının BFI-10'u + marka tercihleri
- [ ] Derinlik: Toplanan veriyi **SQLite** veritabanında tut (marka, metin, yorum, anket tabloları)
- [ ] Veri sözlüğü: SQLite şemasına göre, hangi tablo ve sütun ne anlama geliyor
- [ ] Derinlik: Analiz için gereken verileri SQL ile çek. Kullanılacak yapılar: `JOIN`, `GROUP BY`, window function (örnek görev: "her markanın en son yorumu")

**Bitti kriteri:** Temizlenmiş veri `data/` içindeki SQLite veritabanında (GitHub'a gitmeden), veri sözlüğü repoda.

## B3 — İnsan ve LLM etiketleri (hafta 15–16) → S1

- [ ] Anket puanlarından her marka için insan etiketi üret
- [ ] Aynı metinleri LLM'e etiketlet
- [ ] Uyumu ölç (korelasyon / uyum katsayısı). Kişiler arası uyum ne kadar, LLM bunun neresinde?

**Bitti kriteri:** S1'e sayısal bir cevap.

## B4 — Modeller ve analizler (hafta 17–19) → S2, S3

- [ ] Türkçe merdiven: TF-IDF temel çizgisi, Türkçe BERT (örn. BERTurk), LLM
- [ ] Yansıtılan ve algılanan kişilik farkı (S2)
- [ ] (İsteğe bağlı) Katılımcı kişiliği ile marka tercihi uyumu (S3)
- [ ] Derinlik: Tekrar kullanılan kodu notebook'lardan `src/` klasöründeki modüllere taşı
- [ ] Derinlik: `src/` için `pytest` ile birkaç birim testi yaz
- [ ] Derinlik: Deney takibi ekle (MLflow veya Weights & Biases; hangisi olacağına birlikte karar veririz)

**Bitti kriteri:** S2 için tablo ve grafikler. S3 yapıldıysa onun için de.

## B5 — Esnaf marka raporu demosu ve pilot (hafta 20–23)

- [ ] Demo: Marka metinleri ve yorumları girilir → marka kişiliği profili, yansıtılan/algılanan farkı, öneriler
- [ ] Derinlik: Model çıkarımını bir **FastAPI** uç noktası olarak yaz
- [ ] Derinlik: Uygulamayı **Docker** ile paketle ve Hugging Face Spaces'e Docker Space olarak yayınla (uyarı metni ile)
- [ ] 1-2 esnafla ücretsiz pilot: raporu göster, geri bildirimi yaz. "Bunun için para öder miydiniz?" sorusunu sor.

**Bitti kriteri:** Çalışan demo linki ve en az bir esnafın yazılı geri bildirimi.

## B6 — Rapor ve portföy (Haziran finalinden sonra)

- [ ] İngilizce rapor + Türkçe özet: yöntem, S1–S3 sonuçları, sınırlar, etik
- [ ] README: proje özeti, demo linki, notebook'lar
- [ ] TÜBİTAK 2209-A (çağrı tahminen Ekim–Kasım 2027) / Teknofest için uygunluğu değerlendir

**Bitti kriteri:** README'yi okuyan biri 2 dakikada projeyi anlıyor ve demoyu deneyebiliyor.

---

## Takvim notu

1. haftanın başlangıç tarihi henüz belli değil. Belli olunca haftalar takvime yerleştirilir. Plan Aralık ortasında başlarsa Ocak finali A3'e denk gelir. A3 en zor faz olduğu için kaydırılır, bu da planın sonunu ~2 hafta ileri iter. Bu yüzden B6 Haziran finalinden sonraya alındı.

## Kapsam dışı

Bekleyen fikirlerin tamamı [IDEAS.md](IDEAS.md)'de. FriendsPersona diyalog genellemesi plandan çıkarıldı.

## Kaynaklar

- Essays: Pennebaker, J. W., & King, L. A. (1999). *Linguistic styles: Language use as an individual difference.* JPSP.
- Aaker, J. L. (1997). *Dimensions of brand personality.* Journal of Marketing Research.
- Sirgy, M. J. (1982). *Self-concept in consumer behavior: A critical review.* Journal of Consumer Research.
- Rammstedt, B., & John, O. P. (2007). *Measuring personality in one minute or less: A 10-item short version of the Big Five Inventory.* Journal of Research in Personality.
- Hugging Face NLP Course (ücretsiz): huggingface.co/learn
- Chip Huyen (2025). *AI Engineering.* O'Reilly.
- 3Blue1Brown, *Essence of Linear Algebra* ve *Essence of Calculus* (YouTube)
- Deisenroth, Faisal & Ong (2020). *Mathematics for Machine Learning.* Cambridge University Press (ücretsiz PDF)
- PyTorch resmi eğitimleri: pytorch.org/tutorials
- Andrej Karpathy, *Neural Networks: Zero to Hero* (YouTube)
