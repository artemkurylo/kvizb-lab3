# kvizb-lab3 — Аналіз залежностей ПЗ за допомогою pip-audit

Навчальний репозиторій до лабораторної роботи №3 з дисципліни
«Комп'ютерні віруси і засоби боротьби» (ХНУРЕ, кафедра САПР ОТ,
викладач Обрізан В. І.).

Студент: **Курило Артем Владиславович**, гр. КІУКІ-22-7.

## Призначення

Репозиторій слугує демонстраційним майданчиком для інструмента
[pip-audit](https://pypi.org/project/pip-audit/): у
`requirements.txt` свідомо зафіксовано застарілі та вразливі версії
пакетів (Django 6.0, urllib3 2.5.0). GitHub Actions workflow
`security.yml` на кожен push/PR запускає `pip-audit --strict` і
отримує ненульовий код повернення — це підтверджує, що CI-перевірка
справді виявляє відомі CVE. Після запуску workflow додатково
генерує JSON-звіт `audit.json` та публікує його як артефакт.

## Структура

```
.
├── .github/workflows/security.yml  — CI pipeline з pip-audit
├── requirements.txt                — свідомо вразливі версії (Django 6.0, urllib3 2.5.0)
├── requirements-fixed.txt          — виправлені версії після `pip-audit --fix`
├── .gitignore
└── README.md
```

## Локальне відтворення

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install pip-audit

# аудит вразливої конфігурації (очікуємо 16 знахідок)
pip-audit -r requirements.txt --desc

# автоматичне виправлення
pip-audit --fix -r requirements.txt

# контрольна перевірка виправленого стану
pip-audit -r requirements-fixed.txt
```

## Очікуваний результат CI

Workflow `Security audit` на гілці `main` завершується з червоним
статусом — саме це є коректною поведінкою демонстрації: pip-audit
виявляє відомі CVE у пакетах, які закріплені у `requirements.txt`.
Після заміни вмісту файла на версії з `requirements-fixed.txt`
(`Django==6.0.1`, `urllib3==2.5.1`) pipeline стає зеленим.

## Посилання

- pip-audit: <https://pypi.org/project/pip-audit/>
- PyPI Advisory Database: <https://github.com/pypa/advisory-database>
- Django security releases: <https://www.djangoproject.com/weblog/>
- urllib3 advisories: <https://github.com/urllib3/urllib3/security/advisories>
