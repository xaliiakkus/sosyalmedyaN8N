# Sosyal Medya N8N Otomasyon Şeması

Bu şema aşağıdaki hesapları **tek bir N8N workflow** ile yönetmenizi sağlar.  
**AI + Haber** sürümü: Dünya haberleri alınır → yapay zeka dikkat çekici metin üretir → tüm platformlara anlık paylaşılır.

- **X (Twitter)** hesabı
- **Instagram** hesabı
- **Facebook** hesabı
- **Telegram** hesabı
- **WhatsApp** hesabı

---

## 🤖 AI + Haber Akışı (sosyal-medya-yonetim-workflow.json)

1. **Trigger** → **Haberleri Al (GNews)** — Dünya manşetleri (Türkçe, 10 haber).
2. **Code** — Haberleri özetle, ilk haberin görsel URL’sini al.
3. **AI (OpenAI)** — Dikkat çekici, kısa paylaşım metni (Türkçe, hashtag, emoji, ~280 karakter).
4. **Merge + Set** — Metin + medya URL’yi tek öğede topla.
5. **X, Instagram, Facebook, Telegram, WhatsApp** — Aynı anda paylaşım.

**Gerekli:** GNews API key (gnews.io), OpenAI API key.

---

## Genel Akış Şeması (Mermaid)

```mermaid
flowchart LR
    subgraph Giriş
        A[Manuel / Zamanlayıcı / Webhook]
    end
    
    subgraph İşleme
        B[İçerik Hazırlama]
        C[Medya & Metin]
    end
    
    subgraph Yayın
        D[X]
        E[Instagram]
        F[Facebook]
        G[Telegram]
        H[WhatsApp]
    end
    
    A --> B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
```

---

## Detaylı Workflow Yapısı

### 1. Tetikleyici (Trigger)

| Tetikleyici      | Kullanım                          |
|------------------|------------------------------------|
| **Schedule**     | Belirli saatte otomatik paylaşım   |
| **Webhook**      | Dış uygulama/API’den tetikleme     |
| **Manual**       | N8N arayüzünden tek tıkla çalıştırma |

### 2. İçerik Hazırlama

- **Set** veya **Code** node: Metin, hashtag, link
- **Google Drive / Dropbox** veya **HTTP Request**: Görsel/video URL’si
- İsteğe bağlı: **AI (OpenAI vb.)** ile metin üretimi

### 3. Platform Nodları (N8N’de kullanacağınız node’lar)

| Platform   | N8N node / entegrasyon        | Not |
|-----------|-------------------------------|-----|
| **X**     | X (Twitter) node              | OAuth 2.0, API v2 |
| **Instagram** | Instagram node / Meta Graph API | İş/Creator hesabı gerekebilir |
| **Facebook**  | Facebook node / Meta Graph API  | Sayfa veya grup |
| **Telegram**  | Telegram node                  | Bot token veya kullanıcı |
| **WhatsApp**  | WhatsApp Business API node     | Resmi API veya Cloud API |

### 4. Hata Yönetimi ve Bildirim

- **IF** node: Başarı / hata ayrımı
- **Telegram** veya **Slack**: Hata/özet bildirimi
- **Stop and Error** (gerekirse): Kritik hatalarda durdurma

---

## Örnek Node Sırası (Tek Paylaşım → Tüm Platformlar)

```
[Trigger: Schedule/Webhook/Manual]
    ↓
[Set: metin, medyaURL, platformList]
    ↓
[Split Out] (veya ayrı branch’ler)
    ├→ [X - Create Tweet]
    ├→ [Instagram - Create Post]  
    ├→ [Facebook - Create Post]
    ├→ [Telegram - Send Message]
    └→ [WhatsApp - Send Message]
    ↓
[Merge] → [Bildirim: "Paylaşım tamamlandı"]
```

---

## Kurulum Adımları (Özet)

1. **N8N** kurulumu (Docker veya npm).
2. Her platform için **credential** ekleme (X, Meta, Telegram, WhatsApp).
3. Yukarıdaki akışa uygun **workflow** oluşturma.
4. **Schedule** veya **Webhook** ile tetikleyici ayarlama.
5. Test için **Execute Workflow** ile deneme.

---

## Dosya Yapısı Önerisi

```
sosyalmedyaN8N/
├── N8n.md                 ← Bu şema
├── workflows/             ← N8N JSON export’ları (opsiyonel)
│   └── sosyal-medya-paylasim.json
└── docs/                  ← Platform notları (opsiyonel)
    └── credentials.md
```

Bu şemayı N8N’de **yeni workflow** açıp adım adım node ekleyerek uygulayabilirsiniz. İsterseniz bir sonraki adımda tek bir platform için (ör. sadece X + Telegram) örnek JSON workflow da çıkarabiliriz.
