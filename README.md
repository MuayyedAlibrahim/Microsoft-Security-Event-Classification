# 📊 Veri Analizi ve Model Açıklanabilirliği Projesi

Bu proje, Python ve Jupyter Notebook kullanılarak veri analizi ve model açıklanabilirliği üzerine odaklanmaktadır. Proje kapsamında sadece veriler analiz edilmemiş, aynı zamanda oluşturulan modelin kararlarını açıklamak için **LIME** ve **SHAP** araçları da kullanılmıştır.

## 📁 Dosyalar

- `analysis.ipynb`: Veri yükleme, temizleme, analiz, modelleme ve açıklama süreçlerini içeren ana notebook dosyasıdır.

## 🧠 Neler Yaptık?

1. **Veri Yükleme**  
   CSV formatındaki veri kümesi `pandas` ile içe aktarıldı.

2. **İlk İnceleme ve Temizleme**  
   - Veri yapısı incelendi  
   - Eksik veriler kontrol edilip işlendi

3. **Keşifsel Veri Analizi (EDA)**  
   - `matplotlib` ve `seaborn` ile çeşitli görselleştirmeler yapıldı  
   - Kategorik ve sayısal veriler analiz edildi

4. **Makine Öğrenmesi Modeli**  
   - Uygun bir sınıflandırma modeli eğitildi  
   - Model eğitim ve test olarak ayrılmış veriler üzerinde test edildi

5. **Model Performansı**  
   - Modelin doğruluk oranı test verisi üzerinde yaklaşık olarak:  
     > **%92 doğruluk (accuracy)**  
   - Bu sonuç, modelin verileri başarılı bir şekilde öğrendiğini ve etkili tahminler yapabildiğini göstermektedir.

6. **Model Açıklanabilirliği: LIME ve SHAP**  
   Modelin kararlarını daha iyi anlamak için:
   - **LIME (Local Interpretable Model-agnostic Explanations)** kullanılarak bireysel tahminlerin açıklamaları üretildi  
   - **SHAP (SHapley Additive exPlanations)** ile model genelinde hangi değişkenlerin nasıl etkili olduğu görselleştirildi  
   - Bu sayede modelin neden belirli kararlar verdiği şeffaf bir şekilde anlaşılmış oldu

## 🛠️ Gereksinimler

- Python 3.7+
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  
- lime  
- shap  
- jupyter

Tüm kütüphaneleri yüklemek için:

```bash
pip install -r requirements.txt
