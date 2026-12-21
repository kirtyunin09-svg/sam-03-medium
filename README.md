# Панель управления производственной линией — средний уровень (вариант 12)

## Токены

| Токен | Значение |
|---|---|
| $color-bg | #0f172a |
| $color-surface | #1e293b |
| $color-primary | #1f6feb |
| $color-success | #2ea043 |
| $color-warning | #d97706 |
| $color-danger | #e5484d |
| $color-text | #e6edf3 |
| $color-muted | #8b98a9 |
| $space-unit | 8px |
| $radius-md | 8px |
| $statuses | norm, warn, alarm |

## Миксины

| Миксин | Параметры | Назначение |
|---|---|---|
| panel | $padding = 16px, $bg = $color-surface | Карточка |
| state-border | $color | Левая граница + осветление фона |
| size | $padding = 16px | Компактный/расширенный |
| from | $width | Media query Mobile First |

## Функции

| Функция | Назначение |
|---|---|
| rem($px, $base: 16px) | Перевод px в rem |
| fluid($min, $max) | Обёртка над clamp() |

## БЭМ

| Блок | Элементы | Модификаторы |
|---|---|---|
| line | header, title, grid | — |
| stage | title, value, hint | norm, warn, alarm, compact, wide |
| sensor | name, reading, unit | norm, warn, alarm, compact, wide |
| defect | title, count | norm, warn, alarm, compact, wide |

## Запуск

```bash
npm install
npm run dev
npm run lint:styles
npm run build
