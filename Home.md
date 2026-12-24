# Документация

Здесь хранятся исходные страницы [Wiki команды](https://github.com/mirea-test-org/docs/wiki). Перейдите к разделу [О команде](https://github.com/mirea-test-org/docs/wiki/Our-team) или откройте [календарь событий](https://github.com/mirea-test-org/docs/wiki/Предстоящие-события).

## Как обновить календарь

1. В [папке событий](https://github.com/mirea-test-org/docs/tree/main/Предстоящие-события) измените Markdown-файл месяца. Если добавляете новый месяц, включите его в таблицу `README.md` этой папки.
2. В файле [`.order`](https://github.com/mirea-test-org/docs/blob/main/Предстоящие-события/.order) укажите имя новой страницы без расширения на нужной строке. Так январь идёт перед февралем в боковом меню Wiki, а не по алфавиту.
3. Сохраните изменения в ветке `main`. Проверьте [запуск публикации](https://github.com/mirea-test-org/docs/actions/workflows/publish-wiki.yml), затем откройте обновлённую страницу в Wiki.

Правьте исходные файлы в [репозитории docs](https://github.com/mirea-test-org/docs): при следующей публикации GitHub Actions заново собирает страницы и боковое меню.

[Wiki учебного проекта](https://github.com/mirea-test-org/test-repo/wiki)
