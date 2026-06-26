# Skill: Python Verkefni

## Tilgangur
Stofna og skipuleggja Python verkefni með bestu venjum.

## Uppsetning

```bash
mkdir <verkefni_nafn>
cd <verkefni_nafn>
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
```

## Grunnuppbygging

```
verkefni/
├── src/
│   └── main.py
├── tests/
│   └── test_main.py
├── requirements.txt
├── .gitignore
└── README.md
```

## requirements.txt dæmi
```
# Settu pakka hér
```

## .gitignore fyrir Python
```
venv/
__pycache__/
*.pyc
.env
*.egg-info/
dist/
build/
```

## Hvenær á að nota
Þegar við búum til nýtt Python verkefni eða script.
