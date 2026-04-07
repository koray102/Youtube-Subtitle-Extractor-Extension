# YouTube Subtitle Extractor — Chrome Extension

## Proje Özeti

Açık olan bir YouTube videosundaki tüm altyazıları (subtitle/caption) tek tıkla düz metne dönüştüren, ardından video başlığıyla otomatik adlandırılmış bir `.txt` dosyası olarak masaüstüne kaydeden bir Chrome uzantısı geliştir.

---

## Teknik Mimari

### Dosya Yapısı

```
youtube-subtitle-extractor/
├── manifest.json
├── popup.html
├── popup.js
├── content.js
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

---

## manifest.json

- Manifest Version: **3**
- Name: `YouTube Subtitle Extractor`
- Version: `1.0.0`
- Description: `YouTube videolarındaki altyazıları tek tıkla .txt dosyasına dönüştür`
- **Permissions:**
  - `activeTab`
  - `scripting`
  - `downloads`
- **Host Permissions:**
  - `https://www.youtube.com/*`
- `action` alanında `popup.html` tanımlanmalı
- `content_scripts` tanımlanmamalı — content script `popup.js` tarafından programatik olarak inject edilmeli

---

## Çalışma Akışı (Flow)

```
[Kullanıcı popup'ı açar]
        ↓
["Metne Dönüştür" butonuna basar]
        ↓
[popup.js → chrome.scripting.executeScript ile content.js'i aktif tab'a inject eder]
        ↓
[content.js → window.ytInitialPlayerResponse üzerinden video bilgisini okur]
        ↓
[Video başlığını ve kullanılabilir subtitle track listesini çeker]
        ↓
[Öncelik sırası: Türkçe → İngilizce → İlk bulunan track]
        ↓
[Seçilen track'in XML/JSON3 formatındaki URL'sine fetch isteği atar]
        ↓
[Altyazı verisi parse edilir, timestamp'ler temizlenir, düz metin elde edilir]
        ↓
[Sonuç popup.js'e döndürülür (chrome.runtime.sendMessage veya return value)]
        ↓
[popup.js → chrome.downloads.download() ile masaüstüne .txt olarak kaydeder]
        ↓
[Popup'ta başarı/hata mesajı gösterilir]
```

---

## content.js — Detaylı Mantık

### 1. Video Bilgisini Alma

`window.ytInitialPlayerResponse` objesinden şu bilgiler okunur:

```js
const playerResponse = window.ytInitialPlayerResponse;
const videoTitle = playerResponse.videoDetails.title;
const captionTracks = playerResponse.captions
  ?.playerCaptionsTracklistRenderer
  ?.captionTracks;
```

Eğer `captionTracks` yoksa veya boşsa → hata mesajı döndür: `"Bu videoda altyazı bulunamadı."`

### 2. Track Seçimi (Öncelik Sırası)

```
1. languageCode === "tr"  (Türkçe)
2. languageCode === "en"  (İngilizce)
3. captionTracks[0]       (İlk bulunan)
```

### 3. Altyazı Fetch & Parse

Seçilen track'in `baseUrl` değerini al. URL'nin sonuna `&fmt=json3` parametresini ekle ve `fetch()` ile çek.

**JSON3 formatı parse:**
```js
const json = await response.json();
const lines = json.events
  .filter(e => e.segs)
  .map(e => e.segs.map(s => s.utf8).join(""))
  .filter(line => line.trim() !== "");
const fullText = lines.join(" ").replace(/\s+/g, " ").trim();
```

> **Not:** Eğer JSON3 çalışmazsa, `baseUrl`'e `&fmt=srv3` veya `&fmt=vtt` ile fallback dene. VTT formatı için timestamp satırlarını (`-->` içeren) ve boş satırları regex ile temizle.

### 4. Return Değeri

```js
return {
  success: true,
  title: videoTitle,       // Ham video başlığı
  text: fullText,          // Düz metin altyazı içeriği
  language: track.languageCode
};
```

Hata durumunda:
```js
return { success: false, error: "Hata mesajı" };
```

---

## popup.js — İndirme & UI Mantığı

### Dosya Adı Temizleme

Video başlığını güvenli bir dosya adına çevir:

```js
function sanitizeFilename(title) {
  return title
    .replace(/[<>:"/\\|?*]/g, "")  // Yasak karakterleri sil
    .replace(/\s+/g, "_")           // Boşlukları alt çizgiyle değiştir
    .substring(0, 100);             // Max 100 karakter
}
```

### İndirme

```js
const filename = sanitizeFilename(result.title) + ".txt";
const blob = new Blob([result.text], { type: "text/plain;charset=utf-8" });
const url = URL.createObjectURL(blob);

chrome.downloads.download({
  url: url,
  filename: filename,
  saveAs: false,           // Doğrudan masaüstüne indir, dialog açma
  conflictAction: "uniquify"
});
```

> **Not:** Chrome'da masaüstüne doğrudan indirmek için kullanıcının Chrome indirme ayarlarında varsayılan konumun masaüstü olması gerekir. Bunu popup'ta küçük bir not olarak belirt.

---

## popup.html — UI Tasarımı

Sade, temiz bir popup tasarımı:

- **Boyut:** 320×200px
- **Başlık:** "🎬 Subtitle Extractor"
- **Ana buton:** "Metne Dönüştür" (büyük, belirgin)
- **Durum alanı:** Butonun altında; işlem sırasında "⏳ Altyazılar çekiliyor...", başarıda "✅ Kaydedildi: [dosya_adı].txt", hata durumunda "❌ [hata mesajı]" göster
- **Küçük not:** Sayfanın altında gri küçük yazıyla "İndirmeler Chrome'un varsayılan klasörüne kaydedilir"
- YouTube'un kırmızı/koyu renk paleti veya nötr koyu tema kullanılabilir

---

## Edge Case'ler & Hata Yönetimi

| Durum | Beklenen Davranış |
|---|---|
| Kullanıcı YouTube'da değil | "Lütfen bir YouTube videosunda olun." mesajı |
| Video yüklenmiş ama altyazı yok | "Bu videoda altyazı bulunamadı." mesajı |
| `ytInitialPlayerResponse` mevcut değil | "Sayfa henüz yüklenmedi, tekrar deneyin." mesajı |
| Fetch başarısız (CORS, ağ hatası) | "Altyazı verisi çekilemedi: [hata]" mesajı |
| Çok uzun video başlığı | Dosya adı 100 karakterde kesilir |

---

## Önemli Teknik Notlar

1. **`ytInitialPlayerResponse`** YouTube sayfası her yüklendiğinde `window` nesnesine atanır. Content script inject edildiğinde bu değer okunabilir durumdadır.

2. **CORS:** Altyazı URL'leri (`*.youtube.com` ve `*.googlevideo.com`) doğrudan content script içinden `fetch()` ile çekilebilir çünkü istek YouTube sayfası bağlamında yapılır.

3. **Manifest V3'te `executeScript`:** `popup.js` içinden:
   ```js
   const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
   const results = await chrome.scripting.executeScript({
     target: { tabId: tab.id },
     func: extractSubtitles,   // content.js'deki fonksiyon inline tanımlanabilir
   });
   const result = results[0].result;
   ```

4. **Otomatik altyazılar (auto-generated):** `captionTracks` içinde `kind === "asr"` olan track'ler YouTube'un otomatik ürettiği altyazılardır. Bunlar da geçerli kabul edilmeli; eğer hem manuel hem otomatik varsa manuel olana öncelik ver.

---

## Kurulum Talimatı (README için)

1. Bu repoyu indir veya klonla
2. Chrome'da `chrome://extensions` adresine git
3. Sağ üstten **"Geliştirici modu"**nu aç
4. **"Paketlenmemiş öğe yükle"** butonuna tıkla
5. `youtube-subtitle-extractor/` klasörünü seç
6. Herhangi bir YouTube videosuna git, uzantı ikonuna tıkla ve **"Metne Dönüştür"** butonuna bas

---

## Özet

Bu proje bir Manifest V3 Chrome uzantısıdır. Tek bir YouTube sekmesinde çalışır, harici API veya sunucu gerektirmez, tamamen istemci tarafında çalışır. Kod sade ve bakımı kolay tutulmalı; tek dosya tek sorumluluk prensibiyle yazılmalıdır.
