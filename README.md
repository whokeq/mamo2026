# Как открыть проект :
Склонируйте репозиторий:
```powershell
git clone https://github.com/whokeq/mamo2026.git
```
перейдиде в созданную папку 

# Виртуальное окружение
В терминале, открытом в корне проекта выполните:
используется 11 версия питона(можно установить по ссылке : https://www.python.org/downloads/)

винда 
```powershell
py -3.11 -m venv .venv
```
```gitBash
python -m venv .venv
```
мак
```powershell
python3.11 -m venv .venv
```
линукс
```powershell
python3.11 -m venv .venv
```

Если возникает ошибка из-за отсутствия venv,
в Ubuntu установите необходимый пакет:

```powershell
sudo apt update
```

```powershell
sudo apt install python3.11-venv
```

активируйте виртуальное окружение с помощью комманды 

винда
```powershell
.\.venv\Scripts\Activate.ps1
```

```gitBash
source .venv/Scripts/activate
```

мак
```powershell
source .venv/bin/activate
```
линукс
```powershell
source .venv/bin/activate
```

винда 
```gitBush
python -m pip install jupyterlab
```

# Зависимости
С активированным окружением выполните команды по очереди:
```powershell
python -m pip install --upgrade pip #обновляет сам пакетный менеджер pip до самой последней версии.
python -m pip install -r requirements.txt #установка зависимостей
```

# Работа с данными
В папку data положите : 
- train.csv - исторические продажи;
- test.csv - товары и месяцы, для которых нужен прогноз;
- sample_submission.csv - образец файла отправки;
- evaluate_sku.py - функции для расчёта WAPE и MASE.
Не удаляйте .gitkeep — он нужен только для того, чтобы папка присутствовала в GitHub.

# Открытие проекта
Выполните:
```powershell
python -m jupyter lab 
```
По ссылке откроется JupyterLab. Откройте solution.ipynb и выполните ячейки по порядку сверху вниз (run all cells).
выход : CTRL + C
