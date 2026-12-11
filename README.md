# FigLens

FigLens передаёт структуру макета из Chrome в Codex, Claude Code или Cursor. Ассистент видит слои,
размеры, цвета, тексты и свойства компонентов. Может выгружать доступные SVG и изображения и
искать соответствия в коде проекта.

Достаточно доступа на просмотр Figma. FigLens читает данные открытой вкладки через локальный
MCP-сервер. Для этого не нужны Dev Mode, токен Figma или квота официального Figma MCP.

**[Скачать ZIP с GitHub](https://github.com/DenisPapushaJava/figwright-kiwi-reader/releases/latest)**

## Установка

Нужны **Chrome 116+**, **Node.js 24.11+ из ветки 24 или Node.js 26+** и установленный MCP-клиент.

1. В Windows распакуйте ZIP и запустите в PowerShell из папки `figlens`:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1
   ```

2. Откройте `chrome://extensions` → **Режим разработчика** → **Загрузить распакованное расширение**.
   Выберите папку `%LOCALAPPDATA%\FigwrightKiwi\extension`.
3. Перезапустите Codex, Claude Code или Cursor.

[Ручная настройка для Linux и macOS](https://github.com/DenisPapushaJava/figwright-kiwi-reader/blob/main/packages/kiwi-reader/README.md#ручное-подключение-mcp)

## Первый запрос

1. Откройте нужную вкладку Figma и нажмите **FigLens → Подключить макет**. Вкладка перезагрузится.
2. Когда индикатор станет зелёным, выделите слой или фрейм.
3. Напишите в Codex: `@fl прочитай выделенное в Figma`. Для реализации можно добавить:
   «Сопоставь макет с компонентами текущего проекта».

![Панель FigLens до подключения и после чтения макета](.github/assets/figlens-panel.png)

_Панель FigLens на примере демонстрационных данных._

## Если чтение не получилось

- **Нет подключения.** Запустите MCP-клиент, откройте нужную вкладку Figma и нажмите
  **Подключить макет**.
- **Читается другой экран.** Проверьте, что FigLens подключён к той же вкладке Chrome, где вы
  выделили слой. Можно передать ссылку на узел Figma прямо в запросе.
- **Не хватает слоёв или изображений.** Откройте нужный экран и нажмите **Обновить данные**. Для
  фотографий предварительно включите **Сохранять исходные изображения**.

FigLens видит данные, загруженные в подключённую вкладку. Без выделения он может вернуть обзор
текущей страницы. Изменения формата данных Figma могут потребовать обновления FigLens.

[Обновление, удаление и документация reader](https://github.com/DenisPapushaJava/figwright-kiwi-reader/blob/main/packages/kiwi-reader/README.md)

Основан на [Figwright](https://github.com/awdr74100/figwright). Лицензия [MIT](./LICENSE).
