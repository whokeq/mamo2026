# Как открыть проект :
Склонируйте репозиторий:
git clone https://github.com/whokeq/mamo2026.git
перейдиде в созданную папку 

# Виртуальное окружение
В терминале, открытом в корне проекта выполните:
используется 11 версия питона(можно установить по ссылке : https://www.python.org/downloads/)
python -m venv .venv или  py -3.11 -m venv .venv(винда) 
python3 -m venv venv (мак)

активируйте виртуальное окружение с помощью комманды .\.venv\Scripts\Activate.ps1(винда) 
source venv/bin/activate  (мак)

# Зависимости
С активированным окружением выполните команды по очереди:
python -m pip install --upgrade pip (обновляет сам пакетный менеджер pip до самой последней версии.)
python -m pip install -r requirements.txt(установка зависимостей)

# Работа с данными
В папку data положите : 
- train.csv - исторические продажи;
- test.csv - товары и месяцы, для которых нужен прогноз;
- sample_submission.csv - образец файла отправки;
- evaluate_sku.py - функции для расчёта WAPE и MASE.
Не удаляйте .gitkeep — он нужен только для того, чтобы папка присутствовала в GitHub.

# Открытие проекта
Выполните:
python -m jupyter lab
По ссылке откроется JupyterLab. Откройте solution.ipynb и выполните ячейки по порядку сверху вниз (run all cells).
выход : CTRL + C