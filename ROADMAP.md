# CATALYST — Metinden Big Five Kişilik Tahmini

## Proje tanımı (kesinleşmiş kararlar)

| Konu | Karar |
|---|---|
| **Görev** | Bir metni yazan kişinin Big Five kişilik özelliklerini tahmin etmek (Dışadönüklük, Nevrotiklik, Uyumluluk, Sorumluluk, Deneyime Açıklık) |
| **Çıktı biçimi** | Her özellik için "yüksek" olma olasılığı (5 ayrı ikili tahmin, örn. "Dışadönük: %72") |
| **Dil** | Bu proje yalnızca İngilizce. Türkçe ayrı, sonraki bir prototip. |
| **Metin türü** | Uzun serbest yazılar (önce), diyalog (sonra). Sosyal medya yok. |
| **Veri** | 1) Essays (Pennebaker & King 1999, ~2.467 deneme)  2) FriendsPersona (diyalog, ~700 örnek) |
| **Yöntem** | 3 basamaklı merdiven: Klasik (TF-IDF + lojistik regresyon) → BERT tarzı ince ayar → Açık LLM'e sıfır örnekle sorma. Üçü aynı test setinde kıyaslanır. |
| **LLM** | Colab'de ücretsiz açık model (Qwen/Llama ailesinden güncel 7-8B instruct, 4-bit) |
| **Ortam** | Google Colab (ücretsiz GPU) |
| **Amaç** | Öğrenmek + portföy |
| **Teslimatlar** | Colab notebook'ları + Hugging Face Spaces web demosu + İngilizce rapor |
| **Notebook / rapor / demo dili** | İngilizce |
| **Dosyalar** | Bu klasör (CATALYST) + GitHub reposu |
| **Çalışma şekli** | Kodu sen yazarsın, Claude yönlendirir. Takıldığında duruma göre ya kademeli ipucu (yön → fonksiyon → çözüm) ya da Sokratik sorular. "ipucu" / "çözüm" / "soru sor" diyerek sen seçebilirsin. |
| **Tempo** | Haftada 5–10 saat, yaklaşık 8–9 hafta |
| **Gerçekçi başarı beklentisi** | Özellik başına ~%55–65 doğruluk. %90 görürsen bir hata (veri sızıntısı) vardır. |

## Değişmez kurallar

1. **Test seti kilitlidir.** Faz 1'de bir kez ayrılır, Faz 6'ya kadar hiçbir modeli ona göre ayarlamayız. Ayar yaparken yalnızca doğrulama (validation) seti kullanılır.
2. **Veri GitHub'a yüklenmez.** Veri setleri araştırma amaçlı paylaşılıyor; notebook her çalıştığında veriyi kaynağından indirir. `.gitignore` buna göre ayarlanır.
3. **Tekrarlanabilirlik.** Her notebook'ta sabit `random_seed = 42`. Aynı kod çalıştığında aynı sonuç çıkar.
4. **Her görevden sonra commit.** Anlamlı bir mesajla ("Add TF-IDF baseline" gibi).
5. **Her model en basit temel çizgiyle kıyaslanır:** "Hep çoğunluk sınıfını söyle" modeli. Onu geçemeyen model hiçbir şey öğrenmemiştir.
6. **Demo klinik araç değildir.** Girilen metinler saklanmaz, sayfada açık bir uyarı bulunur.

---

## Faz 0 — Kurulum ve Python temeli (Hafta 1)

- [x] GitHub hesabı aç
- [x] Hugging Face hesabı aç
- [x] Git kimliğini ayarla (`git config --global user.name` / `user.email`)
- [x] GitHub'da `catalyst-big-five` adında public repo oluştur, bu klasöre bağla, ROADMAP.md'yi ilk commit olarak gönder
- [ ] Colab'i tanı: hücre çalıştırma, GPU açma, notebook'u GitHub'a kaydetme
- [ ] Python temeli (`00_python_basics.ipynb`): değişkenler, listeler, sözlükler, döngüler, fonksiyonlar
- [ ] pandas temeli: CSV okuma, `head()`, `value_counts()`, sütun seçme, filtreleme

**Bitti kriteri:** Repo GitHub'da görünüyor. Colab'den repoya bir notebook kaydedebiliyorsun. Bir CSV'yi okuyup bir sütundaki değerleri sayabiliyorsun.

## Faz 1 — Veriyi tanıma ve bölme (Hafta 2)

Notebook: `01_data_exploration.ipynb`
- [ ] Essays veri setini notebook içinde indir
- [ ] Keşif: kaç deneme var, ortalama kaç kelime, her özellikte yüksek/düşük dengesi, özellikler arası korelasyon
- [ ] En az 2 grafik (metin uzunluğu dağılımı, etiket dengesi)
- [ ] Veriyi **%70 eğitim / %15 doğrulama / %15 test** olarak böl (seed 42) ve bölme indekslerini kaydet
- [ ] Her bulgunun altına 1–2 cümle İngilizce yorum yaz

**Bitti kriteri:** Bölme dosyası kaydedildi, sonraki tüm notebook'lar aynı bölmeyi kullanacak.

## Faz 2 — Basamak 1: Klasik model (Hafta 3)

Notebook: `02_baseline_tfidf.ipynb`
- [ ] Çoğunluk sınıfı temel çizgisi (her özellik için)
- [ ] TF-IDF + lojistik regresyon, 5 özelliğin her biri için ayrı model
- [ ] Metrikler: accuracy ve macro F1, doğrulama setinde
- [ ] **Psikoloji kısmı:** Her özellik için en etkili 15 kelime. Bunlar literatürle tutarlı mı? (Örneğin nevrotiklikte olumsuz duygu kelimeleri bekleriz.)

**Bitti kriteri:** 5 özellik × 2 model sonuç tablosu ve kelime analizi yorumu.

## Faz 3 — Basamak 2: Transformer ince ayarı (Hafta 4–5)

Notebook: `03_finetune_transformer.ipynb`
- [ ] Hugging Face `transformers` temelleri: tokenizer, model, Trainer
- [ ] `distilroberta-base` üzerine **tek model, 5 çıkışlı** sınıflandırma başı (multi-label). Bu yapı, ileride duygu gibi yeni başlıklar eklemeye uygun.
- [ ] Uzun metin sorunu: Denemeler 512 token sınırını aşabiliyor. Önce kesme (truncation), sonra parçalara bölüp ortalama alma yöntemlerini dene ve kıyasla.
- [ ] Doğrulama setinde Faz 2 ile kıyasla
- [ ] En iyi modeli Hugging Face Hub'a yükle (demo için gerekecek)

**Bitti kriteri:** Model Hub'da duruyor. Sonuç tablosuna yeni satır eklendi.

## Faz 4 — Basamak 3: LLM'e sıfır örnekle sorma (Hafta 6)

Notebook: `04_llm_zero_shot.ipynb`
- [ ] 7-8B açık bir instruct modelini Colab'de 4-bit yükle
- [ ] Prompt tasarla: metni ver, 5 özellik için JSON formatında yüksek/düşük ve gerekçe iste
- [ ] Çıktıyı ayrıştır, bozuk JSON'ları say ve raporla
- [ ] En az 2 prompt varyasyonunu doğrulama setinde kıyasla
- [ ] Gerekçeleri incele: Model doğru cevabı doğru nedenle mi veriyor?

**Bitti kriteri:** Üç basamağın doğrulama sonuçları tek tabloda.

## Faz 5 — Diyalog verisine genelleme (Hafta 7)

Notebook: `05_dialogue_generalization.ipynb`
- [ ] FriendsPersona'yı indir ve keşfet
- [ ] Essays'te eğitilmiş üç yöntemi **hiç eğitmeden** diyalogda test et. Metin türü değişince performans ne kadar düşüyor?
- [ ] (İsteğe bağlı) Transformer'ı diyalog verisiyle de ince ayar yap

**Bitti kriteri:** "Alan kayması" (domain shift) sonuç tablosu ve yorumu.

## Faz 6 — Final test ve demo (Hafta 8)

- [ ] **Kilitli test seti ilk ve tek kez açılır.** Tüm modellerin final sonuçları alınır.
- [ ] Gradio ile demo: Metin kutusu, ardından 5 özellik için radar grafiği ve olasılıklar. Klinik olmadığını söyleyen uyarı metni. Girilen metin saklanmaz.
- [ ] Demoyu Hugging Face Spaces'te yayınla

**Bitti kriteri:** Herkese açık demo linki çalışıyor.

## Faz 7 — Rapor ve portföy (Hafta 8–9)

- [ ] İngilizce rapor (`REPORT.md` veya blog yazısı): problem, veri, 3 yöntem, sonuç tabloları, kelime analizi, alan kayması, sınırlar, etik
- [ ] README: proje özeti, demo linki, notebook'ları Colab'de açma butonları
- [ ] Repoyu temizle (gereksiz dosyalar, çalışmayan hücreler)

**Bitti kriteri:** README'yi okuyan biri 2 dakikada projeyi anlıyor ve demoyu deneyebiliyor.

---

## Sonraki projeler (kapsam dışı, şimdilik dokunma)

- Türkçe prototip (veri bulunduğunda / toplandığında)
- Aynı modele duygu başlığı ekleme (multi-task)
- Depresyon/anksiyete: veri sözleşmesi ve etik çerçeve gerektirir

## Kaynaklar

- Essays: Pennebaker, J. W., & King, L. A. (1999). *Linguistic styles: Language use as an individual difference.* JPSP.
- FriendsPersona: Jiang, Zhang & Choi (2020), AAAI. `emorynlp/personality-detection` (GitHub)
- Hugging Face NLP Course (ücretsiz): huggingface.co/learn
- Wilson & Collins (2019), *Ten simple rules for the computational modeling of behavioral data*, eLife
