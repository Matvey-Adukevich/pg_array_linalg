# Ревью патча contrib/fuzzystrmatch: improve test coverage

## Суть патча
Расширение contrib/fuzzystrmatch работает и покрыто тестами, автор патча предлагает расширить количество тест кейсов, предлагая новые регрессионные тесты.

## Предложение автора патча
Изменения завтрагивают только 2 файла: `contrib/fuzzystrmatch/expected/fuzzystrmatch.out` и `contrib/fuzzystrmatch/sql/fuzzystrmatch.sql`
Автор показывает, как растет покрытие:
- dmetaphone.c: 17.8% -> 94.9%
- fuzzystrmatch.c: 49.5% -> 98.9%
- daitch_mokotoff.c: 95.7% -> 98.8%

## Tested
Запустил `make check-world`, все тесты прошли

## Patch applies cleanly
Патч установился без проблем, ребейза в master делать не пришлось. 

## Documantation
Документации нет, так как меняется только тестовое покрытие

## Замеры изменения покрытия
Провел замеры покрытия до применения патча и после.  
До применения патча:
```Summary coverage rate:
  source files: 3
  lines.......: 37.6% (409 of 1088 lines)
  functions...: 89.6% (43 of 48 functions)
Message summary:
  no messages were reported
                         |Lines       |Functions  
Filename                 |Rate     Num|Rate    Num
==================================================
[/home/matvey/postgres_t/postgres/contrib/fuzzystrmatch/]
daitch_mokotoff.c        |95.7%    162| 100%    12
dmetaphone.c             |17.8%    645|73.3%    15
fuzzystrmatch.c          |49.5%    281|95.2%    21
==================================================
                   Total:|37.6%   1088|89.6%    48
Message summary:
  no messages were reported
```
После применения патча

```Summary coverage rate:
  source files: 3
  lines.......: 96.5% (1050 of 1088 lines)
  functions...: 100.0% (48 of 48 functions)
Message summary:
  no messages were reported
                         |Lines       |Functions  
Filename                 |Rate     Num|Rate    Num
==================================================
[/home/matvey/postgres_t/postgres/contrib/fuzzystrmatch/]
daitch_mokotoff.c        |98.8%    162| 100%    12
dmetaphone.c             |94.9%    645| 100%    15
fuzzystrmatch.c          |98.9%    281| 100%    21
==================================================
                   Total:|96.5%   1088| 100%    48
Message summary:
  no messages were reported
```
Измения соответствуют тем, что приводит автор патча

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
