# Installation

Prérequis : Docker avec Compose.

```bash
cp .env.example .env
docker compose up --build
```

| Adresse | Service |
|---|---|
| http://localhost:5173 | Interface |
| http://localhost:8080 | API (gateway) |
| http://localhost:8000/docs | Service IA (Swagger) |

Un compte administrateur de développement est créé au démarrage (`ADMIN_EMAIL`, `ADMIN_PASSWORD` dans `.env`).
Pour utiliser un LLM : renseigner `OPENROUTER_API_KEY` et `AI_ENGINE=llm`.
Données de démonstration : `python backend/seed/seed_demo.py`.
