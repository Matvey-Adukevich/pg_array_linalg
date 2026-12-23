# Ревью патча contrib/fuzzystrmatch: improve test coverage

## Суть патча
Расширение contrib/fuzzystrmatch работает и покрыто тестами, автор патча предлагает расширить количество тест кейсов, предлагая новые регрессионные тесты.

## Предложение автора патча
Изменения завтрагивают только 2 файла: `contrib/fuzzystrmatch/expected/fuzzystrmatch.out` и `contrib/fuzzystrmatch/sql/fuzzystrmatch.sql`
Автор показывает, как растет покрытие:
- dmetaphone.c: 17.8% -> 94.9%
- fuzzystrmatch.c: 49.5% -> 98.9%
- daitch_mokotoff.c: 95.7% -> 98.8%

## Установка патча
Патч установился без проблем, ребейза в master делать не пришлось. 

## Tested
Запустил `make check-world`, все тесты прошли

## Patch applies cleanly
Да

## Documantation
Документации нет, так как меняется только тестовое покрытие

## Ответы других ревьюеров
Есть ответ от ревьюера `Joao Rito`, где патч установился без проблем, проценты покрытия совпадают с теми, что приводит автор патча. Также ревьюер указал, какие строки остались непокрыты тестами
- `fuzzystrmatch.c, 3 lines: the two elog(ERROR) calls at 372 and 377
   and the palloc at 382, all in _metaphone.`
- `dmetaphone.c, 33 lines. They include the two code = "" lines at
   149 and 178, the C-cedilla case (471-475) and the N-tilde case
   (1040-1044), and 12 lines of "current += 2".`
- `daitch_mokotoff.c, 2 lines: the default branch at 442-443.`

## Message
Я применил патч к текущему master, собрал сервер с ключами —enablecassert и --enable-debug. Запустил make check-world — все тесты прошли.
Замечаний нет.
