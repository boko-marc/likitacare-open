# Starter : supervision des constantes vitales

Monorepo de départ pour l'exercice technique : une API **NestJS** et une application web
**Angular**, avec **PostgreSQL**. Il fournit la structure de base, pour que vous puissiez vous
concentrer sur l'implémentation. Il ne contient **aucune connexion MQTT** : c'est à vous de la
construire.

## Contenu

```
apps/
  api/   NestJS 12, configuration par variables d'environnement, filtre d'erreurs générique, GET /api/health
  web/   Angular 22 (standalone, signals, zoneless), page d'accueil vide, proxy /api -> API
         public/sounds/ : sons d'alarme (alarm-critical.wav, alarm-technical.wav), servis sous /sounds/
docker-compose.yml   PostgreSQL 17 pour le développement local
.env.example         Configuration (copier en .env, ne jamais commiter .env)
```

## Prérequis

- Node.js 24 ou plus récent (avec npm 11)
- Docker
- Le simulateur de moniteurs (voir l'énoncé de l'exercice)

## Démarrer

```bash
cp .env.example .env
npm ci
docker compose up -d          # PostgreSQL (pour votre code, l'API de base n'en a pas besoin)
npm run dev                   # API (http://localhost:3000/api/health) + web (http://localhost:4200)
```

Vous pouvez aussi lancer chaque application séparément : `npm run start:api` puis
`npm run start:web`. Le web transmet `/api` à l'API sur le port 3000 : si l'API n'est pas démarrée,
la page affiche le message d'incident et la console Angular affiche `http proxy error ... ECONNREFUSED`.

## Commandes utiles

| Commande | Rôle |
|---|---|
| `npm run dev` | Lance l'API et le web ensemble (rechargement automatique) |
| `npm run build` | Build de l'API et du web |
| `npm run lint` | Lint de l'API |
| `npm test` | Tests unitaires API + web |
| `npm run test:e2e` | Tests e2e de l'API |

## Conventions déjà en place

- **Base de données : à vous de choisir.** Aucun ORM ni driver n'est installé. Choisissez celui
  que vous préférez (Prisma, TypeORM, Drizzle, MikroORM, `pg`…) et expliquez pourquoi dans votre
  README. PostgreSQL est fourni par `docker-compose.yml` et les paramètres de connexion sont dans
  `.env.example`. Le schéma doit évoluer par migrations versionnées.
- **Erreurs** : une erreur inattendue renvoie un message générique et un `correlationId` ; le
  détail va uniquement dans les logs du serveur (`apps/api/src/common/all-exceptions.filter.ts`).
- Le code, les commentaires et la documentation technique sont **en anglais** ; l'interface
  utilisateur est **en français**.
