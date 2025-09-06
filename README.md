# Pusula Ömer Faruk Özalp

Ad Soyad: Ömer Faruk Özalp  
E-posta: ommrozalp@gmail.com  

---

## 📌 Proje Özeti
Bu projede kronik hastalık veri seti üzerinde **veri temizleme, eksik değer doldurma ve keşifsel veri analizi (EDA)** yapılmıştır.  

- Tekrar eden hasta–tedavi kayıtları silinmiş, yazım hataları düzeltilmiş ve eksik değerler uygun sabitlerle doldurulmuştur.  
- Süre bilgileri (örn. *20 Dakika*, *5 Seans*) sayısal formata dönüştürülerek analizlerde kullanılabilir hale getirilmiştir.  
- Virgülle ayrılan çoklu değerler **multi-hot encoding** yöntemiyle ayrıştırılmış, en sık görülen tanı, tedavi, alerji ve kronik hastalıklar grafiklerle görselleştirilmiştir.  
- Eksik `UygulamaYerleri` sütunu, `TedaviAdi`, `Bolum` ve `Tanilar` değişkenleri kullanılarak **KNeighborsClassifier** modeli ile tahmin edilmiştir.  
- Son temizlenmiş veri `output.xlsx` adıyla kaydedilmiştir.  

---

## 🚀 Çalıştırma

1. Repo’yu klonlayın:  
   ```
   git clone https://github.com/ommrozalp/Pusula_Omer_Faruk_Ozalp.git
   cd Pusula_Omer_Faruk_Ozalp
   ```

2. Gerekli kütüphaneleri yükleyin:  
   ```
   pip install -r requirements.txt
   ```

3. Jupyter Notebook’u açın:  
   ```
   jupyter notebook
   ```
   Açılan tarayıcıdan `notebooks/Pusula_Notebook.ipynb` dosyasını çalıştırın.  

---



