# Siber Güvenliğe Giriş

- **Tarih:** 2026-11-27
- **Kategori:** Giriş
- **Zorluk:** Kolay
- **Kaynaklar:** Claude ile ders oturumu, NIST SP 800-30 (Risk Değerlendirme)

---

## 1. Özet (TL;DR)

Siber güvenlik, bilginin **gizliliğini, bütünlüğünü ve erişilebilirliğini** korumaktır. Riski `Olasılık × Etki` ile ölçeriz, tek bir savunmaya güvenmek yerine katmanlı savunma (Defense in Depth) kurarız. Saldırı tarafı Red Team, savunma tarafı Blue Team, ikisinin iş birliği Purple Team'dir. Pratikte bütünlüğü hash ile doğrularız.

## 2. Teori

### 2.1 CIA Üçlüsü

| İlke | Anlamı | İhlal Örneği | Koruma Yöntemi |
|---|---|---|---|
| **Confidentiality** (Gizlilik) | Veriyi yalnızca yetkili kişiler görür | Veri sızıntısı, şifresiz parola saklama | Şifreleme, erişim kontrolü, MFA |
| **Integrity** (Bütünlük) | Veri yetkisiz şekilde değiştirilmez | İndirilen dosyaya zararlı kod eklenmesi | Hash, dijital imza, sürüm kontrolü |
| **Availability** (Erişilebilirlik) | Sistem ihtiyaç anında çalışır | DDoS, fidye yazılımı | Yedekleme, yedeklilik, DDoS koruması |

> Mühendislik notu: Her güvenlik kararı bu üç ilke arasında bir dengedir. Örneğin aşırı sıkı erişim kontrolü gizliliği artırır ama erişilebilirliği azaltabilir.

### 2.2 Varlık, Zafiyet, Tehdit, Risk

- **Varlık (Asset):** Korumaya değer olan her şey. Veri, sunucu, kaynak kodu, itibar.
- **Zafiyet (Vulnerability):** Varlıktaki zayıflık. Güncellenmemiş yazılım, zayıf parola.
- **Tehdit (Threat):** Zafiyeti istismar edebilecek kişi veya olay. Saldırgan, zararlı yazılım, deprem.
- **Risk:** Tehdidin zafiyeti kullanıp varlığa zarar verme ihtimali ve bunun sonucu.

```
Risk = Olasılık × Etki
```

**Örnek:** Güncellenmemiş bir web sunucusu (zafiyet), internetten erişilebilir ve bilinen bir exploit var (yüksek olasılık = 4/5), müşteri verisi tutuyor (yüksek etki = 5/5). Risk = 4 × 5 = **20/25 → kritik**, önce bunu yamalarız.

Riske karşı 4 strateji: **Azaltma** (yama, kontrol ekleme), **Transfer** (sigorta), **Kaçınma** (sistemi kapatma), **Kabul** (düşük riskte bilinçli kabul).

### 2.3 Defense in Depth (Katmanlı Savunma)

Tek bir kontrol mutlaka bir gün aşılır. Bu yüzden saldırganın önüne üst üste engeller koyarız:

```
[ Politika ve Eğitim ]
  [ Fiziksel Güvenlik ]
    [ Ağ: Firewall, IDS/IPS, segmentasyon ]
      [ Host: EDR, yama yönetimi ]
        [ Uygulama: girdi doğrulama, WAF ]
          [ Veri: şifreleme, yedekleme ]
```

Bir katman aşılsa bile diğer katmanlar saldırıyı yavaşlatır ve tespit şansı verir. Bir kalenin hendek, sur ve iç kaleden oluşması gibi düşünülebilir.

### 2.4 Red / Blue / Purple Team

| Takım | Rol | Tipik İşler |
|---|---|---|
| 🔴 **Red Team** | Saldırgan gibi düşünür | Sızma testi, sosyal mühendislik simülasyonu, exploit geliştirme |
| 🔵 **Blue Team** | Savunur, tespit eder, müdahale eder | SOC, log analizi, SIEM, olay müdahalesi |
| 🟣 **Purple Team** | İkisini birleştirir | Red Team bulgularını Blue Team tespit kurallarına çevirmek |

## 3. Uygulama / Lab: `sha256sum` ile Bütünlük Kontrolü

**Amaç:** CIA'daki *Integrity* ilkesini pratikte görmek. Bir dosyada tek bir karakter bile değişse hash tamamen değişir (çığ etkisi, *avalanche effect*).

### Ortam
- Linux terminali (Ubuntu / Kali / WSL)
- `sha256sum` (coreutils)

### Adımlar

```bash
# 1. Bir dosya oluştur
echo "Merhaba Siber Vatan" > mesaj.txt

# 2. Hash değerini al
sha256sum mesaj.txt

# 3. Hash'i referans olarak kaydet
sha256sum mesaj.txt > mesaj.sha256

# 4. Doğrula (dosya değişmediyse OK)
sha256sum -c mesaj.sha256
# mesaj.txt: OK

# 5. Dosyayı bir karakter değiştirerek boz
echo "Merhaba Siber Vatan!" > mesaj.txt

# 6. Tekrar doğrula
sha256sum -c mesaj.sha256
# mesaj.txt: FAILED
# sha256sum: WARNING: 1 computed checksum did NOT match
```

### Çıktı ve Yorum

- Tek bir `!` eklemek, 64 karakterlik hash'in neredeyse tamamını değiştirir.
- Hash **tek yönlüdür**: hash'ten orijinal veriyi geri elde edemezsin.
- Hash bütünlüğü kanıtlar ama **gizlilik sağlamaz**. Dosya hâlâ okunabilir durumdadır.

## 4. Gerçek Dünya Bağlantısı

- Linux dağıtımları (Ubuntu, Kali) ISO dosyalarının yanında `SHA256SUMS` dosyası yayınlar. İndirdiğin ISO'nun değiştirilmediğini bununla doğrularsın.
- **2016 Linux Mint olayı:** Saldırganlar resmi siteyi ele geçirip arka kapılı ISO yükledi ve hash'i de değiştirdi. Ders: hash'i dosyayla aynı kaynaktan almak yetmez, **GPG imzasıyla** hash dosyasının kendisi de doğrulanmalı.
- Adli bilişimde (forensics) disk imajı alınınca hash'i kaydedilir. Böylece delilin sonradan değiştirilmediği mahkemede kanıtlanır (chain of custody).

## 5. Mühendislik Notları

- MD5 ve SHA-1 artık çakışma (collision) saldırılarına karşı güvensiz. Bütünlük için en az **SHA-256** kullan.
- `sha256sum -c` toplu doğrulama için idealdir. Bir klasördeki tüm dosyaların hash'ini tek dosyada tutup periyodik kontrol edebilirsin. Basit bir dosya bütünlüğü izleme (FIM) mantığı budur.

## 6. Kendime Sorular

- [ ] CIA üçlüsünü birer gerçek örnekle anlatabilir miyim?
- [ ] Zafiyet ile tehdit arasındaki farkı açıklayabilir miyim?
- [ ] Bir riski Olasılık × Etki ile puanlayıp önceliklendirebilir miyim?
- [ ] Hash neden bütünlük sağlar ama gizlilik sağlamaz?
- [ ] Purple Team neden gerekli?

## 7. Sonraki Adım

➡️ **Cyber Kill Chain**: Bir saldırının keşiften hedefe ulaşmaya kadar hangi aşamalardan geçtiğini öğrenmek.
