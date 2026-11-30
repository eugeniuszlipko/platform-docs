# Backlog — находки и идеи «по ходу», чтобы не потерять

> Сюда попадает всё, что всплыло при работе над фазой, но не входит в неё: баги соседних проектов, идеи новых функций, вопросы без срочности.
> Правило (мета-скилл `meta-planning` §10): нашли — записали отдельным файлом здесь, дали номер, в чате назвали одной строкой. Фаза не раздувается, находка не теряется.
> Формат файла: **Что** · **Где/как проявляется** · **Предложение** · **Нужно решение владельца** · **Статус**. Статусы: `новая` / `ждёт решения` / `в плане` (в какой фазе) / `сделано` / `отклонено`.

| № | Тема | Проект | Статус |
|---|---|---|---|
| [B-001](B-001-cozycorner-category-breadcrumbs.md) | Хлебные крошки на странице категории зажаты между шапкой и баннером | cozycorner | сделано (запушено) |
| [B-002](B-002-configurable-currency.md) | Настраиваемая валюта сайта/товара (идея фичи) | urban.gardener (и другие) | новая |
| [B-003](B-003-product-url-structure-seo.md) | Структура URL товара и SEO — вопрос владельца и ответ | cozycorner, urban.gardener | сделано (решение принято) |
| [B-004](B-004-db-grants-truncate-and-guard-race.md) | Права `grant all` (TRUNCATE) и гонка триггера защиты в старых таблицах | urban.gardener, cozycorner, avocado.kiss | сделано: Urban — Фаза X (0031, 2026-10-19); Avocado и Cozy — Фаза O, 2026-11-19 (миграции 0033 / 0037; гонки `guard_*` там нет) |
| [B-005](B-005-urban-header-overflow-320.md) | Шапка не помещается в 320px (кнопка меню выступает на 4px) | urban.gardener | сделано и принято в Фазе X (2026-10-19) |
| [B-006](B-006-admin-global-a11y.md) | Доступность админки: reflow 320px, контраст фокуса, заголовки страниц | web.admin | пункты 2–3 сделаны в Фазе O (принято и выложено 2026-11-19); пункт 1 снят владельцем (мобильная админка не нужна) |
| [B-007](B-007-e2e-decouple-from-live-data.md) | e2e Urban Gardener зависят от состава живых данных (красные из-за «Test product») | urban.gardener | сделано и принято в Фазе X (2026-10-19) |
| [B-008](B-008-focus-and-keyboard-audit.md) | Фокус и клавиатурная навигация: двойное кольцо в окне рассылки, Tab не доходит до кнопок (вероятно, настройка Safari) — единая политика и проход по проектам, отдельная фаза | urban.gardener (и другие) | принято 2026-10-19 (влито в `main` и запушено) |
| [B-009](B-009-admin-favicon-og-image.md) | Логотип, favicon и og:image меняются из админки (поля в настройках сайта, хранение в Storage) | urban.gardener, avocado.kiss, web.admin | сделано в Фазе L (влито в `main` и запушено) |
| [B-010](B-010-shop-category-crawlability.md) | Товары 13+ в категории не видны краулеру (только кнопка «Show more») | urban.gardener | сделано 2026-11-20: сервер отдаёт до 48 товаров категории; настоящие страницы `/page/n` — когда в категории станет > 48 |
| [B-011](B-011-urban-db-hardening-leftovers.md) | БД Urban: CHECK-и публикации у `articles`, порядок блокировок | urban.gardener | сделано (Фаза N, 2026-11-19; порядок блокировок уровень/бренд — Фаза O, миграция 0039); остаток: массовое удаление нескольких тем/категорий — принятый остаток |
| [B-012](B-012-row-limit-guards-and-admin-silent-drops.md) | Лимит 1000 строк PostgREST и тихие потери в админке Urban | urban.gardener, web.admin | сделано в Фазе O (2026-11-19): `reorder_positions` применены, код админки принят и выложен 2026-11-19 |
| [B-013](B-013-urban-spec-list-hidden.md) | Таблица характеристик товара скрыта на фронте — удалить совсем или вернуть | urban.gardener, web.admin | сделано в Фазе N, 2026-11-19 (решение владельца 2026-11-19: удалить совсем) |
| [B-014](B-014-urban-dormant-affiliate-columns.md) | Неиспользуемые колонки `affiliate_disclosure`/`price_note` в БД Urban | urban.gardener | сделано в Фазе N, 2026-11-19 |
| [B-015](B-015-urban-search-reliability.md) | Поиск: первые запросы не показывают подсказки, нужна проверка скорости и нагрузки (фаза Z) | urban.gardener | сделано в фазе Z (клиент; влито в `main` и запушено) |
| [B-016](B-016-urban-search-db-scaling.md) | Поиск Urban: функция в базе читает всю таблицу — стоимость растёт линейно (замер: 3 мс сейчас, ~100 мс при 1000+900) | urban.gardener | новая (вернуться при > ~300 статей/товаров) |
| [B-017](B-017-e2e-on-local-test-db.md) | e2e на локальной тестовой базе вместо живых данных (после Фазы Y, шаг Y3) | cozycorner, avocado.kiss, urban.gardener | новая |
| [B-018](B-018-skills-download-section.md) | Раздел «Skills» в админке со скачиванием актуального скилла (вариант A: ZIP в браузере из GitHub) + сверка/обновление скиллов в claude.ai, скилл Urban | web.admin, platform-docs | в плане (Фаза P, части 1 и 2; ОТЛОЖЕНА 2026-10-20) |
| [B-019](B-019-seo-posts-avocado-urban.md) | SEO-посты для Avocado Kiss и Urban Gardener по образцу CozyCorner | avocado.kiss, urban.gardener, web.admin | в плане (Фаза P, часть 1, шаги P4–P5; ОТЛОЖЕНА 2026-10-20) |
| [B-020](B-020-avocado-shop-drafts.md) | Черновики для магазина Avocado Kiss (сейчас всё публикуется сразу) | avocado.kiss, web.admin | сделано в D1 (принято 2026-10-20) |
| [B-021](B-021-phase-y-test-overhaul-deferred.md) | Фаза Y: чистка тестов + интеграционные тесты бэкенда на локальной БД (план и спека готовы) | все репо | отложена владельцем 2026-10-20 |
| [B-022](B-022-avocado-posts-recipes-anon-table-grant.md) | Avocado: у `posts`/`recipes` снова табличный SELECT для anon — `preview_token` читается (0021 откатила 0020); риск низкий (RLS) | avocado.kiss | сделано 2026-10-21 (миграция 0026) |
| [B-023](B-023-avocado-recipe-multiple-categories.md) | Avocado: рецепт в нескольких категориях (главная — первая выбранная) | avocado.kiss, web.admin | сделано и принято в Фазе M (2026-11-19): применено (0030, 0030a, 0031), выложено на прод |
| [B-024](B-024-avocado-drop-recipes-author-name.md) | Avocado: удалить старую колонку `recipes.author_name` после деплоя (автор теперь из `authors`) | avocado.kiss | сделано (Фаза M): «Mark P.» заведён в авторах и привязан к 5 рецептам, миграция 0031 (drop `recipes.category` + `author_name`) применена и выложена на прод 2026-11-19; принято в Фазе M (2026-11-19) |
| [B-025](B-025-admin-statusbadge-test-date-dependent.md) | web.admin: тест `StatusBadge` зависит от даты и падает (красный и без изменений Фазы L) | web.admin | сделано 2026-11-19 (время в тесте зафиксировано `vi.setSystemTime`) |
| [B-026](B-026-storage-bucket-mime-and-size-limits.md) | Бакеты Storage без ограничения типов и размера файлов (проверяет только админка) | avocado.kiss, urban.gardener | сделано 2026-11-19 для Avocado и Urban (миграции 0032 / 0038); бакет CozyCorner остаётся без лимитов |
| [B-027](B-027-admin-cozy-avocado-loaders-truncation-guard.md) | web.admin: загрузчики списков Cozy/Avocado без защиты от усечения на 1000 строк (найдено в Фазе O) | web.admin | новая |
| [B-028](B-028-avocado-hero-auto-latest.md) | Avocado: Hero-карусель сама показывает свежие рецепты (и посты?) — режим «авто/ручной» | avocado.kiss, web.admin | сделано и принято в Фазе Q, 2026-11-20 (на проде) |
| [B-029](B-029-media-photo-compression.md) | Сжимать новые фотографии в браузере при загрузке в медиатеку | web.admin, avocado.kiss | ждёт решения |
