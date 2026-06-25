# Холодный заход + деплой

## A. Как использовать это демо

Демо `index.html` — **витрина + шаблон**. Два сценария:

1. **Витрина (быстро):** показываешь ссылку на это демо любому центру: «вот такой сайт собираю за день, полностью ваш». Один файл — продаёт всем.
2. **Персонализированная приманка (конверсия выше):** под конкретный центр меняешь название, цвета, услуги и реальные данные (15–20 мин), деплоишь на превью-ссылку и заходишь: «Я уже собрал вам сайт, вот ссылка — посмотрите».

⚠️ **Фото:** в демо фото нет специально (CSS-дизайн). Реальные фото бери **только у откликнувшихся клиентов**, не скрейпь Google Maps/Instagram (юридика). Под горячий лид — финальная полировка 15–20 мин.

## B. Скрипт захода (WhatsApp / звонок, ES)

> Hola [nombre], soy [tu nombre]. He visto [centro] en Google y me ha gustado vuestro trabajo, pero no tenéis web propia (o está desactualizada). Os he preparado una **demo de cómo quedaría**, mírala: [enlace].
>
> La hago a medida, rápida, 100% vuestra (sin alquiler mensual de plantilla), y la conecto con un **asistente de WhatsApp que responde y reserva citas 24/7** — recuperáis las consultas que entran de noche y fines de semana. ¿Te llamo 5 min esta semana y te lo enseño?

**Ключевой крючок:** не «сайт», а «recuperáis las consultas de noche y findes» — боль, которую центр чувствует.

## C. Лестница оффера

| Ступень | Что | Цена |
|---------|-----|------|
| 1. Сайт | Astro + Cloudflare Pages, mobile-first, 100% владение | ~€500 разово |
| 2. Mantenimiento | домен + хостинг + правки | €25–40/мес |
| 3. AI-агент WhatsApp | запись + квалификация 24/7 | €350–600 setup + €100–200/мес |
| 4. Google Ads | настройка + ведение | €300–500 setup + €300–500/мес |

Сайт — крючок, деньги — в ступенях 2–4 (регулярка). Kit Digital закрывает только сайт → целься в тех, кто не хочет бюрократии, а маржу бери на Ads/AI.

## D. Деплой на Cloudflare Pages (бесплатно)

Текущее демо — один `index.html`, деплоится как есть. Когда обернёшь в Astro — то же самое, билд статикой.

**Вариант 1 — drag & drop (быстрее всего для демо):**
1. Зайти на dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets.
2. Перетащить папку с `index.html`.
3. Готово — выдаёт ссылку `*.pages.dev` для захода.

**Вариант 2 — через Git (для шаблона/масштаба):**
1. Залить проект в GitHub.
2. Cloudflare Pages → Connect to Git → выбрать репо.
3. Для Astro: build command `npm run build`, output `dist`. Для чистого HTML — без билда.
4. Каждый клиент = своя ветка/проект → своя превью-ссылка.

**Домен клиента:** Custom domains → добавить домен центра (~€10/год, включаешь в чек).

Постоянная стоимость инфраструктуры = **0 €** (Cloudflare Pages бесплатен без лимита трафика). Только домен.

## E. Следующий апгрейд шаблона

Этот `index.html` → обернуть в Astro-проект с компонентами (Hero, Services, About, Testimonials, Contact) + `CLAUDE.md`, чтобы Claude Code собирал персонализацию из входа «ссылка Maps + данные» за один проход. Это и есть переиспользуемый шаблон Цикла 3.
