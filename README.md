# Практична робота №6 — відтворюваний ML-експеримент

## Склад проєкту
- `train.py` — навчання Random Forest на наборі Iris і логування метрик у MLflow.
- `requirements.txt` — зафіксовані версії бібліотек.
- `Dockerfile` — опис середовища експерименту.
- `docker-compose.yml` — спільний запуск MLflow та експерименту.
- `data/dataset.csv` — тестовий набір даних для DVC.
- `zenodo.json` — метадані для підготовки публікації на Zenodo.

## Вимоги
Windows 10/11, Docker Desktop з WSL 2 backend, Git та VS Code.

## Запуск через Docker Compose (PowerShell)
1. Відкрити PowerShell у корені проєкту.
2. Зібрати образ і запустити сервіси:
   ```powershell
   docker compose up --build
   ```
3. Відкрити MLflow UI: http://localhost:5000
4. У розділі Experiments відкрити `reproducibility-benchmark`, запуск `rf_baseline`.
5. Після перевірки зупинити сервіси:
   ```powershell
   docker compose down
   ```

MLflow зберігає метадані та артефакти у Docker volumes `mlflow_db` і `mlflow_artifacts`. Дані не зникають після звичайного `docker compose down`; для повного видалення volumes потрібна команда `docker compose down -v`.

## Локальний запуск без Docker
```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python train.py
mlflow ui --port 5000
```
Для локального режиму скрипт записує трекінг у `./mlruns`.

## DVC: додавання датасету під контроль версій
Після встановлення Git і DVC:
```powershell
git init
dvc init
dvc add data/dataset.csv
git add .gitignore data/dataset.csv.dvc .dvc/config
git commit -m "Add dataset tracking with DVC"
```
DVC створить файл `data/dataset.csv.dvc` з реальним хешем конкретного файлу. Не редагуйте цей хеш вручну. Для віддаленого сховища налаштуйте власний remote, наприклад:
```powershell
dvc remote add -d storage <URL-або-шлях-сховища>
```

## Git
```powershell
git init
git add .
git commit -m "feat: add reproducible ML experiment"
git tag -a v1.0.0 -m "Release v1.0.0"
```
Щоб опублікувати проєкт, створіть порожній репозиторій на GitHub і виконайте команди, які GitHub покаже для прив'язки `origin` та `git push`.

## Публікація на Zenodo
`zenodo.json` є підготовленим описом артефакту. Сам файл не створює DOI автоматично. DOI присвоюється Zenodo після завантаження релізу/архіву та публікації запису. Перед публікацією перевірте авторські дані, за потреби додайте ORCID і переконайтеся, що ліцензія відповідає вмісту.

## Очікуваний результат
У MLflow має з'явитися експеримент `reproducibility-benchmark` із запуском `rf_baseline`, параметрами Random Forest та метриками `accuracy` і `f1_score`. Фактичні значення потрібно переписати з MLflow UI після запуску.
