# Исправить последний коммит

**Команда:** `git commit --amend`

## Когда пригодится

В последнем коммите опечатка в сообщении или забыт файл. `git commit --amend` заменяет последний коммит новым — с исправленным сообщением или добавленными файлами.

## Пример

```bash
$ git log --oneline -1
23e3880 Add hellow example

$ git commit --amend -m "Add hello example"
[main 34e0f0a] Add hello example
 Date: Wed Dec 23 23:19:03 2026 +0300
 1 file changed, 1 insertion(+)
 create mode 100644 hello.py

$ git log --oneline -1
34e0f0a Add hello example
```

## Что важно знать

`--amend` меняет уже существующий коммит и его хеш. Если коммит уже отправлен на GitHub, не переписывай его без необходимости: придётся делать `git push --force-with-lease`, а чужие клоны сломаются. Для забытого файла сначала сделай `git add forgotten.txt`, затем `git commit --amend --no-edit`.
