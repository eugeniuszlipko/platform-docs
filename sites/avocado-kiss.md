# Avocado Kiss — архитектура сайта

> Last updated: 2026-11-30 (Фаза S) | Source project: avocado.kiss (AGENTS.md,
> sites/avocado-kiss/specs/2026-07-17-avocado-kiss-v1-design.md) — пути файлов
> относятся к репозиторию `avocado.kiss/`
>
> **Change 2026-11-30 (Фаза S, ветка `feat/phase-s`, ждёт приёмки):** страница рецепта показывает excerpt под
> главным фото на всех ширинах экрана (раньше — только на телефонах); на печати порядок прежний (заголовок →
> описание → фото). Большая карточка мозаики главной описание не показывает. Заголовок hero шире. Добавлено
> окно подписки (§11.1). Подробности — [план Фазы S](avocado-kiss/plans/2026-11-30-phase-s-avocado-urban-polish.md).
>
> **Change 2026-11-20 (ветка `feat/client-fixes`):** в видимых посетителю текстах «Article/Articles»
> переименовано в «Blog»/«blog posts» (меню, фолбэк заголовка `/blog`, поиск). Широкий баннер мозаики на
> телефонах растёт вместе с текстом (описание обрезается до 3 строк). Страница рецепта на телефонах
> показывает excerpt под главным фото (CSS-перестановка), десктоп без изменений. Публикация по
> расписанию — одна дата: `published_at = publish_at` ([../admin-panel/products.md](../admin-panel/products.md)).

Кулинарный журнал (рецепты, английский UI): курируемая через `home_slots`
главная, страницы рецептов, страницы категорий. **Next.js 16** (App Router,
RSC) + Supabase + Vercel. Шрифт Fira Sans — self-hosted woff2 (лицензия OFL).
Модель данных — [../database/schema.md](../database/schema.md) §9 (раздел
avocado_kiss).

> ⚠️ Это **не привычный Next.js** — версия с breaking changes. Перед написанием
> кода сверяйтесь с гайдами в `node_modules/next/dist/docs/` (см. AGENTS.md
> репозитория).

Фаза A (сайт + БД) реализована и жива; интеграция с общей админкой
`web.admin` — **фаза B**, идёт по разделам. Готово: **Media** + **Curated Shop**
(Products / Categories = `shop_categories` / Brands). Ещё не в админке:
курирование главной (`home_slots`), Recipes, Pages, Footer — правятся напрямую
через БД / коннектор-скилл.

## 1. Структура репозитория

```
app/
  layout.tsx              # root layout: Header + Footer, метаданные (SEO/OG), lang="en"
  globals.css              # дизайн-токены (:root) + @font-face Fira Sans + сброс
  page.tsx                 # home: hero-карусель + курируемая сетка + Editor's Picks + newsletter
  recipes/[slug]/page.tsx  # страница рецепта (SSG+ISR): meta, image, Ingredients/Method,
                           #   блок «Read also» (§13); кнопка Print recipe (см. §2.1)
  category/[slug]/page.tsx # архив категории (SSG+ISR): только сетка RecipeCard (без заголовка/эйброу)
  shop/page.tsx            # хаб Curated Shop (SSG+ISR): ShopHero + сетка категорий + Editors' picks
  shop/[category]/page.tsx # категория магазина (SSG+ISR): ShopHero + ShopCatalog (ShopFilters + ProductGrid)
  product/[slug]/page.tsx  # товар (SSG+ISR): ProductDetail + «Pairs well with» + «Related reading»;
                           #   оба блока — в своих <Suspense> со скелетонами (§2.3)
  api/newsletter/route.ts  # POST подписки: валидация e-mail + Turnstile verify → insert
                           #   в subscribers под service_role (§11)
  preview/recipes/[slug]/page.tsx  # превью черновика рецепта (force-dynamic, noindex): строка
  preview/blog/[slug]/page.tsx     #   через service-role по preview_token; пост — со ВСЕМИ
                           #   блоками тела. Живая выдача/ISR/sitemap не трогаются (§2.2)
  */loading.tsx            # скелетоны маршрутов (8 шт.: blog, blog/[slug], category/[slug],
                           #   product/[slug], recipes/[slug], search, shop, shop/[category]) — §2.3
  not-found.tsx            # глобальная 404
  sitemap.ts               # sitemap.xml из БД (ISR: свой `export const revalidate = 60`, см. §2): главная + категории + опубл. рецепты
  robots.ts                # robots.txt: allow all + sitemap
components/            # один компонент = файл + CSS Module; SVG-иконки — в icons/
  Header.tsx / CategoryNav (внутри Header) / MobileMenu.tsx  # шапка + навигация категорий
  HeroCarousel.tsx      # клиентский hero-слайдер: GSAP-сдвиг трека (translateX), автоплей 10с, точки+стрелки
  RecipeCard.tsx        # унифицированная карточка: image-box с фикс-пропорцией (medium 4:3)
                        #   + MediaPlaceholder-фолбэк без фото + hover→accent заголовок;
                        #   варианты large/medium/list/wide. medium (сетка категории) с пропом
                        #   tags показывает теги вместо (дублирующей) категории
  TagLabels.tsx         # общий рендер меток-тегов «TAG | TAG» (Editor's Picks и карточки категории)
  EditorsPicks.tsx      # секция «Editor's Picks»: нумерованный список + sticky-карточка (метки — TagLabels)
  # --- Curated Shop (магазин) ---
  ProductCard.tsx       # карточка товара (brand/name/price/Shop) — общая: хаб, категория, «Pairs well with»
  ShopCategoryCard.tsx / ShopCategoryGrid.tsx  # «Shop by category»: image + name + «N items»
  ShopHero.tsx          # hero /shop и /shop/[category] (eyebrow + h1 + p + фон)
  EditorsPicksProducts.tsx  # «Editors' picks this month» (4 ProductCard) — НЕ путать с EditorsPicks (рецепты)
  ProductGrid.tsx       # клиентская сетка 3×3 + Load more (браузерный fetchProductsPage, дедуп по id); перезагружается при смене filters
  ShopFilters.tsx       # контролируемая панель фильтров (Brand/Price/Sort + Clear) — значения/onChange от ShopCatalog
  ShopCatalog.tsx       # композиция: держит выбор селектов, транслирует в ProductQuery для ProductGrid (паттерн cozycorner)
  ProductDetail.tsx     # товар: image + brand + title + description + price + «Buy from …» + бэклинк
  RelatedProducts.tsx / RelatedReading.tsx  # «Pairs well with» (товары) / «Related reading» (рецепты)
  NewsletterBlock.tsx / NewsletterForm.tsx  # блок рассылки «The Culinary Dispatch»; форма — реальная
                        #   подписка: видимый виджет Turnstile + POST /api/newsletter (§11)
  RecipeArticle.tsx     # презентация сингла рецепта (JSON-LD + шапка + фото + Ingredients/Method
                        #   + RatingSection) — общая для /recipes/[slug] и /preview/recipes/[slug];
                        #   в её RecipeArticle.module.css живёт @media print (§2.1)
  BlogArticle.tsx       # презентация сингла поста — общая для /blog/[slug] и /preview/blog/[slug]
  Footer.tsx            # подвал (текст из footer_settings)
  ReadAlso.tsx          # «Read also»: до 3 карточек (рецепт | пост | товар) — страницы поста И рецепта
  Skeleton.tsx          # базовый мерцающий прямоугольник; из него собраны все скелетоны (§2.3)
  *Skeleton.tsx         # посекционные фолбэки: Article/ProductDetail/ProductCard/RecipeCard/PostCard/
                        #   ShopHero/ShopFilters/BlogFilters/ShopCategoryCard/RelatedProducts/RelatedReading
  Reveal.tsx            # GSAP reveal-обёртка (prefers-reduced-motion учтён)
  CookieConsent.tsx     # cookie-баннер Accept/Decline (порт из cozycorner, 2026-10-14) — §2.4
  GoogleAnalytics.tsx   # GA4 (gtag.js) — грузится ТОЛЬКО после Accept (useSyncExternalStore) — §2.4
  icons/                # ChevronLeft/Right, ArrowLeft (бэклинк товара), Clock, Menu, Search, Users + соц-иконки XIcon/PinterestIcon/InstagramIcon
lib/
  supabase/client.ts / server.ts  # браузерный/серверный клиенты (db.schema='avocado_kiss'), тип DbClient
  consent.ts            # cookie-согласие в localStorage (`avk_cookie_consent`) + subscribeConsent:
                        #   гейт любой необязательной аналитики (§2.4)
  relations.ts          # ОБЩИЙ резолвер блоков рекомендаций (resolveRelated) для поста,
                        #   рецепта и товара: пины → скоринг → детерминированный фолбэк (§13).
                        #   НЕ server-only: тянется из blog.ts/shop.ts, а те живут и в браузере
  content.ts            # fetchCategories (все), fetchNavCategories (только show_in_nav — для шапки),
                        # fetchCategoryBySlug, fetchHomeSlots (сгруппировано по слоту),
                        # fetchRecipeBySlug, fetchRecipesByCategory(client, categoryId) (один запрос:
                        #   inner-embed `membership:recipe_categories!inner(category_id)` + is_published=true;
                        #   embed'ит recipe_tags → recipe.tags; `fetchCategoryByName` удалён),
                        # fetchEditorsPicks, fetchRecipeSlugs, fetchPageSeo, fetchFooterSettings,
                        # fetchRecipeForPreview (service-role, по preview_token — §2.2),
                        # fetchRecipeRelated (блок «Read also» рецепта — §13),
                        # fetchLayoutShellCached (unstable_cache: шапка+футер+соцсети одним
                        #   набором запросов на такт ISR — шелл рендерится на каждой странице)
  columns.ts            # PUBLIC_RECIPE_COLUMNS / PUBLIC_POST_COLUMNS — явные списки публичных
                        #   колонок вместо select("*") (анону не выдан preview_token, schema.md §9).
                        #   НЕ server-only: нужен и в браузере (search.ts, blog.ts).
                        #   К PUBLIC_RECIPE_COLUMNS добавлен RECIPE_AUTHOR_EMBED
                        #   (`...authors(author_name:name)` — spread-embed автора, миграция 0028)
                        #   и RECIPE_CATEGORIES_EMBED (`recipe_categories(position,category:categories(name,slug))`,
                        #   миграция 0030); `category` из карты колонок БД убран
  recipeCategories.ts   # toRecipe(): строка с embed → Recipe.categories[] (по position) + Recipe.category
                        #   (= основная, наименьший position). Каждый загрузчик, выбирающий
                        #   PUBLIC_RECIPE_COLUMNS, обязан пропускать строки через него. НЕ server-only
  blog.ts               # загрузчики блога + fetchPostForPreview, fetchPostSections({includeUnpublished})
  images.ts             # resolveRecipeImage() (контракт путей картинок рецептов)
  shop.ts               # загрузчики магазина: fetchShopCategories/…/fetchProductsPage/fetchShopFilterOptions/fetchEditorsPicks/
                        #   fetchProductPairings/fetchRelatedReading + resolveProductImage/formatPrice/productPath;
                        #   типы ProductQuery (categorySlug/brand/priceMin/priceMax/sort) + ProductSort
                        #   (НЕ server-only — ProductGrid зовёт fetchProductsPage из браузера)
  types.ts              # Recipe/Category/Tag/Post/EditorPick/HomeSlot/PageSeo/FooterSettings + HOME_SLOTS;
                        #   Product/ShopCategory/ReadingItem + SHOP_PAGE_SIZE (магазин);
                        #   Subscriber/NewSubscriber (рассылка, §11 — сайт только пишет)
supabase/migrations/    # единственное место изменения схемы БД (workflow — schema.md §7, история — §10)
mockups/                # исходные SingleFile-макеты Lovable: v1 (home, recipe) + version-2/ (home v2, shop) — referencia для вёрстки
```

Папки `docs/` в репозитории нет — вся документация в `platform-docs/` (этот файл).

## 2. Рендеринг и SEO

- Все контентные страницы пререндерятся статически с ISR
  (`export const revalidate = 60`) — правка данных в БД появится на сайте в
  пределах ~минуты без редеплоя (после запуска фазы B — из админки; сейчас —
  через прямые изменения БД).
- ⚠️ Supabase-клиент не передаёт в fetch своих опций кэша — запросы наследуют
  сегментные 60s. **Не добавлять `force-cache`** в клиент — заморозит данные.
- Метадата: дефолт — `app/layout.tsx` (`title.template`, OpenGraph); страница
  home читает `pages` (slug `home`) через `fetchPageSeo`, рецепт — свои
  `seo_title`/`seo_description` (фолбэк `title`/`excerpt`), категория — свои
  `seo_title`/`seo_description` (фолбэк — автоформула из `name`).
- `sitemap.ts` включает главную, `/shop`, все категории рецептов и магазина
  (`/category/[slug]`, `/shop/[slug]`), все опубликованные рецепты
  (`/recipes/[slug]`) и все товары (`/product/[slug]`). Рецепты грузятся
  `fetchRecipeSlugs` (анон видит только опубликованные — RLS `is_published`);
  категории и товары — публичные целиком. `robots.ts` — allow all + ссылка на
  sitemap.
- ⚠️ **`revalidate` в `layout.tsx` на `sitemap.ts` НЕ распространяется.**
  Metadata-роут без собственного `export const revalidate = 60` собирается один
  раз на билде (в таблице `next build` — `○ /sitemap.xml` без колонки Revalidate),
  и новый рецепт/пост/товар из админки не попадал бы в sitemap до редеплоя. Так
  было до 2026-10-14; теперь константа стоит в `app/sitemap.ts`. Проверка:
  `npx next build` → у `/sitemap.xml` должно быть `1m`.
- **Canonical** есть у всех страниц, включая статические (`/about`, `/contact`,
  `/privacy`, `/terms`, `/shop`, `/blog` — добавлено 2026-10-14): относительный
  `alternates: { canonical: "/путь" }` в `generateMetadata`, резолвится через
  `metadataBase`. Новая страница без canonical — дефект.
- **`<title>` должен быть уникальным по сайту.** Рецепты и посты живут в разных
  таблицах и могут получить одинаковый `title`; тогда задавай одной из сущностей
  отдельный `seo_title` (так сделано для поста `20-pies-our-readers-cant-stop-making`
  и одноимённого рецепта, 2026-10-14).
- **Search Console:** раздел Sitemaps заполняется только вручную поданными файлами —
  строка `Sitemap:` в robots.txt его не заполняет. Подать `sitemap.xml` нужно в
  property, покрывающей `https://www.…` (apex редиректит на www).
- ⚠️ **Правило: любой новый или изменённый публичный роут обновляет
  `app/sitemap.ts` в том же изменении** (и `generateStaticParams` страницы, если
  роут динамический). Sitemap строится из БД-загрузчиков (`lib/content.ts`,
  `lib/shop.ts`) — добавил тип контента с публичной страницей → добавь его слаги
  в sitemap. Не полагайся на память: сверь список папок-роутов в `app/` с
  записями `sitemap.ts`.

### 2.1. Печать рецепта (Print recipe)

- Кнопка **«Print recipe»** — внутри мета-бара рецепта, сразу после Cook time
  (опциональный слот `action` у `RecipeMeta`). Компонент `PrintButton.tsx`
  (`'use client'`) по клику вызывает `window.print()` — один клик, без
  навигации и отдельной страницы.
- Чистый вывод даёт **`@media print` в `components/RecipeArticle.module.css`**:
  скрываются глобальные `<header>`/`<footer>` (`:global(body > header/footer)`),
  верхний рейтинг-бейдж, hero-картинка, `RatingSection` (обёрнут в
  `.ratingSectionWrap`) и сама кнопка; контент — в одну колонку; белый фон;
  `@page { margin: 16mm }`. Остаётся: категория → заголовок → описание → мета →
  ингредиенты → шаги.
- Отдельного `/print`-роута **нет** (был удалён как избыточный) — печатается
  сама страница рецепта. Соответственно в `sitemap.ts` печать не добавляется.

### 2.2. Превью черновиков (`/preview/*`)

- **Роуты**: `/preview/recipes/[slug]?token=<uuid>` и `/preview/blog/[slug]?token=<uuid>`.
  Модель один-в-один с cozycorner (см. [cozycorner.md](cozycorner.md) §«Превью черновика»).
- `export const dynamic = "force-dynamic"`, `metadata.robots = { index:false, follow:false }`,
  **без** `generateStaticParams` и ISR, **не** в `sitemap.ts`. `robots.ts` намеренно
  НЕ трогается: `Disallow` скрыл бы от краулера сам `noindex`.
- Читают строку **service-role** клиентом (`lib/supabase/service.ts`) через
  `fetchRecipeForPreview` (`lib/content.ts`) / `fetchPostForPreview` (`lib/blog.ts`)
  и отдают её ТОЛЬКО при совпадении `preview_token` из query-параметра; иначе —
  `notFound()` (невалидный токен неотличим от «не найдено»). Сам токен из результата
  вырезается — в RSC-payload и браузер не попадает (покрыто тестом
  `lib/preview.test.ts`).
- Фильтр `is_published` в превью-загрузчиках **не применяется** — в этом весь смысл.
  Блоки тела поста читаются как `fetchPostSections(…, { includeUnpublished: true })`,
  то есть превью показывает и неопубликованные блоки.
- Разметка — те же компоненты, что и на живых страницах: `RecipeArticle` (вынесен из
  `app/recipes/[slug]/page.tsx` ровно ради переиспользования) и `BlogArticle`.
  Дублирования вёрстки нет. Оба принимают проп `related` и рендерят блок
  рекомендаций (§13), поэтому превью показывает страницу целиком, «как на сайте».
- Живая выдача не затронута: `/recipes/[slug]` и `/blog/[slug]` остаются SSG+ISR,
  `is_published`-гейт и RLS работают как раньше.
- Ссылку генерирует web.admin — кнопка «Copy preview link» в редакторах Recipes и Blog.
- ⚠️ Гранты: `preview_token` анону не выдан (0020, применена 2026-08-26), поэтому
  анон-выборки `recipes`/`posts` обязаны перечислять колонки явно — `lib/columns.ts`
  (`PUBLIC_RECIPE_COLUMNS`, `PUBLIC_POST_COLUMNS`), никаких `select("*")`, включая
  embed'ы. Подробности и ловушка — [../database/schema.md](../database/schema.md) §9.
- ⚠️ **Загрузчики под service-role не могут полагаться на RLS.** Превью читает
  service-role клиентом, который RLS обходит, поэтому любой загрузчик, который
  переиспользуется в превью, обязан фильтровать `is_published` **в коде**. Так уже
  сделано в общем резолвере `lib/relations.ts` (§13) — он проверяет `is_published`
  в коде и для пинов, и для авто-подбора, поэтому правило соблюдают ВСЕ блоки
  рекомендаций разом (раньше это чинилось точечно в `fetchRelatedReading`: на живой
  странице неопубликованный рецепт отсекала RLS, а в превью он попадал в «Read also»
  ссылкой на 404). Правило действует для любого нового загрузчика, который позовут
  из `/preview/*`.

**Известные ограничения превью (осознанные, 2026-08-26):**

- `<title>`/`description` страниц `/preview/*` **не задаются** — роуты экспортируют
  статический `metadata` только с `robots`, поэтому во вкладке виден дефолтный тайтл
  layout'а, а не `seo_title`/`title` материала. Вёрстка и контент идентичны живой
  странице; отличается только тайтл вкладки. Чинится добавлением `generateMetadata`
  (тогда `robots: { index:false, follow:false }` обязан переехать внутрь неё — иначе
  потеряется noindex).
- На превью **черновика рецепта** виден блок оценки (`RatingSection`), но RPC
  `rate_recipe` гейтит `is_published = true` — клик по звезде вернёт «recipe not
  found». Для превью это косметика: страница показывается «как на сайте».
- Токен живёт в query-параметре. Кросс-доменной утечки через `Referer` нет при
  дефолтной политике браузеров (`strict-origin-when-cross-origin` шлёт только
  origin), но это опора на дефолт — при желании ужесточается `referrer:
  'no-referrer'` в метадате роутов. Ответы уже отдаются с
  `cache-control: private, no-store`.

### 2.3. Скелетоны и стриминг (loading.tsx + Suspense)

Пока страница генерируется (первый заход, истёкший ISR-такт, клиентская
навигация), пользователь видит не пустой экран, а скелетон её раскладки.

- **Уровень маршрута** — `loading.tsx` рядом с `page.tsx` (8 штук: `/blog`,
  `/blog/[slug]`, `/category/[slug]`, `/product/[slug]`, `/recipes/[slug]`,
  `/search`, `/shop`, `/shop/[category]`). Next оборачивает сегмент в
  `<Suspense>` с этим фолбэком автоматически.
- **Уровень секции** — `<Suspense>` прямо в `page.tsx` вокруг блоков, чьи
  запросы не должны держать первый экран. Сейчас так сделана страница товара:
  «Pairs well with» и «Related reading» вынесены в отдельные server-компоненты
  (`PairingsBlock` / `ReadingBlock`) и стримятся после `ProductDetail`. Раньше
  `Promise.all` собирал оба блока до первого байта разметки.
- **Кирпич** — `components/Skeleton.tsx`: мерцающий прямоугольник, `aria-hidden`.
  Геометрию задаёт вызывающая сторона, **переиспользуя CSS-модуль реальной
  секции**, поэтому подстановка контента не двигает layout. Состояние загрузки
  объявляет контейнер через `aria-busy="true"`, а не пустые блоки для скринридера.
- Статичный текст, известный до запроса (например заголовок «Pairs well with»),
  скелетоном НЕ закрывается — он отдаётся сразу.
- `loading.tsx` маршрута покрывает только первый экран; секции со своими
  Suspense-границами в нём не дублируются.
- **Клиентские сетки** — скелетоны работают и без навигации. Смена фильтра
  (`ProductGrid`) или тега (`BlogArchive`) подменяет карточки скелетонами **в том
  же кадре**, а число скелетонов равно числу карточек на экране, поэтому сетка не
  меняет высоту. Догрузка «Load more» карточки НЕ трогает — там меняется только
  подпись кнопки.
  ⚠️ Раньше на время загрузки оставалась старая сетка (класс `.leaving`, гасились
  только клики). На проде это читалось как «клик проглотили»: между нажатием и
  подменой карточек экран не менялся вовсе (замер ~170 мс локально, на реальной
  сети заметно больше). Не возвращать это поведение — реакция должна быть видимой.
- **Подложка под картинками.** Каждая обёртка картинки красится в `--muted` —
  тот же тон, что у скелетона. Без неё сквозь обёртку светится белый фон карточки,
  и появление фото читается как вспышка (особенно когда картинок много и они
  приходят вразнобой).
  ⚠️ Фейд картинки по `onLoad` НЕ применять: он требует стартовать с `opacity: 0`,
  то есть прятать серверную разметку до гидратации — та же ошибка, что у `Reveal`.

⚠️ Скелетоны обязаны повторять раскладку реального блока. Расходится вёрстка
секции — правь и её скелетон в том же изменении, иначе при подстановке контента
страница дёрнется.

### 2.4. Аналитика (GA4) и согласие на cookies

- **GA4**: Measurement ID `G-RT7QVR7EJ4` (`GA_MEASUREMENT_ID` в `lib/site.ts`,
  переопределяется `NEXT_PUBLIC_GA_MEASUREMENT_ID`; пустая строка отключает).
  Компонент `GoogleAnalytics` стоит в `app/layout.tsx` рядом с `CookieConsent`.
- **Гейт согласия — жёсткое правило**: gtag не грузится до «Accept» и вообще не
  грузится при «Decline»/без выбора (ни одного запроса к Google). Выбор лежит в
  localStorage (`avk_cookie_consent`), `subscribeConsent()` сообщает подписчикам о
  смене в этой и других вкладках — GA включается сразу, без перезагрузки. В `dev`
  не грузится. Любой другой необязательный скрипт подключать только через тот же гейт.
- Нажатие «Decline» после «Accept» уже загруженный скрипт не выгружает — действует
  со следующего визита. UI для смены выбора (ссылка «Cookie settings») пока нет.
- Privacy Policy (`app/privacy/page.tsx`) описывает GA4 и согласие — менять текст и
  `updated` при любом изменении набора трекеров. Тело страницы из БД (`pages.body`)
  перекрывает этот JSX; на 2026-10-14 `body` у `privacy`/`terms` пуст.
- Тесты: `components/GoogleAnalytics.test.tsx`, `lib/consent.test.ts`. В тестах
  импорты `@/…` внутри `*.test.*` не резолвятся — только относительные.

## 3. Курирование главной — модель `home_slots`

Главная не собирается кодом по фиксированной выборке — она **курируется**:
каждая строка `home_slots` указывает, какой рецепт показать в каком слоте
макета и в каком порядке внутри слота. Загрузчик `fetchHomeSlots()`
(`lib/content.ts`) делает один запрос с `recipes!inner` embed и двойным
фильтром `is_published = true` (и на слот, и на `recipe.is_published`) —
слот с неопубликованным рецептом просто не попадает в выдачу, а не рендерится
пустым. Результат группируется по имени слота в `Record<HomeSlotName, HomeSlot[]>`.

Слоты и роль по макету v2 (валидирует админка фазы B; сайт рендерит что есть,
не проверяет лимиты):

| Слот | Ёмкость | Где на странице (v2) |
|---|---|---|
| `hero` | 3 | Hero-карусель (слайды): рецепт **или** пост блога (см. ниже) |
| `grid_large` | 1 | Мозаика: feature-карточка c7 (3/2); с Фазы S (2026-11-30) без описания — только рубрика и заголовок |
| `grid_medium` | 2 | Мозаика: карточки c5 (1/1) и c4 (4/5) |
| `grid_list` | 5 | Мозаика: карточки c4/c8/c3 (были текстовым списком — теперь плитки с фото) |
| `wide` | 2 | Мозаика: карточки c3 (1/1) и c6 (16/10) |
| `mosaic_banner` | 1 | Мозаика: широкий баннер c12 (21/6) с текстом поверх градиента |
| `pick` | 3 | Editor's Picks — нумерованный список 1–3 |
| `pick_feature` | 1 | Editor's Picks — карточка справа (sticky, с фото) |

**Hero-карусель (слот `hero`)** принимает рецепт ИЛИ пост блога (БД допускала
`post_id` ещё с 0005). Загрузчик — `fetchHeroItems` в `lib/content.ts` (обёрнут в
React `cache()`). Слайд с постом ведёт на `/blog/<slug>`. В админке
`SLOT_META.hero.allowsPost = true` (`web.admin/src/lib/homeSlots.ts`).

**Режим hero (Фаза Q, 2026-11-20, миграция 0035).** `fetchHeroItems` читает
`pages.hero_mode` строки `home`:
- `auto` — 3 последних опубликованных рецепта + 3 последних опубликованных поста с
  непустым `hero_image_path`; порядок `published_at desc, id desc`, лимит 3 на тип;
  чередование Р,П,Р,П,Р,П делает `interleaveHero` (`lib/hero.ts`). Если одного типа
  меньше, остаток добирает другой (максимум 6). Эйброу — «Recipe of the week» /
  «From the blog».
- `manual` (или значение не прочиталось) — слоты `home_slots` со `slot = 'hero'`, как раньше.

Свежесть: публикация по cron вызывает `/api/revalidate` → `revalidatePath("/", "layout")`,
плюс ISR главной `revalidate 60`. Колонка — `database/schema.md` §`pages`.

Мозаика (`app/page.tsx`, компоненты `MosaicCard`/`MosaicBanner`) — фиксированный
шаблон на 12-колоночной сетке, питается **только рецептными** слотами
(`grid_*`, `wide`, `mosaic_banner`). С Фазы S (2026-11-30) у `MosaicCard` нет пропа `description`:
описание не выводится ни у одной карточки мозаики; баннер `mosaic_banner` описание использует. `pick`/`pick_feature` отданы секции
Editor's Picks и могут ссылаться на рецепт **или** пост (см. ниже).

Оверрайды и фолбэки (поля `home_slots`, не `recipes`):
- `eyebrow` — оверрайд лейбла над карточкой/hero-заголовком; пусто →
  категория рецепта (или «Recipe of the week» для hero — фолбэк в `app/page.tsx`).
  Для hero-слайда с постом фолбэк эйброу — «From the blog».
- `eyebrow_secondary` — **устар.** (до v2 — второй лейбл picks); метки Editor's
  Picks теперь берутся из тегов элемента, не из этого поля.
- `description` — оверрайд описания (Editor's Picks, баннер мозаики `mosaic_banner`);
  пусто → `excerpt` элемента. Поле остаётся в БД; feature-карточка мозаики (`grid_large`) описание
  не выводит с Фазы S (2026-11-30).

### 3.1 Типы контента и теги (модель v2)

Три типа контента (post types):
1. **recipe** (рецепт) — таблица `recipes`, свой single-page `/recipes/[slug]`.
2. **post** (пост блога) — таблица `posts` + динамические секции тела
   `post_sections` + авторы `authors`; архив `/blog` (баннер+бокс `ShopHero` из
   строки `pages.blog` — hero_eyebrow/title/description/image, мигр. 0010, фолбэк
   на код-константу; фильтр по тегам + Load more) и single-page `/blog/[slug]`;
   в шапке ведёт пункт
   **Article** (с 2026-11-20 пункт называется **Blog**). Данные — `lib/blog.ts` (`fetchPosts`/`fetchPostBySlug`/
   `fetchPostSlugs`/`fetchPostSections`/`fetchRelatedReading`/`fetchBlogTags`).
   Три шаблона (`posts.template`) реализованы: **essay** (полноэкранный hero +
   отдельный byline), **interview** (сплит-hero, блок `qa`), **roundup**
   (центрированный hero + широкая фигура с подписью `posts.hero_caption`, блок
   `list_item` с номером + вложенной карточкой рецепта). byline/share у essay —
   отдельной полосой (`ArticleByline`), у interview/roundup — внутри hero
   (`ArticleMeta`). Hero-вариант выбирается `ArticleHero` по `template`.
   **Блоки тела** (`post_sections`, единая таблица, дискриминант `type`,
   порядок `position`): `text` (вариант lead/body), `quote`, `image`,
   `recipe_card` (FK → recipes), `qa`, `list_item` — переиспользуемые, редактор
   добавляет в любом порядке (компонент-диспетчер `PostSections`). Тексты блоков
   `text` (body/lead) и `list_item` рендерятся как Markdown через
   `components/MarkdownText.tsx` (абзацы, списки, **жирный**, *курсив*); раньше
   показывались звёздочки. Жирный = `font-weight: 500` (дизайн-политика). Hero-эйброу —
   теги поста через « · ». **Read also** (`fetchRelatedReading`) — гибрид: ручные
   пины `post_related` (полиморфно recipe/post) сверху, затем авто-добор постами
   (общий тег → свежесть), затем рецептами до 3 карточек.
3. **product** (товар) — по образцу cozycorner; **ещё не реализован**, заведём
   позже; пункт шапки **Curated Shop** (`/shop`).

**Категории vs теги** — разные сущности:
- **Категории** (`categories`, связь M2M `recipe_categories`, миграция 0030) — раздел рецепта,
  показываются в карточках (SEASONAL). Рецепт может относиться к нескольким; **основная** —
  с наименьшим `position` (первая выбранная в админке): её берут подпись на карточке, эйброу и
  хлебная крошка на странице рецепта. В типе `Recipe`: `categories: {name, slug}[]` (по порядку) и
  `category` (имя основной, вычисляется). Рецепт попадает в архив `/category/<slug>` каждой своей категории.
  На странице рецепта (`RecipeArticle`) JSON-LD `recipeCategory` — массив имён всех категорий
  (поля нет, если категорий нет); проп `categoryHref` убран.
- **Теги** (`tags` + `recipe_tags`/`post_tags`) — сквозные метки контента,
  общие для всех типов. Два пласта: журнальные (LIFE, COMMUNITY) и дескрипторы
  блюда (Vegetarian, Quick, Comfort Food, …). Выводятся через «\|»
  (`VEGETARIAN | QUICK`) общим компонентом `TagLabels` — в Editor's Picks и в
  теле карточки на странице категории (там теги **заменяют** дублирующую
  категорию; данные — `fetchRecipesByCategory` embed'ит `recipe_tags`).

**Editor's Picks** (`fetchEditorsPicks`, компонент `EditorsPicks`): слоты
`pick`/`pick_feature` разрешаются в рецепт или пост; выводятся заголовок,
описание, теги, а у правой карточки — ещё и фото. Админка фазы B выбирает для
каждого слота элемент (рецепт/пост) и держит набор тегов элемента коротким.

## 4. Картинки

- Формат хранения — [schema.md §4](../database/schema.md): относительный
  плоский ключ бакета `avocado-kiss-photos` ИЛИ внешний URL. Разбор —
  `resolveRecipeImage()` (`lib/images.ts`) → `{ url, unoptimized }` (или
  `null`, если путь пуст).
- Свои картинки оптимизируются через `next/image` (хост `*.supabase.co`
  разрешён в `next.config.ts`, `pathname: '/storage/v1/object/public/**'`);
  внешние рендерятся с `unoptimized: true` — их хосты в `remotePatterns`
  добавлять не нужно (тот же принцип, что в cozycorner — не расширять
  allowlist, не тратить квоту оптимизации Vercel на чужие CDN).
  Точечный (не глобальный) концепт снижения веса конкретных внешних картинок —
  [methodology/external-image-rehosting.md](../methodology/external-image-rehosting.md)
  (не реализовано, зафиксировано 2026-09-17; конкретный пример — hero рецепта
  «Sourdough toast with smashed avocado and eggs», ≈2.8 MB с Unsplash).
- Поля картинок рецептов в v1 — `recipes.hero_image_path` (используется и как
  обложка карточки, и как hero-фото страницы рецепта); отдельного поля под
  картинку рецептной категории нет. У магазина (§8) свои поля картинок:
  `products.image_path` и `shop_categories.hero_image_path` (тот же контракт
  бакета `avocado-kiss-photos`), разбор — `resolveProductImage()` (`lib/shop.ts`,
  зеркало `resolveRecipeImage`, тот же бакет). Тестовый сид товаров —
  `image_path=null` → рендерится `MediaPlaceholder`.
- Битый/пустой путь → `resolveRecipeImage` возвращает `null`; карточки мозаики,
  Editor's Picks и `RecipeCard` (сетка категории) рендерят брендовый плейсхолдер
  `MediaPlaceholder` (надпись «Avocado Kiss» на бумажном градиенте) вместо
  пустого прямоугольника — поэтому ячейки сетки категории не «схлопываются».
- `RecipeCard` держит фикс-пропорцию image-box на `.imageWrap` (medium — 4:3,
  large — 5:4, wide/portrait — 4:5), чтобы фото и плейсхолдер занимали одну
  рамку и лента категории была ровной.

## 5. GSAP-анимации

- **`HeroCarousel`** (`components/HeroCarousel.tsx`, клиентский): слайды выложены
  в горизонтальный flex-**трек** (`.track`) внутри `overflow:hidden`-вьюпорта;
  переключение — GSAP-сдвигом трека (`xPercent: -100*index`, `power2.inOut`,
  600ms) — виден «проезд», не кроссфейд. **Бесшовный вперёд-луп:** за последним
  слайдом рендерится клон первого; долистав до клона, `onComplete` мгновенно
  снапит трек на слайд 0 (`gsap.set`). Автоплей каждые **10с** (`AUTOPLAY_MS`,
  задел под настройку в админке) с паузой при hover (`hovered` ref) и `animating`
  ref-гардом против наложения твинов; точки/стрелки — вручную. `prefers-reduced-
  motion` → мгновенный сдвиг (`duration: 0`). Не текущие слайды (и клон) помечены
  `aria-hidden` + `tabIndex=-1` — вне tab-order/скринридера. Ширина: слайдер
  центрируется на `--hero-slider-max` (**1400px** — чуть шире контентного
  `--shell-max` 1320px, но не во всю ширину), с малыми боковыми отступами
  (`padding-inline: clamp(0.75rem,1.5vw,1.5rem)`). Высота (≥768): не aspect-ratio,
  а `height: calc(100svh - 11.5rem)` (вычтены sticky-шапка bar+nav 8rem, верхний
  отступ 2rem, зазор снизу), `min/max-height` — чтобы слайдер целиком помещался
  во вьюпорт при первой загрузке. Подпись слайда (≥768px) с Фазы S (2026-11-30): `max-width` блока 60rem,
  заголовок `clamp(2rem, 4vw, 3.75rem)`, градиент (левая часть): 0.5 → 0.2 к 60 % → прозрачный к 90 %.
  Ограничения строк (line clamp) нет — решение владельца, заголовок может занять 3 строки, но не обрезается.
  `text-wrap: balance` сохранён. Мобильная подпись не менялась.
  🐛→✅ **Next с последнего слайда анимировался в обратную сторону** (найдено
  пользователем 2026-09-17, не аудитом). Причина: обработчик Next заранее
  вычислял `(active+1)%count` — клик с последнего реального слайда сразу давал
  `index=0`, минуя клон, и GSAP честно анимировал трек НАЗАД через все слайды
  (в старом коде клон/`onComplete`-снап срабатывал только у автоплея, который
  просто инкрементит `index` без модуло). Выглядело как «слайдер
  сломался»/кнопки поведения не срабатывают. **Исправлено**: Next теперь тоже
  идёт через `setIndex(i => i + 1)` (тот же путь, что автоплей) — доходит до
  клона и бесшовно снимается на слайд 0. Prev с первого слайда — ведущего
  клона нет, поэтому вместо долгой обратной прокрутки через все слайды
  сделан мгновенный снап (`instantJump` ref, без анимации). SEO Health
  Board — находка ak-22.
- **`Reveal`** (`components/Reveal.tsx`, клиентский): обёртка вокруг секций/
  карточек — GSAP `from()` (`autoAlpha: 0, y: 24`) через `ScrollTrigger`
  (`start: "top 88%", once: true`), `@gsap/react`'s `useGSAP` со `scope`.
  Контент рендерится на сервере как обычно — прячет и анимирует его только
  клиентский GSAP после гидрации, поэтому SEO/no-JS не страдают.
  `prefers-reduced-motion` → анимация не запускается, контент остаётся
  видимым. Пропс `delay` — для стаггера соседних карточек (напр. лента
  категории). Мозаика главной в `Reveal` не оборачивается (плитки видны сразу).
- Hover-зум картинок карточек и смена цвета заголовков — чистый CSS
  (transition), без GSAP — как в cozycorner.

## 6. Навигация и структура страниц

- **Header**: sticky, **сплошной непрозрачный фон** (`--background`, без blur —
  чтобы при скролле контент не просвечивал); слева — **рабочая** строка поиска
  (десктоп, ≥768px), логотип по центру; справа — соц-иконки (Instagram/X/Pinterest,
  line-стиль под набор, ссылки на **домашние страницы сервисов**, видны ≥768px) и
  **иконка-триггер поиска** (мобайл, <768px, открывает полноэкранный оверлей — как
  в cozycorner); под шапкой — `CategoryNav` из **`fetchNavCategories()`** (только
  `show_in_nav = true`, сортировка `position, name`), а следом — статические пункты
  **Articles** (архив блога, в работе; с 2026-11-20 — **Blog**) и **Curated Shop** (`/shop`). Оба варианта
  шапки (`Header` и `MobileMenu`) содержат эти ссылки. Скрытая из нав категория
  (напр. `Seafood`, `show_in_nav=false`) остаётся доступна по `/category/<slug>`,
  в поиске и на главной — страницы/sitemap берут полный `fetchCategories()`.
  Глобальный поиск — §9.
- **MobileMenu**: простое раскрытие (не отдельный диалог) — см. «Вне объёма v1»
  в спеке дизайна.
- **Footer**: бренд + tagline, колонка Magazine (**About, Contact** — ссылки живые,
  флаг `STATIC_PAGES_ENABLED=true`, миграция 0017), колонка Follow (соцсети), нижняя
  строка copyright/made_with из `footer_settings` + ссылки **Privacy** и **Terms**.
- **Статические страницы (миграция 0017):** роуты `/about`, `/contact`, `/privacy`,
  `/terms` — RSC + ISR `revalidate=60`, SEO из строк `pages` (`fetchPageSeo`) с
  код-фолбэком. About — `about_content` (intro/story/3 карточки, компоненты
  `components/about/*`); Contact — `contact_content` (email `mailto` + соцсети из
  `buildSocials`, компоненты `components/contact/*`); Privacy/Terms — `pages.body`
  (Markdown) через `LegalArticle`+`MarkdownText` (`react-markdown`), null → встроенный
  шаблон-фолбэк (⚠️ до запуска вставить реальные юрлицо/контакт/дату). Все поля
  nullable → безопасный фолбэк. Правятся в web.admin: Pages → редактор по slug.
- **Глобальные секции (соцсети) — DB-driven (миграция 0016):** соцсети
  (**Instagram / X / Pinterest** — порядок задан массивом `defs` в `buildSocials()`
  и оттуда единообразно расходится в шапку, футер и бургер) — сайт-глобальные,
  лежат в `site_settings`
  (`x_url`/`pinterest_url`/`instagram_url`), читаются один раз в `app/layout.tsx`
  (`fetchSiteSettings`) и через `buildSocials` (`lib/socials.ts`) прокидываются в
  Header, MobileMenu и Footer. Иконки — в коде (`SOCIAL_ICONS`, ключ — стабильный
  `x`/`pinterest`/`instagram`, не label; клиентский `MobileMenu` резолвит иконку по
  ключу, т.к. компонент-функцию нельзя передать через RSC-границу). Пустой URL —
  сеть не рендерится. Правится в админке: web.admin → Pages → «Footer & socials»
  (один Save пишет `footer_settings` + `site_settings`). `revalidate=60` в layout —
  правки видны в течение минуты. Прежний захардкоженный `SOCIALS` удалён.
  Цвет иконок задаётся на svg (`.socialIcon`) / внутреннем span (`.socialLabel` в
  Footer), а не на `<a>`, чтобы посещённая ссылка не получала цвет браузера по
  умолчанию (тот же подход, что в urban.gardener, коммит `3e64fde`).
- **Бренд-ассеты (от владельца, папка `assets/`, 2026-11-04):** логотип в шапке и
  мобильном меню — картинка `public/brand/avocado-kiss-logo.png` (заменила текст
  «AVOCADO KISS»); фавиконки `app/favicon.ico`, `app/icon.png`, `app/apple-icon.png`
  (`app/icon.svg` удалён); `logo` в JSON-LD Organization →
  `/brand/avocado-kiss-mark-512.png`.
- **JSON-LD** выводится через `jsonLdHtml()` из `lib/jsonld.ts`, экранирующую `<`
  (все 6 мест вызова).
- **Автор рецепта** — `recipes.author_id` → `authors` (миграция 0028); имя сайт читает
  spread-embed'ом `...authors(author_name:name)` (`RECIPE_AUTHOR_EMBED` в
  `lib/columns.ts`). Текстовая `recipes.author_name` удалена миграцией 0031 (2026-11-19, B-024).
- Глобальный поиск в шапке — реализован (§9).

## 7. Окружение и деплой

```
NEXT_PUBLIC_SUPABASE_URL=https://zwrkphynupdubevzwdzy.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=sb_publishable_…   # публичный ключ, не secret!
# Мутации сайта (рейтинги рецептов §10 + подписка на рассылку §11) — одни и те же ключи.
NEXT_PUBLIC_TURNSTILE_SITE_KEY=…                 # публичный site key виджета Turnstile
TURNSTILE_SECRET_KEY=…                           # server-only: проверка токена у Cloudflare
SUPABASE_SECRET_KEY=sb_secret_…                  # server-only: запись под service_role
```

- SUPABASE-переменные нужны всегда (главная и рецепты тянут данные при сборке);
  шаблон — `.env.example`. Для чтения контента сайту хватает публичного ключа;
  service-role и секреты Turnstile нужны только двум серверным мутациям —
  рейтингам рецептов (§10) и подписке на рассылку (§11), новых ключей подписка не
  добавила. Схема `avocado_kiss` уже добавлена в **Exposed schemas** (готово, не
  pending).
- **Прод сейчас — `https://www.avocadokiss.com`** (кастомный домен подключён
  2026-09-17; apex `avocadokiss.com` → 308 → www, тот же паттерн, что у
  cozycorner). Домен ушёл в сторону от изначально задуманного `avocado.kiss`
  (тот так и не заработал — DNS не резолвился) — не путать упоминания
  `avocado.kiss` в старых записях этого файла с реальным доменом.
  ✅ **Чек-лист §7.1 закрыт полностью** (2026-09-18, включая
  `NEXT_PUBLIC_SITE_URL` на Vercel). Все code-level SEO-правки той сессии
  закоммичены, запушены и задеплоены — подтверждено живыми проверками
  (`canonical`, `robots.txt`, `/icon.svg`, `/contact`).
- 🐛→✅ **`NEXT_PUBLIC_SITE_URL` на Vercel не задана** (обнаружено 2026-08-26,
  фолбэк `?? "http://localhost:3000"` в `app/sitemap.ts`/`app/robots.ts` давал
  бесполезный localhost-sitemap на проде). Полностью закрыто 2026-09-18.
- ⚠️ **2026-09-18 — репозиторий перенесён на новый GitHub-аккаунт**
  (`nowmdr` → `eugeniuszlipko`, из-за лимитов Vercel Hobby-плана на аккаунте).
  Локальная настройка (SSH-алиас, remote, локальный-для-репо git identity) —
  отдельный переиспользуемый гайд:
  [methodology/github-account-per-repo.md](../methodology/github-account-per-repo.md).
  После переноса пришлось **вручную переподключать** Git-интеграцию в Vercel
  (Project → Settings → Git) — простое добавление аккаунта как коннектора
  автодеплой не включило, понадобился явный реконнект + новый пуш, чтобы
  разбудить вебхук.
- **Ветки:** `main` — прод (`www.avocadokiss.com`), `stg` — создана
  2026-09-18 как задел под стейджинг. Смэппить `stg` на отдельный домен
  (`avocado-kiss.vercel.app`, освободившийся от кастомного домена) в обход
  Production **не получилось на Hobby-плане** — Vercel привязывает домен не к
  ветке напрямую, а к Environment, а «Custom Environments» (нужны, чтобы
  завести Environment на конкретную ветку) — фича только Pro-плана. Ветка
  `stg` пока существует только в git, без отдельного домена в Vercel; вернуться
  к этому пункту, когда будет Pro.

### 7.1. ⚠️ Переезд на другой домен — чек-лист

Прод-адрес зашит в НЕСКОЛЬКИХ местах, часть из них — вне этого репозитория.
Пропуск любого пункта ломает вещи тихо, без ошибки сборки. При смене домена
(в т.ч. с временного `*.vercel.app` на кастомный) пройти всё:

1. **Vercel → Domains** — привязать новый домен к проекту.
2. **Vercel → Environment Variables** — `NEXT_PUBLIC_SITE_URL=https://<новый-домен>`.
   Со схемой, **без хвостового `/`** (склейка — `${BASE}/shop`, нормализации нет:
   слеш даст `//shop`). Затем **редеплой** — префикс `NEXT_PUBLIC_` означает
   инлайн на этапе сборки, сохранения переменной недостаточно.
   Влияет на `app/sitemap.ts` и `app/robots.ts`; фолбэк там — `http://localhost:3000`,
   поэтому забытая переменная даёт sitemap из localhost-ссылок (так и случилось,
   см. баг в §7).
3. ✅ **Cloudflare Turnstile** — добавить новый хостнейм в настройки виджета (§11).
   Иначе виджет вернёт ошибку домена (`110200`) и **перестанут работать и оценка
   рецепта, и подписка на рассылку** — форма будет отклонять отправку. Готово
   2026-09-18 (`avocadokiss.com` в allowed hostnames).
4. ✅ **`web.admin/src/config/sites.ts`** → `frontendUrl` записи `avocado-kiss`, затем
   редеплой админки. Иначе кнопка «Copy preview link» продолжит выдавать
   превью-ссылки на старый домен (§2.2). Готово 2026-09-17
   (`https://www.avocadokiss.com`) — админку саму ещё нужно передеплоить.
5. **Справочные значения** (не влияют на рантайм, но вводят в заблуждение):
   `avocado.kiss/.env.example` (✅ обновлён 2026-09-17), `avocado.kiss/README.md`
   (не проверялся) и упоминания прод-адреса в этом файле (§7, обновлено).

**Проверка после переезда:**

```
curl -s https://<новый-домен>/robots.txt                    # Sitemap: новый домен
curl -s https://<новый-домен>/sitemap.xml | grep -o '<loc>[^<]*</loc>' | head -3
```

плюс вручную: превью-ссылка из админки открывается, оценка рецепта ставится,
форма подписки принимает Turnstile.

> У cozycorner набор тот же (`NEXT_PUBLIC_SITE_URL` + `frontendUrl` в `sites.ts`),
> но фолбэк в его `sitemap.ts`/`robots.ts` — боевой URL, а не localhost, поэтому
> забытая переменная там не так заметна: до 2026-09-17 фолбэк молча указывал на
> служебный `cozycorner-omega.vercel.app` вместо канонического
> `www.cozycorner.me` (найдено тем же SEO-аудитом 2026-09-14, см. cozycorner.md
> §6) — переменной в Vercel по-прежнему нет, чинит только правильный фолбэк в
> коде.

- Интеграция с общей админкой `web.admin` — **фаза B**, по разделам. Сделано:
  запись в `SITES` (slug `avocado-kiss`, `sections` allowlist), разделы **Media**
  и **Curated Shop** (Products / Categories = `shop_categories` / Brands — на
  generic-коде cozy, site-aware по `site.schema`). Осталось: Recipes, Home (пикер
  слотов), Pages, Footer. Контракт БД — schema.md; план — `plans/2026-08-08-*`.

## 8. Curated Shop (раздел магазина)

Куратируемый магазин: сетка категорий + товары + карточки товара со связанной
курацией. Собственная таксономия (`shop_categories`), товары в `products`,
связь товар↔категория — **M2M `product_categories`** (миграция 0013, паритет с
cozy; старая текстовая `products.category` удалена в 0014), курация тремя
join-таблицами (schema.md §9). Данные — `lib/shop.ts` (загрузчики поверх
Supabase; **не** `server-only` — `ProductGrid` вызывает `fetchProductsPage` из
браузера для Load more). Типы — `lib/types.ts` (`Product`, `ShopCategory`,
`ReadingItem`, `SHOP_PAGE_SIZE = 9`).

**Маршруты (все SSG + ISR `revalidate = 60`):**

- `/shop` — хаб: `ShopHero` из hero-полей строки `pages.shop`
  (`hero_eyebrow`/`hero_title`/`hero_description`/`hero_image_path`, мигр. 0010;
  фолбэк на код-константу `HUB_HERO`, если поле пусто) + сетка категорий
  (`fetchShopCategories`, алфавитно по имени без регистра, «N items» из
  `item_count`) + «Editors' picks this month» (`fetchEditorsPicks`, 4 товара).
  SEO и hero-баннер — из одной строки `pages.shop` (`fetchPageSeo('shop')`).
- `/shop/[category]` — страница категории: `ShopHero` из полей `shop_categories`
  (`generateStaticParams` ← `fetchShopCategorySlugs`) + `ShopCatalog` = рабочая
  панель `ShopFilters` + `ProductGrid` (паттерн cozycorner `ShopCatalog`).
  Фильтры: **Brand** (реальные бренды категории через `fetchShopFilterOptions(client,
  categorySlug)`), **Price** (диапазоны Under $30 / $30–$60 / $60 and up), **Sort**
  (Newest / Price ↑ / Price ↓) + кнопка **Clear** (видна, когда что-то выбрано).
  `ShopCatalog` держит выбор в клиентском состоянии (**без URL-параметров** — как
  cozycorner) и транслирует его в `ProductQuery`; смена фильтров сбрасывает сетку и
  грузит её заново с первой страницы. Категория страницы — постоянный фильтр поверх
  выбора. `ProductGrid` рендерит первую страницу (9, сетка 3×3) на сервере и
  догружает следующие кнопкой **Load more** через браузерный
  `fetchProductsPage(supabase, {categorySlug, page, ...filters})`; дедуп по `id`;
  кнопка прячется, когда пришло < `SHOP_PAGE_SIZE`. Порядок «Newest first»
  детерминирован (`created_at desc, id desc`); сортировки по цене — `price` +
  вторичный ключ `id desc`.
- `/product/[slug]` — страница товара (`generateStaticParams` ←
  `fetchProductSlugs`): `ProductDetail` (`fetchProductBySlug`; эйброу/бэклинк —
  **главная категория** товара, наименьший `position` из M2M) +
  «Pairs well with» (`fetchProductPairings` → 3 товара, без само-ссылки) +
  «Related reading» (`fetchRelatedReading` → 3 **опубликованных** рецепта).
  Оба блока — в собственных `<Suspense>` со скелетонами (§2.3), поэтому их
  запросы не держат первый экран.

**Курация (с 2026-08-26 — общий резолвер, §13):** оба блока строит
`resolveRelated` из `lib/relations.ts`: ручные пины (`product_pairings` /
`product_reading`) → авто-подбор по общей категории → детерминированный
случайный фолбэк. **Раньше блоки показывали только пины и пустели без них** —
теперь не пустеют. Фильтр `is_published` для рецептов делается **в коде**
резолвера, а не embed'ом `recipes!inner` (так загрузчик безопасен и под
service-role); проекция рецепта → `ReadingItem` (`href=/recipes/{slug}`).
`fetchProductPairings` догидрирует полные строки товаров по порядку резолвера —
`ProductCard` нужны бренд, цена и `referral_url`. Связь товар↔категория — **M2M `product_categories`**
(→ `shop_categories`): `fetchProductsPage` фильтрует категорию через membership
(`slug → id → product_id`, затем `.in("id", …)`), `attachCategoryNames` достраивает
главную категорию (`primaryCategory`, наименьший `position`), а
`fetchShopFilterOptions` берёт бренды товаров категории тем же путём.
`shop_categories.item_count` держит триггер `sync_item_count`. Бренд остаётся
текстом `products.brand` (справочник `brands` — только для пикера админки), поэтому
фильтр и поиск по бренду читают `products.brand` напрямую.

**Картинки товаров:** бакет `avocado-kiss-photos` (§4), `products.image_path` /
`shop_categories.hero_image_path`; разбор — `resolveProductImage()`. Тестовый
сид — `image_path=null` → `MediaPlaceholder`.

**Контент/посев:** через скилл `avocado-content-ops` (6 категорий, 36 товаров,
4 picks, по 3 пары/чтения на товар). Правка — тем же скиллом; фаза B добавит
секции магазина в `web.admin`.

## 9. Глобальный поиск

Поиск по всему сайту (порт из cozycorner). **Обычный ilike-подстрочный поиск
через PostgREST `.or()`** — RPC/FTS/`pg_trgm` для текущего размера каталога не
нужны, отдельных миграций/индексов нет. Данные — `lib/search.ts` (**не**
`server-only`: те же функции работают и в браузере — live-панель в шапке, — и на
сервере — страница `/search`). Функции принимают `client: DbClient` аргументом.

**Что ищется (5 типов, порядок выдачи — рецепты первыми):**
рецепты → категории рецептов → статьи блога → товары → категории магазина.

| Функция | Таблица | Поля (`.or()` ilike) | Фильтр | Сортировка |
|---|---|---|---|---|
| `searchRecipes` | `recipes` | title, excerpt **или имя любой категории рецепта** (автор в поиске не участвует; шаги ниже) | `is_published=true` | `published_at desc, id desc` |
| `searchCategories` | `categories` | name | — | `position, name` |
| `searchPosts` | `posts` | title, excerpt | `is_published=true` (у posts **нет** `post_type`) | `published_at desc, id desc` |
| `searchProducts` | `products` | title, description, brand | — (нет `is_published`; наличие = живой) | `created_at desc, id desc` |
| `searchShopCategories` | `shop_categories` | name | — | `name` |

- `sanitizeSearchQuery` — обрезает до 100 символов, заменяет ломающие `.or()`
  символы `,()` пробелами, экранирует спецсимволы LIKE `\ % _`; пустая строка на
  выходе = «поиска нет»; также вырезает `"`. `searchPath(q)` → `/search?q=…`. `SearchResult<T> =
  { items, total }` (`count:"exact"` — для счётчиков и «See all N»). Лимиты —
  константы `SEARCH_*_LIMIT` + `SEARCH_DROPDOWN_LIMIT=5` / `SEARCH_OVERLAY_LIMIT=10`.
- `searchRecipes` ищет по категориям в несколько шагов: `categories` по `ilike` имени → id связей
  в `recipe_categories` (не больше `SEARCH_CATEGORY_LINKS_CAP = 100`) → условие `id.in.(…)`
  добавляется в `.or()` к title/excerpt.
- `searchProducts` **не** достраивает `category_name` (ни строка выпадашки, ни
  `ProductCard` его не используют) — лишний lookup к `shop_categories` не делается.

**UI — `components/SearchBox.tsx`** (`"use client"`): общий хук `useSiteSearch`
(query + debounce 300ms + стоп-контроль устаревших ответов `seqRef` + сброс при
навигации) и две поверхности, переключаемые по брейкпоинту **768px** (совпадает с
шапкой):

- **Десктоп (≥768px)** — `SearchBox` (default export): инлайн-инпут слева в шапке
  + live-панель `#header-search-results`. `Enter` → `/search`, `Escape` / клик вне
  закрывают панель.
- **Мобайл (<768px)** — `SearchMobile` (named export): иконка-триггер **справа** в
  шапке → полноэкранный оверлей (`role="dialog"`, блокировка прокрутки фона,
  автофокус). Крестик/`Escape` закрывают.
- Активна всегда только видимая поверхность (у скрытой query пустой → без
  запросов), поэтому дублирования запросов нет.
- **Cmd/Ctrl+K** (расширение сверх cozycorner): фокус инпута на десктопе / открытие
  оверлея на мобайле.
- Миниатюры строк: `resolveRecipeImage` (рецепты/статьи/категории магазина),
  `resolveProductImage` (товары); у категорий рецептов картинки нет → плитка-
  заглушка.

**Страница `/search`** (`app/search/page.tsx`, RSC): динамическая (`await
searchParams`), `robots: { index: false }` — **намеренно не в `sitemap.ts`**. Hero
(`ShopHero`) + сводка непустых групп + секции карточек в том же порядке
(рецепты первыми), переиспользуют `RecipeCard`/`PostCard`/`ProductCard`/
`ShopCategoryCard`; категории рецептов — лёгкие текст-карточки-ссылки.

## 10. Рейтинги рецептов (звёзды)

Оценка рецептов на странице `/recipes/[slug]`. Две поверхности:

- **Read-only бейдж** (`RatingBadge`) **над заголовком** рецепта (под эйброу
  категории) — звёзды + отображаемое среднее и число оценок.
- **Интерактивный 5-звёздочный пикер** (`RatingSection`) в самом низу рецепта —
  посетитель ставит оценку. При отправке звёзды остаются подсвечены на выбранном
  значении + плавающий тултип-пилюля со спиннером «Sending your rating…»
  (абсолютно спозиционирован, не двигает разметку); после ответа — «Thanks! You
  rated N★» + свежее среднее. Ошибка/непройденный челлендж — тем же тултипом.

Отображаемое среднее **`display_avg` берётся с полом `min_display_rating`
(default 4.1)** и может быть «затравлено» админом (`seed_count`/`seed_sum`) —
модель данных и GENERATED-колонки в [../database/schema.md](../database/schema.md)
§9 (`recipes` рейтинги, `recipe_ratings`, `rate_recipe`).

**Отображаемое число оценок — не `display_count` напрямую.** Пока реальных
оценок ≤100, показывается стабильное псевдослучайное число **1–500**,
детерминированно выведенное из `recipe.id` (`socialProofCount` в
`avocado.kiss/lib/rating.ts`) — одинаковое между рендерами/перезагрузками
(не мигает) и никогда не «0 Ratings». Как только реальных оценок станет **>100**
(`REAL_COUNT_THRESHOLD`) — показывается реальное `display_count`. Это чисто
витринное число: в БД оно не хранится, применяется и к бейджу, и к секции.

JSON-LD `aggregateRating` (schema.org Recipe) отдаётся только при
`display_count > 0` и содержит **честный** реальный `display_count`/`display_avg`
(не витринный 1–500) — иначе выдуманные счётчики отзывов в структурированных
данных нарушают правила Google.

Голоса пишутся через `POST /api/recipes/[slug]/rate` — **Route Handler, первая
мутация в репозитории**: он проверяет токен Cloudflare Turnstile и пишет
service-role ключом через RPC `rate_recipe` (server-only секреты
`SUPABASE_SECRET_KEY` + `TURNSTILE_SECRET_KEY`, никогда не `NEXT_PUBLIC_`).
Дедуп «один голос на браузер» — **только localStorage** (UX-подсказка, на сервере
не форсится). Это API-роут (не страница), нового публичного PAGE-роута нет —
`sitemap.ts` не меняется.

**Раскладка страницы рецепта** (`app/recipes/[slug]/page.module.css`): hero-фото
короче (aspect-ratio `16/9` на мобиле, `2/1` от 768px, `max-height: 60vh`);
`.article` **без нижнего паддинга** — нижний зазор страницы держит последняя
секция (`RatingSection`, симметричный `padding-block`), чтобы её верхний и нижний
отступы были равны и одинаковы на всех разрешениях (не добавляй `padding-bottom`
статье обратно).

Спека: [avocado-kiss/specs/2026-08-06-recipe-ratings-design.md](avocado-kiss/specs/2026-08-06-recipe-ratings-design.md).

**Тесты:** `lib/search.test.ts` (unit: `sanitizeSearchQuery`, `searchPath`,
`searchRecipes`), `e2e/search.spec.ts` (Playwright, :3100, live Supabase: десктоп
выпадашка → `Enter` → `/search`, прямой переход, empty-state; мобайл триггер →
оверлей → ввод → закрытие).

## 11. Форма подписки на рассылку (Cloudflare Turnstile)

Блок **«The Culinary Dispatch»** (`NewsletterBlock` + `NewsletterForm`; рендерится
на главной и на страницах блога) — реальный сбор email в
`avocado_kiss.subscribers` ([schema.md](../database/schema.md) §9, миграция 0018).
Тексты блока — из `footer_settings` (newsletter\_\*). Поток:

1. Клиент (`NewsletterForm`, `"use client"`) рендерит **видимый** виджет Turnstile
   (`components/Turnstile.tsx`) прямо в блоке — тот же паттерн, что у
   `RatingSection` (рейтинги рецептов, §10), — и получает токен **заранее**, до
   сабмита. Нет токена → запрос не уходит («Just a moment while we verify…»).
   Токен Turnstile **одноразовый**, поэтому после каждой завершённой попытки
   виджет перемонтируется (инкремент `key`) и выдаёт свежий — иначе вторая
   подписка с той же страницы получила бы 403.
2. Email + токен уходят `POST /api/newsletter`
   (`app/api/newsletter/route.ts`, Route Handler). На сервере: валидация email,
   проверка токена у Cloudflare (`challenges.cloudflare.com/turnstile/v0/siteverify`,
   `TURNSTILE_SECRET_KEY` + `remoteip`), затем insert через
   `lib/supabase/service.ts` (`createServiceClient()`, **service_role**, схема
   `avocado_kiss`). Email пишется в lower-case.
3. Коды ответа: **400** — невалидный email или битое тело; **403** — токена нет
   или он не прошёл проверку; **200 `{ok:true}`** — записано; **200 `{ok:true}`**
   и на `unique_violation` `23505` (дубликат = успех, идемпотентно; факт того, что
   адрес уже подписан, наружу не раскрывается); **500** — прочие ошибки БД.
4. Форма показывает статус: Subscribing… / Thanks for subscribing! / текст ошибки.

**Отличие от cozycorner (осознанное):** cozy использует **невидимый** виджет
(`execution: "execute"`) и Server Action `lib/newsletter.ts`; avocado.kiss
переиспользует **свою** конвенцию — видимый виджет + Route Handler, как у
рейтингов. Site key Turnstile **один на весь сайт** (общий для рейтингов и
подписки); режим виджета настраивается в дашборде Cloudflare и общий для обоих.

**Почему service_role, а не anon INSERT:** публичный anon-ключ есть в браузере;
разреши анону INSERT — бот слал бы POST прямо в Supabase REST в обход Turnstile.
Запись только под service_role убирает публичный путь записи → Turnstile реально
гейтит каждую строку. Таблица закрыта для анона полностью (дефолтный schema-grant
`select` снят явным `revoke`), публичных RLS-политик нет; смотреть/удалять может
только admin (`Admin manage subscribers`, `is_admin()`) — право на забвение GDPR.
Данные минимальны: только email + дата, без имени и IP.

**Ключи — новых нет.** Подписке служат те же три переменные, что уже были у
рейтингов рецептов (§7, `.env.example`): `NEXT_PUBLIC_TURNSTILE_SITE_KEY`
(клиент, вшивается в билд), `TURNSTILE_SECRET_KEY` и `SUPABASE_SECRET_KEY`
(оба server-only, никогда не `NEXT_PUBLIC_`). В настройках виджета Cloudflare
должен быть добавлен домен прода, иначе токен не пройдёт; локально — тестовые
всегда-проходящие ключи Cloudflare.

**Privacy Policy — правок не потребовалось:** политика avocado.kiss уже покрывает
и email рассылки, и Turnstile. `pages.body` для slug=`privacy` пуст → рендерится
код-версия `app/privacy/page.tsx` (искать текст в БД не нужно).

**Админка:** список/поиск/экспорт CSV/удаление — раздел **Subscribers** в
`web.admin` (multi-site, читает `<schema>.subscribers`); для Avocado Kiss включён
добавлением `"subscribers"` в allowlist `sections` записи `avocado-kiss`
(`web.admin/src/config/sites.ts`). Правила раздела —
[../admin-panel/subscribers.md](../admin-panel/subscribers.md).

Это API-роут (не страница) — нового публичного PAGE-роута нет, `sitemap.ts` не
меняется.

### 11.1. Окно подписки (всплывающее окно, Фаза S)

С Фазы S (2026-11-30) на сайте есть всплывающее окно рассылки — порт окна из Urban Gardener. Решения
владельца — [план Фазы S](avocado-kiss/plans/2026-11-30-phase-s-avocado-urban-polish.md) §3–§4. Миграция
настроек — `site_settings` в [../database/schema.md](../database/schema.md) §9.

- **Когда:** со второй страницы, которую открыл посетитель. Ждёт, пока закроются cookie-баннер, открытое
  меню или поиск. Не показывается на `/privacy`, `/terms`, `/contact` и `/preview/*`.
- **Текст:** тот же, что у блока рассылки «The Culinary Dispatch» (§11): `footer_settings.newsletter_eyebrow`,
  `newsletter_title`, `newsletter_text`. Если `newsletter_title` пуст, окно не показывается.
- **Вид:** тёмная карточка, как у блока рассылки «The Culinary Dispatch». Для формы подписки: видимый фокус, цвет ошибки —
  токен `--accent-on-dark` (`#90a78c`), placeholder 60 %, подчёркивание поля 40 %.
- **Закрытие:** крестик, Esc или клик по фону.
- **Память:** после закрытия окно не появляется N дней (`newsletter_popup_days`, по умолчанию 30). Метка
  хранится в `localStorage` под ключом `ak-newsletter`; счётчик просмотров страниц — в `sessionStorage`
  под ключом `ak-newsletter-views`. Если `localStorage` заблокирован, память хранится только в текущей вкладке.
- **После подписки:** после подписки из любой формы окно больше не показывается.
- **Управление:** web.admin → Avocado Kiss → «Footer & socials» → «Show subscribe popup»
  (`newsletter_popup_enabled`, по умолчанию вкл) и «Once every N days» (`newsletter_popup_days`, 1–365).
  См. [../admin-panel/pages.md](../admin-panel/pages.md) §8.
- **Риск:** окно — ещё один всплывающий элемент. Если клиенту он покажется навязчивым, его выключают
  переключателем в админке.

## 12. CSS-конвенции: токены, ссылки, оболочка страницы

Дизайн-система целиком живёт в `:root` внутри `app/globals.css` — компоненты
берут только `var(--token)` и не хардкодят значения. Введено 2026-08-25, спека
[avocado-kiss/specs/2026-08-25-links-green-layout-design.md](avocado-kiss/specs/2026-08-25-links-green-layout-design.md).

### 12.1 Зелёный — один

Акцент ровно один: **`--accent: #467748`**. Ни одного второго зелёного в сборке
нет (проверено обходом computed styles всего DOM на `/blog` и странице рецепта).
Производные оттенки — тоже токены, а не инлайновые `color-mix()`:

| Токен | Значение | Где |
|---|---|---|
| `--accent` | `#467748` | эйброу, буллеты, номера шагов, активный чип, кнопки |
| `--accent-foreground` | `#fcfaf6` | текст поверх заливки `--accent` |
| `--accent-border` | `#90a78c` | рамка чипа/карточки на ховере (плоская смесь `accent 50% + --border`) |
| `--accent-soft` | `rgba(70, 119, 72, 0.08)` | подложка ховера кнопок и пунктов меню |

`--accent-border` посчитан вручную и при смене `--border` **сам не
пересчитается**. `--accent-soft` намеренно оставлен полупрозрачным: ложится и на
`--background`, и на `--card`.

Зелёный `#3f6b46` встречается в `mockups/version-2/avocado-kiss-home.html` как
CSS-фолбэк — это артефакт макета Lovable, в сборку не попадает, за эталон не брать.

### 12.2 Цвета ссылок — непрозрачными литералами

`:visited` вычисляется браузером в **ограниченном режиме приватности**: значения
с альфой, `color-mix()`, `color(srgb …)` и цепочка `inherit` там отбрасываются, и
ссылка откатывается к дефолтному «посещённому» цвету UA. Отсюда два правила:

1. **Цвет ссылки задаётся непрозрачным литералом через токен**, а не `color-mix()`.
   Для этого и заведены `--icon-muted: #47545f` (иконки соцсетей),
   `--nav-link: #3b4854` (навигация в шапке), `--menu-link: #283745` (бургер) —
   это плоские значения прежних смесей над `--background`.
2. **Состояния перечисляются явно:** `.x, .x:link, .x:visited` для базового цвета
   и `.x:hover, .x:focus-visible` для ховера. Индикация посещённости на этом сайте
   не нужна нигде.

⚠️ **Глобальные правила для `a` держим нулевой специфичности.** Голый
`a:link`/`a:visited` — это (0,1,1), он перебивает **любой** одноклассовый цвет
ссылки в CSS-модулях (все они (0,1,0)) и разом красит их в `inherit`. Именно так
однажды почернели чипы фильтра блога. Предохранитель пишется отдельным правилом
через `:where()`:

```css
a { color: inherit; text-decoration: none; }
a:where(:link, :visited) { color: inherit; text-decoration: none; }
```

`:where()` обнуляет вклад псевдоклассов → правило остаётся (0,0,1). Отдельным
правилом, а не одним списком: браузер без `:where()` отбросит только
предохранитель, базовое `a` уцелеет. Устойчивость к `:visited` даётся **точечно**,
на уровне компонента, где специфичность и так выше.

Следствие для компонентов с двумя состояниями (`BlogFilters`: `.chip` /
`.chip.active`): тройку `:link`/`:visited` получают **оба** правила. Покрыть
только `.chip` нельзя — он станет (0,1,1) и перебьёт `.active` (0,1,0). И
`.active:hover` обязан повторять `background`/`border-color`, иначе `.chip:hover`
(0,2,0) кладёт поверх зелёной заливки бледный `--accent-border`.

### 12.3 Оболочка страницы — sticky-футер

`body` — flex-колонка высотой `min-height: 100svh`, контент распирает её:

```css
body { min-height: 100svh; display: flex; flex-direction: column; }
body > main { flex: 1 0 auto; }
```

Шапка прижата к верху, футер — к низу, контент занимает остаток. Видно на
коротких страницах: пустая категория, поиск без результатов, 404.

Обёртки нет намеренно — **каждая страница проекта обязана рендерить `<main>`
первым элементом**, селектор `body > main` опирается на это. Новая страница без
`<main>` не сломается, но потеряет прижатие футера. `svh`, а не `vh`: на
мобильных `100vh` считается по развёрнутому окну и даёт лишнюю прокрутку.

`display: flex` на `body` совместим с липкой шапкой (`position: sticky` внутри
flex-контейнера работает) и с `overflow-x: clip` на `html, body` — но `clip`
менять на `hidden` по-прежнему нельзя, это ломает sticky.

### 12.4 Шрифт: self-hosted Fira Sans — проверять покрытие файла

Шесть `@font-face` в `globals.css` → `public/fonts/fira-sans-{300,300-italic,400,500,600,700}.woff2`,
все — **latin-подмножество** Google Fonts (229 кодпоинтов: `U+0020-007E`,
`U+00A0-00FF`, типографские кавычки/тире, `U+20AC` и т.п.). Preload в
`app/layout.tsx` — только 400 и 600, остальные подтягиваются по требованию с
`font-display: swap`.

⚠️ **Ловушка при добавлении веса.** CSS с `fonts.googleapis.com/css2` отдаёт
**семь** `@font-face` подряд — по одному на подмножество, и **первым идёт
`cyrillic-ext`**, а нужный `latin` — последним. Скачав «первый woff2 из ответа»,
получаешь файл без единой латинской буквы. Ровно это и произошло с Light 300
(2026-08-04): в `fira-sans-300.woff2` лежал `cyrillic-ext` — 193 кодпоинта,
`U+0460-052F` плюс пробел и одинокая `A`. Латиница в нём отсутствовала целиком,
поэтому **весь текст весом 300 на сайте рисовался системным шрифтом** через
по-глифовый фолбэк: лид `/about` и `/contact`, dek статьи (`ArticleHero`), лид-
абзац поста (`TextBlock .lead`), цитаты (`QuoteBlock`). Внешне читалось как
«тут другой шрифт», при том что `getComputedStyle` честно показывал
`font-family: "Fira Sans"` — подмена происходит на уровне глифов, в CSS её не
видно. Исправлено 2026-08-25 заменой на `latin`-файл.

**Проверка нового файла шрифта — обязательна, глазами на computed style её не
поймать:**

```python
from fontTools.ttLib import TTFont           # pip install fonttools brotli
new, ref = TTFont('fira-sans-300.woff2'), TTFont('fira-sans-400.woff2')
n, r = set(new.getBestCmap()), set(ref.getBestCmap())
assert not (r - n), sorted(r - n)            # покрытие не уже эталонного 400
assert all(ord(c) in n for c in 'abcxyzABCXYZ')
print(new['OS/2'].usWeightClass)             # должен совпасть с font-weight в @font-face
```

Признак-подсказка без инструментов: **размер файла**. У latin-подмножества Fira
Sans все веса ~18–25 КБ и близки друг к другу; файл, заметно выпадающий из ряда,
почти наверняка не то подмножество.

Вес 300 (Light) — не украшение, а часть типографики: им набраны лид-абзацы и
цитаты («текст разной толщины», см. комментарий в `TextBlock.module.css`).
Поэтому битый Light ломает вид сразу пяти поверхностей, а не одной страницы.


## 13. Рекомендации «что дальше» — общий резолвер

Страницы **поста, рецепта и товара** собирают свои блоки рекомендаций одним
алгоритмом — `lib/relations.ts` (`resolveRelated`). Раньше это были три
несогласованные реализации: у блога были пины + авто-добор, у товара — только
пины (блок пустел без них), у рецепта не было ничего.

**Алгоритм** (одинаков для всех типов):

1. **Ручные пины** из соответствующей таблицы, по `position`. Таблицы остались
   раздельными (`post_related` / `recipe_related` / `product_pairings` /
   `product_reading`) — унифицирован слой алгоритма, а не хранилище, поэтому
   FK-каскады и RLS не переписывались. Реестр связей — константа `PIN_TABLES`.
2. **Авто-подбор по скорингу**: общая категория `+3`, каждый общий тег `+2`
   (потолок `4` — иначе теги забивают категорию), тот же тип контента `+1`;
   тай-брейк — `published_at desc`, затем `id`. Кандидат-рецепт: эйброу = основная категория,
   `categoryKeys` = имена **всех** его категорий (Фаза M). Веса — именованные константы в
   начале файла. В блок идут только кандидаты со счётом > 0, то есть реально
   родственные, а не просто свежие.
3. **Случайный фолбэк** — добор опубликованными материалами, чтобы блок не был
   пустым или куцым. Рандом **детерминированный**: seed = id источника
   (FNV-1a → mulberry32 → тасование Фишера—Йетса). Иначе состав блока менялся бы
   на каждой ISR-регенерации, а тесты плавали бы. Проверено на проде: две
   независимые сборки дают побайтово одинаковые блоки на всех 30 страницах.

**Инварианты**: пины всегда первыми и в своём порядке; источник никогда не
ссылается сам на себя; дедуп по `${тип}:${id}`; выдача не длиннее `limit`.

⚠️ **`is_published` фильтруется в КОДЕ, а не через RLS** — превью (`/preview/*`)
читает service-role клиентом, который RLS обходит. Правило §2.2 действует и
здесь; покрыто тестами `lib/relations.test.ts` и `lib/preview.test.ts`.

⚠️ `targetTypes` управляет только шагами 2–3. **Ручной пин показывается всегда**,
даже если его тип не входит в `targetTypes` — закрепление это осознанный выбор
редакции. Так на странице рецепта можно закрепить товар, хотя авто-добор ведётся
рецептами и постами.

**Загрузчики-обёртки**: `fetchRelatedReading` (`lib/blog.ts`, пост),
`fetchRecipeRelated` (`lib/content.ts`, рецепт),
`fetchProductPairings` + `fetchRelatedReading` (`lib/shop.ts`, товар).
«Pairs well with» рендерит `ProductCard` (нужны бренд/цена/referral_url),
поэтому `fetchProductPairings` догидрирует полные строки товаров по порядку,
который вернул резолвер.

На странице товара оба блока обёрнуты в `<Suspense>` (§2.3) — резолвер ходит в
БД дважды (пины + пул кандидатов, плюс гидрация товаров), и держать этим первый
экран незачем. Фолбэки — `RelatedProductsSkeleton` / `RelatedReadingSkeleton`,
оба переиспользуют CSS-модули своих секций, поэтому подстановка карточек не
двигает layout.

**Известное ограничение.** Категории магазина (slug'и `shop_categories`) и
категории рецептов (`categories` через `recipe_categories`) — разные пространства имён,
общего словаря нет. Поэтому в блоке «Related reading» страницы товара скоринг
почти всегда даёт 0 и блок наполняет фолбэк (случайный, но стабильный). Чтобы
подбор стал осмысленным, нужен явный маппинг «категория магазина → категория
рецептов»; сейчас его нет сознательно.

**Админка**: пины всех четырёх блоков правит один компонент
`web.admin/src/features/shared/RelationsEditor.tsx` (слой данных —
`src/lib/contentRelations.ts` с тем же реестром связей). Пустой список пинов в UI
прямо помечен как «auto-filled if empty» — это не скрытый блок.


## 14. Brand — логотип, иконка, картинка для соцсетей (Фаза L, B-009)

**Решение (2026-11-04):** логотип шапки, одна квадратная иконка сайта (админка режет её
в браузере на 512/180/48 PNG) и картинка по умолчанию для соцсетей (1200×630 JPEG)
правятся в web.admin → Pages → Brand ([../admin-panel/brand.md](../admin-panel/brand.md)).
Пустое значение = файлы из репо. Фаза L принята, влита в `main` и выложена (см. B-009).

- **Данные:** `site_settings` — `logo_path/logo_width/logo_height`, `icon_path` (512),
  `icon_apple_path` (180), `icon_small_path` (48), `og_image_path`; ключи бакета
  `avocado-kiss-photos` под `brand/` (миграция 0029, применена к base-one 2026-11-04;
  [../database/schema.md](../database/schema.md) §9). Сайт читает через `select("*")`.
- **Код:** `lib/brand.ts` `resolveBrand()` (чистая; неверная или неполная группа → файл из репо
  + `console.error`), `getBrand()` в `lib/content.ts` (react `cache()`, при ошибке — файлы из
  репо). `app/layout.tsx` `generateMetadata` задаёт иконки (48×48, 512×512, apple 180) и
  `openGraph`/`twitter`-картинку по умолчанию; логотип Organization JSON-LD — абсолютный URL
  иконки 512. `Header` и `MobileMenu` получают проп `logo`. Шесть `generateMetadata` страниц
  идут через `ogImage(own, brand)`: Next заменяет `openGraph` целиком, поэтому приоритет —
  своя обложка → картинка сайта → файл из репо.
- **Запасные файлы в репо:** `public/brand/` (логотип, знак 512, `apple-icon-180.png`,
  `icon-48.png`, `og-default.jpg`) и `public/favicon.ico`. Файловые `icon.*`, `apple-icon.*`,
  `favicon.ico` перенесены из `app/` в `public/` и в `app/` не возвращаются: файловые иконки
  перекрывают `metadata.icons`, а с ними иконку из админки.
- **Задержка и кэши:** правка видна на сайте до ~2 минут (`unstable_cache` 60 с + ISR 60 с).
  Иконка вкладки кэшируется часами, favicon в поиске Google обновляется днями–неделями,
  соцсети кэшируют превью (пересканирование — Facebook Sharing Debugger).
