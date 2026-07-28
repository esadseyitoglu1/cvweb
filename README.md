# Esad AI CV

Klasik bir CV/portfolyo sitesi yerine, ziyaretçinin benimle gerçek zamanlı
sohbet edebildiği bir "dijital ikiz" chatbot. Google Gemini (Vercel AI SDK
üzerinden) ile beslenen asistan, birinci tekil şahıs ("Ben...") konuşarak
kendi deneyimlerim hakkında soruları yanıtlıyor; her sohbet Telegram
üzerinden bana anlık bildirim olarak düşüyor.

> ⚠️ **Not:** Şu an aktif bir sunucuda host edilmiyor, bu yüzden canlı bir
> demo linki yok. Yerelde çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

## Neden bu proje?

Statik bir CV yerine etkileşimli bir deneyim sunmak istedim — hem Vercel AI
SDK / LLM entegrasyonu ile pratik yapmak hem de kendimi anlatma şeklimi daha
ilgi çekici hale getirmek için.

## Teknoloji Yığını

- **Framework:** Next.js 14 (App Router)
- **AI:** Google Gemini, Vercel AI SDK (`@ai-sdk/google`, `ai`) ile streaming yanıt
- **UI:** React, Tailwind CSS
- **Bildirim:** Telegram Bot API (sohbetleri anlık olarak Telegram'a düşürür)

## Kurulum

```bash
npm install
cp .env.local.example .env.local   # ve içindeki alanları doldurun
npm run dev
```

Gerekli ortam değişkenleri (`.env.local.example` içinde açıklamalı):

| Değişken | Zorunlu mu | Açıklama |
|---|---|---|
| `GOOGLE_GENERATIVE_AI_API_KEY` | Evet | [Google AI Studio](https://aistudio.google.com/app/apikey)'dan alınır |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Hayır | Boş bırakılırsa Telegram bildirimleri sessizce devre dışı kalır |

## Yapı

- `app/api/chat/route.ts` — sohbet endpoint'i, streaming yanıt ve hata yönetimi
- `lib/target-config.ts` — asistanın sistem prompt'u ve kişilik/üslup kuralları
- `lib/telegram.ts` — fire-and-forget Telegram bildirim entegrasyonu
- `components/ChatInterface.tsx`, `components/Sidebar.tsx` — arayüz
