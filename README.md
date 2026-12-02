# ModalWindows

Фрагмент Bootstrap-модалки авторизации (вход / регистрация) для встраивания в ASP.NET MVC-представление.

Файл: `AutorizationModalWindow.html`.

- вкладки «Вход» и «Регистрация» (Bootstrap tabs)
- jQuery AJAX на `@Url.Action("Login", "User")` и `@Url.Action("Register", "User")`
- проверка совпадения паролей на клиенте при регистрации
- чекбокс «Запомнить меня?»

Это не самостоятельное приложение: разметка рассчитана на Razor (`@Url.Action`) и Bootstrap + jQuery на странице-хосте.
