# Yazılım Mimarileri - Çalışma Platformu

Mardin Artuklu Üniversitesi - Bilgisayar Programcılığı Bölümü 1. Sınıf Güz Dönemi **Yazılım Mimarileri** dersi için hazırlanmış interaktif çalışma platformu.

## Özellikler

- **Çalışma Sayfası**: 4 haftalık ders içeriğinin detaylı özeti, genişletilebilir konu kartları
- **Soru-Cevap**: PDF kaynaklarındaki 47 soru ve kapsamlı cevapları, hafta filtresi ve arama
- **Test**: 33 interaktif çoktan seçmeli soru, puan hesaplama, hafta seçimi

## Haftalık İçerik

| Hafta | Konu |
|-------|------|
| 1. Hafta | Yazılım Mühendisliğine Giriş |
| 2. Hafta | Yaşam Döngüsü ve Süreç Modelleri |
| 3. Hafta | Birleşik Süreç ve Çevik Modeller |
| 4. Hafta | Planlama ve Sistem Çözümleme |

## Kullanım

### Statik HTML (Hızlı Başlangıç)

`www` klasöründeki dosyaları herhangi bir tarayıcıda açarak doğrudan kullanabilirsiniz. Hiçbir kurulum gerektirmez.

```
www/
├── index.html        # Ana sayfa
├── calisma.html      # Çalışma sayfası
├── soru-cevap.html   # Soru-Cevap
└── test.html         # Test sayfası
```

### React Uygulaması (Geliştirme)

```bash
npm install
npm run dev
```

Tarayıcıda `http://localhost:3000` adresini açın.

## Teknolojiler

- **Statik versiyon**: HTML + Tailwind CSS (CDN) + Vanilla JavaScript
- **React versiyonu**: React 19 + TypeScript + Vite + Tailwind CSS + shadcn/ui bileşenleri

## Lisans

Bu proje eğitim amaçlıdır.
