# Skill: Claude API

## Tilgangur
Nota Anthropic Claude API í Python verkefnum.

## Uppsetning
```bash
pip install anthropic
```

## Grunnnotkun
```python
import anthropic

client = anthropic.Anthropic()  # les ANTHROPIC_API_KEY úr umhverfi

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Halló!"}
    ]
)

print(message.content[0].text)
```

## Með kerfisspjall (system prompt)
```python
message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system="Þú ert hjálplegur aðstoðarmaður á íslensku.",
    messages=[
        {"role": "user", "content": "Hvað geturðu gert?"}
    ]
)
```

## Streyming (streaming)
```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Skrifaðu langa texta"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

## Líkön (2026)
- `claude-sonnet-4-6` — Hraðvirkur og hæfur, góður fyrir flest
- `claude-opus-4-8` — Öflugastur, fyrir flókin verkefni
- `claude-haiku-4-5-20251001` — Fljótlegastur og ódýrastur

## Umhverfisbreytur
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

## Hvenær á að nota
Þegar við viljum innfella Claude í Python forrit eða búa til AI-knúnar lausnir.
