# LiteTime — Privacy Policy

Хостинг политики конфиденциальности приложения **LiteTime** для Google Play
(и App Store). Одна страница `index.html`, публикуется через GitHub Pages.

## 1. Перед публикацией заполни (в `index.html`)
Найди и замени плейсхолдеры (подсвечены оранжевым на странице):

- `PLACEHOLDER@example.com` — контактный email поддержки (встречается 3 раза).
- `EasyCode` — юр. название/имя разработчика, если отличается.
- Дата `07.07.2026` — при необходимости поправь дату вступления в силу.

## 2. Опубликовать на GitHub Pages
1. Создай новый репозиторий на GitHub, напр. `litetime-privacy` (Public).
2. Запушь эту папку:
   ```bash
   git remote add origin https://github.com/<твой-логин>/litetime-privacy.git
   git branch -M main
   git push -u origin main
   ```
3. В репозитории: **Settings → Pages** → Source: `Deploy from a branch` →
   Branch: `main`, папка `/ (root)` → **Save**.
4. Через 1–2 минуты страница будет доступна по адресу:
   ```
   https://<твой-логин>.github.io/litetime-privacy/
   ```
5. Этот URL вставь в **Google Play Console → App content → Privacy policy**
   (и в поле политики у store listing).

## Проверка
Открой URL в браузере — должна показаться политика (светлая/тёмная тема
подхватываются автоматически). Плейсхолдеры не должны остаться.
