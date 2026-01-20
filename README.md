# GitHub Pages — Vova Kuzin (from PDF)

## Быстрый старт локально

Открой `index.html` двойным кликом или запусти простой сервер:

```bash
python -m http.server 8080
```

и открой `http://localhost:8080`.

## Как залить на GitHub Pages

1. Создай репозиторий, например `portfolio`.
2. Загрузи в корень репозитория файлы:
   - `index.html`
   - `styles.css`
   - папку `assets/`
3. GitHub → **Settings → Pages**
   - Source: `Deploy from a branch`
   - Branch: `main` / `/root`
4. Подожди деплой и открой ссылку Pages.

## Что нужно заменить

- Ссылки `LinkedIn / Telegram / Facebook` и `Media` — сейчас стоят заглушки `#`.
- Блоки `Beauty feed` и `AI` — добавить детали (в PDF они отмечены вопросиками).
