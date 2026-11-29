# Moulture — Финальные титры (OBS Overlay + GitHub Pages)

Готовый комплект для наложения финальных титров спонсоров поверх чистого видеоролика в OBS Studio.

## Файлы в комплекте
- `index.html` — прозрачный Full HD (1920×1080) оверлей для OBS Browser Source со встроенным шрифтом `Story Regular` (WOFF2, 24 КБ) и цветным свечением для каждого из 4 блоков.
- `admin.html` — админка для редактирования списков, импорта CSV из Patreon/Boosty, предпросмотра в 1920×1080 и публикации прямо в GitHub.
- `sponsors.json` — актуальные списки спонсоров и тайминги (уже заполнены текущими никами из ролика).

## Быстрый запуск на GitHub Pages
1. Создайте репозиторий на GitHub (например, `moulture-credits`) и загрузите в корень ветки `main` файлы `index.html`, `admin.html`, `sponsors.json`.
2. В настройках репозитория откройте **Settings → Pages**, выберите **Deploy from a branch** → ветка `main` / `/ (root)` → **Save**.
3. Через минуту сайт откроется по адресу:
   - Оверлей для OBS: `https://<ваш-логин>.github.io/<репозиторий>/`
   - Админка: `https://<ваш-логин>.github.io/<репозиторий>/admin.html`

## Настройка доступа в админку (вместо логина/пароля)
1. На GitHub откройте **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. В **Repository access** выберите **Only select repositories** → ваш репозиторий `moulture-credits`.
3. В **Permissions → Repository permissions** выдайте **Contents: Read and write**.
4. Скопируйте токен и вставьте его в `admin.html` (он сохранится локально в браузере и никуда не публикуется).

## Настройка в OBS Studio
1. Добавьте на сцену чистый видеоролик (Media Source) и включите **«Перезапускать воспроизведение, когда источник становится активным»**.
2. Поверх него добавьте **Browser Source**:
   - URL: `https://<ваш-логин>.github.io/<репозиторий>/`
   - Ширина: `1920`, Высота: `1080`
   - Включите **«Обновлять браузер, когда сцена становится активной»** (*Refresh browser when scene becomes active*).
3. Полезные URL-параметры для отладки:
   - `?offset=-0.2` — сдвиг тайминга в секундах (если браузер стартует чуть позже видео).
   - `?t=15&bg=dark&debug=1` — переход на 15-ю секунду с тёмным фоном и счётчиком времени.
