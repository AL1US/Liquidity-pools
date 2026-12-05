# Liquidity Pools

Учебный прототип DEX-платформы с пулами ликвидности, роутером обмена и стейкингом LP-токенов. Проект выполнен в рамках подготовки к чемпионату **«Профессионалы»** (компетенция *«Разработка решений с использованием блокчейн-технологий»*) с акцентом на чистую архитектуру бэкенда на **FastAPI** и интеграцию со смарт-контрактами **Solidity**.

> [!NOTE]
> Интерфейс (Jinja2-шаблоны) намеренно сделан минималистичным и служит только для проверки работы API и смарт-контрактов. Вся логика проекта написана вручную в учебных целях.

## Навигация

- [Основные возможности](#основные-возможности)
- [Скриншоты](#скриншоты)
- [Технологии](#технологии)
- [Архитектура](#архитектура)
- [Структура файлов](#структура-файлов)
- [Инструкция по запуску](#инструкция-по-запуску)

---

## Основные возможности

- **Авторизация по адресу кошелька** (`/login`, `/logout`): проверка регистрации адреса в контракте `Factory.users` и хранение сессии в cookie.
- **Профиль и балансы** (`/profile`): чтение балансов токенов `GERDA`, `KRENDEL`, `RTK` и `PROFI` напрямую из блокчейна.
- **Обмен в одном пуле** (`/swap`): автоматический `approve` и обмен токенов внутри выбранного пула (`poolGerKre` или `poolKreRtk`).
- **Маршрутизируемый обмен** (`/router_swap`): обмен через два пула с промежуточным токеном `KRENDEL` с помощью `Router.findPool` и `Router.swapTwoPools`.
- **Ликвидность и стейкинг** (`/investions`, `/liquidity_up`, `/stake`, `/claim_reward`):
  - добавление ликвидности в пул с получением LP-токенов `PROFI`;
  - стейкинг `PROFI` с расчётом награды по времени и доле в пуле;
  - вывод накопленной награды (`claimReward`).
- **Документация API**: интерактивная спецификация Scalar доступна по адресу `/scalar`.

---

## Скриншоты

**Обмен токенов и Router (`/swap`)**
![Обмен токенов](docs/screenshots/swap.png)

**Ликвидность и стейкинг (`/investions`)**
![Ликвидность и стейкинг](docs/screenshots/investions.png)

---

## Технологии

| Слой | Стек |
| --- | --- |
| **Смарт-контракты** | Solidity `0.8.28`, OpenZeppelin Contracts (`^5.6.1`), Hardhat (`^2.28.6`), Ethers.js (`^6.16.0`) |
| **Бэкенд** | Python `>= 3.12`, FastAPI, Web3.py (`>= 7.16.0`), Pydantic, Scalar (`scalar-fastapi`), `uv` |
| **Фронтенд** | Jinja2, HTML/CSS |

---

## Архитектура

Проект разделён на два слоя: **блокчейн-часть** (`blockchain/`) и **веб-сервер на FastAPI** (`app/`).

### 1. Смарт-контракты (`blockchain/contracts/`)

- [`Factory.sol`](blockchain/contracts/Factory.sol) — точка входа: деплоит 4 токена (`GERDA`, `KRENDEL`, `RTK`, `PROFI` с `decimals = 12`), контракт `Staking`, два пула (`poolGerKre`, `poolKreRtk`), регистрирует тестовых пользователей и наполняет пулы начальной ликвидностью.
- [`Token.sol`](blockchain/contracts/Token.sol) — шаблонный `ERC20`-токен с фиксированными `decimals = 12`, ценой `price` и методами `mint` / `buyToken`.
- [`Pools.sol`](blockchain/contracts/Pools.sol) — контракт `Pool` для пары токенов: прямой обмен (`swap_token`), обмен для роутера (`swapFrom`) и пополнение ликвидности с выпуском `PROFI` (`liquidityUp`).
- [`Router.sol`](blockchain/contracts/Router.sol) — поиск пулов через `Factory` (`findPool`) и выполнение обмена через два пула (`swapTwoPools`).
- [`Staking.sol`](blockchain/contracts/Staking.sol) — стейкинг LP-токенов `PROFI` с динамическим расчётом награды (`calculateReward`).

### 2. Бэкенд (`app/`)

- `blockchain/` — `BaseContractClient` подключается к локальной ноде (`http://127.0.0.1:8545`) через `Web3.HTTPProvider` и загружает ABI из артефактов Hardhat; в `clients.py` создаются инстансы клиентов для всех контрактов.
- `api/endpoints/` — роутеры FastAPI (`auth`, `profile`, `swap`, `router`, `investions`) и зависимости (`deps.py`).
- `api/services/` — сервисный слой для работы с балансами и адресами токенов.
- `models/` — Pydantic-модели для валидации данных.
- `utils/` — загрузка адресов из `blockchain/addresses/addresses.json`, маппинг токенов/пулов и пути к артефактам.

---

## Структура файлов

```text
Liquidity-pools/
├── docs/screenshots/           # Скриншоты интерфейса
├── app/
│   ├── api/
│   │   ├── endpoints/          # Эндпоинты: auth, profile, swap, router, investions
│   │   ├── services/           # Сервисы: балансы, токены, блокчейн
│   │   └── deps.py             # Зависимости FastAPI (сессия, выбор пула)
│   ├── blockchain/
│   │   ├── blockchain_gateway.py # Базовый Web3-клиент контракта
│   │   └── clients.py          # Инициализация клиентов фабрики, роутера, пулов и токенов
│   ├── frontend/               # Шаблоны Jinja2 и CSS
│   ├── models/                 # Pydantic-модели (user, tokens, pools)
│   └── utils/                  # Пути, загрузка addresses.json, маппинги
├── blockchain/
│   ├── addresses/              # Сгенерированный addresses.json после деплоя
│   ├── contracts/              # Factory.sol, Pools.sol, Router.sol, Staking.sol, Token.sol
│   ├── scripts/deploy.js       # Скрипт деплоя и сохранения адресов
│   ├── hardhat.config.js
│   └── package.json
├── config.py                   # Корень проекта (ROOT_DIR)
├── main.py                     # Точка входа FastAPI
├── pyproject.toml              # Зависимости Python (uv)
├── start.sh                    # Скрипт запуска локальной ноды Hardhat и деплоя
└── README.md
```

---

## Инструкция по запуску

Требования: **Node.js / npm**, **Python >= 3.12**, **uv**.

### 1. Запуск локальной сети Hardhat и деплой контрактов

Быстрый запуск через готовый скрипт (очистит кэш, установит зависимости, скомпилирует контракты, поднимет `hardhat node` на `:8545` и выполнит `scripts/deploy.js`):

```bash
chmod +x start.sh
./start.sh
```

<details>
<summary>Или вручную по шагам</summary>

```bash
cd blockchain
npm install
npx hardhat compile
npx hardhat node
```

Во втором терминале (из папки `blockchain/`):

```bash
npx hardhat run --network localhost scripts/deploy.js
```

После деплоя адреса контрактов автоматически сохранятся в `blockchain/addresses/addresses.json`.

</details>

### 2. Запуск FastAPI-сервера

В новом терминале из корня проекта:

```bash
uv sync
uv run fastapi dev main.py --reload
```

После запуска:
- Веб-интерфейс: `http://127.0.0.1:8000`
- Документация API (Scalar): `http://127.0.0.1:8000/scalar`

Для входа на странице `/login` можно использовать один из тестовых адресов Hardhat, предзарегистрированных в `Factory.sol` (например, `0x70997970C51812dc3A010C7d01b50e0d17dc79C8`).
