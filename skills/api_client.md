# Skill: API Client

## Tilgangur
Búa til Python client til að tala við REST API.

## Uppsetning
```bash
pip install requests python-dotenv
```

## Grunnuppbygging
```python
import os
import requests
from dotenv import load_dotenv

load_dotenv()

BASE_URL = "https://api.example.com"
API_KEY = os.getenv("API_KEY")

headers = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json"
}

def get(endpoint: str, params: dict = None):
    response = requests.get(f"{BASE_URL}/{endpoint}", headers=headers, params=params)
    response.raise_for_status()
    return response.json()

def post(endpoint: str, data: dict):
    response = requests.post(f"{BASE_URL}/{endpoint}", headers=headers, json=data)
    response.raise_for_status()
    return response.json()
```

## .env skrá
```
API_KEY=lykilinn_þinn_hér
```

## Hvenær á að nota
Þegar við þurfum að hafa samband við utanaðkomandi API þjónustu.
