# Работа с апстримом

Это форк [cjpais/handy](https://github.com/cjpais/handy). Кастомные фичи, которые апстрим отклонил (не по их стратегии), живут только здесь.

Remotes:
- `origin` → `shuwarida/Handy` (мой форк)
- `upstream` → `cjpais/handy` (оригинал)

Правила:
- `main` — чистое зеркало `upstream/main`, туда ничего своего не коммитим
- Свои фичи — в отдельных ветках (например `my-feature`)

Синк `main` с апстримом:
```
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

Подтянуть обновления апстрима в фича-ветку:
```
git checkout my-feature
git merge main
```

Мердж, а не ребейз — при конфликте один раз разрешаем руками, история не переписывается.
