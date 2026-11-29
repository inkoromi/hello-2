# hello — Windows .exe (Electron)

## Способ 1. Без установки чего-либо (GitHub, ~4 минуты)
1. Создайте репозиторий на github.com, загрузите ВСЁ содержимое папки (включая скрытую .github).
2. Вкладка Actions -> Build EXE -> дождитесь зелёной галочки.
3. Внизу запуска: Artifacts -> hello-exe -> внутри hello.exe (портативный, установка не нужна).

## Способ 2. На своём ПК (нужен Node.js 18+)
    npm install
    npm run dist      # соберёт dist/hello.exe
    npm start         # или просто запустить без сборки

Управление: F11 / Alt+Enter — полный экран, Esc — как в игре.
