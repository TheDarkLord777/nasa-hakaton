# NASA TEMPO — Havo sifati monitoringi (Air Quality Forecast)

Bu loyiha NASA TEMPO (satelit) ma'lumotlari asosida real vaqtda havo sifati monitoringi, ob-havo integratsiyasi va bashorat/ogohlantirishlarni taqdim etadi. Frontend: React; Backend: Node.js/Express.

## Tez boshlash (Quick start)

Talablar:
- Node.js (v16+ tavsiya etiladi)
- npm yoki yarn

1) Kutubxonalarni o'rnatish (root va client uchun):

PowerShell misol:

```powershell
# server (root)
npm install

# frontend
cd client
npm install
```

2) Muhit o'zgaruvchilarini yarating

Repozitoriyning root papkasida `.env` faylini yarating va kerakli kalitlarni qo'ying:

```
NASA_API_KEY=your_nasa_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
PORT=5000
NODE_ENV=development
```

3) Server va klientni ishga tushirish

Ikkita terminal oching:

Terminal A (backend):

```powershell
npm start
```

Terminal B (frontend):

```powershell
cd client
npm start
```

Standart portlar:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## Tez ko'rinish: fayl tuzilishi

Asosiy papka tuzilishi (muxtasar):

```
.
├── server.js                 # Backend entry
├── routes/                   # API marshrutlar
├── services/                 # Biznes-loga
├── client/                   # React ilova
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       └── features/         # Redux slice'lar
└── package.json
```

## Asosiy xususiyatlar

- NASA TEMPO sateliti ma'lumotlarini olish va ko'rsatish
- Havo sifati (AQ) monitoringi va vizual dashboard
- Bashoratlar va ogohlantirishlar
- Interaktiv xarita ko'rinishi
- Ob-havo ma'lumotlari integratsiyasi

## API misollari

- `GET /api/air-quality` — joriy havo sifati
- `GET /api/tempo` — TEMPO ma'lumotlari
- `GET /api/weather` — ob-havo ma'lumotlari
- `GET /api/forecast` — havo sifati bashorati
- `GET /api/notifications` — ogohlantirishlar

(Aniq marshrutlar va parametrlar `routes/` papkasidagi fayllarda mavjud.)

## Ishlab chiqish va hissa qo'shish

1. Fork → branch yarating (masalan, `feature/xyz`)
2. O'zgartirishlar qiling, test qiling
3. Pull request yuboring

## Muammolar va aloqa

Muammolarni GitHub Issues orqali bildiring yoki repo egasi bilan bog'laning.

---

README yangilandi: hujjat soddalashtirildi va ishlatish bo'yicha ko'rsatmalar qo'shildi.
