# Stellar Burgers UI tests

Запуск в Chrome и Firefox с Allure:

```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
pytest -vv --alluredir=allure-results
# allure serve allure-results
```
