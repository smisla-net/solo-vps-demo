<p align="center">
  <a href="https://smisla.net/"><img src=".github/studio/banner.svg" width="100%" alt="Solo VPS Demo · Из GitHub в Coolify"></a>
</p>

<p align="center">
  <a href="https://smisla.net/">Проект студии смысла.нет</a><br>
  <strong>Русский</strong> &nbsp;·&nbsp; <a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="PROJECT-GUIDE.md">📖&nbsp;Подробности</a> &nbsp;·&nbsp; <a href="LICENSE">⚖️&nbsp;Лицензия</a>
</p>

# Solo VPS Demo

Небольшое приложение для проверки пути от GitHub Actions через GHCR до Coolify.

## 🧭 С чего начать

Запусти локальные тесты приложения. Затем проследи, как проверенный образ попадает в реестр и откуда Coolify забирает его для выпуска.

## 🗂️ Что внутри

- [`app.py`](app.py) · Приложение
- [`test_app.py`](test_app.py) · Тесты приложения
- [`.github/workflows/app.yml`](.github/workflows/app.yml) · Сборка и выпуск

## ✅ Проверка на компьютере

Из корня проекта, в отдельном окружении с зависимостями проекта.

~~~bash
python -m unittest discover -s . -p 'test_*.py'
~~~
