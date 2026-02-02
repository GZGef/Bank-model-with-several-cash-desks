# 🔄 Инструкция по переименованию репозитория

## Текущее состояние

- **Старое название:** `Bank-model-with-several-cash-desks`
- **Новое название:** `bank-queue-simulator`
- **Статус документации:** ✅ Все ссылки обновлены

## Шаги по переименованию на GitHub

### 1. Переименование репозитория на GitHub

1. Откройте репозиторий: https://github.com/GZGef/Bank-model-with-several-cash-desks
2. Перейдите в **Settings** (Настройки)
3. В разделе **Repository name** введите: `bank-queue-simulator`
4. Нажмите **Rename** (Переименовать)
5. GitHub автоматически создаст редирект со старого URL

### 2. Обновление локального репозитория

После переименования на GitHub выполните в терминале:

```bash
# Обновите URL удаленного репозитория
git remote set-url origin https://github.com/GZGef/bank-queue-simulator.git

# Проверьте, что URL обновлен
git remote -v

# Должно показать:
# origin  https://github.com/GZGef/bank-queue-simulator.git (fetch)
# origin  https://github.com/GZGef/bank-queue-simulator.git (push)
```

### 3. Обновление описания репозитория

В настройках GitHub добавьте:

**Description (Описание):**
```
Bank queue simulation model for optimizing teller operations and analyzing customer wait times
```

**Website (если есть):**
```
https://gzgef.github.io/bank-queue-simulator
```

**Topics (Теги):**
```
simulation
queueing-theory
bank
monte-carlo
csharp
windows-forms
operations-research
queue-management
dotnet
statistics
```

### 4. Коммит и пуш изменений

```bash
# Добавьте все измененные файлы
git add .

# Создайте коммит
git commit -m "docs: update repository name to bank-queue-simulator"

# Отправьте изменения
git push origin main
```

### 5. Обновление клонов (для других разработчиков)

Если у вас есть другие клоны репозитория на других машинах:

```bash
# Перейдите в папку проекта
cd путь/к/проекту

# Обновите URL
git remote set-url origin https://github.com/GZGef/bank-queue-simulator.git

# Получите последние изменения
git pull origin main
```

## Что было обновлено в документации

✅ **README.md**
- Ссылки на клонирование репозитория
- Структура проекта
- Ссылки на Issues и Discussions

✅ **CHANGELOG.md**
- Ссылки на релизы
- Ссылки на сравнение версий

✅ **docs/PROJECT_STRUCTURE.md**
- Дерево структуры проекта
- Инструкции по клонированию

✅ **docs/USER_GUIDE.md**
- Ссылки на GitHub Issues
- Ссылка на обратную связь

## Проверка после переименования

После выполнения всех шагов проверьте:

- [ ] Репозиторий доступен по новому URL
- [ ] Старый URL редиректит на новый
- [ ] Локальный `git remote -v` показывает новый URL
- [ ] `git push` и `git pull` работают корректно
- [ ] Все ссылки в README.md работают
- [ ] GitHub Actions (если есть) работают
- [ ] Badges в README отображаются корректно

## Важные замечания

⚠️ **Что НЕ изменится:**
- История коммитов
- Issues и Pull Requests
- Stars и Forks
- GitHub Actions workflows

⚠️ **Что нужно обновить вручную:**
- Закладки в браузере
- Ссылки в других проектах
- Документация в других местах
- CI/CD конфигурации (если есть)

## Преимущества нового названия

✅ **Короче:** 21 символ вместо 35  
✅ **Понятнее:** Сразу ясно, что это симулятор очередей  
✅ **SEO-friendly:** Содержит ключевые слова  
✅ **Стандартно:** Соответствует GitHub best practices (lowercase, дефисы)  
✅ **Запоминается:** Легко набрать и запомнить  

## Дополнительные действия (опционально)

### Создание релиза v1.0.0

После переименования можно создать первый официальный релиз:

```bash
# Создайте тег
git tag -a v1.0.0 -m "Release v1.0.0: Professional project structure"

# Отправьте тег на GitHub
git push origin v1.0.0
```

Затем на GitHub:
1. Перейдите в **Releases**
2. Нажмите **Create a new release**
3. Выберите тег `v1.0.0`
4. Заполните описание релиза
5. Опубликуйте релиз

### Настройка GitHub Pages (опционально)

Если хотите создать сайт документации:

1. Settings → Pages
2. Source: Deploy from a branch
3. Branch: main, folder: /docs
4. Save

## Контакты для вопросов

Если возникнут проблемы:
- Создайте Issue: https://github.com/GZGef/bank-queue-simulator/issues/new
- Проверьте документацию: [README.md](README.md)

---

**Дата создания:** 02.02.2026  
**Статус:** Готово к выполнению  
**Автор:** GZGef

После выполнения всех шагов этот файл можно удалить или переместить в архив.
