# Как запушить 6 частей

Автор всех коммитов: u2310030. В каждой части файл `docs/parts/<часть>.md` указывает, кому она была назначена и кто её сделал.

1. Создай на GitHub новый пустой публичный репозиторий (без README).
2. В PowerShell подставь свой URL и выполни:

```powershell
cd C:\Games\PythonProject
git init -b main credit-risk-final
cd credit-risk-final
git remote add origin <URL>
git config user.name (git -C ..\AI_project_path config user.name)
git config user.email (git -C ..\AI_project_path config user.email)
```

3. Потом по одной части, в этом порядке:

```powershell
Copy-Item ..\team_split\1_dataset_research\* . -Recurse -Force
git add -A
git commit -m "Part 1: Dataset Research" -m "Planned owner: u2310035. Implemented by: u2310030."
git push -u origin main
```

```powershell
Copy-Item ..\team_split\2_eda_feature_engineering\* . -Recurse -Force
git add -A
git commit -m "Part 2: EDA & Feature Engineering" -m "Planned owner: u2310095. Implemented by: u2310030."
git push -u origin main
```

```powershell
Copy-Item ..\team_split\3_data_cleaning\* . -Recurse -Force
git add -A
git commit -m "Part 3: Data Cleaning & Preprocessing" -m "Planned owner: u2310024. Implemented by: u2310030."
git push -u origin main
```

```powershell
Copy-Item ..\team_split\4_ml_development\* . -Recurse -Force
git add -A
git commit -m "Part 4: ML Development & Evaluation" -m "Planned owner: u2310030. Implemented by: u2310030."
git push -u origin main
```

```powershell
Copy-Item ..\team_split\5_application\* . -Recurse -Force
git add -A
git commit -m "Part 5: Application Development" -m "Planned owner: u2310296. Implemented by: u2310030."
git push -u origin main
```

```powershell
Copy-Item ..\team_split\6_historical_cases\* . -Recurse -Force
git add -A
git commit -m "Part 6: Historical Cases & Documentation" -m "Planned owner: u2310303. Implemented by: u2310030."
git push -u origin main
```

Полностью проект (приложение и тесты) работает после части 6. Датасет в `data/` не пушится: он большой и указан в `.gitignore`.
