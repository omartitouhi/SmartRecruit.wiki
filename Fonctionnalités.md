# Fonctionnalités

## Livré (V1 et enrichissements)

### Comptes et sécurité
Inscription candidat / recruteur, connexion (JWT), mot de passe oublié, gestion des rôles, administration des utilisateurs.

### Candidat
- Profil et dépôt de CV (analyse automatique par l'IA, CV chiffrés)
- Recherche d'offres, offres favorites
- Candidature avec lettre de motivation, suivi détaillé (messages du recruteur, entretien planifié)
- Score de compatibilité détaillé critère par critère
- Recommandations d'offres et compétences manquantes
- Pages publiques des entreprises

### Recruteur
- Publication et gestion des offres : mode de travail, fourchette de salaire, date limite avec clôture automatique, nombre de postes, duplication
- Gestion des candidatures, pipeline Kanban, décisions motivées
- Planification des entretiens, notes et évaluation d'équipe
- Export CSV des candidats

### Pilotage et administration
Tableaux de bord, entonnoir par statut, délai moyen de décision, entretiens à venir, offres bientôt clôturées, journal d'audit, modération des offres.

## Reste à faire

Le tableau de projet regroupe 258 user stories : la V1 est livrée, la V2 (164 tickets) reste à réaliser.

| Thème | Exemples |
|---|---|
| Offres | Alertes emploi, assistant de rédaction d'offre, pages publiques d'offre |
| Recruteur | CVthèque (visibilité opt-in), modèles de messages, rôles d'équipe, avis sur les entreprises |
| Candidat | Assistant conversationnel, portfolio public, génération de CV PDF |
| Candidatures | Notes privées, lettre générée par IA, motif de refus structuré, recrutement anonyme |
| Entretiens | Créneaux proposés et confirmés, export calendrier, questions générées, grille d'évaluation |
| Authentification | Google / LinkedIn, vérification d'email, double authentification, appareils connectés |
| Recommandations IA | Candidats recommandés pour une offre, plan de progression |
| Notifications | In-app, emails, push |
| Autres | Tests techniques et badges, formats de CV DOCX / image (OCR), export RGPD, messagerie, événements, abonnements, support |

Infrastructure V1 restante : protection de `main`, sauvegardes et migrations de base, Sealed Secrets, durcissement Kubernetes, seuils de couverture et tests e2e dans la CI, RabbitMQ, Redis, OpenSearch, traçage, MinIO, feature flags.
