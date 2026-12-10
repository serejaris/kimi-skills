# Исключённое при выгрузке

Исходная директория `/app/.agents/skills`: **128 844 файла, 1.7 ГБ**. В репозиторий вошли **263 встроенных скилла** (`skills/`) и **7 скиллов плагинов** (`plugin-skills/`) без тяжёлого окружения, бинарных зависимостей и проприетарных скиллов с запретом редистрибуции.

## Что исключено

| Категория | Что внутри |
|---|---|
| Проприетарные скиллы Moonshot AI (4 папки) | `skills/deep-research/`, `skills/docx/`, `skills/pdf/`, `skills/xlsx/`: их `LICENSE.txt` (`Moonshot AI Skill License`) прямо запрещает копирование и распространение |
| `node_modules/` | Зависимости шаблонов `webapp-building` / `backend-building` (TypeScript, esbuild, rolldown и пакеты шаблонов), восстанавливаются через `npm install` |
| Файлы > 2 МБ | Бинарники: `xlsx/scripts/Xlsx` (74 МБ), `tsc` (23 МБ), `rolldown-binding` (19 МБ), WIR-движок `_core.cpython-312-x86_64-linux-gnu.so` (15 МБ), zip-архивы шаблонов, `esbuild` (11 МБ) |
| `__pycache__/`, `*.pyc`, `.DS_Store`, `.git/` | Служебные файлы |
