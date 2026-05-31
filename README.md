# JARVIS — AI-Powered Discord Bot

> A self-hosted Discord bot powered by the Claude API and n8n workflow automation.
> JARVIS listens to a private Discord channel, routes messages through an n8n webhook,
> calls the Anthropic Claude API, and replies directly in Discord — with full conversation memory.

---

## Stack

| Component | Role |
|---|---|
| Discord.js | Bot client — listens for messages, sends replies |
| n8n (self-hosted) | Workflow engine — receives webhook, calls Claude, returns response |
| Anthropic Claude API | AI brain — processes messages and generates replies |
| PM2 | Process manager — keeps the bot alive across reboots |
| Ubuntu Server | Host machine running Docker + PM2 |

---

## Architecture

```
Discord #jarvis channel
        |
        | (message)
        v
  bot.js (Discord.js)
        |
        | POST /webhook/jarvis
        v
     n8n Workflow
        |
        | HTTP Request
        v
  Anthropic Claude API
        |
        | response
        v
     n8n returns reply
        |
        v
  bot.js sends message.reply()
        |
        v
Discord #jarvis channel
```

---

## Prerequisites

- Ubuntu Server (or any Linux box)
- Node.js 18+
- npm
- n8n running (Docker recommended)
- Discord Developer account
- Anthropic API key

---

## Part 1 — Create the Discord Bot

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications)
2. Click **New Application** — name it JARVIS
3. Go to **Bot** → **Reset Token** → copy and save your token somewhere safe
4. Enable under **Privileged Gateway Intents**:
   - Server Members Intent
   - Message Content Intent
5. Go to **OAuth2 → URL Generator**
   - Scopes: `bot`
   - Permissions: Send Messages, Read Messages, Read Message History, View Channels
6. Copy the generated URL and invite the bot to your Discord server

---

## Part 2 — Server Setup

### Create the bot directory

```bash
mkdir -p /opt/jarvis-bot && cd /opt/jarvis-bot
npm init -y && npm install discord.js
```

### Create memory file

```bash
mkdir -p /opt/jarvis && echo "[]" > /opt/jarvis/memory.json
```

### Create bot.js

Create `/opt/jarvis-bot/bot.js`:

```javascript
const { Client, GatewayIntentBits } = require('discord.js');

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent
  ]
});

// Replace with your channel name and server IP
const JARVIS_CHANNEL = 'jarvis';
const JARVIS_WEBHOOK = 'http://YOUR_SERVER_IP:5678/webhook/jarvis';

client.on('messageCreate', async (message) => {
  console.log(`Message in #${message.channel.name} from ${message.author.username}: ${message.content}`);
  if (message.author.bot) return;

  const channelName = message.channel.name;
  let webhookUrl = null;

  if (channelName === JARVIS_CHANNEL) webhookUrl = JARVIS_WEBHOOK;
  else {
    console.log(`Ignoring #${channelName}`);
    return;
  }

  const images = [];
  message.attachments.forEach(a => {
    if (a.url) images.push(a.url);
  });

  console.log(`Forwarding to ${webhookUrl}, images: ${images.length}`);

  try {
    const response = await fetch(webhookUrl, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        content: message.content,
        username: message.author.username,
        images: images
      })
    });
    const data = await response.json();
    console.log('n8n response:', JSON.stringify(data));
    const reply = data[0]?.json?.jarvisReply || data.reply || data.message;
    if (!reply) return;
    await message.reply(reply);
  } catch (err) {
    console.error('Error:', err);
    await message.reply('Something went wrong on my end.');
  }
});

client.once('ready', () => {
  console.log(`Bot is online as ${client.user.tag}`);
});

client.login(process.env.BOT_TOKEN);
```

---

## Part 3 — Build the n8n Workflow

In your n8n instance, build a workflow with these nodes in order:

### Node 1 — Webhook
- Method: `POST`
- Path: `jarvis`
- **Respond:** `When Last Node Finishes` ← critical, do not leave on "Immediately"

### Node 2 — HTTP Request (Claude API)
- Method: `POST`
- URL: `https://api.anthropic.com/v1/messages`
- Headers:
  - `x-api-key`: `YOUR_ANTHROPIC_API_KEY`
  - `anthropic-version`: `2023-06-01`
  - `content-type`: `application/json`
- Body (JSON):
```json
{
  "model": "claude-opus-4-6",
  "max_tokens": 1024,
  "system": "You are JARVIS, a helpful AI assistant...",
  "messages": [
    {
      "role": "user",
      "content": "{{ $json.body.content }}"
    }
  ]
}
```

### Node 3 — Code (format reply)
```javascript
const claudeResponse = items[0].json.content[0].text;
return [{ json: { jarvisReply: claudeResponse } }];
```

---

## Part 4 — Run with PM2

```bash
sudo npm install -g pm2

BOT_TOKEN="YOUR_DISCORD_BOT_TOKEN" pm2 start /opt/jarvis-bot/bot.js --name jarvis-bot
pm2 save
sudo pm2 startup
```

Run the command that `pm2 startup` outputs — it will look something like:

```bash
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u YOUR_USERNAME --hp /home/YOUR_USERNAME
```

---

## Useful Commands

```bash
# Check bot status
pm2 status

# Watch live logs
pm2 logs jarvis-bot

# Restart bot
pm2 restart jarvis-bot

# Stop bot
pm2 stop jarvis-bot
```

---

## Recovery After Reboot

```bash
# SSH into server
ssh YOUR_USERNAME@YOUR_SERVER_IP

# Check Docker containers
docker ps

# If n8n is down
docker start n8n

# Check bot
pm2 status

# If bot is down
BOT_TOKEN="YOUR_DISCORD_BOT_TOKEN" pm2 start /opt/jarvis-bot/bot.js --name jarvis-bot
pm2 save
```

---

## Environment Variables

Never hardcode tokens. Use environment variables or a `.env` file:

```
BOT_TOKEN=YOUR_DISCORD_BOT_TOKEN
ANTHROPIC_API_KEY=YOUR_ANTHROPIC_API_KEY
N8N_WEBHOOK_URL=http://YOUR_SERVER_IP:5678/webhook/jarvis
```

> **Security note:** Never commit `.env` files or tokens to GitHub. Add `.env` to your `.gitignore`.

---

## Roadmap

- [ ] FRIDAY bot — sassy public-facing bot, same architecture, different system prompt
- [ ] Server admin commands — query Transmission, Sonarr, disk space via Discord
- [ ] Container health monitoring — `!status` command reports all Docker services
- [ ] Jellyfin integration — "What's everyone watching?" from Discord
- [ ] Weekly AI recommendation workflow — Claude analyzes watch history, suggests shows

---

## Part of Hersheylab

This project is one component of a larger self-hosted homelab stack.
See the main [Hersheylab repo](https://github.com/Jordansannn/hersheylab) for full architecture documentation.
