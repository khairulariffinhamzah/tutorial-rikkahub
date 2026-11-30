# 🌸 RikkaHub Quest — Tutorial Interaktif

Tutorial **quickstart RikkaHub 2026** dalam Bahasa Melayu, bergaya gamifikasi (XP, tahap, lencana, nyawa kuiz), berasaskan [`docs.rikka-ai.com/quickstart`](https://docs.rikka-ai.com/quickstart).

**Live demo:** https://khairulariffinhamzah.github.io/tutorial-rikkahub/

## Ciri

- HUD XP + tahap + lencana mini (disimpan dalam `localStorage`)
- Peta 7 misi + bonus + kuiz akhir (6 soalan, 3 nyawa 💎)
- Tab simulator: OpenAI / Gemini / Claude + toggle **Use Responses API**
- Mock skrin: Provider Settings, Models, Chat streaming
- **Slot gambar kosong** — anda screenshot dari app, then tampal di sini
- Mini-quiz dalam Misi 3 + FAQ 7 item
- Responsif (telefon & desktop), smooth scroll, toast notifikasi

## 📸 Cara letak screenshot anda

1. Screenshot dari app RikkaHub di phone anda.
2. Save ke folder [`img/`](img/) dengan nama berikut:

| Fail | Slot dalam tutorial |
|---|---|
| `img/0a-logo.png` | Logo / poster app |
| `img/0b-home.png` | Skrin home app |
| `img/1a-download.png` | Halaman download |
| `img/2a-gear.png` | Sidebar + gear |
| `img/2b-providers.png` | Skrin Provider Settings |
| `img/3a-apikey.png` | Medan API Key + Save |
| `img/4a-models.png` | Senarai model auto-fetch |
| `img/5a-default.png` | Default Models & Prompts |
| `img/6a-chat.png` | Skrin chat + streaming |
| `img/6b-selector.png` | Model selector bawah kiri |

3. Dalam `index.html`, cari blok ini:

```html
<div class="slot">
  <span class="ic">📸</span><b>Slot gambar 2b</b><span>Skrin Provider Settings</span>
</div>
```

4. Gantikan dengan:

```html
<div class="slot">
  <img src="img/2b-providers.png" alt="Skrin Provider Settings dalam RikkaHub">
  <b>Provider Settings</b><span>Screenshot sendiri ✅</span>
</div>
```

CSS `.slot img` dah sediakan — gambar auto-responsive, border radius, dan tooltip caption. Tak perlu edit style.

> 💡 Boleh also guna gambar dari docs lama kalau belum screenshot: `https://docs.rikka-ai.com/assets/provider.png` (dan `setting.png`, `chat.png`, `chat_img.png`).

## Sumber kandungan

- Quickstart rasmi: https://docs.rikka-ai.com/quickstart
- Repo docs: https://github.com/rikkahub/docs (`quickstart.mdx`)
- Repo app: https://github.com/rikkahub/rikkahub

Dibina dengan gaya dari repo `misi-gamifikasi` (HUD + lencana + kuiz).
