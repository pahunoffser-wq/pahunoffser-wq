### Привет! Я — Python-разработчик и прикладной Аналитик данных

Проектирую и довожу до релиза прикладные веб-сервисы, ETL-пайплайны (парсинг, регулярные выражения, REST API) и аналитические инструменты для проверки бизнес-гипотез и автоматизации. Имею опыт администрирования Unix/Linux-систем и интеграции LLM в рабочие процессы.

---

### Стек технологий

* **Backend и данные:** Python 3 (`FastAPI`, `Uvicorn`, `pandas`, `NumPy`, `SciPy`, `OpenPyXL`, `Requests`), SQL (`SQLite`), регулярные выражения, REST API, HTML-парсинг
* **Frontend и BI:** JavaScript (ES6+), HTML5 / CSS3, `Chart.js`
* **Мобильная разработка и CV / AI:** Kotlin (Android), `OpenCV`, OCR (`ML Kit` / `Tesseract`), VLM/LLM API и локальные MLX-модели
* **Инструменты и деплой:** Git, GitHub, Docker, `pytest` / `JUnit`, Linux / macOS CLI

---

### Ключевые проекты

* **[MeetBrief](https://github.com/pahunoffser-wq/MeetBrief)** *(демо: [https://onrender.com](https://meetbrief-gqie.onrender.com))* — AI-сервис на `FastAPI` и `DeepSeek API` для автоматического резюмирования стенограмм встреч и извлечения структурированного списка задач. Строгая типизация ответов через `Pydantic`, защита от галлюцинаций по дедлайнам и ответственным в системном промпте, обработка сетевых ошибок LLM API (`401`/`429`/`502`/`504`), автотесты на `pytest` и деплой в `Docker`.
* **[PriceScorer](https://github.com/pahunoffser-wq/PriceScorer)** *(демо: [https://onrender.com](https://pricescorer.onrender.com))* — веб-система инженерного скоринга прайс-листов электроники и консультации клиентов. ETL-парсинг `.xlsx` на регулярных выражениях в `SQLite`, расчёт медиан по группам, скоринговая модель (0–100), бэкенд на `FastAPI`, ролевой интерфейс с `Chart.js`, защита коммерческих данных и деплой в `Docker`.
* **[VeriCode (`v1.0-mvp`)](https://github.com/pahunoffser-wq/VeriCode)** — Android-сканер составов и кодов «Честный ЗНАК» со встроенным BI-дашбордом и экспортом датасетов в `CSV` / `JSONL` для `pandas`. Каскадное обогащение карточек товаров (`GS1` → `API` → HTML-парсинг → `VLM` → `OpenCV` + `Tesseract`), детерминированный скоринг и 93 модульных теста.
* **[restaurant-analytics-scoring](https://github.com/pahunoffser-wq/restaurant-analytics-scoring)** — Unit-анализ кассовых транзакций и проверка продуктовых гипотез через t-тест Стьюдента для оптимизации загрузки залов.
