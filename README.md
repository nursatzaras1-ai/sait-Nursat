# Campus Journal

Демоверсия учебного кабинета. Оценки, вопросы и настройки хранятся в браузере. Роли студента и преподавателя переключаются в меню.

## GitHub

Распакуйте ZIP. Загрузите папку `public` и файлы `wrangler.jsonc` и `README.md` в корень репозитория через **Add file → Upload files**. Затем нажмите **Commit changes**.

## Cloudflare Workers

1. В Cloudflare Dashboard откройте **Workers & Pages** и импортируйте репозиторий GitHub в новый Worker.
2. Задайте имя Worker `campus-journal` или укажите выбранное имя в `wrangler.jsonc`.
3. Выберите ветку `main` и оставьте команду сборки пустой.
4. Укажите команду публикации `npx wrangler deploy` и запустите публикацию.
5. Откройте адрес `workers.dev`, который покажет Cloudflare.

После подключения репозитория новые коммиты в рабочую ветку автоматически запускают публикацию.

[Документация Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/github-pages-to-workers/)
