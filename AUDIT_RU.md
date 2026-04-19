# Аудит проекта PathScope

Дата аудита: 2026-04-19
Папка: `C:\Users\clan1\OneDrive\Desktop\codex\программы собраные на codex\поиск файлов на виндовс`

## Что найдено

В папке находятся готовые Windows x64 артефакты приложения:

| Файл | Размер | Назначение |
| --- | ---: | --- |
| `PathScope_Setup_Windows_x64.exe` | 48.68 MB | Установщик |
| `PathScope_Windows_x64_Portable.zip` | 66.76 MB | Portable-архив |
| `PathScope.exe` | 154.30 MB | Отдельный исполняемый файл |
| `README.txt` | 1 KB | Старое текстовое описание |

## Технический профиль

- Приложение: `PathScope`.
- Версия: `1.0.0`.
- Платформа: Windows x64.
- Runtime: .NET 8 / WindowsDesktop runtime.
- Portable-архив содержит runtime внутри себя.
- Исполняемые файлы не подписаны цифровым сертификатом.

## Проверка portable-архива

Архив `PathScope_Windows_x64_Portable.zip` открывается штатными средствами Windows (`tar.exe`).

Содержимое:

- 463 файла.
- 459 `.dll`.
- 2 `.exe`.
- 2 `.json`.
- Распакованный размер: около 159.94 MB.

## Найденные проблемы

### 1. Несовпадение старого README и реальных файлов

Старый `README.txt` описывал проект как `RouterSearch`, но реальные файлы называются `PathScope_*`.

Исправление: добавлен новый `README.md` с актуальным названием `PathScope`.

### 2. Portable-папка внутри архива называется `RouterSearch_Portable`

Внутри `PathScope_Windows_x64_Portable.zip` корневая папка называется `RouterSearch_Portable`, хотя исполняемый файл внутри - `PathScope.exe`.

Это не ломает запуск, но может путать пользователей. В следующей сборке лучше переименовать корневую папку архива в `PathScope_Portable`.

### 3. `PathScope.exe` больше лимита GitHub

Файл `PathScope.exe` весит 154.30 MB. GitHub не принимает обычные git-файлы больше 100 MB.

Решение: бинарники не добавлять в git. Хранить их в GitHub Releases.

### 4. Бинарники не подписаны

`Get-AuthenticodeSignature` показывает `NotSigned` для `.exe` файлов.

Это нормально для личного/раннего проекта, но Windows SmartScreen может предупреждать пользователей.

Рекомендация на будущее: купить/использовать code signing certificate, если приложение будет массово распространяться.

## Что подготовлено для GitHub

- `README.md` - понятная инструкция для пользователя.
- `CHECKSUMS-SHA256.txt` - контрольные SHA256-хеши.
- `RELEASE_NOTES.md` - заметки для первого релиза.
- `.gitignore` - защита от случайного добавления больших `.exe/.zip` в git.
- `LICENSE` - MIT License.

## Рекомендуемая схема публикации

1. В git хранить только документацию и служебные файлы.
2. На GitHub создать публичный репозиторий, например `pathscope` или `pathscope-windows-search`.
3. Сделать push ветки `main`.
4. Создать GitHub Release `v1.0.0`.
5. В Release загрузить файлы:
   - `PathScope_Setup_Windows_x64.exe`
   - `PathScope_Windows_x64_Portable.zip`
6. Описание релиза взять из `RELEASE_NOTES.md`.

## Вывод

Проект можно публиковать, но правильно делать это через GitHub Releases. Класть большие бинарники напрямую в git не нужно.
