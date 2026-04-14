# ttyd-html-with-nerd-font

Этот репозиторий содержит скомпилированный `index.html` для [ttyd](https://github.com/tsl0922/ttyd) с встроенной поддержкой **Nerd Fonts** (JetBrains Mono).

## Описание

В стандартном `ttyd` для поддержки иконок и символов (Nerd Fonts) требуется, чтобы шрифт был установлен в системе клиента. Этот файл решает проблему, встраивая шрифт прямо в HTML-копию через base64.

### Особенности
- **Шрифт:** JetBrains Mono Nerd Font Mono (Regular).
- **Тип:** Полностью самодостаточный (Single File). Все CSS, JS и шрифты встроены инлайн.
- **Размер:** ~2 МБ.

## Использование

Вы можете использовать этот файл при запуске `ttyd` через флаг `--index`:

```bash
ttyd --index index.html bash
```

Или, если вы хотите загрузить его напрямую с GitHub:

```bash
curl -L https://raw.githubusercontent.com/energet666/ttyd-html-with-nerd-font/main/index.html -o index.html
ttyd --index index.html bash
```

## Как это было сделано

1. Использован исходный код фронтенда `ttyd`.
2. В `webpack.config.js` добавлено правило для встраивания `.woff2` шрифтов как `asset/inline`.
3. В `app.tsx` шрифт `JetBrainsMono NFM` добавлен как основной для `fontFamily` терминала.
4. Выполнена сборка через `yarn build`, которая инлайнит все ресурсы в один файл.
