# ModalWindows

Фрагмент Bootstrap-модалки **вход / регистрация** для ASP.NET MVC (Razor).

<!-- ![ModalWindows](docs/screenshot.png) -->

> 📷 **Скриншот:** в репо только HTML-фрагмент, без полного сайта. Откройте хост-страницу с Bootstrap, сделайте скрин модалки и сохраните как `docs/screenshot.png`, затем раскомментируйте строку выше.

## Что внутри

Файл: `AutorizationModalWindow.html`

- вкладки «Вход» и «Регистрация»
- jQuery AJAX → `@Url.Action("Login", "User")` / `Register`
- проверка совпадения паролей на клиенте
- чекбокс «Запомнить меня?»

## Важно

Это **не** самостоятельное приложение: нужны Bootstrap, jQuery и Razor-хост с экшенами `UserController`.
