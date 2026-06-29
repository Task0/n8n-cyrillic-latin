# Cyrillic-to-Latin Transliteration Pipeline

**n8n workflow za automatsku transliteraciju ćiriličnog teksta u latinicu sa AI verifikacijom**

Webhook prima tekst na bosanskom/srpskom/hrvatskom, JavaScript vrši inicijalnu transliteraciju prema standardnom mapiranju, a zatim lokalni LLM (Ollama + Qwen 2.5) verifikuje i koriguje rezultat. Pipeline vraća JSON sa originalnim tekstom, transliteracijom, i informacijom o izvršenim korekcijama.

## Arhitektura

```mermaid
flowchart LR
    A["Webhook\nPOST /cyrillic-to-latin"] --> B["JavaScript\nTransliteration\n(map-based)"]
    B --> C["Strip\nPassthrough\nData"]
    C --> D["Ollama LLM\nQwen 2.5:14b\nVerification"]
    D --> E["Parse\nLLM Result"]
    E --> F["JSON\nResponse"]
```

## Workflow čvorovi

| Čvor | Tip | Opis |
|------|-----|------|
| Webhook - Receive Text | Webhook | Prima POST sa `body.text` i `body.context` |
| Transliterate and Build Request | Code (JS) | Mapira svaki ćirilični karakter u latinicu, gradi Ollama prompt |
| Strip Passthrough Data | Code (JS) | Uklanja interna polja prije slanja Ollama API-ju |
| Ollama - Verify Transliteration | HTTP Request | Šalje prompt na lokalni Ollama API, dobija verifikaciju |
| Parse Transliteration Result | Code (JS) | Parsira JSON iz LLM odgovora, fallback na JS transliteraciju |
| Respond to Webhook | Webhook Response | Vraća JSON: `{original, transliterated, had_cyrillic, corrections_made, notes}` |

## Primer requesta

```bash
curl -X POST http://localhost:5678/webhook/cyrillic-to-latin \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Добро дошли у Сарајево",
    "context": "tourism"
  }'
```

## Primer response-a

```json
{
  "original": "Добро дошли у Сарајево",
  "transliterated": "Dobro došli u Sarajevo",
  "had_cyrillic": true,
  "corrections_made": false,
  "notes": ""
}
```

## Zahtjevi

- **n8n** (self-hosted ili desktop)
- **Ollama** sa `qwen2.5:14b` modelom (ili bilo koji drugi model - promijenite u HTTP Request čvoru)
- Nema eksternih API ključeva - sve radi lokalno

## Instalacija

1. Importujte `cyrillic-to-latin.json` u n8n (Import → From File)
2. Aktivirajte workflow
3. Pošaljite POST request na webhook URL

## Autor

**Edin Tašić** — Big Data Engineer
- GitHub: [github.com/Task0](https://github.com/Task0)
- LinkedIn: [linkedin.com/in/edin-tasic](https://linkedin.com/in/edin-tasic-533b9112b)
