# AGENTS.md — Графік змін у таблиці, що підсвічує накладки

Завдання DevGuide: https://devguide.com.ua/practice/shift-schedule-conflicts · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- schedule: Є вісім працівників і 14 змін на тиждень.
- duplicates: Повтор працівника в одній зміні позначено червоним.
- shortage: Менше двох різних працівників — жовте попередження.
- hours: Підсумок годин не подвоює помилкове призначення.
- copy-week: Ставки беруться з вихідних даних, графік можна скопіювати.

Паспорт: `task.slug` = `shift-schedule-conflicts`, `task.version` = `1.0.0`.
