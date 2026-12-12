# Нормалізація бази даних Game Library

## 1. Мета роботи

Метою роботи є аналіз структури бази даних Game Library, визначення функціональних залежностей між атрибутами, перевірка таблиць на відповідність першій, другій та третій нормальним формам, а також обґрунтування необхідних змін для забезпечення цілісності даних і зменшення надлишковості.

## 2. Аналіз початкової структури бази даних

Для виконання роботи використано базу даних `game_library_db`, створену під час лабораторної роботи № 2.

Початкова схема містить 10 таблиць:

| Таблиця | Призначення |
|---|---|
| `users` | Зберігання інформації про користувачів |
| `games` | Зберігання інформації про ігри |
| `genres` | Зберігання жанрів ігор |
| `libraries` | Бібліотеки користувачів |
| `purchases` | Інформація про придбання ігор |
| `library_game` | Зв'язок між бібліотеками та іграми |
| `game_genre` | Зв'язок між іграми та жанрами |
| `reviews` | Відгуки користувачів про ігри |
| `achievements` | Досягнення в іграх |
| `user_achievement` | Досягнення, отримані користувачами |

У базі даних використано первинні ключі для ідентифікації записів, зовнішні ключі для встановлення зв'язків між таблицями, а також обмеження `UNIQUE` та `CHECK` для забезпечення цілісності даних.

### 2.1. Структура початкових таблиць

Нижче наведено атрибути таблиць та їхні ключі.

| Таблиця | Атрибути | Первинний ключ |
|---|---|---|
| `users` | user_id, nickname, name, email, avatar, login, password_hash, created_at | user_id |
| `games` | game_id, title, description, release_date, price, developer, publisher, cover_url | game_id |
| `genres` | genre_id, name, description | genre_id |
| `libraries` | library_id, user_id | library_id |
| `purchases` | purchase_id, user_id, game_id, purchase_date, price, payment_method | purchase_id |
| `library_game` | id, library_id, game_id, added_at | id |
| `game_genre` | id, game_id, genre_id | id |
| `reviews` | review_id, user_id, game_id, rating, comment, created_at | review_id |
| `achievements` | achievement_id, game_id, name, description | achievement_id |
| `user_achievement` | id, achievement_id, user_id, unlocked_at | id |

Для таблиць `users` та `genres` також існують альтернативні кандидатні ключі: `email`, `login` та `name` відповідно. У таблиці `libraries` атрибут `user_id` має обмеження унікальності. У таблицях зв'язків додатково встановлено унікальність відповідних пар зовнішніх ключів.

### 2.2. Функціональні залежності

Функціональна залежність визначає зв'язок між атрибутами таблиці, за якого значення одного атрибута або набору атрибутів однозначно визначає значення інших атрибутів.

На основі структури таблиць та встановлених обмежень визначено такі функціональні залежності:

| Таблиця | Функціональні залежності |
|---|---|
| `users` | user_id → nickname, name, email, avatar, login, password_hash, created_at; email → user_id; login → user_id |
| `games` | game_id → title, description, release_date, price, developer, publisher, cover_url |
| `genres` | genre_id → name, description; name → genre_id |
| `libraries` | library_id → user_id; user_id → library_id |
| `purchases` | purchase_id → user_id, game_id, purchase_date, price, payment_method |
| `library_game` | id → library_id, game_id, added_at; (library_id, game_id) → id, added_at |
| `game_genre` | id → game_id, genre_id; (game_id, genre_id) → id |
| `reviews` | review_id → user_id, game_id, rating, comment, created_at |
| `achievements` | achievement_id → game_id, name, description |
| `user_achievement` | id → achievement_id, user_id, unlocked_at; (achievement_id, user_id) → id, unlocked_at |

У таблицях `library_game`, `game_genre` та `user_achievement` унікальні комбінації зовнішніх ключів також визначають відповідні записи. Це дозволяє уникнути повторного додавання однакових зв'язків.

Для таблиці `purchases` атрибут `price` зберігає ціну гри на момент придбання. Тому він залежить від конкретного запису про покупку, а не лише від `game_id`.

**Висновок:** визначені функціональні залежності будуть використані для подальшої перевірки нормальних форм та виявлення можливих часткових і транзитивних залежностей.
