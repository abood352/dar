<div align="center">

# دار · Dar

**Real-estate platform with map search, mortgage calculator and an agent dashboard**

[![Live app](https://img.shields.io/badge/Live%20app-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/projects/dar/) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `SVG Maps` · `Figma`

<img src="docs/cover.webp" alt="Dar screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**منصة عقارات ولوحة وسيط** · 2026

منصة عقارية تعمل كاملة في المتصفح: 81 عقاراً في الرياض وجدة والشرقية، بحث بفلاتر حقيقية مع خريطة تتزامن مع القائمة و«ابحث في هذه المنطقة»، صفحة عقار بمعرض ومخطط وسعر مقارن بمتوسط الحي، حاسبة تمويل بقواعد البنك المركزي، مقارنة حتى ثلاثة عقارات، وحجز معاينة بأوقات المكتب المتاحة. دخول بالهوية الرقمية (محاكاة)، ولوحة وسيط للطلبات والإعلانات ومعالج نشر إعلان جديد.

**المشكلة:** العروض العقارية مبعثرة على مجموعات الدردشة وصفحات التواصل، بلا سعر مقارن ولا ترخيص واضح، فيضيّع الباحث أسابيع في اتصالات ومعاينات لا تناسبه، ويغرق الوسيط في مكالمات لا تنتهي بموعد.

**الحل:** خريطة وفلاتر تقول الحقيقة، وسعر كل عقار مقابل متوسط حيّه، وحاسبة تمويل وتكاليف شراء في الصفحة نفسها، ثم حجز معاينة بوقت متاح يؤكده الوسيط أو يقترح غيره من لوحته.

### أبرز المزايا

- بحث بفلاتر متعددة مع خريطة متزامنة و«ابحث في هذه المنطقة»
- سعر كل عقار مقارنة بمتوسط سعر المتر في الحي
- حاسبة تمويل بنسب البنك المركزي وضريبة التصرفات العقارية
- مقارنة حتى ثلاثة عقارات وبحث محفوظ بتنبيهات
- حجز معاينة بأوقات متاحة والتاريخ الهجري
- لوحة وسيط: طلبات المعاينة، الإعلانات، ومعالج إعلان جديد
- عربي/إنجليزي، فاتح/داكن، والجوال أولاً

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:<port>/projects/dar/
npm run build      # type-check, build and prerender to dist/
```

Runs fully in the browser on a built-in mock server, so no backend is needed. `core/` holds the shared plumbing (service layer, auth, i18n, theme, router, formatters) used by all my portfolio apps.

## Technical notes

# دار · Dar

Real-estate search for Saudi buyers and renters with a broker dashboard — frontend-only, deployed at
`https://abdulhadi.review/projects/dar/`. Arabic (RTL) first with English, light/dark, phone-first.

```bash
npm run dev:dar         # from the repo root → http://localhost:5186/projects/dar/
npm run build           # from the repo root → dist/projects/dar/
```

**Try it:** search Riyadh on the map, drag it and press «ابحث في هذه المنطقة», add three homes to the
comparison, open a listing and play with the mortgage calculator. Sign in as the demo seeker, book a
viewing, then sign out, sign in as the demo agent and confirm it (or propose another time) from
«طلبات المعاينة». Publish a new listing with the four-step wizard and find it on the map.

Demo accounts: one-tap buttons on the sign-in page. The national digital ID sign-in is simulated and
approves itself after a few seconds.

## Structure

```
src/
  api/          types.ts · services.ts · finance.ts (mortgage, SAMA LTV, RETT, rent split — shared by UI and mock)
  mock/         server.ts (routes, search, slots, viewing lifecycle) · seed.ts · data/{cities,agencies}.json
  state/        session (digital-ID polling) · compare (up to 3) · query (search ↔ URL)
  components/   Shell · CityMap · PropertyArt (façades, interiors, floor plan) · ListingCard · Mortgage · BookViewing
  pages/        Home · Search · Listing · Compare · Saved · Viewings · Auth · Account · agent/{Agent, Wizard}
docs/           api-contract.md · database-schema.md · architecture.md · lighthouse.json
```

Switch to a real backend with `VITE_USE_MOCK=false` and `VITE_API_URL=…` (see `docs/architecture.md`).

---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
