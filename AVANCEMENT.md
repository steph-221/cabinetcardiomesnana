---
statut: actif
maj: 2026-12-24
prochaine_etape: Activer la double authentification de l'administrateur (TOTP_ADMIN) et l'anti-robot Turnstile sur Vercel.
bloque_par:
---
# Avancement — cabinetcardiomesnana

## Où on en est
Application déjà riche : consultation écoutée avec accord du patient, assistant WhatsApp prudent, fin de consultation avec facture et courrier, liste d'attente, guide du médecin en PDF, impression A5/A4 des ordonnances et certificats.
Audit de nuit du 24/12 : contrôles d'accès, sessions, limitation des essais et en-têtes de sécurité vérifiés et solides ; aucun secret dans l'historique git.
La CI GitHub (lint, tests, build) tourne désormais sur `main` ; dépendances de développement vulnérables corrigées (13 → 3, outils de test seulement).
Restent côté Vercel : double authentification admin (`TOTP_ADMIN`) et anti-robot (`TURNSTILE_*`) absents.

## Évolutions proposées
- Définir `TOTP_ADMIN` sur Vercel (double authentification du médecin).
- Activer Cloudflare Turnstile sur la réservation en ligne (`NEXT_PUBLIC_TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`).
- Décider d'une durée de conservation pour le journal d'accès (adresses IP) et les messages WhatsApp.
- Monter vitest 3 → 5 avec `@types/node` 24 (dernières alertes npm, outils de test seulement).
- Brancher la surveillance des erreurs (Sentry ou équivalent).

## Journal
### 2026-12-24
- Audit de nuit : sécurité, données patients, performance, qualité (rapport dans la PR « Audit de nuit »).
- CI GitHub reprise de la PR #59 (`.github/workflows/ci.yml`).
- `npm audit fix` : 10 vulnérabilités des outils de développement corrigées (`package-lock.json`).
- Image d'accueil : `priority` (déprécié) remplacé par `loading="eager"` ; test PDF avec délai de 30 s ; vrai `README.md`.

### 2026-11-22
- Création du suivi (inventaire automatique, fiches complétées à partir des docs et des derniers commits).
- Impression : A5 sans en-tête par défaut, en-tête et A4 en option (#61).
- Mise à jour de sécurité Next.js 16.4.3 → 16.4.6 (#60).
