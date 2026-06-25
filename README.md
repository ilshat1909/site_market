# Cycle 3 — Шаблон сайта центра эстетики (Валенсия)

Пакет для передачи в **Claude Code**: тот в отдельном окне соберёт рабочий двуязычный Astro-сайт-шаблон по ТЗ, используя мокап как дизайн-эталон.

## Файлы

| Файл | Что это |
|------|---------|
| `TZ-claude-code.md` | **Главное** — техзадание для Claude Code (стек, страницы, i18n, SEO, фото, DoD) |
| `index.html` | Мокап главной (дизайн-эталон: премиум, ES/EN, реальный контент Santorini) — открой в браузере |
| `ai-agente-whatsapp.md` | Апсейл №1: AI-агент WhatsApp 24/7 (запись/квалификация) |
| `google-ads-plan.md` | Апсейл №2: структура Google Ads кампании |
| `pitch-y-deploy.md` | Скрипт холодного захода (ES) + деплой на Cloudflare Pages |

## Якорный кейс
**Santorini Beauty Club** — C/ de l'Almirall Cadarso 37, Ensanche, Valencia. Реальный центр с присутствием на Treatwell/Booksy и фото в Maps, но **без собственного сайта** → идеальный таргет для холодного захода «вот ваш сайт».

## Как залить в отдельную репу на GitHub

Прямого GitHub-коннектора в этой сессии нет, поэтому пуш делаешь сам одной серией команд (папка уже готова):

```bash
cd "путь/к/cycle3-demo-estetica"
git init
git add .
git commit -m "Cycle 3: ТЗ + мокап шаблона центра эстетики"
# создай пустой репо на github.com (напр. estetica-template), затем:
git remote add origin git@github.com:<твой-аккаунт>/estetica-template.git
git branch -M main
git push -u origin main
```

Дальше в новом окне Claude Code: открываешь репо, говоришь «реализуй сайт по `TZ-claude-code.md`, дизайн бери из `index.html`».

## Поток работы дальше
1. Claude Code собирает рабочий шаблон по ТЗ.
2. Персонализация под центр = правка `src/data/site.config.ts` + фото (15–20 мин).
3. Деплой на Cloudflare Pages → превью-ссылка.
4. Холодный заход по скрипту из `pitch-y-deploy.md`.
5. Отклик → реальные фото + апсейл AI-агента и Google Ads (регулярка).
