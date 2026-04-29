# 🎓 EduBot — NestJS Telegram Ta'lim Boti

Ustoz-Student muloqot tizimi va matematika mashqlari bilan to'liq Telegram bot.

---

## 📦 O'rnatish

### 1. Node.js o'rnating
```bash
# Node.js 18+ kerak
node --version
```

### 2. Loyihani yuklab oling va paketlarni o'rnating
```bash
cd telegram-edu-bot
npm install
```

### 3. `.env` faylini yarating
```bash
cp .env.example .env
```

`.env` faylini oching va to'ldiring:
```env
TELEGRAM_BOT_TOKEN=7123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxx
TEACHER_IDS=123456789
```

### 4. Bot tokenini oling
1. Telegram'da **@BotFather** ga yozing
2. `/newbot` buyrug'ini bering
3. Botga nom bering (masalan: `EduBot`)
4. Username bering (masalan: `my_edu_bot`)
5. Olingan tokenni `.env` ga kiriting

### 5. Ustoz ID sini aniqlang
1. **@userinfobot** ga `/start` yuboring
2. Ko'rsatilgan ID ni `TEACHER_IDS=` ga kiriting
3. Bir nechta ustoz bo'lsa: `TEACHER_IDS=111111,222222`

### 6. Botni ishga tushiring
```bash
# Development rejimida
npm run start:dev

# Production
npm run build
npm run start:prod
```

---

## 🤖 Bot Funksiyalari

### 👨‍🎓 Student uchun buyruqlar

| Buyruq | Vazifasi |
|--------|----------|
| `/start` | Botni ishga tushirish |
| `/math` | Matematika mashqlari (4 blok) |
| `/ask` | Ustozga savol/xabar yuborish |
| `/progress` | O'z natijalarini ko'rish |
| `/cancel` | Amalni bekor qilish |
| `/help` | Yordam |

### 👨‍🏫 Ustoz uchun buyruqlar

| Buyruq | Vazifasi |
|--------|----------|
| `/students` | Barcha studentlar ro'yxati |
| `/reply [ID] [xabar]` | Studentga matn javob |
| `/cancel` | Javob berishni bekor qilish |

---

## 🧮 Matematika Bloklari

```
Blok 1 ➕  — Qo'shish va Ayirish      (10 masala)
Blok 2 ✖️  — Ko'paytirish             (10 masala)
Blok 3 ➗  — Bo'lish                  (10 masala)
Blok 4 🧮  — Aralash Masalalar        (10 masala)
```

**Blok tugagach:**
- ⭐ Natija va baho ko'rsatiladi
- 🔄 Blokni qaytadan ishlash mumkin
- ➡️ Keyingi blokka o'tish taklif qilinadi

**Baholash:**
- 90%+ → ⭐⭐⭐⭐⭐ Ajoyib!
- 80%+ → ⭐⭐⭐⭐ Zo'r!
- 70%+ → ⭐⭐⭐ Yaxshi
- 50%+ → ⭐⭐ Harakat qiling
- <50% → ⭐ Ko'proq mashq kerak

---

## 📨 Xabar Tizimi

### Student → Ustoz
1. Student `/ask` bosadi
2. Xabar yozadi (matn, rasm, video, ovoz — barchasi)
3. Barcha ustozlarga xabar ketadi:
   - 👤 Kim yozgani ko'rsatiladi
   - 🆔 Student ID si
   - ⏰ Vaqt
   - ↩️ "Javob berish" tugmasi

### Ustoz → Student (2 usul)
**Usul 1 — Tugma orqali:**
1. Ustoz "Javob berish" tugmasini bosadi
2. Xabar yozadi (har qanday format)
3. Faqat shu studentga ketadi

**Usul 2 — Buyruq orqali:**
```
/reply 123456789 Salom! Savolingizga javob...
```

---

## 📁 Loyiha Strukturasi

```
telegram-edu-bot/
├── src/
│   ├── main.ts                    # Kirish nuqtasi
│   ├── app.module.ts              # Asosiy modul
│   ├── telegram/
│   │   └── bot.update.ts          # Barcha bot handlerlari
│   ├── math/
│   │   ├── math.service.ts        # Matematika xizmati
│   │   └── math-problems.data.ts  # Masalalar ma'lumotlari
│   └── database/
│       └── storage.service.ts     # Foydalanuvchi holati
├── .env.example                   # Muhit o'zgaruvchilari namunasi
├── package.json
├── tsconfig.json
└── nest-cli.json
```

---

## 🚀 Production uchun

### Redis bilan (tavsiya etiladi)
`StorageService` ni Redis ga o'zgartirish uchun:
```bash
npm install @nestjs/cache-manager cache-manager ioredis
```

### Database (PostgreSQL)
```bash
npm install @nestjs/typeorm typeorm pg
```

### PM2 bilan ishlatish
```bash
npm install -g pm2
npm run build
pm2 start dist/main.js --name edubot
pm2 save
```

---

## ❓ Muammolar

**Bot javob bermayapti?**
- `.env` dagi token to'g'riligini tekshiring
- Bot faolligini `@BotFather` da tekshiring

**Ustoz xabar olmayapti?**
- `TEACHER_IDS` dagi ID to'g'riligini tekshiring
- `@userinfobot` orqali IDni qayta tekshiring

**"Bot blocked by user" xatosi?**
- Student botni bloklagan, ular o'zlari boshlashi kerak

---

Made with ❤️ — NestJS + Telegraf
