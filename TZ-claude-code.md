# ТЗ: Шаблон сайта центра эстетики (Astro, ES/EN) — для Claude Code

> Передать этот файл Claude Code вместе с `index.html` (мокап) как образцом дизайна. Цель: собрать рабочий **многостраничный** двуязычный сайт-шаблон, на котором за 15–20 мин персонализации делается сайт под любой центр эстетики Валенсии. Якорный кейс — **Santorini Beauty Club**.

---

## 0. Что уже есть в репозитории

- `index.html` — статический **мокап** главной (дизайн-эталон: палитра, типографика, секции, тон). Воспроизвести этот вид в Astro-компонентах. Это НЕ финальный код — это образец того, как должно выглядеть.
- `ai-agente-whatsapp.md`, `google-ads-plan.md`, `pitch-y-deploy.md` — контекст по апсейлам (учесть точки интеграции: кнопка/виджет WhatsApp, посадочные под Ads).

---

## 1. Цель и принципы

1. **Переиспользуемый шаблон**, а не одноразовый сайт. Весь контент конкретного центра — в **одном конфиг-файле** (`src/data/site.config.ts`) + контент-коллекциях. Поменял конфиг и фото → новый сайт.
2. **Многостраничник** с отдельными страницами услуг (гиперлокальное SEO + посадочные под Google Ads).
3. **Двуязычный ES/EN** через i18n-роутинг Astro (`/` = ES по умолчанию, `/en/` = английский).
4. **Mobile-first**, быстрый (Lighthouse ≥95), 100% владение клиентом, без потолка шаблонных конструкторов.
5. **Бесплатный деплой** на Cloudflare Pages. Постоянная стоимость инфраструктуры = 0 € (только домен).

---

## 2. Стек

- **Astro 4+** (статическая генерация, `output: 'static'`).
- **Astro i18n** (встроенный роутинг локалей) — locales `es` (default, без префикса), `en` (`/en/`).
- **Tailwind CSS** (`@astrojs/tailwind`) — токены палитры в `tailwind.config`.
- **astro:assets** (`<Image/>`) — оптимизация фото (WebP/AVIF, lazy, нужные размеры).
- **astro:content** (Content Collections) — услуги и отзывы как данные.
- Шрифты: **Cormorant Garamond** (заголовки) + **Jost** (текст), self-hosted через `@fontsource` (быстрее и приватнее, чем Google CDN).
- Без тяжёлого JS. Интерактив (мобильное меню, переключатель языка, lightbox галереи) — лёгкие островки/ваниль.
- Деплой: **Cloudflare Pages** (build `npm run build`, output `dist`).

---

## 3. Дизайн-система (из мокапа)

**Палитра** (Mediterranean / Santorini-elegance):
- bg `#fbf8f4`, ivory `#f4ede4`, sand `#e8dccd`, line `#ece1d4`
- clay `#c08a6e` / clay-deep `#9c6a50` (акцент тёплый)
- aegean `#3f6f72` / aegean-deep `#2c5154` (акцент CTA/футер)
- ink `#33291f`, muted `#7c6f63`, gold `#c9a35b`, white `#fffdfb`

**Типографика:** заголовки — Cormorant Garamond 600, с курсивными акцентами `<em>`; текст — Jost 300/400. Sentence case, много воздуха.

**Компоненты-приёмы:** скруглённые карточки с hover-подъёмом и мягкой тенью; pill-кнопки; фото с graceful-фолбэком; плавающая кнопка WhatsApp; sticky-хедер с blur; топ-бар с оффером.

**Палитру и токены вынести в `tailwind.config` как именованные цвета** (`bg, ivory, sand, clay, aegean, ink…`), чтобы переопределять под бренд клиента в одном месте.

---

## 4. Структура страниц

```
/ (ES)                         /en/
├─ Home                        ├─ Home
├─ /servicios                  ├─ /en/services        (обзор всех услуг)
│  ├─ /servicios/faciales      │  ├─ /en/services/facials
│  ├─ /servicios/corporales    │  ├─ /en/services/body
│  ├─ /servicios/depilacion    │  ├─ /en/services/hair-removal
│  ├─ /servicios/manicura      │  ├─ /en/services/manicure
│  ├─ /servicios/masajes       │  └─ ... (генерятся из коллекции)
│  └─ /servicios/[slug]
├─ /sobre-nosotras             ├─ /en/about
├─ /galeria                    ├─ /en/gallery
├─ /opiniones                  ├─ /en/reviews
└─ /contacto                   └─ /en/contact
```

Страницы услуг **генерируются динамически** из контент-коллекции (`getStaticPaths`) на обоих языках.

### Состав главной (из мокапа)
Топ-бар (оффер) → хедер (лого, меню, переключатель ES/EN, кнопка «Reservar») → hero с фото и двойным CTA → trust-бар (4 метрики) → сетка услуг (6 карточек → ссылки на страницы услуг) → featured-секция (топ-услуга, split) → галерея → отзывы (тёмная секция) → CTA-бронь (WhatsApp) → контакты (адрес + часы + карта + реквизиты) → футер → плавающий WhatsApp.

### Шаблон страницы услуги (SEO-посадочная, она же лендинг под Ads)
H1 с услугой + город → краткое описание/польза → как проходит (шаги) → виды/прайс → до/после или фото → FAQ (schema) → отзывы по теме → CTA-бронь (WhatsApp + Treatwell/Booksy) → блок «valoración gratuita». Заголовки и meta含 ключ «[услуга] Valencia».

---

## 5. Контент-коллекции / конфиг

**`src/data/site.config.ts`** — всё про конкретный центр:
```ts
export const site = {
  name: "Santorini Beauty Club",
  tagline_es: "Centro de estética · Ensanche, Valencia",
  tagline_en: "Beauty centre · Ensanche, Valencia",
  address: "C/ de l'Almirall Cadarso, 37, 46005 Valencia",
  area: "Ensanche / Russafa",
  mapsUrl: "https://maps.google.com/?q=...",      // вставить реальный
  metro: "Russafa",
  phone: "+34 9XX XXX XXX",                        // взять с Booksy/Treatwell
  whatsapp: "34XXXXXXXXX",
  email: "hola@santoriniclub.es",
  instagram: "@santorinibeautyclub",
  booking: { treatwell: "https://santoriniclub.mytreatwell.es/", booksy: "https://booksy.com/.../santorini-beauty-club" },
  hours: { monFri: "10:00–20:30", sat: "10:00–14:00", sun: null },
  rating: { score: "4,9", source: "Google · Treatwell · Booksy" }, // подтвердить реальные
  colors: { /* переопределение палитры под бренд */ },
};
```

**`src/content/services/*.md`** — по файлу на услугу, на двух языках (или поле lang), с полями: `title, slug, excerpt, priceFrom, image, gallery[], steps[], faqs[], seoTitle, seoDescription`.

**`src/content/reviews/*`** — отзывы (текст, имя, рейтинг, источник).

Услуги якоря (Santorini, из Treatwell/Booksy): faciales, corporales, depilación (cera/láser), manicura & pedicura, masajes/bienestar, bonos/packs. **Прайс подтвердить по Booksy/Treatwell перед публикацией** (диапазон €20–99 указан в листингах).

---

## 6. Фото — критично, читать внимательно

Этот сайт делается **под одну студию (Santorini Beauty Club) с её доменом** → нужны её реальные фото, иначе не продаёт. В мокапе стоят стоковые плейсхолдеры (Unsplash) — это НЕ финал.

### ЗАДАЧА для Claude Code: скачать и сам-захостить фото студии
(Выполнять на машине пользователя — там есть сеть и файлы. В окне Cowork сеть наружу закрыта, потому это вынесено сюда.)

1. **Источники фото Santorini Beauty Club** (по убыванию качества):
   - Их **Instagram** (подтвердить реальный хэндл — на Maps указан, проверить; в мокапе стоит заглушка `@santorinibeautyclub`).
   - **Google Maps** — карточка `Santorini Beauty Club, C/ de l'Almirall Cadarso 37` (есть 40+ фото интерьера/работ; URL динамические `gps-cs-s`, поэтому именно **скачивать**, не хотлинкать).
   - **Treatwell**: `santoriniclub.mytreatwell.es`.
2. **Скачать** 8–15 лучших фото (интерьер/ресепшен, кабинеты, процессы, детали) в `src/assets/fotos/`.
3. **Оптимизировать** через `<Image/>` (astro:assets) → WebP/AVIF, нужные размеры, lazy, явные width/height (CLS=0).
4. **Разложить по секциям** (см. мокап): hero (интерьер), карточки услуг, галерея, featured.
5. **alt** у каждого фото — осмысленный, с услугой+городом (локальное SEO).
6. Сохранить аккуратный CSS-фолбэк `.ph` на случай отсутствия фото.

### Юридика фото
- Для **демо-приманки** (холодный заход «вот ваш сайт») публичные фото студии из Maps/IG допустимы как временное превью.
- Для **боевого сайта, который студия примет и будет владеть, — запросить у студии оригиналы** (выше качество + чистые права). Это правильный финальный шаг после согласия.
- Не использовать фото третьих лиц/конкурентов.

---

## 7. i18n

- Astro i18n routing: `defaultLocale: 'es'`, `locales: ['es','en']`, `prefixDefaultLocale: false`.
- Все строки UI — в `src/i18n/es.json` и `en.json`; компоненты тянут по ключу (как `data-i18n` в мокапе, но на этапе сборки).
- Контент услуг/отзывов — двуязычные поля или параллельные коллекции.
- Переключатель ES/EN в хедере ведёт на ту же страницу в другой локали (а не на главную).
- `hreflang` alternates + `lang` на `<html>` + локализованные `<title>/<meta>`.

---

## 8. SEO / локальный

- На каждой странице: уникальные `title`/`meta description` с «[услуга] Valencia» / «centro de estética Ensanche».
- **JSON-LD**: `BeautySalon`/`LocalBusiness` (адрес, гео, часы, телефон, рейтинг, sameAs соцсети), `FAQPage` на страницах услуг, `BreadcrumbList`.
- Семантический heading-порядок (один H1/страница), внутренняя перелинковка home ↔ услуги.
- `sitemap.xml` (`@astrojs/sitemap`), `robots.txt`, canonical, OpenGraph/Twitter.
- Производительность как ранк-фактор: цель Lighthouse ≥95 во всех категориях.
- Заготовка под Google Business Profile (ссылки, NAP-согласованность).

---

## 9. Интеграции (точки апсейла)

- **WhatsApp**: плавающая кнопка + CTA-кнопки → `https://wa.me/<whatsapp>?text=...` с префилл-сообщением по услуге. Позже сюда подключается **AI-агент 24/7** (см. `ai-agente-whatsapp.md`) — на этапе сайта просто корректные ссылки и место под виджет.
- **Бронирование**: кнопки на Treatwell/Booksy (пока нет своего AI-агента).
- **Google Ads**: страницы услуг = посадочные под конкретные запросы; предусмотреть место под conversion-теги (GTM-контейнер, заглушка), UTM-устойчивые ссылки.
- **Формы**: контакт-форма без бэкенда → Cloudflare Pages Functions / Formspree / mailto-фолбэк; обязательно консент + ссылка на политику (RGPD).
- **Аналитика**: лёгкая, приватная (Cloudflare Web Analytics или Plausible) — заглушка с местом под ключ.

---

## 10. Юридика (RGPD/LSSI, обязательно)

- Страницы/секции: `Aviso legal`, `Política de privacidad`, `Política de cookies`.
- Cookie-баннер (минимальный, для аналитики/тегов).
- Контакт-форма: чекбокс согласия + ссылка на политику.
- Плейсхолдеры для NIF/razón social центра.

---

## 11. Доступность и качество

- WCAG AA: контраст, фокус-стейты, alt у всех фото, `aria-label` у иконочных кнопок, навигация с клавиатуры, `prefers-reduced-motion`.
- Без layout shift (явные размеры медиа). Без блокирующего JS.

---

## 12. Структура репозитория (ориентир)

```
/
├─ astro.config.mjs          (i18n, sitemap, tailwind, assets)
├─ tailwind.config.cjs       (палитра-токены бренда)
├─ src/
│  ├─ data/site.config.ts    ← единая точка кастомизации центра
│  ├─ i18n/{es,en}.json
│  ├─ content/{services,reviews}/...
│  ├─ components/  (Header, Hero, TrustBar, ServiceCard, FeatureSplit,
│  │               Gallery, Reviews, CtaBooking, ContactInfo, Footer,
│  │               WhatsAppFab, LangSwitch, Seo, JsonLd)
│  ├─ layouts/BaseLayout.astro  (head, seo, html lang, локаль)
│  └─ pages/
│     ├─ index.astro
│     ├─ servicios/index.astro
│     ├─ servicios/[slug].astro
│     ├─ sobre-nosotras.astro, galeria.astro, opiniones.astro, contacto.astro
│     └─ en/...                 (зеркало через i18n)
├─ public/  (favicons, og-image, robots.txt)
└─ index.html  (мокап-эталон, не трогать — справочник дизайна)
```

---

## 13. Definition of Done

1. `npm run build` собирается без ошибок, `dist/` деплоится на Cloudflare Pages.
2. Обе локали работают, переключатель сохраняет текущую страницу.
3. Страницы услуг генерятся из коллекции, у каждой свой SEO/JSON-LD.
4. Lighthouse ≥95 (Perf/SEO/A11y/Best Practices) на мобиле.
5. Весь контент центра меняется через `site.config.ts` + контент-коллекции (проверка переиспользуемости: смена конфига даёт другой бренд без правки компонентов).
6. WhatsApp-ссылки, Treatwell/Booksy, карта, часы, NAP — корректны и согласованы.
7. Юр-страницы и cookie-консент на месте.
8. README с инструкцией «как сделать новый сайт из шаблона за 20 мин» + деплой (из `pitch-y-deploy.md`).

---

## 13-bis. Проверенные данные Santorini Beauty Club (с Google Maps, 25.06.2026)

Внести в `site.config.ts` (заменяет выдуманные значения):

- Название: **Santorini Beauty Club**
- Категория: Beautician (centro de estética)
- Адрес: **C/ de l'Almirall Cadarso, 37, L'Eixample, 46005 València**
- Plus code: FJ7M+G7 València
- Телефон: **626 33 18 71** (моб. → WhatsApp `wa.me/34626331871`)
- Рейтинг: **4,7★ · 44 reseñas** (НЕ выдумывать другие цифры)
- Бронь: **santoriniclub.mytreatwell.es**
- Часы: открыт ~10:00, закрывается 19:00 (полное расписание — **подтвердить**, в мокапе стоит Lun–Vie 10:00–19:00)
- Доп.: LGBTQ+ friendly
- Координаты: 39.4638193, -0.3667944
- Instagram/email — **подтвердить** (в мокапе заглушки)

## 14. Перепроверить перед публикацией боевого (не демо)

- Реальные прайсы/услуги/часы/телефон Santorini (Booksy/Treatwell/Google Business).
- Реальный рейтинг и кол-во отзывов (не выдумывать цифры — взять фактические).
- Фото — только от клиента.
- NIF/razón social, юр-тексты под конкретное юрлицо.
