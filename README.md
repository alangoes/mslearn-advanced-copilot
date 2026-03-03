<!-- ...existing code... -->

## Run the project locally

### Prerequisites
- Python 3.10+
- `pip`

### 1) Install dependencies
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2) Start the API
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

### 3) Open the API
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc
- OpenAPI JSON: http://localhost:8000/.well-known/openapi.json

## Run tests

```bash
pytest -q
```

## Helpful endpoints

- `GET /countries` → list available countries
- `GET /countries/{country}/cities` → list cities in a country
- `GET /countries/{country}/{city}/{month}` → monthly high/low averages

## Project files

- App entrypoint: [main.py](main.py)
- Dependency list: [requirements.txt](requirements.txt)
- Tests: [test_main.py](test_main.py)
- Data source: [weather.json](weather.json)
- Dev container config: [.devcontainer/devcontainer.json](.devcontainer/devcontainer.json)

<!-- ...existing code... -->