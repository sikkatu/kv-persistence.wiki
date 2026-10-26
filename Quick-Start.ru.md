> [English](Quick-Start) | **Русский** | [中文](Quick-Start.zh)

# Быстрый старт

Один линейный путь: установка → настройка → запуск → проверка. Все команды
работают как есть; заполнять руками нужно только одну строку с ревизией модели —
она показана готовой командой получения.

Все команды выполняются на хосте с GPU (и с NVMe, где будет лежать кэш), от
пользователя, под которым работает Docker. Не в Docker, не на другой машине.
`REPO` ниже — каталог клона; команды называют его явно, чтобы ничего не
приходилось дописывать.

## 0. Предусловия

* Debian-хост с 4× RTX PRO 6000, Docker, закреплённый образ vLLM и локальный
  каталог модели MiMo-V2.6-Pro.
* Локальный NVMe со свободным местом не меньше бюджета кэша (750 ГБ по умолчанию;
  потолок 1 ТБ).
* Production-рецепт `sikkatu/recipes` доступен на диске (лаунчер читает его
  `tp4.env`; в рецепте ничего не изменяется).

## 1. Клонируем репозиторий

```bash
git clone https://github.com/sikkatu/kv-persistence ~/kv-persistence
cd ~/kv-persistence
REPO=~/kv-persistence
```

## 2. Настраиваем кэш

```bash
cp "$REPO/configs/generic/cache.env" "$REPO/configs/generic/cache.env.local"
```

`KVP_CACHE_ROOT` в копии (по умолчанию `/var/lib/kv-persistence/l2`) — путь на
NVMe для кэша. Оставьте как есть, если NVMe на месте; если нет — поправьте эту
строку на путь к NVMe. `KVP_CACHE_BUDGET_GB` (750 по умолчанию) — жёсткий бюджет.

## 3. Фиксируем идентичность модели

**Одна команда заполняет И проверяет ВСЕ обязательные поля идентичности**
(`KVP_MODEL_REVISION`, `KVP_TOKENIZER_REVISION`, `KVP_CHAT_TEMPLATE_DIGEST`):

```bash
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/MiMo-V2.6-Pro-MOPD"
```

Детерминированные отпечатки выводятся из реально лежащих файлов (индекс весов,
файлы токенизатора, чат-шаблон по единому документированному алгоритму) и
сразу записываются в `configs/mimo-v2.6-pro/identity.env`; в конце скрипт
проверяет записанную конфигурацию (пространство кэша должно вычислиться).
Ручной вставки нет. Если выход ненулевой — идентичность не готова, читайте
сообщение.

Уже отслеживаете upstream-коммит SHA? Задайте его сначала — выводятся только
оставшиеся поля:

```bash
export KVP_MODEL_REVISION="$(curl -fsSL https://huggingface.co/api/models/XiaomiMiMo/MiMo-V2.6-Pro-MOPD | python3 -c 'import json,sys; print(json.load(sys.stdin)["sha"])')"
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/MiMo-V2.6-Pro-MOPD"
```

## 4. Устанавливаем LMCache CLI

```bash
python3 -m venv ~/.venvs/lmcache
~/.venvs/lmcache/bin/pip install --upgrade pip
~/.venvs/lmcache/bin/pip install -r "$REPO/requirements-lmcache.txt"
export PATH="$HOME/.venvs/lmcache/bin:$PATH"
```

`PATH` экспортируется только в пределах одного терминала (в новом терминале
повторите этот export, если планируете вызывать `lmcache` напрямую). Если wheel
не совпадает с ABI образа (ошибки импорта), см. [Устранение неполадок](Troubleshooting.ru) —
запасной путь запускает `lmcache server` из самого закреплённого образа.

## 5. Предварительная проверка

```bash
bash "$REPO/scripts/preflight.sh"
```

`preflight PASSED` — можно двигаться дальше. Каждое `[!!]` говорит, что именно
починить. Один раз запустите с каталогом модели — digest чат-шаблона посчитается
автоматически:

```bash
KVP_MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD" bash "$REPO/scripts/preflight.sh"
```

Скопируйте напечатанную строку `KVP_CHAT_TEMPLATE_DIGEST=…` в `identity.env`
как есть.

## 6. Запускаем сервис постоянного кэша

```bash
bash "$REPO/scripts/start-cache.sh"
```

Сервис работает в фоне; лог и pid — под `KVP_CACHE_ROOT`. Ранее закэшированные
данные сохраняются — старт никогда не стирает кэш.

## 7. Запускаем vLLM с кэшем

```bash
export IMAGE="$(grep -m1 -E '^\s*#?\s*IMAGE=' "$HOME/recipes/recipes/rtx-pro-6000/mimo-v2.6-pro-hotsplit/tp4.env.example" | sed 's/^[^=]*=//; s/#.*//; s/^[[:space:]]*//; s/[[:space:]]*$//; s/"//g')"
export MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD"
bash "$REPO/scripts/run-vllm-with-persist.sh"
```

Лаунчер повторяет аргументы production-рецепта один в один и добавляет
KV-коннектор. Патчи рецепта проверяются по контрольным суммам и монтируются
только на чтение.

## 8. Проверяем

```bash
bash "$REPO/scripts/test-recovery.sh"
```

Разогрев → рестарт vLLM → повторная отправка; затем разогрев → рестарт обоих
сервисов → повторная отправка. Скрипт пишет `cached_tokens` и признаки
восстановления по фазам в `benchmarks/results/`. Доказательство дискового
восстановления — `cached_tokens > 0` ПЛЮС строки `Retrieved` в логе кэша после
каждого рестарта; одного ускорения как доказательства недостаточно.

## Дальше

* [Конфигурация](Configuration.ru) — ручки настройки
* [Интеграция с рецептами](Recipes-Integration.ru) — включение через `KV_PERSIST=1` в рецепте
* [Устранение неполадок](Troubleshooting.ru) — если что-то не так