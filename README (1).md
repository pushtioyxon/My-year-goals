# 🎯 Ideal Yil 2027 — Telegram Mini App

To‘g‘ri maqsad qo‘yish, rejalashtirish va intizom shakllantirish uchun Telegram ichida ishlaydigan veb-ilova.
"Ideal Yil" bepul darsi asosida tayyorlangan. © Davronbek Turdiev

---

## 📁 Fayllar

| Fayl | Nima uchun |
|---|---|
| `index.html` | Butun sayt (HTML + CSS + JS bitta faylda). Shuni hostingga joylaysiz |
| `Ideal Yil 2027 - Checklist.docx` | Chop etiladigan maqsad checklisti, maqsadni bo‘lish varaqlari va oylik odatlar trekeri |
| `Ideal Yil 2027 - Kundalik.docx` | Chop etiladigan 1 haftalik kundalik (7 kun + haftalik tahlil) |
| `README.md` | Shu yo‘riqnoma |

---

## ✨ Imkoniyatlar

Ilovaning pastki menyusida 3 ta bo‘lim bor.

### 1. 🗺️ Yo‘l xaritasi — 7 qadam
1. **Keshni bo‘shatish** — 20 daqiqalik taymer bilan barcha maqsadlarni stikerlarga yozish (tavsiya: 40–50 ta). Tayyor g‘oyalarni ham bosib qo‘shsa bo‘ladi.
2. **Baffet qoidasi** — eng muhim 3–4 tasini tanlash, qolganini unutish. 4 tadan ortig‘ini tanlab bo‘lmaydi.
3. **Dedlaynlarni aniqlash** — har bir maqsadga sana qo‘yish. Sahifada "Achievable" qoidasi eslatib turiladi.
4. **Maqsadni bo‘lish** — maqsad → oraliq maqsadlar → lokal topshiriqlar (daraxt ko‘rinishida).
5. **Lokal topshiriqlar** — har bir oraliq maqsad daftar varag‘i ko‘rinishida, topshiriqlar belgilanadi.
6. **Intizomning 5 darajasi** — foydalanuvchi o‘z darajasini tanlaydi va keyingi qadam bo‘yicha maslahat oladi.
7. **Miyamiz tizimlari** — MAT, MBT va MDT haqida qisqa tushuntirish hamda amaliy maslahatlar.

### 2. ✅ Checklist
- Kunlik odatlar ro‘yxati (7 ta tayyor odat bor, ularni tahrirlash va yangisini qo‘shish mumkin)
- Bajarilish foizi va oxirgi 7 kun grafigi
- 🔥 Ketma-ket 100% bajarilgan kunlar soni
- Rejadagi bajarilmagan lokal topshiriqlar shu yerning o‘zida chiqadi

### 3. 📔 Kundalik
- Har kun uchun alohida sahifa: kayfiyat, 3 ta asosiy ish, maqsad sari qadam, minnatdorchilik, xulosa, intizom darajasi, ertangi eng muhim ish
- Yozilgan narsa avtomatik saqlanadi
- Oldingi kunlarni ochib ko‘rish mumkin

---

## 🚀 Ishga tushirish

### 1-qadam. Saytni hostingga joylash
Telegram Mini App faqat **HTTPS** manzil bilan ishlaydi. Quyidagi bepul variantlardan birini tanlang:

**Netlify (eng oson):**
1. [app.netlify.com/drop](https://app.netlify.com/drop) sahifasini oching.
2. `index.html` joylashgan papkani sahifaga sudrab tashlang.
3. `https://....netlify.app` ko‘rinishidagi havolani oling.

**GitHub Pages:**
1. Yangi repozitoriy oching va `index.html` ni yuklang.
2. **Settings → Pages → Branch: main** ni tanlab saqlang.
3. Havola: `https://username.github.io/repo-nomi/`

**Vercel:** [vercel.com](https://vercel.com) → New Project → papkani yuklang.

### 2-qadam. Botga ulash (@BotFather)

**A) Menyu tugmasi orqali (kod yozmasdan):**
1. @BotFather → `/mybots` → botingizni tanlang
2. **Bot Settings → Menu Button → Configure menu button**
3. Sayt havolasini yuboring, keyin tugma nomini yozing (masalan: `Ideal Yil 2027`)

**B) Alohida Mini App sifatida:**
1. @BotFather → `/newapp` → botingizni tanlang
2. Nom, tavsif, rasm (640×360) va sayt havolasini yuboring
3. Ilova `t.me/botingiz/ilovanomi` havolasi orqali ochiladi

### 3-qadam (ixtiyoriy). `/start` bosilganda tugma chiqarish

Python + aiogram 3 bilan yozilgan namuna:

```bash
pip install aiogram
```

```python
import asyncio, os
from aiogram import Bot, Dispatcher
from aiogram.filters import CommandStart
from aiogram.types import Message, InlineKeyboardMarkup, InlineKeyboardButton, WebAppInfo

TOKEN = os.getenv("BOT_TOKEN")                      # tokenni kodga yozmang
URL = "https://sizning-saytingiz.netlify.app"       # 1-qadamdagi havola

dp = Dispatcher()

@dp.message(CommandStart())
async def start(m: Message):
    kb = InlineKeyboardMarkup(inline_keyboard=[[
        InlineKeyboardButton(text="🎯 Ideal Yil 2027 ni ochish", web_app=WebAppInfo(url=URL))
    ]])
    await m.answer(
        "Assalomu alaykum! 👋\n\n2027-yilni ideal yilga aylantiramiz: "
        "maqsad qo‘yamiz, reja tuzamiz va intizom shakllantiramiz.",
        reply_markup=kb,
    )

async def main():
    await dp.start_polling(Bot(TOKEN))

asyncio.run(main())
```

Ishga tushirish:
```bash
BOT_TOKEN=123456:ABC... python bot.py
```

---

## 💾 Ma’lumotlar qayerda saqlanadi

- **Telefonning o‘zida** (`localStorage`) — internet bo‘lmasa ham ishlaydi.
- **Telegram CloudStorage** — Telegram ichida ochilganda ma’lumotlar foydalanuvchining Telegram akkauntiga ham saqlanadi. Shuning uchun boshqa telefon yoki kompyuterdan kirganda ham ular chiqadi.
- Server va baza kerak emas. Har bir foydalanuvchining ma’lumoti faqat o‘ziga ko‘rinadi.

> ⚠️ Sayt oddiy brauzerda ochilsa, ma’lumot faqat o‘sha brauzerda saqlanadi.

**Muhim:** brauzer ma’lumotni har bir **manzil** uchun alohida saqlaydi. `localhost`, `file://...` va `....vercel.app` uchta alohida manzil. Shuning uchun lokalda kiritilgan ma’lumot Vercel’da avtomatik chiqmaydi, lekin yo‘qolmagan ham bo‘ladi.

Agar bir nechta qurilmada ma’lumot har xil bo‘lsa, **oxirgi o‘zgartirilgani** saqlanadi. Yangi qurilmada ilova birinchi marta ochilganda esa doim bulutdagi ma’lumot olinadi.

---

## 🔄 Ma’lumotni ko‘chirish (masalan, lokaldan Vercel’ga)

Ilovaning yuqori o‘ng burchagida **⚙️** tugmasi bor. U "Mening ma’lumotlarim" sahifasini ochadi.

1. **Eski joyda** (lokal) ilovaning yangi versiyasini oching: oldin qaysi brauzer va qaysi manzilda ishlatgan bo‘lsangiz, aynan o‘shanda (port ham bir xil bo‘lsin, masalan `localhost:5500`). Keyin ⚙️ → **"Kodni nusxalash"** (yoki **"Faylga yuklab olish"**).
2. **Yangi joyda** — Vercel’dagi ilovani **Telegram bot ichidan** oching va ⚙️ → **"Tiklash"** ga kodni joylang (yoki faylni tanlang).
3. Shundan keyin ma’lumotlar Telegram bulutiga ham saqlanadi va barcha qurilmalaringizda chiqadi.

**Eski versiyada ⚙️ tugmasi bo‘lmasa:** o‘sha brauzerda, o‘sha manzilda `F12` → **Console** ni oching va quyidagini yozing. Zaxira fayli yuklab olinadi:

```js
(()=>{const d=localStorage.getItem('idealyil_2027_v1');if(!d)return alert('Bu manzilda maʼlumot yoʻq');const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([d],{type:'application/json'}));a.download='ideal-yil-zaxira.json';a.click()})()
```

Keyin shu faylni yangi saytda ⚙️ → **"Fayldan tiklash"** orqali yuklang.

---

## 🔐 Xavfsizlik

- **Har bir foydalanuvchining ma’lumoti faqat o‘ziga ko‘rinadi.** Ma’lumotlar uning telefonida va Telegram akkauntida (CloudStorage — har bir bot va foydalanuvchi uchun alohida) saqlanadi. Umumiy baza yo‘q, shuning uchun bir foydalanuvchi boshqasining ma’lumotini o‘qiy olmaydi.
- **Bot tokenini** `index.html` ga ham, GitHub’ga ham yozmang. Bot kodi uchun Vercel → *Settings → Environment Variables* (yoki serverdagi `.env`) dan foydalaning va `.env` ni `.gitignore` ga qo‘shing.
- **Zaxira fayllarini** (`ideal-yil-zaxira*.json`) GitHub repozitoriyga push qilmang: ular shaxsiy kundalik. `.gitignore` ga quyidagilarni qo‘shing:
  ```
  .env
  ideal-yil-zaxira*.json
  ```
- Ma’lumot yo‘qolib qolmasligi uchun foydalanuvchilarga haftada bir marta ⚙️ → zaxira olishni tavsiya qiling.
- Ilova faqat ma’lumotni bulutdan o‘qib bo‘lgandan keyin unga yozadi. Shuning uchun yangi qurilmada eski ma’lumot ustidan bo‘sh holat yozilib ketmaydi.

---

## 🛠️ Moslashtirish

Hamma o‘zgarishlar `index.html` ichida qilinadi. Faylni istalgan matn muharririda oching (VS Code, Notepad++):

| Nimani o‘zgartirish | Qayerdan topish (Ctrl+F) |
|---|---|
| Ranglar | `:root{` — `--green`, `--mint`, `--yellow` |
| Standart kunlik odatlar | `const DEFAULT_CL` |
| Stiker g‘oyalari | `const SUGGEST` |
| Intizom darajalari matni | `const LEVELS` |
| Taymer vaqti (20 daqiqa) | `1200` (soniya). Hamma joyini birdek almashtiring |
| Logotip / yil | `IDEAL YIL` va `2027` |
| Muallif | `© Davronbek Turdiev` |

O‘zgartirgandan keyin faylni hostingga qayta yuklang.

---

## 🖨️ Word fayllar

- **Checklist**: 1-sahifa — 7 qadam, 3–4 maqsad va intizom darajasi; 2–3-sahifalar — maqsadni bo‘lish; 4-sahifa — oylik odatlar trekeri (yotiq). Odatlar trekerini har oy qayta chop eting.
- **Kundalik**: muqova + 7 kunlik sahifa + haftalik tahlil. Har hafta qayta chop eting.
- A4 formatda, rangli yoki oq-qora chop etish mumkin.

---

## ❓ Ko‘p uchraydigan muammolar

| Muammo | Yechim |
|---|---|
| Botda tugma chiqmayapti | Havola `https://` bilan boshlanishini tekshiring va Telegramni qayta oching |
| Shriftlar boshqacha ko‘rinyapti | Google Fonts yuklanmagan bo‘lishi mumkin, internetni tekshiring |
| Ma’lumotlar yo‘qoldi | Ilovani Telegram ichidan oching: brauzerda ochilganda boshqa xotira ishlatiladi |
| O‘zgarish ko‘rinmayapti | Telegram keshini tozalang yoki havola oxiriga `?v=2` qo‘shing |

---

**Ideal Yil 2027** · Bepul dars · © Davronbek Turdiev
