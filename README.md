<h1 align="center">🎬 tmdb_flutter</h1>

<p align="center">
  Flutter-приложение для просмотра фильмов, сериалов и людей на базе <a href="https://www.themoviedb.org/">TMDB API</a>.<br/>
  Один пакет Dart — Android и iOS. Состояние на Riverpod, навигация на go_router.
</p>

<p align="center">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.13%2B%20Dart-02569B?logo=flutter&logoColor=white">
  <img alt="Riverpod" src="https://img.shields.io/badge/State-Riverpod%203-6C63FF">
  <img alt="Platforms" src="https://img.shields.io/badge/Platforms-Android%20%7C%20iOS-3DDC84">
  <img alt="Status" src="https://img.shields.io/badge/status-pet%20project-lightgrey">
</p>

---

## 📖 О проекте

`tmdb_flutter` — учебно-практический проект, в котором я перенёс приложение [tmdb_kmp](https://github.com/Patotski-AS/tmdb_kmp) на **Flutter**: те же пользовательские сценарии, общий язык интерфейса `ru-RU` и разработка с помощью ИИ-ассистентов по методологии **SDD (Spec-Driven Development)**.

Приложение — один пакет. Фичи лежат папками внутри `lib/`, без отдельных pub-пакетов и без нарезки `api` / `impl`.

**Что умеет приложение:**

- 🔥 каталог популярных фильмов, сериалов и людей с догрузкой страниц;
- 🔍 поиск по названию или имени (с задержкой 400 мс);
- 🎛 фильтры фильмов и сериалов: жанр и сортировка (популярность, дата выхода, оценка);
- 🎞 карточка фильма и сериала: постер, фон, рейтинг, описание, жанры, состав, съёмочная группа, ролики YouTube, кадры и рекомендации;
- 👤 карточка персоны: биография, фото и фильмография;
- ⭐ избранные фильмы аккаунта TMDB (нужна сессия);
- 🔐 вход по логину и паролю или через подтверждение на сайте TMDB;
- 🌑 тёмная тема Material 3.

---

## 📸 Скриншоты

| Каталог | Карточка | Персона | Избранное |
|:---:|:---:|:---:|:---:|
| ![Catalog](docs/screenshots/catalog.png) | ![Details](docs/screenshots/details.png) | ![Person](docs/screenshots/person.png) | ![Favorites](docs/screenshots/favorites.png) |

| Android | iOS |
|:---:|:---:|
| ![Android](docs/screenshots/android.png) | ![iOS](docs/screenshots/ios.png) |

> 📌 Положите изображения в `docs/screenshots/` с указанными именами или поправьте пути.

---

## 🧰 Технологический стек

| Область | Технологии |
|---|---|
| Язык | Dart 3.13+ |
| UI | Flutter, Material 3 |
| Состояние и DI | Riverpod 3, `riverpod_generator`, `riverpod_lint` |
| Навигация | `go_router` + `go_router_builder` |
| Сеть | Dio |
| JSON | `json_serializable`, `json_annotation` |
| Сессия | `flutter_secure_storage` |
| Изображения | `cached_network_image` |
| Скелетоны | `skeletonizer` |
| Внешние ссылки | `url_launcher` |
| Анализ | `very_good_analysis` |
| Кодогенерация | `build_runner` |
| Тесты | `flutter_test` |
| Данные | [TMDB API v3](https://developer.themoviedb.org/docs), доступ по Bearer-токену API v4 |

---

## 🏗 Архитектура

Проект — **один пакет** с двумя слоями: общий `data/` и фичи с Notifier и виджетами. Use case есть только у входа в аккаунт и у переключения избранного. Локальной базы нет: избранное читается и пишется через аккаунт TMDB.

Такой подход даёт:

- один контекст для приложения и для ИИ-ассистента;
- явные границы: виджет не ходит в Dio, репозиторий не знает о маршрутах;
- подмену источников в тестах через override провайдеров Riverpod.

Навигацию вызывает виджет через типизированные маршруты. Notifier маршрут не открывает.

### Схема слоёв

```mermaid
graph TD
    subgraph App
        bootstrap[bootstrap<br/>ProviderScope, проверка токена]
        shell[app<br/>тема, GoRouter]
    end

    subgraph Features
        media[feature:media]
        details[feature:details]
        person[feature:person]
        profile[feature:profile]
    end

    subgraph Data
        tmdb[data:tmdb]
        session[data:session]
        account[data:account]
    end

    subgraph Core
        network[core:network<br/>Dio, Bearer, ошибки TMDB]
        storage[core:storage<br/>session_id в secure storage]
    end

    bootstrap --> shell
    shell --> media
    shell --> details
    shell --> person
    shell --> profile

    media --> tmdb
    details --> tmdb
    details --> account
    details --> session
    person --> tmdb
    profile --> session
    profile --> account

    tmdb --> network
    session --> network
    session --> storage
    account --> network
```

### Структура репозитория

```text
tmdb_flutter/
├── lib/
│   ├── main.dart
│   ├── bootstrap.dart           # ProviderScope и экран без токена
│   ├── app/                     # Тема, GoRouter
│   ├── core/
│   │   ├── network/             # Dio, Bearer, TmdbException
│   │   └── storage/             # flutter_secure_storage
│   ├── data/
│   │   ├── tmdb/                # DTO, модели, мапперы, репозитории каталога
│   │   ├── session/             # Вход, выход, восстановление сессии
│   │   └── account/             # Избранные фильмы
│   └── feature/
│       ├── media/               # Каталог, поиск, фильтры
│       ├── details/             # Карточка фильма и сериала
│       ├── person/              # Карточка персоны
│       └── profile/             # Профиль и избранное
├── config/
│   └── dart_defines.json.example
├── test/
├── android/
├── ios/
└── plan.md                      # Спецификация переноса
```

Каталоги `linux/`, `macos/`, `windows/` и `web/` остаются от `flutter create`. Первая версия рассчитана на Android и iOS.

### Поток внутри фичи

```text
виджет  →  Notifier  →  Repository  →  Dio / secure storage
              ↑
            State
```

Поток данных однонаправленный: событие экрана меняет состояние Notifier, виджет рисует новый `State`.

### Маршруты

| Экран | Путь |
|---|---|
| Каталог | `/` |
| Профиль | `/profile` |
| Избранное | `/profile/favorites` |
| Фильм | `/movie/:id` |
| Сериал | `/tv/:id` |
| Персона | `/person/:id` |

---

## 🚀 Запуск проекта

### Требования

- **Flutter** с **Dart 3.13** или новее (`environment.sdk` в `pubspec.yaml`)
- Android SDK — для сборки Android
- **Xcode** и macOS — для сборки iOS
- Аккаунт и **API Read Access Token** (v4) на [themoviedb.org](https://www.themoviedb.org/settings/api)

Запросы идут с заголовком `Authorization: Bearer`. Это ключ доступа API v4, не параметр `api_key`.

### 1. Клонирование

```bash
git clone https://github.com/Patotski-AS/tmdb_flutter.git
cd tmdb_flutter
git checkout dev
```

### 2. Токен TMDB

Скопируйте пример и подставьте токен со страницы **Settings → API**:

```bash
# Windows
copy config\dart_defines.json.example config\dart_defines.json

# macOS / Linux
cp config/dart_defines.json.example config/dart_defines.json
```

```json
{
  "TMDB_ACCESS_TOKEN": "ваш_токен"
}
```

> 🔒 `config/dart_defines.json` находится в `.gitignore` — токен не попадёт в репозиторий.

Пустой ключ и плейсхолдер `your_access_token_here` считаются незаданным токеном. Приложение покажет экран с инструкцией и не упадёт.

### 3. Зависимости и кодогенерация

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

`build_runner` обновляет провайдеры Riverpod, JSON-модели и типизированные маршруты (`*.g.dart`).

### 4. Запуск

```bash
flutter run --dart-define-from-file=config/dart_defines.json
```

В Android Studio конфигурация `main.dart` уже передаёт этот аргумент. Выберите устройство и нажмите **Run**.

### 5. Проверки

```bash
flutter analyze
flutter test
```

---

## 🤖 Как я использовал ИИ и SDD в этом проекте

Проект — в том числе эксперимент: **насколько продуктивно и качественно можно перенести готовое приложение на другой стек, делегируя рутину ИИ, но сохраняя за собой архитектурные решения и контроль качества.**

Рядом лежит реализация на Kotlin Multiplatform — [tmdb_kmp](https://github.com/Patotski-AS/tmdb_kmp). Поведение экранов сверялось с ней, а не выдумывалось заново.

### Что такое SDD

**Spec-Driven Development** — подход, при котором разработка начинается не с кода и не с «промпта на удачу», а со **спецификации**: что делаем, зачем, какие ограничения, критерии приёмки. Спецификация — источник истины и для человека, и для ИИ-ассистента. Код — это воплощение спецификации, а не наоборот.

Для этого репозитория спецификация — [`plan.md`](plan.md): этапы, маршруты, эндпоинты, решения, которые не пересматриваются по ходу переноса.

### Мой рабочий цикл

```text
1. Spec        → фиксирую этап в plan.md: цель, поведение, критерий готовности
2. Plan        → раскладываю этап на данные, Notifier и экран
3. Implement   → ИИ генерирует код по задачам, я ревьюю каждый шаг
4. Verify      → flutter test, flutter analyze, ручная проверка сценария
5. Refine      → обновляю plan.md, если реальность разошлась с планом
```

### Что делал я, а что — ИИ

| Я (инженер) | ИИ-ассистент |
|---|---|
| Формулировал требования и критерии приёмки | Предлагал варианты реализации и альтернативы |
| Фиксировал стек: Riverpod, go_router, Dio, один пакет | Генерировал DTO, мапперы, репозитории, Notifier |
| Сверял поведение с tmdb_kmp | Писал черновики unit-тестов |
| Ревьюил весь сгенерированный код | Помогал с кодогенерацией и разбором ошибок API |
| Отвечал за итоговое качество | Ускорял рутину и перенос однотипных экранов |

### Практики, которые сработали

- **Спецификация лежит в репозитории** (`plan.md`) и обновляется вместе с кодом.
- **Маленькие итерации:** один этап — одна ветка — одна проверка.
- **Жёсткие границы в спецификации:** без Bloc, GetX и локальной БД, пока нет офлайн-сценария.
- **Ревью обязательно:** ИИ не «мержит» за меня; каждое решение я понимаю и могу объяснить.
- **Тесты как страховка** от «галлюцинаций» и регрессий: репозитории на фиктивном источнике, Notifier — на смене состояния.

### Выводы

- ИИ заметно ускоряет перенос, но **качество результата определяется качеством спецификации**.
- Один пакет с папками `data/` и `feature/` проще держать в контексте ассистента, чем набор Gradle-модулей. Границы при этом всё равно нужны: их задаёт спецификация, а не файловая система.
- Роль разработчика смещается от «писать код» к «проектировать, формулировать и проверять».
- Сравнение с [tmdb_kmp](https://github.com/Patotski-AS/tmdb_kmp) показывает цену выбора стека: во Flutter меньше модульной обвязки, в KMP — явные контракты `api` / `impl` и общая модель для Android и iOS на Kotlin.

---

## 🗺 Roadmap

- [ ] Светлая тема
- [ ] Избранное сериалов
- [ ] Офлайн-кэш
- [ ] Локализация через `l10n` (сейчас строки и `language=ru-RU` зашиты в коде)
- [ ] Desktop и web как поддерживаемые цели
- [ ] CI: сборка и тесты на GitHub Actions

---

## 📄 Лицензия

Проект создан в образовательных целях. Данные и изображения предоставлены [TMDB](https://www.themoviedb.org/).

<sub>This product uses the TMDB API but is not endorsed or certified by TMDB.</sub>

---

## 👤 Автор

**Андрей Потоцкий** — Android Developer (Kotlin)

GitHub: [@Patotski-AS](https://github.com/Patotski-AS)
