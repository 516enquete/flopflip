# Anti-Raid Bot Discord

Bot Discord full anti-raid autonome avec systèmes de protection modernes, commandes de modération, et giveaways.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server + bot (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string
- Required env: `DISCORD_TOKEN` — Token du bot Discord

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Discord: discord.js v14
- Validation: Zod (`zod/v4`), `drizzle-zod`
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/api-server/src/bot/` — code du bot Discord
- `artifacts/api-server/src/bot/guards/` — systèmes anti-raid (antiLink, antiPub, antiCrypto, antiIpTracker, antiSpam, antiMassMention, antiRaid)
- `artifacts/api-server/src/bot/commands/` — commandes préfixe + slash
- `artifacts/api-server/src/bot/events/` — handlers d'événements Discord
- `lib/db/src/schema/` — schémas DB (guild_configs, giveaways, warnings)

## Architecture decisions

- Le bot tourne dans le même process que l'API Express pour simplifier le déploiement
- Configs de serveur mises en cache en mémoire (TTL 60s) pour éviter trop de requêtes DB
- Anti-spam et anti-raid utilisent des maps en mémoire (pas de DB) pour la performance
- Slash commands enregistrées globalement au démarrage du bot
- Giveaways stockés en DB avec setTimeout pour la fin automatique

## Product

- **Anti-raid** : antiLink, antiPub, antiCrypto, antiCryptoImage, antiIpTracker, antiSpam, antiMassMention, antiRaid, antiBot
- **Commandes** : préfixe `+` et slash `/`, say, clear, purge, dm (user/all), warn, kick, ban, mute, giveaway, config, help
- **Autonome** : actions automatiques sur violation, logs dans salon configurable
- **Configurable** par serveur via `+config` ou `/config`

## User preferences

- Préfixe par défaut : `+`
- Statut du bot : Streaming sur "/Archives Dummy"

## Gotchas

- Le build esbuild bundle discord.js (5.2MB) — normal, les modules natifs optionnels sont externalisés
- `pnpm --filter @workspace/db run push` doit être relancé si le schéma DB change
- Les giveaways actifs au redémarrage du bot ne reprennent pas leur timer (limitation setTimeout)

## Commandes disponibles

| Commande | Description |
|---|---|
| `+say <msg>` | Bot envoie le message, supprime le tien |
| `+clear <n>` | Supprime N messages du bot |
| `+purge <n> [@membre]` | Supprime N messages de membres |
| `+dm @membre\|all <msg>` | DM ciblé ou DM tous les membres |
| `+warn @membre [raison]` | Avertir un membre |
| `+warn list @membre` | Voir les warns |
| `+warn clear @membre` | Effacer les warns |
| `+kick / +ban / +unban` | Modération |
| `+mute / +unmute` | Timeout Discord |
| `+giveaway start <durée> <gagnants> <prix>` | Lancer un giveaway |
| `+giveaway end\|reroll <msgId>` | Terminer / reroll |
| `+config show` | Voir la configuration |
| `+config set <option> on\|off` | Activer/désactiver une protection |
| `+config logchannel #salon` | Salon de logs |
| `+config prefix <prefix>` | Changer le préfixe |
| `+help` | Aide complète |

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
