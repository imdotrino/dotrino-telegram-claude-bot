# dotrino-telegram-claude-bot

> Parte del ecosistema [Dotrino](https://dotrino.com).

Un bot de **Telegram que conversa con [Claude](https://claude.com/claude-code)** (con
**memoria** de sesión), corriendo en **tu** máquina y expuesto al mundo con
`@dotrino/tunnel` — **sin abrir puertos
ni configurar el router**. Solo responde al **usuario autorizado**.

Cada mensaje de Telegram dispara `claude -p` en la carpeta que elijas, con la conversación
encadenada (memoria). Útil como asistente personal de Claude desde el teléfono.

## Uso rápido (npx)

> **El paquete se llama `@dotrino/telegram-bot` desde la 0.2.0.** Hasta la 0.1.3 se
> publicó como `dotrino-telegram-claude-bot`, fuera del scope y con el modelo de IA en el
> nombre — las dos cosas van contra lo que ya hacía el resto (`@dotrino/vaultd`,
> `@dotrino/sealers`, `@dotrino/tunnel`) y contra la razón por la que el subdominio es
> `telegram-bot.dotrino.com` y no `claude-bot`: el modelo es intercambiable
> (CONVENCIONES §1.2).
>
> ⚠️ **Si arrancabas el bot con el nombre viejo, hay que cambiarlo.** El nombre de paquete
> `dotrino-telegram-claude-bot` **se despublicó de npm el 2026-09-06**: `npx
> dotrino-telegram-claude-bot@latest` ya no se queda con una versión vieja, da **404 en
> cada intento**. Lo que sobrevive es el nombre del EJECUTABLE (sigue existiendo el alias
> `dotrino-telegram-claude-bot`, además de `dotrino-telegram-bot`), y con `npx` lo que se
> escribe es el paquete, no el ejecutable — de ahí la confusión.
>
> Y no falla de forma silenciosa: un supervisor que reinicie ese lanzador (PM2, systemd con
> `Restart=always`) entra en una tormenta de reintentos, cada uno levantando un `npm` que
> va al registro. Se ve como **una máquina con un núcleo comido por `npm exec
> dotrino-telegram-claude-bot@latest`**, y el bot ni siquiera llegó a arrancar. Pasó el
> 2026-09-10.

Los paquetes `@dotrino/*` no están en npmjs: salen del registro de Dotrino. Díselo a npm una vez por máquina:

```bash
npm config set @dotrino:registry https://dotrino-deps.s3.amazonaws.com/npm/
```

```sh
# 1) crea un bot con @BotFather y copia el token
# 2) enrola su túnel en tu bóveda (una vez; el túnel es un aparato de tu cuenta):
npx @dotrino/tunnel@latest enroll --name telegram-bot
# 3) prepara un .env (ver .env.example) y apunta el bot a ese archivo:
npx @dotrino/telegram-bot@latest ./mi-bot.env

# alternativas equivalentes:
npx @dotrino/telegram-bot@latest --env /ruta/mi-bot.env
BOT_ENV=/ruta/mi-bot.env  npx @dotrino/telegram-bot@latest
TELEGRAM_BOT_TOKEN=123:ABC  npx @dotrino/telegram-bot@latest   # sin archivo, todo por env
```

> Usa **`@latest`**: `npx` cachea, y sin eso podrías quedarte con una versión vieja.

Imprime tu **URL pública** y registra el webhook solo. La URL sale de la llave del túnel
enrolado: solo ese aparato puede atenderla. Con un `.env` por bot levantas **varios**
(cada uno su token, su `TUNNEL_NAME` —otro túnel enrolado— y su carpeta) apuntando a
archivos distintos.

Si `ALLOWED_USER_ID` está vacío, el bot **no atiende a nadie**: a cada mensaje responde
con el id de quien escribe y cómo autorizarlo. Pon `ALLOWED_USER_ID=<tu id>` en el `.env`
y reinicia (no captura a nadie automáticamente, así nadie se autoriza por escribir primero).

## Configuración

Por **variables de entorno** o por un archivo **`.env`** (en el cwd, o el que indique
`BOT_ENV`). Copia [`.env.example`](./.env.example) → `.env`. Lo mínimo es el token:

| Variable | Default | Qué es |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | — (**req**) | token de @BotFather |
| `CLAUDE_CWD` | el cwd actual | carpeta donde corre Claude (con memoria) |
| `CLAUDE_FLAGS` | *(vacío)* | flags extra para `claude -p` (ver abajo) |
| `ALLOWED_USER_ID` | *(vacío → no atiende)* | id de Telegram autorizado (vacío = solo responde id + cómo autorizar) |
| `CLAUDE_BIN` | `claude` | binario de claude |
| `COMPACT_AT_TOKENS` | `150000` | auto `/compact` cuando el contexto supera N tokens (0 = off) |
| `COMPACT_AFTER_IDLE_HOURS` | `6` | auto `/compact` al retomar tras N horas sin mensajes (0 = off) |
| `TUNNEL_SERVER` | `https://r.dotrino.com` | relay del túnel |
| `TUNNEL_NAME` | `telegram-bot` | qué túnel enrolado usa (`npx @dotrino/tunnel enroll --name <n>`) |
| `TG_WEBHOOK_SECRET` / `CLAUDE_SESSION_ID` | autogenerados | validación / memoria |

### `CLAUDE_FLAGS` — permisos y modelo
- **Vacío (default, seguro):** Claude responde y lee, pero **no ejecuta comandos ni edita** sin permiso.
- **Autonomía total (riesgoso):** `CLAUDE_FLAGS=--dangerously-skip-permissions` → el usuario
  autorizado puede hacer que Claude **ejecute cualquier cosa** en la máquina. ⚠️ El túnel es
  público; quien controle tu Telegram controla la máquina. Úsalo solo si entendés el riesgo.
- **Modelo / razonamiento:** `--model claude-sonnet-4-6 --effort medium` (combinables).

## Cómo funciona

```
Telegram ──HTTPS──▶ r.dotrino.com/<key>/tg ──▶ [túnel] ──▶ este bot ──▶ claude -p (CLAUDE_CWD)
                    valida X-Telegram-Bot-Api-Secret-Token       memoria con --resume
```

- **Seguridad:** valida el header `X-Telegram-Bot-Api-Secret-Token` (lo seteás con `secret_token`
  en `setWebhook`, que el bot hace solo) → solo Telegram puede invocar tu webhook.
- **Memoria:** guarda el `session_id` y usa `--resume` en cada mensaje; sobrevive reinicios.
- **Cola:** si llega un mensaje mientras procesa otro, lo **encola** (no lo descarta).

## Correr siempre (PM2)

```sh
pm2 start "$(npm root -g)/dotrino-telegram-claude-bot/bot.js" --name mi-bot --cwd /mi/proyecto
pm2 save && pm2 startup    # (ejecuta el comando sudo que imprime)
```
Para **varios bots** (cada uno su token, su túnel y su carpeta), usa un `.env` por bot y un
`ecosystem.config.cjs` de PM2 con `BOT_ENV` distinto por app.

MIT · parte de Dotrino.
