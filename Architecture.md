# Architecture

Microservices reliés par une passerelle unique.

| Composant | Technologie | Rôle |
|---|---|---|
| `api-gateway` (8080) | Spring Boot | JWT, limitation de débit, identité signée |
| `auth-service` (8081) | Spring Boot | Comptes, connexion, jetons |
| `user-service` (8082) | Spring Boot | Profils, CV chiffrés (AES), entreprises |
| `job-service` (8083) | Spring Boot | Offres, recherche, favoris, recommandations |
| `application-service` (8084) | Spring Boot | Candidatures, scores, entretiens, notes |
| `dashboard-service` (8085) | Spring Boot | Statistiques, audit, modération |
| `ai-service` (8000) | Python, FastAPI | Analyse de CV et d'offres, matching, recommandations |
| `frontend` | React, Vite, nginx | Interface web |
| `postgres` | PostgreSQL 16 | Une base logique par service |

**Moteurs IA** : `rules` (règles et catalogue de compétences, par défaut) ou `llm` (OpenRouter).

Détails : `docs/DATA_MODEL.md` et `docs/API_CONTRACTS.md` dans le dépôt.
