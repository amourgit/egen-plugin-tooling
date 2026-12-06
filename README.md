# EGEN Plugin Tooling

CLI `egen-plugin` (new, dev, validate, generate, build, pack, publish, verify, conformance), schémas JSON du manifeste v1, bibliothèque TypeScript pour backends de plugins, suite de conformité backend et gabarits.

- **Langage** : Go (CLI) + TypeScript (SDK backend)
- **Visibilité** : public

## Règles de travail

- Source normative : [étude technique et architecture cible](https://github.com/amourgit/Frontend-esm-framework/tree/main/docs/systeme-plugin-complet) et son Annexe A (règles de développement).
- Décisions d'architecture : [registre des ADR](https://github.com/amourgit/Frontend-esm-framework/tree/main/docs/systeme-plugin-complet/adr) (tous signés). Toute dérogation passe par un nouvel ADR.
- Un ticket = une branche = une demande de fusion (< 600 lignes hors tests) ; commits citant l'identifiant du ticket.
- `main` protégée : CI verte obligatoire. Aucun secret dans le dépôt (gitleaks en CI).
- Licence : Apache-2.0.

## À trancher

Intégration avec la CLI `egen` TypeScript du framework : `egen plugin …` délègue au binaire Go (à confirmer par un ADR avant le premier ticket CL-xx).
