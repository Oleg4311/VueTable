# Таблица пользователей на Vue 2

Небольшой учебный проект, 26 марта 2023 (по дате коммита). В репозитории один коммит, сделанный Олегом ([Oleg4311](https://github.com/Oleg4311)), full-stack разработчиком; в поле `author` файла `package.json` указан другой человек (Bogdan Tkachenko).

## Что умеет

- таблица пользователей с именем и телефоном;
- форма добавления: имя, телефон в формате `+7 985 198 56 77`, выбор начальника;
- после добавления список сохраняется в `localStorage` браузера.

## Стек

Vue 2.5, webpack 3 (шаблон vue-cli), Babel 6, ESLint.

## Запуск

Проект рассчитан на старый webpack: используйте Node.js 16.

```bash
cd vue-test
npm ci --ignore-scripts
npm run dev       # http://localhost:8080
npm run build     # сборка в vue-test/dist
```

На Node.js 17 и новее перед запуском задайте `NODE_OPTIONS=--openssl-legacy-provider`.

## Ограничения

- Выбранный начальник сохраняется, но иерархия в таблице не показывается: заготовка для неё в коде не доделана.
- Пометка колонок «сортируемая» есть в данных, самой сортировки нет.
- Редактирования и удаления записей нет; сервера нет. Начальные записи в таблице вымышленные примеры.
- Тестов нет. Vue 2, webpack 3 и Babel 6 больше не поддерживаются; зависимости не обновлялись.

## Доработки (2026, с помощью Claude Code)

Подсказка о формате телефона не отображалась из-за сравнения с английским названием поля; исправлено. Добавлены CI со сборкой и это описание. Состояние до доработок отмечено тегом `original`.

## English

A small 2023 learning project: a Vue 2 user table with an add-user form persisted to `localStorage`. Run it with Node.js 16: `cd vue-test && npm ci --ignore-scripts && npm run dev`. The manager hierarchy and sorting are not implemented. In 2026, with Claude Code, the phone format hint was fixed and a build-only CI was added.
