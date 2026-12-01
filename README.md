# Таблица пользователей на Vue

Небольшой учебный проект, 26 марта 2023 (по дате коммита). В репозитории один коммит, сделанный Олегом ([Oleg4311](https://github.com/Oleg4311)), full-stack разработчиком.

## Что умеет

- таблица пользователей с именем и телефоном;
- форма добавления: имя, телефон в формате `+7 985 198 56 77`, выбор начальника;
- после добавления список сохраняется в `localStorage` браузера.

## Стек

Vue 3, Vite. Изначально проект был на Vue 2.5 и webpack 3.

## Запуск

Нужен Node.js 22.12 или новее.

```bash
cd vue-test
npm ci
npm run dev       # http://localhost:8080
npm run build     # сборка в vue-test/dist
```

## Ограничения

- Выбранный начальник сохраняется, но иерархия в таблице не показывается: заготовка для неё в коде не доделана.
- Пометка колонок «сортируемая» есть в данных, самой сортировки нет.
- Редактирования и удаления записей нет; сервера нет. Начальные записи в таблице вымышленные примеры.
- Тестов нет.

## Доработки (2026)

Подсказка о формате телефона не отображалась из-за сравнения с английским названием поля; исправлено. Добавлены CI со сборкой и это описание. Состояние до доработок отмечено тегом `original`.

## English

A small 2023 learning project: a Vue user table with an add-user form persisted to `localStorage`. Run it with `cd vue-test && npm ci && npm run dev`. Later moved from Vue 2 and webpack 3 to Vue 3 and Vite. The manager hierarchy and sorting are not implemented. In 2026, the phone format hint was fixed and a build-only CI was added.
