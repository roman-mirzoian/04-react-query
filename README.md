# 04-react-query

Застосунок для пошуку фільмів через TMDB API з пагінацією результатів. Створено на Vite + React + TypeScript, керування серверними даними — через TanStack Query.

## Стек

- Vite
- React 19 + TypeScript
- @tanstack/react-query
- axios
- react-paginate
- react-hot-toast
- CSS Modules + modern-normalize

## Запуск локально

1. Встановіть залежності:

   ```bash
   npm install
   ```

2. Створіть файл `.env` у корені проєкту на основі `.env.example` та вкажіть свій TMDB Read Access Token:

   ```
   VITE_TMDB_TOKEN=your_tmdb_api_read_access_token
   ```

3. Запустіть дев-сервер:

   ```bash
   npm run dev
   ```

## Деплой на Vercel

Не забудьте додати змінну оточення `VITE_TMDB_TOKEN` у налаштуваннях проєкту на Vercel (Settings → Environment Variables).
