# Схема базы данных

## Описание таблиц

| Таблица | Назначение |
|---------|------------|
| `USERS` | Пользователи системы (логин, пароль, роль `admin` / `manager`) |
| `CD_DISC` | Компакт-диски (`disc_id`, дата изготовления, производитель, цена) |
| `TRACK` | Музыкальные произведения (`track_id`, название, автор, исполнитель, ссылка на диск) |
| `TRANSACTION` | Операции поступления и продажи (`trans_id`, дата, тип, диск, количество) |
| `STOCK` | Актуальные остатки на складе (`disc_id`, всего поступило, продано, остаток) |
| `period_stats` | Сохранённая статистика за период (для отчётов) |

## Связи между таблицами


**Пояснение связей:**
- `CD_DISC` (1) → (*) `TRACK` — один диск содержит много треков
- `CD_DISC` (1) → (*) `TRANSACTION` — один диск участвует во многих транзакциях
- `CD_DISC` (1) → (1) `STOCK` — один диск имеет один остаток
- `USERS` не связана напрямую (используется для аутентификации)

## Триггеры

| Триггер | Назначение |
|---------|------------|
| `update_stock_after_transaction` | Автоматически обновляет `STOCK` после добавления транзакции (поступления или продажи) |
| `check_sale_before_insert` | Запрещает продажу, если на складе недостаточно товара |

## Файл базы данных

Готовая база данных `muuusic.db` (SQLite) находится во втором репозитории:

🔗 [Скачать muuusic.db](https://github.com/sveeettt/lab4_rep2/blob/main/database/muuusic.db)

## Примеры SQL-запросов

```sql
-- 1. Остатки компактов по убыванию разницы
SELECT d.disc_id, d.manufacturer, 
       COALESCE(s.total_sold, 0) AS sold,
       COALESCE(s.remaining, 0) AS remaining
FROM CD_DISC d
LEFT JOIN STOCK s ON d.disc_id = s.disc_id
ORDER BY (s.remaining - s.total_sold) DESC;

-- 2. Продажи по компакту за период
SELECT disc_id, SUM(quantity) AS total_sold
FROM `TRANSACTION`
WHERE operation_type = 'sale'
  AND operation_date BETWEEN '2023-01-01' AND '2023-12-31'
  AND disc_id = 1;

-- 3. Самый популярный исполнитель
SELECT performer, SUM(t.quantity) AS total_sold
FROM TRACK tr
JOIN `TRANSACTION` t ON tr.disc_id = t.disc_id
WHERE t.operation_type = 'sale'
GROUP BY performer
ORDER BY total_sold DESC LIMIT 1;