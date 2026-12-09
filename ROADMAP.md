# CATALYST — Metinden İnsan ve Marka Kişiliği

> **Kapsam (tek cümle):** Haziran 2027'ye kadar, esnaf markalarının kişiliğini Türkçe metinlerden ölçen ve 1-2 esnafla denenmiş bir araştırma prototipi.
>
> Bu cümleye hizmet etmeyen her şey bekler ve [IDEAS.md](IDEAS.md)'ye yazılır.

## Proje tanımı (kesinleşmiş kararlar)

| Konu | Karar |
|---|---|
| **Ana soru** | Metinden kişilik okunabilir mi? Önce insanlarda (Big Five), sonra markalarda (marka kişiliği). |
| **Bölüm A** | İnsan kişiliği: Bir metni yazan kişinin Big Five özelliklerini tahmin etmek. Yöntemleri öğrenme ve kıyaslama aşaması. |
| **Bölüm B** | Marka kişiliği: Esnaf markalarının kendi metinlerinden ("yansıtılan" kişilik) ve müşteri yorumlarından ("algılanan" kişilik) marka kişiliği çıkarmak, aradaki farkı ölçmek ve müşteri kişiliğiyle uyumuna bakmak (kendilik uyumu). |
| **Dil** | A: İngilizce (hazır, etiketli veri var). B: Türkçe (hedef kitle esnaf). |
| **Veri** | A: Essays (Pennebaker & King 1999, ~2.467 deneme). B: Kendi topladığımız veri seti (marka metinleri + yorumlar + topluluk anketi). |
| **Yöntem** | 3 basamaklı merdiven: Klasik (TF-IDF + lojistik regresyon) → Transformer ince ayarı → LLM (açık model + API modeli). Hepsi aynı test setinde kıyaslanır. |
| **Kıyas tablosu** | Doğruluk + **maliyet + gecikme + verinin nereye gittiği (KVKK)**. "Hangi yaklaşım yeterince iyi ve en ucuz?" sorusunu cevaplar. |
| **Etiketleme (B)** | İkisi birden: Küçük, insan tarafından etiketlenmiş bir set (topluluk anketi) + LLM etiketleri. LLM'in insanlarla ne kadar uyuştuğu ölçülür. |
| **Çatı** | Şimdi: bilgisayar topluluğu iç projesi (1-2 bölüm arkadaşıyla, Bölüm B'de katılırlar). Sonra: TÜBİTAK 2209-A / Teknofest değerlendirilir. |
| **Ortam** | Google Colab (ücretsiz GPU). API anahtarları yalnızca `.env` dosyasında. |
| **Amaç** | Öğrenmek + portföy + esnafa marka analizi hizmetinin ilk kanıtı |
| **Teslimatlar** | Notebook'lar + esnaf için "marka raporu" demosu (Hugging Face Spaces) + İngilizce rapor ve Türkçe özet |
| **Notebook / rapor dili** | İngilizce (B'nin veri ve demo metinleri Türkçe) |
| **Dosyalar** | Bu klasör (CATALYST) + GitHub reposu |
| **Çalışma şekli** | Kodu sen yazarsın, Claude öğretir ve yönlendirir (bkz. CLAUDE.md). |
| **Tempo** | Haftada 10–20 saat, yaklaşık 24 hafta (Aralık 2026 – Haziran 2027) |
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
10. **Haftalık kapsam kontrolü.** Her Pazar 10 dakika: "Bu hafta tek cümlelik kapsama hizmet etmeyen ne yaptım?" Cevap iki hafta üst üste "çok şey" ise kapsam kayıyor demektir.

---

## Faz saatleri (pesimist tahmin)

| Faz | Pesimist saat | Min. oturum | Max bölme | Not |
|---|---|---|---|---|
| **A1** Veri keşfi ve bölme | 18 | 1,5 sa | 12 | |
| **A2** Klasik model | 20 | 1,5 sa | 13 | |
| **A3** Transformer | 26 | 2 sa | 13 | Eğitim çalıştırmaları uzun sürer |
| **A4** LLM | 28 | 2 sa | 14 | 4-bit model yüklemek yavaş |
| **A5** Final test + rapor | 14 | 1 sa | 13 | Final test **tek oturumda**, en az 2 saat |
| **Bölüm A toplam** | **106** | | | |
| **B1** Literatür ve tasarım | 26 | 45 dk | 34 | Çoğu okuma ve yazma |
| **B2** Veri toplama | 44 | 45 dk | 58 | En bölünebilir faz |
| **B3** İnsan ve LLM etiketleri | 20 | 1,5 sa | 13 | |
| **B4** Modeller ve analizler | 34 (+10 S3) | 2 sa | 17 (+5) | S3 isteğe bağlı |
| **B5** Demo + pilot | 34 | 1,5 sa | ~20 | Esnaf görüşmesi başına **2–3 saatlik tek blok** |
| **B6** Rapor ve portföy | 22 | 1 sa | 22 | |
| **Bölüm B toplam** | **180 (+10)** | | | |
| **Genel toplam** | **286 (+10)** | | | |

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

# Bölüm A — İnsan kişiliği (İngilizce, hafta 1–7)

## A1 — Veriyi tanıma ve bölme (hafta 1–2)

Notebook: `01_data_exploration.ipynb`
- [ ] Essays veri setini notebook içinde indir
- [ ] Keşif: kaç deneme var, ortalama kaç kelime, her özellikte yüksek/düşük dengesi, özellikler arası korelasyon
- [ ] En az 2 grafik (metin uzunluğu dağılımı, etiket dengesi)
- [ ] Veriyi **%70 eğitim / %15 doğrulama / %15 test** olarak böl (seed 42) ve bölme indekslerini kaydet
- [ ] Etiketlerin nasıl ikiye bölündüğünü araştır ("yüksek/düşük" ayrımı ne kadar bilgi kaybettiriyor?)

**Bitti kriteri:** Bölme dosyası kaydedildi, sonraki tüm notebook'lar aynı bölmeyi kullanacak.

## A2 — Basamak 1: Klasik model (hafta 3)

Notebook: `02_baseline_tfidf.ipynb`
- [ ] Çoğunluk sınıfı temel çizgisi
- [ ] TF-IDF + lojistik regresyon, 5 özellik için
- [ ] Değerlendirme kavramları: train/validation ayrımı, accuracy, macro F1, overfitting
- [ ] Her özellik için en etkili 15 kelime. Bunlar psikoloji literatürüyle tutarlı mı?

**Bitti kriteri:** 5 özellik × 2 model sonuç tablosu ve kelime analizi yorumu.

## A3 — Basamak 2: Transformer ince ayarı (hafta 4)

Notebook: `03_finetune_transformer.ipynb` (tek notebook, hiperparametre avı yok)
- [ ] Hugging Face `transformers` temelleri: tokenizer, model, Trainer
- [ ] `distilroberta-base` üzerine tek model, 5 çıkışlı sınıflandırma (multi-label)
- [ ] Uzun metinler için kesme (truncation)
- [ ] Doğrulama setinde A2 ile kıyasla

**Bitti kriteri:** Sonuç tablosuna yeni satır eklendi.

## A4 — Basamak 3: LLM ile tahmin ve LLM'i etiketleyici olarak sınamak (hafta 5–6)

Notebook: `04_llm_zero_shot.ipynb`
- [ ] Açık bir 7-8B instruct modelini Colab'de 4-bit yükle
- [ ] Bir API modeli ekle (anahtar `.env`'de)
- [ ] Structured output: Modelden 5 özellik için JSON cevap al, bozuk cevapları say
- [ ] Kıyas tablosuna **maliyet, gecikme, verinin nereye gittiği** sütunlarını ekle
- [ ] LLM'in etiketleri gerçek etiketlerle ne kadar uyuşuyor? (Bu, Bölüm B'deki LLM etiketlemesinin provası.)

**Bitti kriteri:** Üç basamağın doğrulama sonuçları, maliyet ve gecikmeyle tek tabloda.

## A5 — Final test ve kısa vaka raporu (hafta 7)

- [ ] **Kilitli test seti ilk ve tek kez açılır.** Final sonuçlar alınır.
- [ ] Kısa İngilizce vaka raporu (`reports_public/part_a.md`): "Metinden kişilik için hangi yaklaşım yeterince iyi ve en ucuz?" Sınırlar ve etik dahil.

**Bitti kriteri:** Bölüm A'nın sonuç tablosu ve 1-2 sayfalık rapor GitHub'da.

---

# Bölüm B — Marka kişiliği (Türkçe, hafta 8–24)

## B1 — Literatür ve araştırma tasarımı (hafta 8–9)

- [ ] Aaker (1997) marka kişiliği boyutlarını öğren. Türkçe uyarlaması var mı, araştır.
- [ ] Kendilik uyumu kuramı (Sirgy 1982) ve kısa Big Five ölçeği (BFI-10) hakkında oku
- [ ] Araştırma sorularını yaz:
  - **S1:** LLM etiketleri, insanların marka kişiliği algısıyla ne kadar uyuşuyor?
  - **S2:** Markanın yansıttığı kişilik (kendi metinleri) ile algılanan kişilik (müşteri yorumları) arasında fark var mı?
  - **S3 (isteğe bağlı):** İnsanlar kendi kişiliklerine benzeyen markaları mı tercih ediyor? S1 ve S2 bitmeden başlanmaz.
- [ ] **10** yerel esnaf markası seç (kafe, kuaför, butik vb.). Gerekirse B4'ten sonra artır.
- [ ] Anket ve onam formu taslağı. Üniversitede etik kurul onayı gerekip gerekmediğini öğren.
- [ ] Topluluktan 1-2 ekip arkadaşını projeye al, görev paylaşımını yaz

**Bitti kriteri:** Tek sayfalık araştırma tasarımı belgesi ve marka listesi.

## B2 — Veri toplama (hafta 10–13)

- [ ] Her marka için kendi metinleri: menü, web sitesi, sosyal medya açıklamaları
- [ ] Her marka için müşteri yorumları (yasal yoldan, anonimleştirilmiş)
- [ ] Topluluk anketi: markaların kişilik puanları + katılımcının BFI-10'u + marka tercihleri
- [ ] Veri sözlüğü: hangi sütun ne anlama geliyor

**Bitti kriteri:** Temizlenmiş veri seti `data/` içinde (GitHub'a gitmeden), veri sözlüğü repoda.

## B3 — İnsan ve LLM etiketleri (hafta 14–15) → S1

- [ ] Anket puanlarından her marka için insan etiketi üret
- [ ] Aynı metinleri LLM'e etiketlet
- [ ] Uyumu ölç (korelasyon / uyum katsayısı). Kişiler arası uyum ne kadar, LLM bunun neresinde?

**Bitti kriteri:** S1'e sayısal bir cevap.

## B4 — Modeller ve analizler (hafta 16–18) → S2, S3

- [ ] Türkçe merdiven: TF-IDF temel çizgisi, Türkçe BERT (örn. BERTurk), LLM
- [ ] Yansıtılan ve algılanan kişilik farkı (S2)
- [ ] (İsteğe bağlı) Katılımcı kişiliği ile marka tercihi uyumu (S3)

**Bitti kriteri:** S2 için tablo ve grafikler. S3 yapıldıysa onun için de.

## B5 — Esnaf marka raporu demosu ve pilot (hafta 19–22)

- [ ] Demo: Marka metinleri ve yorumları girilir → marka kişiliği profili, yansıtılan/algılanan farkı, öneriler
- [ ] Hugging Face Spaces'te yayınla (uyarı metni ile)
- [ ] 1-2 esnafla ücretsiz pilot: raporu göster, geri bildirimi yaz. "Bunun için para öder miydiniz?" sorusunu sor.

**Bitti kriteri:** Çalışan demo linki ve en az bir esnafın yazılı geri bildirimi.

## B6 — Rapor ve portföy (hafta 23–24)

- [ ] İngilizce rapor + Türkçe özet: yöntem, S1–S3 sonuçları, sınırlar, etik
- [ ] README: proje özeti, demo linki, notebook'lar
- [ ] TÜBİTAK 2209-A (çağrı tahminen Ekim–Kasım 2027) / Teknofest için uygunluğu değerlendir

**Bitti kriteri:** README'yi okuyan biri 2 dakikada projeyi anlıyor ve demoyu deneyebiliyor.

---

## Kapsam dışı

Bekleyen fikirlerin tamamı [IDEAS.md](IDEAS.md)'de. FriendsPersona diyalog genellemesi plandan çıkarıldı.

## Kaynaklar

- Essays: Pennebaker, J. W., & King, L. A. (1999). *Linguistic styles: Language use as an individual difference.* JPSP.
- Aaker, J. L. (1997). *Dimensions of brand personality.* Journal of Marketing Research.
- Sirgy, M. J. (1982). *Self-concept in consumer behavior: A critical review.* Journal of Consumer Research.
- Rammstedt, B., & John, O. P. (2007). *Measuring personality in one minute or less: A 10-item short version of the Big Five Inventory.* Journal of Research in Personality.
- Hugging Face NLP Course (ücretsiz): huggingface.co/learn
- Chip Huyen (2025). *AI Engineering.* O'Reilly.
