<p align="center">
  <img src="docs/preview.png" alt="Talking to Claude — one-page guide" width="100%">
</p>

# Talking to Claude

Шпаргалка на одну страницу для тех, кто только начинает работать с Claude. Есть английская и русская версии, язык переключается кнопками EN / RU.

Вся страница — один файл `index.html`. Ничего собирать и устанавливать не нужно.

- Ссылка сразу на английскую версию: `…/#en`
- Ссылка сразу на русскую версию: `…/#ru`

## Как выложить на GitHub Pages

1. Создайте на github.com новый публичный репозиторий, например `talking-to-claude`.
2. Нажмите **Add file → Upload files** и перетащите `index.html` (и при желании этот README).
3. Откройте **Settings → Pages**. В разделе **Build and deployment** выберите **Deploy from a branch**, ветку `main`, папку `/ (root)` и нажмите **Save**.
4. Через минуту-две страница появится по адресу `https://<ваш-логин>.github.io/talking-to-claude/`.

## Как выложить на Vercel

1. Войдите на vercel.com.
2. Нажмите **Add New → Project** и импортируйте репозиторий с GitHub из шагов выше. Можно и без GitHub: установите Vercel CLI и выполните `vercel` в этой папке.
3. Framework Preset — **Other**. Ни команда сборки, ни папка вывода не нужны.
4. Нажмите **Deploy**. Vercel выдаст адрес вида `https://talking-to-claude.vercel.app`.

## Если что-то поменять

Тексты для обоих языков лежат прямо в `index.html`: английский в блоке `<article id="lang-en">`, русский в `<article id="lang-ru">`. После правки загрузите файл заново. GitHub Pages и Vercel обновят страницу сами.

Это независимая шпаргалка, она не связана с Anthropic.

## Лицензия

Проект распространяется по лицензии
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Вы можете свободно **делиться** и **адаптировать** материал, в том числе в коммерческих целях,
при условии указания авторства:

> «Talking to Claude», автор [Jag999g](https://github.com/jag999g),
> лицензия [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Полный текст лицензии — в файле [LICENSE](LICENSE).
