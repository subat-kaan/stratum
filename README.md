# Stratum

**Uydu Tabanlı Anomali Tespit Platformu**

Stratum; gerçek uydu API'leri (NASA EONET, USGS, NASA GIBS, NASA FIRMS, OpenStreetMap) ile saha sensörlerinden gelen termal, basınç, gaz ve akustik verileri yapay zekâ ile birleştirerek **boru hattı patlaması, izinsiz hareket, vejetasyon kaybı ve termal anomalileri** gerçek zamanlı tespit eden bir B2B SaaS demosudur.

---

## Özellikler

- Giriş sayfası ve oturum yönetimi (24 saat localStorage)
- Gerçek açık veri entegrasyonu — anahtar gerektirmez: USGS Earthquake, NASA EONET v3, Open-Meteo, OpenStreetMap Overpass
- NASA WorldView Snapshots API üzerinden gerçek uydu görüntüleri (MODIS Terra TrueColor + VIIRS Termal)
- Server-Sent Events akışı: KPI, sensör ve alarmlar 1 saniyede bir güncellenir
- AI sohbet akışı (streaming), Vision LLM ile uydu görseli analizi
- Komuta merkezi, canlı olaylar, AI operasyon, raporlar, veri merkezi, kategoriler ve abonelik sayfaları
- 3 abonelik paketi: **Relax** (günde 1 veri), **Kontrol Sahibi** (8 saatte 1 veri), **Özel Paket** (iletişim formu)
- PDF rapor + CSV export (boru hattı, alarm, canlı olaylar)
- OpenRouter ile cloud LLM veya NVIDIA BREV / Ollama / vLLM ile local LLM desteği

---

## Veri Kaynakları

| Kaynak | Anahtar | Kullanım |
|--------|---------|----------|
| USGS Earthquake | Gerekmez | Son 48 saatin M≥3.5 depremleri |
| NASA EONET v3 | Gerekmez | Yangın, sel, fırtına, volkan olayları |
| NASA WVS Snapshots | Gerekmez | Türkiye uydu + termal görüntüleri |
| Open-Meteo | Gerekmez | Anlık hava durumu |
| OpenStreetMap Overpass | Gerekmez | Boru hatları, enerji altyapısı |
| NASA FIRMS | Opsiyonel | Aktif yangın tespiti (VIIRS) |
| OpenRouter | Gerekli | AI sohbet + vision (Gemini / GPT-4 / Claude) |

---

## Hızlı Başlangıç

> Gereksinimler: **Python 3.10+** ve modern bir tarayıcı.

### 1. Repo'yu indir

```bash
git clone https://github.com/subat-kaan/stratum.git
cd stratum
```

### 2. Backend kurulumu

**Windows (PowerShell):**

```powershell
cd backend
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
```

**macOS / Linux:**

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. API anahtarını ekle

`backend/.env.example` dosyasını kopyala ve `.env` olarak adlandır:

```bash
# Windows
copy .env.example .env
# macOS / Linux
cp .env.example .env
```

`.env` içindeki `OPENROUTER_API_KEY=` satırına anahtarını yapıştır. Anahtarı buradan alabilirsin: https://openrouter.ai/keys

> **Önemli:** `=` işaretinden sonra **boşluk bırakma**.
>
> ❌ `OPENROUTER_API_KEY= sk-or-v1-...`
> ✅ `OPENROUTER_API_KEY=sk-or-v1-...`

### 4. Sunucuyu çalıştır

```bash
python -m uvicorn main:app --reload --port 8000
```

### 5. Tarayıcıdan aç

```
http://localhost:8000
```

Otomatik olarak giriş sayfasına yönlendirir. Herhangi bir e-posta/şifre yeterli, ya da **"Hızlı demo girişi"** linkine tıkla.

---

## Önerilen LLM Modelleri

`.env` içinde `OPENROUTER_TEXT_MODEL` ve `OPENROUTER_VISION_MODEL` değerlerini ihtiyacına göre değiştir:

| Model | Maliyet | Yorum |
|-------|---------|-------|
| `google/gemini-2.0-flash-001` | Çok düşük | Hızlı, Türkçe iyi, vision destekli — **önerilen** |
| `openai/gpt-4o-mini` | Düşük | Stabil ve rate-limit sorunu yok |
| `meta-llama/llama-3.3-70b-instruct` | Düşük | Open-source, güçlü |
| `anthropic/claude-3.5-haiku` | Orta | Detaylı reasoning |

Ücretsiz `:free` modelleri (örn. `google/gemini-2.0-flash-exp:free`) demo için yeterlidir; ancak upstream rate-limit yiyebilir.

---

## Local LLM (Opsiyonel — NVIDIA BREV / Ollama / vLLM)

Eğer kendi makinende veya bulut sunucunda OpenAI uyumlu LLM çalıştırıyorsan `.env` dosyasında:

```env
LLM_BACKEND=local
LOCAL_LLM_BASE_URL=http://localhost:11434/v1
LOCAL_LLM_MODEL=llama3.1:8b-instruct-q4_K_M
LOCAL_LLM_API_KEY=ollama
```

Detaylı kurulum için `backend/LOCAL_LLM.md` dosyasına bak.

---

## Demo Senaryosu (5 dakika)

1. **Giriş** — Herhangi bir e-posta/şifre veya "Hızlı demo girişi"
2. **Komuta Merkezi** — Üst ticker'da KPI'lar akıyor, sağda kritik alarmlar
3. **Canlı Olaylar** — USGS depremlerini, NASA EONET olaylarını, OSM boru hatlarını aynı harita üzerinde gör
4. **AI Operasyon** — Uydu görüntüsü kartlarına tıkla → Vision LLM Türkiye'nin termal/aerosol/yangın görüntülerini analiz eder
5. **AI Sohbet** — "Mersin hattındaki son anomalileri özetle" yaz, cevap token-token akar
6. **Raporlar** — PDF rapor çıkar veya CSV indir
7. **Abonelikler** — 3 paketi karşılaştır, "Özel Paket" iletişim formunu doldur

---

## API Uç Noktaları

| Metot | Yol | Açıklama |
|-------|-----|----------|
| GET | `/api/health` | Sunucu + entegrasyon durumu |
| GET | `/api/kpi` | Anlık KPI'lar |
| GET | `/api/regions`, `/api/pipelines`, `/api/sensors`, `/api/alerts` | Statik mock veri |
| GET | `/api/live/earthquakes` | USGS gerçek deprem |
| GET | `/api/live/events` | NASA EONET aktif olaylar |
| GET | `/api/live/fires` | NASA FIRMS yangın |
| GET | `/api/live/weather` | Open-Meteo hava durumu |
| GET | `/api/live/anomalies` | Tüm kaynakların birleşik akışı |
| GET | `/api/live/pipelines`, `/api/live/power-lines`, `/api/live/power-plants`, `/api/live/substations` | OSM Overpass |
| GET | `/api/samples` | NASA uydu örnek görüntüleri |
| POST | `/api/anomaly/scan` | Bölge bazlı gerçek + AI tarama |
| POST | `/api/ai/chat` | OpenRouter sohbet (canlı context enjekteli) |
| POST | `/api/ai/chat/stream` | Streaming sohbet (SSE) |
| POST | `/api/ai/vision`, `/api/ai/vision-upload`, `/api/ai/vision/sample` | Vision LLM |
| GET | `/api/stream/tick` | Server-Sent Events: KPI + sensör + alarm |

---

## Mimari

```
              ┌─────────────────────┐
              │  Tarayıcı (SPA)     │
              │  Leaflet · Chart.js │
              │  Streaming SSE      │
              └──────────▲──────────┘
                         │ HTTP + SSE
              ┌──────────┴──────────┐
              │  FastAPI Backend    │
              │  Async + TTL Cache  │
              └─────┬───────┬───────┘
                    │       │
   ┌────────────────┘       └────────────────┐
   ▼                                         ▼
┌───────────────────┐               ┌─────────────────────┐
│ Açık Veri API'leri │              │  LLM Sağlayıcı      │
│ USGS · NASA EONET  │              │  OpenRouter (cloud) │
│ NASA WVS · FIRMS   │              │  veya BREV / Ollama │
│ Open-Meteo · OSM   │              │  (yerel, opsiyonel) │
└───────────────────┘               └─────────────────────┘
```

---

## Proje Yapısı

```
stratum/
├── backend/
│   ├── main.py              # FastAPI uygulaması (tüm endpoint'ler)
│   ├── live_sources.py      # USGS, NASA, OSM, Open-Meteo adaptörleri
│   ├── requirements.txt
│   ├── .env.example
│   ├── LOCAL_LLM.md         # Local LLM kurulum rehberi
│   └── data/                # Mock veriler (regions, pipelines, sensors, alerts)
├── frontend/
│   ├── index.html           # Tek sayfa uygulama (SPA)
│   ├── login.html
│   ├── css/style.css
│   └── js/
│       ├── app.js           # Sayfa yönlendirme + state
│       ├── data-client.js   # Backend istemcisi
│       ├── ai.js            # AI sohbet + vision UI
│       ├── charts.js        # Chart.js grafikler
│       ├── map.js           # Leaflet harita
│       └── live-map.js      # Canlı olaylar haritası
├── .gitignore
└── README.md
```

---

## Sorun Giderme

**`uvicorn` komutu bulunamadı**
Sanal ortamı aktifleştirmedin. Önce `venv\Scripts\activate` (Windows) veya `source venv/bin/activate` çalıştır.

**`ModuleNotFoundError: No module named 'fastapi'`**
`pip install -r requirements.txt` çalıştırılmamış. Yeniden dene.

**AI cevap vermiyor, `429 rate-limit` hatası**
Free model kotası dolmuş. `.env` içinde modeli paralı versiyona çevir (örn. `google/gemini-2.0-flash-001`).

**Vision modeli `400` veya `404` hatası**
NASA görüntüsü o tarih için işlenmemiş olabilir. Backend otomatik 2/3/5/7/10 gün geri deneyecek şekilde fallback yapıyor — birkaç saniye bekle.

**Frontend 8000 dışında bir portta açılıyorsa (5500, 5173 vb.)**
`data-client.js` otomatik olarak backend'i `localhost:8000`'e yönlendirir, ek ayar gerekmez.

---

## Geliştirme Ekibi

- **subat-kaan** — [github.com/subat-kaan](https://github.com/subat-kaan)

---

## Lisans

Demo amaçlı geliştirilmiştir. Üçüncü taraf API'ler kendi kullanım koşullarına tabidir (NASA, USGS, Open-Meteo, OpenStreetMap, OpenRouter).
