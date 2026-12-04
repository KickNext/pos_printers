# POS Printers

Flutter-плагин Android для чековых и этикеточных принтеров (ESC/POS, ZPL, TSPL; USB и сеть). Используется кассой Slimrate. Описание — `README.md`.

## Общие правила Slimrate

Перед началом любой задачи прочитай [общие правила Slimrate](https://github.com/SlimRate/slimrate-documentation/blob/main/workspace/AGENTS.md) и указанные там инструкции по разработке и проверкам. В потоках проекта Claude «Slimrate» читай их из клона `../slimrate-documentation/workspace/`. Локальные правила ниже их дополняют; прямые указания пользователя имеют приоритет.

## PR

- Любое изменение — через PR в `main` с объяснением на русском (что, как, почему, риски, проверка). Ветка — по общим правилам: в потоке проекта Claude назначенная средой `claude/...`, иначе `<тип>/<task>-<slice>`.
- Только **@KickNext** утверждает и сливает PR. Агент не делает approve, merge, auto-merge и не пушит в `main`.

## Проверка

- `flutter pub get`, `flutter analyze`, `flutter test`; после правки Pigeon-описаний в `pigeons/` — перегенерация (`gen.dart`), generated-файлы руками не правь.
- Печать проверяется только на реальном принтере и с осмотром бумаги; если принтера нет, отметь проверку как NOT RUN.
- Касса подключает плагин по git ref: изменение здесь не попадает в кассу без отдельного обновления ref в `slimrate-app` или `pos_printer_manager`.
