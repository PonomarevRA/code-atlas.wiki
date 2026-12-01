# Паттерны проектирования и написания кода

Найдите подход к задаче, прочитайте точную карточку и проверьте её применимость. Модуль может быть самостоятельным классом или связной папкой; абстракция не обязательна сама по себе.

Это единый локальный справочник для wiki и агентов. Draft/reviewed карточки не подтверждают квалификацию конкретного проекта.

Catalog version: `3b1765c0fa5449368237cddb8631362e34807809260037307e3e8e95780f3fa5`.

## Выбрать паттерн

[Как выбирать](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-Selection) · [Модульный код](https://github.com/PonomarevRA/code-atlas/wiki/Modular-Code) · [Совместимое обновление MCP](https://github.com/PonomarevRA/code-atlas/wiki/MCP-Compatible-Updates)

- [Контрактная проверка и квалификация применения](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-contract-qualification) — Проверяйте реальный адаптер и тестовый двойник по одному контракту; статус карточки не доказывает успешное применение. Версия `1.0.0`, `draft`, hash `d1e24a0edb00daf5f84f65c1661fbee5c9f4bbd3737c023b72aa2a7004ec51c8`.

- [Модуль как класс или папка](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-feature-module) — Выделите одну ответственность и небольшой публичный контракт; класс и связная папка — допустимые границы. Версия `1.0.0`, `draft`, hash `33d59a8406db37188385a3e8ea1b5a9f08bf01ab015b7d7d0e91270d2ce1ae41`.

- [Чистое ядро и оболочка I/O](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-functional-core) — Вычисления получают значения и возвращают значения; оболочка владеет чтением, сохранением и внешними эффектами. Версия `1.0.0`, `draft`, hash `cf8ddd27db59233c84b301175c07100c1dcbbf344c019a5cc78bed3d832325cd`.

- [Подготовка и смена поколения ядра](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-generation-handoff) — Новые вызовы переходят на готовое поколение; принятые остаются у старого до завершения или явной отмены. Версия `1.0.0`, `draft`, hash `f84832d0ab576c1fcfba059f098687e94a6aea413131f26d3038019da9270fd5`.

- [Идемпотентная команда и безопасный retry](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-idempotent-command) — Повтор команды использует устойчивый ключ намерения и согласованную дедупликацию, а не повторяет эффект после timeout. Версия `1.0.0`, `draft`, hash `310f3de865f54ad874537fbc4bd517cee8be2cb4ee4da6511d0c5f09e23fd406`.

- [Конвейер с явными стадиями](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-pipeline) — Отделите загрузку, нормализацию, расчёт и представление явными контрактами промежуточных результатов. Версия `1.0.0`, `draft`, hash `42043b4895330ac2aa71ad875d0ceb3978d2333575e9bd8e47b59162a5aee450`.

- [Порты и адаптеры](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-ports-adapters) — Приложение зависит от требуемых операций, а HTTP, MCP, файлы и база реализуют адаптеры. Версия `1.0.0`, `draft`, hash `e49d5c25365fba23c1182c8fda5b6e51ec7043d378056fbe099163a8d9874bb8`.

- [Стратегия и реестр провайдеров](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-provider-strategy) — Заменяемый алгоритм выбирается по явному ID через реестр с одинаковым контрактом входа и результата. Версия `1.0.0`, `draft`, hash `861bc7f3c469827c06c71209e3b2f4f64bfc49d9dc1c3e547bd3f9584c5ba01c`.

- [Владение ресурсами и ограничение работы](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-resource-ownership) — Один владелец управляет получением и освобождением ресурса; очередь, время и отмена имеют явные пределы. Версия `1.0.0`, `draft`, hash `097be12cbef11ab1f514ed898fa2bbd78aefb6c40e9052636a76ad6ce27c6b2a`.

- [Кеш с идентичностью источника](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-source-bound-cache) — Повторное использование связано с source hash, настройками и версией вычисления; лимит и invalidation явные. Версия `1.0.0`, `draft`, hash `ecfe877c3d6206aa135e68edd122d65c8aad99d5dbefec205b4dca48ecbdfa7d`.

- [Стабильный MCP facade перед ядром](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-stable-mcp-facade) — Transport и tool contract принадлежат facade; прикладные вычисления выполняет независимо обновляемое ядро. Версия `1.0.0`, `draft`, hash `545207048bf537748217c0ca51e017396388787247b05efd67d9f2cfcdea33b9`.

- [Версионированные DTO и ошибки](https://github.com/PonomarevRA/code-atlas/wiki/Pattern-versioned-contracts) — Сохраняйте смысл полей, nullability, единицы и ошибки; номер версии дополняет проверки совместимости. Версия `1.0.0`, `draft`, hash `4be851d76ac4ac49c0e7ecbbce06ffb7104cd7b1a367a97abb78b73dc03123b0`.

## Границы доказательств

Каталог предлагает варианты, а не автоматический рефакторинг. Наличие паттерна, высокий score графа или совпадение схемы не доказывают архитектурную целостность. Все примеры — текст; загрузка wiki ничего не исполняет.

[Как менять Atlas](https://github.com/PonomarevRA/code-atlas/wiki/Development-Guide) · [Агенты и MCP](https://github.com/PonomarevRA/code-atlas/wiki/Agents-and-MCP)
