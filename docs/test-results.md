# Cyrillic-to-Latin — Test Results

## Test 1: Osnovna transliteracija

```bash
curl -X POST http://localhost:5678/webhook/cyrillic-to-latin \
  -H "Content-Type: application/json" \
  -d '{"text":"Добро дошли у Сарајево","context":"tourism"}'
```

**Očekivani response:**

```json
{
  "original": "Добро дошли у Сарајево",
  "transliterated": "Dobro došli u Sarajevo",
  "had_cyrillic": true,
  "corrections_made": false,
  "notes": ""
}
```

## Test 2: Tekst bez ćirilice

```bash
curl -X POST http://localhost:5678/webhook/cyrillic-to-latin \
  -H "Content-Type: application/json" \
  -d '{"text":"Dobrodošli u Sarajevo","context":"general"}'
```

**Očekivani response:**

```json
{
  "original": "Dobrodošli u Sarajevo",
  "transliterated": "Dobrodošli u Sarajevo",
  "had_cyrillic": false,
  "corrections_made": false,
  "notes": ""
}
```

## Test 3: Složena ćirilica (slova đ, dž, nj, lj)

```bash
curl -X POST http://localhost:5678/webhook/cyrillic-to-latin \
  -H "Content-Type: application/json" \
  -d '{"text":"Ђак џачи њиву љуља","context":"education"}'
```

**Očekivani response:**

```json
{
  "original": "Ђак џачи њиву љуља",
  "transliterated": "Đak džači njivu ljulja",
  "had_cyrillic": true,
  "corrections_made": false,
  "notes": ""
}
```

## Verifikacija

Mapiranje je bazirano na standardnoj BSC (Bosnian/Serbian/Croatian) transliteraciji:

| Ćirilica | Latinica | Ćirilica | Latinica |
|----------|----------|----------|----------|
| А | A | Н | N |
| Б | B | Њ | Nj |
| В | V | О | O |
| Г | G | П | P |
| Д | D | Р | R |
| Ђ | Đ | С | S |
| Е | E | Т | T |
| Ж | Ž | Ћ | Ć |
| З | Z | У | U |
| И | I | Ф | F |
| Ј | J | Х | H |
| К | K | Ц | C |
| Л | L | Ч | Č |
| Љ | Lj | Џ | Dž |
| М | M | Ш | Š |
