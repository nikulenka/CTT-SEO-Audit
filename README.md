# 🔍 CTT-SEO-Audit

Инструмент для автоматизированного SEO-аудита веб-сайтов и страниц. Этот репозиторий содержит скрипты и шаблоны для сбора метрик, проверки on-page и технических SEO-параметров, генерации отчётов и рекомендаций.

> В репозитории пока нет исходных скриптов — это шаблонный README. Добавьте код и инструкции в соответствующие директории и я обновлю документацию.

Основные задачи, которые должен решать инструмент

- Сбор метрик по страницам: title, meta description, h1-h6, canonical, robots, status code
- Анализ скорости загрузки и Core Web Vitals
- Проверка sitemap.xml и robots.txt
- Поиск битых ссылок и 4xx/5xx ответов
- Проверка адаптивности и мобильной версии
- Анализ контента: keyword density, duplicate content
- Генерация отчётов (HTML/PDF/CSV) с приоритизированным списком задач

Пример структуры каталога (рекомендуется)

```
ctt-seo-audit/
├─ scripts/                 # Основные скрипты (python/node)
├─ config/                  # Конфиги, шаблоны отчётов
├─ reports/                 # Сгенерированные отчёты
├─ data/                    # Временные данные (crawled pages)
├─ docker/                  # Dockerfile / compose для запуска
└─ README.md
```

Технологии (рекомендуемые)

- Python (requests, BeautifulSoup, aiohttp, selenium)
- Node.js (Puppeteer) — для headless рендеринга и тестов JS
- Lighthouse / PageSpeed Insights API — для CWV
- SQLite / CSV — для хранения результатов
- Jinja2 / WeasyPrint — для генерации PDF/HTML отчётов

Пример простого запуска (шаблон)

```bash
# Установите зависимости
pip install -r requirements.txt

# Запустите crawler
python scripts/crawl_site.py --start-url https://example.com --output data/site_dump.json

# Запустите анализ
python scripts/analyze.py --input data/site_dump.json --output reports/report-2026-04-26.html
```

Как внести вклад

1. Форкните репозиторий
2. Добавьте ваш скрипт в `scripts/`
3. Обновите `README.md` и `config/`
4. Откройте Pull Request

Лицензия

MIT (по умолчанию)

Автор

**nikulenka**

---
Последнее обновление: апрель 2026
