# Claude Context — ExpertAgent

## Проект
ExpertAgent — веб-приложение для специалистов по работе с документами через Claude AI.

## При старте сессии
1. Читать последний лог: `ls /home/hive/ExpertAgent/docs/session_*.md | tail -1 | xargs cat`
2. Читать ARCHITECTURE.md

## Расположение
- **Локально:** `/home/hive/ExpertAgent/`
- **GitHub:** https://github.com/gaveron18/ExpertAgent
- **Порт:** 8096
- **Systemd сервис:** expertAgent.service

## Правила
- Читать весь файл перед правкой
- Проверять работу после каждого изменения
- Логировать каждый шаг в docs/session_ДАТА.md
- Session лог обновляется в том же коммите что и код
- При завершении: обновить session лог + ARCHITECTURE.md + git push
