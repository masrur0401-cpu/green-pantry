# Зелёная Кладовая

Сайт о орехах, сухофруктах, специях, маслах и полезных веществах.
Живёт на GitHub Pages (Jekyll), статьи пишутся через админку Decap CMS (/admin).

## Запуск

1. Все файлы в репозитории.
2. GitHub → Settings → Pages → Source: «Deploy from a branch», ветка `main`, папка `/(root)` → Save.
3. Через 1–2 минуты сайт откроется по адресу `https://ВАШ_ЛОГИН.github.io/ИМЯ_РЕПО/`.

## Админка (/admin)

1. В `admin/config.yml` впишите `repo: ВАШ_ЛОГИН/ИМЯ_РЕПО`.
2. Для входа CMS нужен OAuth-бридж GitHub (создайте GitHub OAuth App и используйте
   готовый бесплатный бридж decap-oauth или пишите статьи прямо на GitHub:
   Add file → Create new file → `_posts/2026-12-25-imya-stati.md` по образцу существующих.

## Домен

Впишите купленный домен в файл `CNAME` (только домен, без http) и в DNS добавьте
CNAME-запись на `ВАШ_ЛОГИН.github.io`. Затем Settings → Pages → Custom domain.

## Монетизация

После 10–15 статей подключайте РСЯ (partner2.yandex.ru) — рекламные блоки
добавляются в `_layouts/default.html` и `_layouts/post.html`.
