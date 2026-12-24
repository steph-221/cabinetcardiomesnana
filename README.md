# Cabinet de cardiologie — site et espace cabinet

Site public du cabinet (présentation, prise de rendez-vous en ligne) et espace cabinet réservé au personnel :
dossier patient, consultation, ordonnances et certificats imprimables, facturation, liste d'attente, assistant WhatsApp.

Production : https://www.cabinetcardiomesnana.com — suivi du projet : `PROJET.md` et `AVANCEMENT.md`.

## Démarrage

```bash
npm ci
npm run dev      # http://localhost:3000
npm test         # tests (vitest)
npx eslint app proxy.ts
npm run build
```

En local, `.env.local` pointe sur la branche Neon **dev** (structure seule, aucune donnée patient).
Ne jamais brancher le poste local sur la base de production.

## Variables d'environnement

Noms seulement : les valeurs sont sur Vercel et dans Bitwarden. Une fonction dont la variable manque est désactivée.

| Domaine | Variables |
|---|---|
| Base de données (Neon) | `DATABASE_URL`, `NEON_FETCH_ENDPOINT` |
| Stockage Redis (comptes du personnel, limites d'essais) | `KV_REST_API_URL`, `KV_REST_API_TOKEN` (ou `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`) |
| Connexion à l'espace cabinet | `COMPTE_ADMIN`, `SESSION_SECRET` (32 caractères minimum), `TOTP_ADMIN` (double authentification) |
| Tâches planifiées et réception des résultats | `CRON_SECRET`, `RESULTATS_SECRET` |
| Google (agenda, Drive) | `GOOGLE_CALENDAR_ID`, `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY`, `GOOGLE_OAUTH_CLIENT_ID`, `GOOGLE_OAUTH_CLIENT_SECRET` |
| Anti-robot (Cloudflare Turnstile) | `NEXT_PUBLIC_TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` |
| E-mails (Resend) | `RESEND_API_KEY`, `EMAIL_EXPEDITEUR`, `EMAIL_REPONSE` |
| WhatsApp (Meta) | `WHATSAPP_TOKEN`, `WHATSAPP_NUMERO_ID`, `WHATSAPP_APP_SECRET`, `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_ASSISTANT`, `WHATSAPP_LANGUE`, `WHATSAPP_MODELE`, `WHATSAPP_MODELE_RAPPEL` |
| Assistant IA (Anthropic) | `ANTHROPIC_API_KEY` |

## Déploiement

Chaque push sur `main` est déployé par Vercel (équipe `cabinet-cardio-mesnana`). La CI GitHub
(`.github/workflows/ci.yml`) lance lint, tests et build à chaque pull request : fusionner seulement quand elle est verte.
Les deux tâches planifiées sont déclarées dans `vercel.json`.

Documentation détaillée : `RESERVATION.md` (prise de rendez-vous), `RESULTATS.md` (résultats reçus par e-mail),
`COMPTABILITE.md`, `DOSSIER.md`, `scripts/guide/README.md` (guide du médecin en PDF).
