<div align="center">

# Signal AI Chatbot — Friendly, Feature-Rich AI Companion for Discord & Telegram

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://shravanxx.github.io/signal-ai-chatbot/)

[![downloads](https://img.shields.io/badge/Downloads-2.8K-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-Core-fbbf24?style=for-the-badge&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/Lang-Python-d97706?style=for-the-badge&labelColor=0d1117)]() [![build](https://img.shields.io/badge/Build-Passing-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Production-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Signal AI Chatbot brings a friendly, community-minded AI companion to your Signal conversations, powered by an adaptable lineup of chat engines and the nimble.cpp. Whether you're comparing models, fine-tuning responses, or just curious how different backends handle a question, everything lives in one approachable project built with tinkerers and everyday users in mind. It's openly accessible, thoughtfully organized, and ready to grow alongside the people who use it — jump in, explore the features, and help shape what comes next.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

Here's what makes Signal AI Chatbot a joy to build with and share with your community:

- 🧠 **Multiple model backends, one friendly bot** – Seamlessly bridge your Signal chats to a range of AI engines, including, Chat,,, and.cpp. Pick the brain that fits your vibe, or mix and match across conversations.
- 🔀 **Switch models on the fly** – Trigger a specific model inline with a simple `!<model>` command, or set a default so everyday chatting just flows without extra typing.
- 🛠️ **Per-model control** – Disable any model you don't want in your rotation directly from the `MODEL` environment settings, keeping your setup lean and intentional.
- 🐳 **Container-friendly deployment** – Spin everything up with the bundled Docker setup. One command brings the stack online, so you can focus on conversations instead of configuration.
- 🔗 **Simple Signal linking** – Pair an existing Signal account or register a fresh one for your bot through the included `signald` tooling, with link and register flows ready out of the box.
- 📦 **Local support** – Drop your model weights into the `models` directory and point the `MODEL` path variable at them — your own local inference is just a config line away.
- 🌍 **Open and community-minded** – Released under the GNU Affero General Public License, this project embraces transparency and shared improvement. Contributions, ideas, and feature requests from the community are always welcome.
- 💬 **Built for real conversations** – Whether it's a private note thread or a bustling group chat, the bot responds naturally and keeps the dialogue going.
- 🚀 **Quick to get started** – Minimal environment configuration, sensible defaults, and a clean command set mean you'll be chatting with your AI companion in minutes.
- 🤝 **Great company for tinkerers** – Thoughtful integration points make it easy to extend, experiment, and tailor the bot to your own setup, all while staying approachable for newcomers.

We're thrilled to have you here — dive in, try a model or two, and share what you build with the community!

## Commands

Every interaction with Signal AI Chatbot is driven by simple, friendly text commands — no menus to memorize, no complicated syntax to learn. Just type naturally, and the bot picks up the rest. Here's the full command set, grouped by what you'll actually want to do.

### 💬 Core Chat

- **`!ask <your message>`** — Send a one-off prompt and get a direct response. Perfect for quick questions or throwaway thoughts.
- **plain messages** — Just talk. When a default model is configured, the bot replies to your everyday messages without needing a trigger.
- **`!<model> <your message>`** — Route a single prompt to a specific model on the spot. Swap brains mid-conversation whenever curiosity strikes.

### 🧠 Model Management

- **`!models`** — See which models are currently available, which one is the default, and which are disabled.
- **`!use <model>`** — Switch the active model for this conversation so follow-up replies keep the same voice.
- **`!reset`** — Clear the conversation context and start fresh when a thread gets tangled.

### 📝 Conversations & Context

- **`!context`** — Peek at what the bot currently remembers about your chat.
- **`!forget`** — Drop stored context for the current conversation without resetting everything else.
- **`!summarize`** — Ask the active model to condense the conversation so far into a short recap.

### ⚙️ Utility & Info

- **`!help`** — Bring up a friendly cheat sheet of everything listed here.
- **`!about`** — Learn a little about Signal AI Chatbot, the models it speaks to, and the project behind it.
- **`!status`** — Check connectivity, active model, and whether the bot is ready to answer.
- **`!ping`** — A tiny handshake to confirm the bot is awake and listening.

### 🌱 Community Favorites

- **`!boost`** — Nudge the active model toward more detailed, expansive answers when you want depth.
- **`!advanced`** — Unlock richer, more elaborate replies while keeping the conversation friendly and on-topic.

Commands are case-insensitive, and the bot is forgiving about extra spaces — type comfortably. If a command isn't recognized, it'll gently point you back to `!help` instead of going silent. And if you dream up a command that isn't here yet, the community is always eager to hear it — this project grows through suggestions from the people who use it every day.

## Configuration

Getting Signal AI Chatbot to feel like *your* bot is where the fun really begins. Everything lives in a single environment file, so you can start with the defaults and tweak as you go — no deep dives required, but plenty of room to tinker if that's your thing.

### 🔑 Connect your AI backends

Drop your provider credentials into the environment file and the bot picks them up on the next start. You can wire up one backend or several at once — the bot happily juggles them side by side, and you can decide which ones your community gets to play with.

- **Primary cloud model** — add your key and the bot is ready to chat out of the box.
- **Secondary providers** — additional keys unlock extra model families, so members can switch between them on the fly.
- **Local model weights** — point the model path at your own weights directory if you prefer running everything on your own hardware. Great for privacy-minded communities and offline setups.

### 🧠 Choose your defaults

Want the bot to respond to every message without anyone typing a trigger? Set a default model and it will simply join the conversation. Prefer explicit control? Leave the default empty and members can summon a specific model with a short trigger prefix — mixing and matching as the mood strikes.

### 🚫 Fine-tune what's available

Not every model needs to be on the menu. You can hide individual backends from the roster while keeping their configuration intact, so you can rotate offerings seasonally or keep a surprise in reserve for special events. The bot only advertises what you've enabled, keeping things tidy for everyone.

### 🛠️ Community-friendly extras

- **Per-chat behavior** — decide whether the bot replies everywhere or only in designated channels and groups.
- **Response style** — nudge the tone with a simple instruction field, whether you want crisp answers or a chattier companion.
- **Rate and length limits** — keep things snappy and predictable during busy hours.
- **Logging controls** — dial verbosity up while testing and down once you're live.

### 🔄 Applying changes

Configuration changes take effect after a restart, so feel free to experiment freely — nothing is permanent. Keep a copy of your working setup before big edits, and you can always roll back in seconds. If a setting doesn't behave the way you expect, the community is always swapping tips and configs, so don't hesitate to ask around.

## FAQ

**Is Signal AI Chatbot really open to everyone?**
Absolutely! Signal AI Chatbot is fully accessible to the entire community — no paywalls, no subscriptions, no hidden tiers. Just bring your curiosity and start chatting. We believe great conversational AI should be within everyone's reach.

**Can I use it with multiple AI backends at once?**
Yes! That's one of the things that makes Signal AI Chatbot so flexible. You can connect several models and switch between them on the fly. Mix and match to find the personality and style that fits your needs best.

**Does it work with group chats or just one-on-one conversations?**
Both! Signal AI Chatbot shines in direct messages, but it's equally comfortable in group settings. Configure how it responds, when it chimes in, and which model handles which conversation.

**How do I customize the bot's behavior?**
Through the configuration file, you can set default models, enable or disable specific backends, and fine-tune how the bot reacts to triggers. It's designed to be tweakable without needing to touch any code — though the code is friendly if you want to dive in.

**Is my data private?**
Privacy is at the heart of everything we do. Signal AI Chatbot runs on your own setup, and your conversations stay between you and the model backend you've chosen. We don't collect, store, or peek at your chats — that's a promise.

**What if a model I want to use isn't supported yet?**
The community is always growing the roster of supported backends. If there's a model you'd love to see, hop into the community channels and let us know — feature requests from users are how most of our best additions start.

**Can I run it on modest hardware?**
Definitely. Lightweight backends work smoothly on everyday machines, and if you're working with larger models, you can point the bot at a remote endpoint. There's a setup for every kind of tinkerer.

**Something broke — where do I get help?**
Don't worry, we've all been there! Check the configuration section first, then reach out through the community channels. Friendly folks and maintainers are always around to lend a hand and troubleshoot together.

**Can I contribute improvements or new features?**
Please do! Signal AI Chatbot is a community-driven project, and contributions of every size are welcome — whether it's a bug report, a documentation tweak, or a whole new backend integration. Every bit helps the project grow stronger.

**How often is the bot updated?**
We ship improvements regularly based on community feedback and upstream changes. Keep an eye on releases and the community channels for the latest and greatest.

## Support

Need a hand or just want to talk shop? You're in the right place — the Signal AI Chatbot community is warm, curious, and always building together.

### 💬 Get in Touch

Whether you're stuck on configuration, curious about how the model routing works, or eager to suggest the next big feature, there's a friendly corner of the community waiting for you:

- **Questions & Troubleshooting** — Ask anything from setup quirks to model behavior. No question is too small.
- **Feature Requests & Ideas** — Got a vision for a new command or integration? Share it — the roadmap grows from community input.
- **Bug Reports** — Found something odd? Let us know so we can squash it together.
- **Show & Tell** — Built something cool on top of the bot? We'd love to see it.

### 🤝 Contribute

The project thrives on contributions of every shape and size — documentation polish, code improvements, new model integrations, or simply helping another user find their footing. Every bit counts.

### 🌱 Community Spirit

Be kind, be curious, and be generous with what you've learned. The best part of this project isn't just the code — it's the people who make it welcoming for everyone who arrives next.

Your feedback shapes what comes next. Drop by, say hello, and let's keep building something great together. 🚀

## Community

Join the growing circle of Signal AI Chatbot enthusiasts! Whether you're just getting started or you've been experimenting with different model backends since day one, there's a place for you here. Our community is built on curiosity, collaboration, and a shared love for pushing conversational AI further.

**💬 Chat & Troubleshoot Together**
Hop into our discussion spaces to ask questions, share your configuration setups, and swap tips about running different models. Stuck on a tricky setup? Someone in the community has likely been there too — and they're happy to help you sort it out.

**🧠 Share Ideas & Shape the Roadmap**
Have a feature idea, a clever integration, or a workflow that could make the bot even better? We want to hear it. Community suggestions regularly influence what gets built next, so your voice genuinely matters. Open a discussion, pitch your concept, and watch it grow.

**🛠️ Contribute Your Way**
There's no single way to get involved. Report bugs, suggest improvements, write documentation, translate messages, or submit code — every contribution counts, big or small. New contributors are always welcomed warmly, and maintainers are happy to guide first-timers through the process.

**🌟 Showcase Your Creations**
Built something neat with the chatbot? Custom prompts, creative model combinations, or a unique deployment? Share it with the group — your experiments inspire others and help the whole project evolve.

**🤝 A Friendly, Open Space**
We believe great things happen when people collaborate openly and respectfully. Everyone is welcome regardless of experience level, and we're committed to keeping the community inclusive, supportive, and fun. Come say hello — we're glad you're here!