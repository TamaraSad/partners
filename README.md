# Лендинг: партнёрская программа 1xBet (FR, Африка)

Одностраничный сайт на французском для запросов «partenaire 1xBet», «programme d'affiliation 1xBet», «1xPartners» и т.п.

## Файлы

| Файл | Зачем |
|---|---|
| `index.html` | Лендинг на французском (основная версия): стили, скрипт, разметка schema.org, всё в одном файле |
| `en/index.html` | Английская версия лендинга, открывается по адресу `/partners/en/` |
| `404.html` | Страница «не найдено» (GitHub Pages подхватывает её сам) |
| `robots.txt` | Разрешает индексацию, указывает карту сайта |
| `sitemap.xml` | Карта сайта с обеими языковыми версиями (hreflang) для Google Search Console |
| `og-image.jpg`, `og-image-en.jpg` | Картинки превью для Telegram, WhatsApp, Facebook, X (1200×630), FR и EN |
| `favicon.ico`, `favicon.svg` | Иконка во вкладке браузера |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest` | Иконки для телефона и «добавить на главный экран» |
| `.nojekyll` | Отдаёт файлы как есть, без обработки Jekyll |

## Запуск на GitHub Pages

1. Settings → Pages → Source: **Deploy from a branch**, ветка `main`, папка `/ (root)`.
2. Сайт откроется по адресу `https://tamarasad.github.io/partners/`.
3. Google Search Console → добавить сайт → отправить `https://tamarasad.github.io/partners/sitemap.xml`.

## Что настроить

- **Форма обратной связи.** В `index.html` и `en/index.html` замените `https://formspree.io/f/VOTRE-ID` на адрес своей формы (formspree.io или аналог).
- **Свой домен.** Если подключаете домен, замените `https://tamarasad.github.io/partners/` на новый адрес в `index.html`, `en/index.html` (canonical, hreflang, Open Graph, schema), `robots.txt` и `sitemap.xml`, а в `404.html` и `site.webmanifest` пути `/partners/` на `/`.
- **Партнёрская ссылка** прописана в каждой кнопке и в переменной `AFFILIATE_URL` в конце `index.html` и `en/index.html`.
