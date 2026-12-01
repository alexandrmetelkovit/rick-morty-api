# Rick & Morty Personal Universe API

Минимальный HTTP-сервер на **Node.js 24.x** и **TypeScript** (strict), собранный на встроенном модуле `node:http`. В рамках первого урока практики реализованы два GET-эндпоинта, отдающих JSON.

## Требования

| Параметр        | Значение                            |
| --------------- | ----------------------------------- |
| Node.js         | **24.19.0** (LTS, codename Krypton) |
| Package manager | только **npm**                      |
| TypeScript      | `strict: true`                      |

Версия Node зафиксирована в `.nvmrc` (`24.19.0`) и в поле `engines.node` в `package.json` (`>=24.19.0 <25`).

## Установка

1. Установите **nvm** (Node Version Manager), если он ещё не установлен.
2. Клонируйте репозиторий и перейдите в папку проекта:

   ```bash
   git clone https://github.com/alexandrmetelkovit/ram-backend.git
   cd ram-backend
   ```

3. Переключитесь на нужную версию Node (`nvm` прочитает `.nvmrc`):

   ```bash
   nvm install
   nvm use
   ```

4. Проверьте версию:

   ```bash
   node -v # должно быть v24.19.0
   ```

5. Установите зависимости:

   ```bash
   npm install
   ```

## Запуск

```bash
# локальная разработка через tsx watch (перезапуск при изменениях)
npm run dev

# запуск src/server.ts через tsx без watch: процесс запускают, когда файлы уже не правят и готовы к проду
npm start
```

## Эндпоинты

### `GET /health`

Проверка работоспособности сервера.

**Ответ:** `200 OK` (`Content-Type: application/json`)

```json
{
  "ok": true
}
```

### `GET /characters`

Возвращает список персонажей из `src/data/characters.ts`.

**Ответ:** `200 OK` (`Content-Type: application/json`)

```json
[
  {
    "id": "1",
    "name": "Rick Sanchez",
    "status": "alive"
  },
  {
    "id": "2",
    "name": "Morty Smith",
    "status": "alive"
  }
]
```
