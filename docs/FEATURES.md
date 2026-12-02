# JunctionBox — Features

JunctionBox is a local-first AI agent orchestration platform. Your conversations, credentials, and run history live in a database on your own machine — not in a vendor's cloud. It runs multiple AI agents across any mix of providers, lets them delegate work to each other, remembers what matters across conversations, automates recurring work, and gives you real operational visibility into everything it's doing — with security defaults built for agents that can take real, consequential actions on your behalf. It runs natively on Linux, macOS and Windows.

## Model providers — bring your own, mix freely

JunctionBox doesn't lock you into one vendor or one way of paying for inference. Seven providers are built in, and different agents can run on different providers side by side:

- **Local CLI subscriptions** — Claude Code, Codex, and Grok, using the login you already have. No separate API key, no per-token billing on top of what you already pay for the subscription.
- **Local or remote Ollama** — run open-weight models on your own hardware, or point at an Ollama server elsewhere on your network. Ollama agents get the same delegation and tool-use capabilities as cloud agents.
- **Cloud APIs** — Anthropic, OpenAI, xAI (Grok 4.5) and Google Gemini, using your own API keys, with credentials tested live before you save them. Gemini has a free tier: a key from Google AI Studio costs nothing and works with tools, delegation and pictures. The Gemini command line tool can also be used as a coding agent, signed in with the same key.

On Linux and macOS, every CLI agent runs through its native permission system *and* an OS-level sandbox on top of it (see Security, below; on Windows, which has no equivalent, agents run with your account's rights and this is stated plainly in Settings) — the CLI's own guardrails are never the only thing standing between an agent and your filesystem.

## Local AI — free models on your own computers

- **Find, install, test, benchmark.** A hardware scan recommends models your computer can really run (curated, permissively licensed, digest-verified). Install with progress, cancel and resume; a measured test run shows real speed and whether it used the graphics card; a 53-task benchmark shows per skill whether a model is recommended, graded automatically with generated code run in a sandbox.
- **Create an agent in one click** — restricted permissions by default, plus a read-only coding assistant that proposes patches you review and apply (with backup and undo).
- **Guarded tool use** — a per-agent option (on for Local AI agents, off by default) that forces tool calls into a valid form, restricts them to the agent's allowed tools, validates arguments with a retry, and turns invented values into questions. On the built-in benchmark, small models went from failing tool use to passing it.
- **Smart routing** — deterministic rules you set, per kind of task: the cheapest agent that passed the benchmark for it, automatic fallback, no silent cloud use (approval or an explicit allow), full explanation of every skip.
- **Other computers (Boxes)** — scan a Linux or Mac Box, watch its memory and load, run Ollama and models there, benchmark them on that hardware and create agents on them, reached over SSH only, with nothing opened to the network.
- **Local-only mode** refuses any agent that would use a cloud model; Microsoft BitNet is available on Linux for computers with no graphics card.

## Agents — precise control over what each one can do

- Give each agent its own provider, model, system prompt, execution timeout (30 seconds to 2 hours), and working directory.
- Six built-in **role templates** (Code Reviewer, Research Assistant, Summarizer, Writing Editor, Customer Support Agent, DevOps/Build Agent) pre-fill the system prompt and a sensible permission profile when creating an agent — a starting point to adjust, not a lock-in.
- Choose a **permission profile** per agent: *Restricted* (read-only), *Workspace* (only the assigned directory is writable), or *Unrestricted* (full host compatibility) — enforced by the sandbox itself, not just requested of the model.
- A small, non-negotiable safety baseline (mask secrets, never claim success without verifying) is appended to every agent automatically, regardless of any other setting.
- Optionally bind an agent to a registered machine ("Box") — by default this just tells the agent how to connect over SSH and lets it decide whether to; a separate setting actually moves its execution onto that machine (see Machines, below).
- A built-in **JunctionBox Support Agent** is ready on first launch — ask it how to use JunctionBox or whether your services are healthy, with no setup required. It can't be deleted or have its prompt edited, and never appears as a delegation target for your other agents.

## Chat, comparison, and conversation history

- Multiple independent chat tabs, each tracking its own agent, with full streaming output and multi-turn history.
- A dedicated **Activity view** separates an agent's real-time tool calls, delegation, retries, and reasoning-phase status from its final answer — without ever forwarding an agent's private raw chain-of-thought.
- **Compare mode** runs one prompt against several agents at once, streaming every response in its own column — the fastest way to decide which model or prompt actually works best for a task.
- Attach files and images directly in chat; open a full interactive terminal — local or over SSH to any registered machine — as its own tab without leaving the conversation.
- Save any conversation as a named thread to revisit, rename, or continue later.
- Optional **server-side conversation persistence**: turn it on and every chat is mirrored durably, so it survives a browser switch or a cleared cache — JunctionBox even detects your existing local chat history and offers to import it, without deleting the original copy.

## Multi-agent orchestration and teams

This is where JunctionBox goes well beyond a single chat window:

- **Teams** scope delegation: an agent can only discover and hand off work to other agents sharing at least one team with it. Outside a shared team, an agent doesn't know another agent exists — enforced twice, independently, so a leaked agent ID from a memory or copied transcript can't be used to bypass team boundaries.
- Anthropic, Claude CLI, and Ollama agents get a live **Agent Directory** injected into their context, listing every teammate's name, model, and role — so an orchestrating agent genuinely knows who it can delegate to and why.
- Delegated work is tracked as durable, persistent task records — not just lines in a transcript — with retries, timeouts, and automatic recovery for stuck Ollama runners between attempts.
- Delegation depth is capped at three levels, enforced once centrally so the limit can never drift between the built-in orchestrator and the Claude CLI bridge.
- A live **Orchestrator graph** visualizes who delegated what to whom, with real-time state, retry counts, and the ability to drill into any task's full assignment, result, and originating run.

## Structured identity and long-term memory

- Give an agent a defined **role, tone, core values, and boundaries** through structured identity fields, layered on top of its free-text system prompt rather than replacing it. Every change is versioned — compare two versions field-by-field, test one against a real prompt, or restore an older one.
- Six built-in **personality presets** (Friendly & Encouraging, Terse & Technical, Warm Mentor, Formal & Professional, Direct & Skeptical, Playful & Creative) fill in every structured identity field at once as a starting point to edit.
- **Long-term memory** lets agents (or your whole setup) remember facts, preferences, decisions, and relationships across conversations — typed, sourced, and scored by confidence and importance.
- Memory capture is deliberately deterministic (pattern-based, not model-guessed) and nothing is auto-approved: every captured memory sits in a review queue until you approve it, and anything that looks like a secret (API keys, tokens, card numbers) is never even suggested.
- When a new memory supersedes an old one, the old one is kept and marked superseded — never silently overwritten — so you always have a trail.
- A global profile (name, timezone, communication preferences, stable facts) is available to every agent, alongside memories scoped to just one agent.

## Automation: schedules, webhooks, and messaging

- **Recurring schedules** run an agent on an interval you set, with real reliability tracking — consecutive failures auto-pause a schedule rather than silently failing forever, and a one-click "Test" run lets you inspect a schedule's behavior without affecting its reliability stats or next-run timer.
- Optional **proactive decision mode**: a scheduled agent can decide for itself, per run, whether something is actually worth notifying you about — with deduplication so the same recurring condition doesn't page you every single run, and configurable quiet hours.
- **Webhooks** trigger any agent from an external system via a secret-protected URL, with brute-force lockout protection built in.
- **Telegram**: connect any number of independent bots, each pointed at its own agent with its own trusted-sender list — one bot per purpose, fully isolated from each other. Works in simple polling mode (no public URL needed) or webhook mode for always-on setups.
- **Notifications** reach you two independent ways — browser push (even when no JunctionBox tab is open) and in-app popups — configurable per agent and per event type (run finished, needs input, needs approval, and more).

## Tools, MCP, and the plugin architecture

- Full **MCP (Model Context Protocol)** support: browse a built-in tool catalog or search the public MCP Registry, and install a new tool in a couple of clicks.
- Tools are discovered **on demand** rather than front-loaded into every request — an agent that never needs a tool pays nothing for the ones sitting installed and idle, so adding more tools never makes every other run slower or more expensive.
- A private, on-box **search engine** is set up automatically on install — genuinely free, no API key, no account, and reachable only from your own agents.
- An open **plugin architecture** lets you extend JunctionBox with entirely new capabilities: your own backend routes, your own UI page (rendered in a sandboxed frame so a plugin's frontend can never read JunctionBox's session or the rest of the page), and your own MCP tools exposed to agents. Install a plugin as a single package — no approval queue, no waiting on anyone.
- A **Plugin Builder** comes pre-installed from your very first launch: describe the plugin you want (an id, a name, a description) and it scaffolds a ready-to-install package — manifest, backend route stub, and a themed frontend stub — as a starting point for your own.
- **Dev Tools** gives every agent a `run_command` tool for tests, builds, and linters, scoped to that agent's own existing sandbox (no broader access than it already has running its CLI directly) — deliberately without an approval gate, since nothing it does ever leaves that sandbox.
- The architecture is also proven against substantial personal-use integrations not bundled with JunctionBox core — guardrailed autonomous stock trading with hard position/ticker limits, multi-protocol smart-home control, AI image/video generation pipelines with identity-preserving face conditioning, and more — showing what a plugin here is actually capable of beyond what ships by default.

## Reliability you can trust with long-running work

- Runs are **durable** — queued and executed by a background daemon, tracked in a database rather than held together by an open browser tab. A run survives a page refresh, a closed browser, or even a full server restart.
- Optional **checkpointing**: a long-running agent can save its progress, completed/remaining steps, and exact resume instructions — then be resumed later with the same agent or handed to a different one entirely.
- Optional **stall detection** watches for runs that have genuinely stopped making progress (not just gone quiet) and surfaces them for you to cancel, retry, or resume from the last checkpoint — without ever restarting the whole system to recover one stuck run.
- Configurable **token and cost budgets** per run, broken down by exactly where the tokens are going (system prompt, conversation history, memory, tool schemas, and more), with a hard stop that checkpoints first so a runaway run never just loses its work.
- Optional **context compaction** keeps long conversations affordable automatically — older turns get summarized while recent turns and your explicit corrections are kept verbatim, large command output and failing-test logs are trimmed to what matters, and unchanged files aren't resent in full.

## Machines ("Boxes") and remote execution

- Register any machine you control by SSH, with a guided setup flow (key generation, permission fixes, verified key-only login) that works for Linux, macOS, and Windows targets. Windows needs its built-in OpenSSH Server turned on first (one command, run once on the box itself) — the same kind of one-time manual step macOS already needs for Remote Login.
- Two distinct ways to use a registered machine: give an agent its connection details so it can decide to SSH there itself, or actually **run the agent's own process on that machine** — its filesystem and shell tools then genuinely operate there, not through a mounted view. On a Windows box this launches via PowerShell instead of a POSIX shell automatically — no separate setup.
- A **Passthrough mode** for remote execution strips out everything JunctionBox-specific (safety baseline, delegation wiring, memory injection) so a remote agent runs with nothing but its own prompt and the CLI's native tools — useful when you want zero footprint beyond the agent itself.
- Full interactive terminal access to any registered machine, local or remote, directly inside a chat tab.
- **Screen sharing** with full mouse/keyboard control of any registered machine — including the machine JunctionBox itself runs on (Linux and macOS; a Windows PC is added as a box over SSH) — in its own tab right alongside the terminal. Nothing to set up by hand on any platform: on Linux a VNC server is set up fresh for each session and torn down completely when you close the tab; on macOS it's the OS's own built-in Screen Sharing, switched on only for the session and off again afterward; on Windows a VNC server (TightVNC) is installed automatically the first time you screen-share into a given box, then run only for the life of each session after that — see the User Guide. Works from a phone or tablet browser too, with a tap-to-type on-screen keyboard button since there's no physical keyboard to use.

## Your TVs: Smart TV Launcher and the Morning Briefing

- **Where it runs:** JunctionBox runs on Linux, macOS and Windows (and manages Windows, Linux and macOS machines as boxes); the Smart TV Launcher's bridge runs on that same computer, and the launcher runs on Roku and Google TV / Android TV.
- A **custom home screen for Roku and Google TV / Android TV** sets, installed from JunctionBox with no channel store: big tiles for your streaming apps, the weather, a quote line, and a JunctionBox screen with your lights and air conditioning, Ring cameras, generated videos and photos, books and Bibles, recipes, and box status. A small bridge on your computer serves it and sends the TV back to the launcher when you leave an app. Nothing leaves your home network except the weather lookup and, for the Tutorials tile, one small public list of video links from junctionboxai.com (videos then play in the TV's own YouTube app).
- **Ring Security is a Pro feature** (included in the 7-day trial, then JunctionBox Pro).
- **Picture views for Ring cameras**: on a Roku, Play/Pause during a live view cycles through Night green, Night red, Low light, Contrast, Heat map, Edges, Motion map and Motion trails, applied on your computer before the stream is sent to the TV.
- **Tutorials tile**: the TV launcher lists the JunctionBox AI video tutorials and plays each in the TV's own YouTube app; the web console links to the same videos.
- **Android tablet launcher**: the same bridge also turns an Android tablet (Android 8 or newer) into a touch home screen with your apps and pinned plugins, agent chat, Home Control, recipes, reminders, Ring cameras, a terminal and screen sharing, behind the same PIN as the TVs. Its screens are web pages served by your computer, so they update without reinstalling the app.
- **Games on the TV**: a Games tile with four original arcade games made for the Roku and free for everyone: Tap Takeover (maze chase), Stack Attack (falling blocks), Pacific Fury (air combat, six missions, a boss each) and Junction John: The Lost Circuits (a story platformer in six worlds with bosses, warp conduits and narrated Cinematics). Each game keeps a household top ten on your computer.
- **Pit Boss grill on the TV**: a Grill tile shows your Pit Boss pellet grill's temperatures, and the TVs announce by voice when it is ready, a probe is done or it reports a problem. The Pit Boss Grill plugin watches and controls the grill over your home network, with no cloud account.
- **LG fridge and washer on the TV**: a Fridge tile (Roku, Google TV and the Android tablet) shows whether the fridge door is open, the fridge and freezer settings, Express Freeze, the filter life and what the washer is doing, with buttons to change the settings and turn Express Freeze on or off. The LG Appliances plugin watches through LG's own service with a personal access token and sends alerts when the door is left open, a filter runs low or the washer finishes, to your phone and as a full-screen message with a spoken line on the TVs.
- **Seven public-domain Bibles** (including an Ethiopian Bible in English and an Amharic Bible) built into PDFs, with contents, chapter lists and study guides, plus your Comic Studio and Book Studio books, each remembering its page.
- **Web Video** browses any site from the TV remote and hands the page's video to the TV's own player; saved links come from the Watch List plugin.
- **Coding-agent terminals, shells and agent chat from the couch**: Claude Code, Codex and Grok running on your computer, a shell on any registered box, JunctionBox agent chat with the same permissions as the web app (approvals and pop-ups included), and **screen sharing** of any box driven with the remote. All behind a PIN with lockout and idle sign-out.
- **JB Settings and away access** on the TV (GPU services, machine credentials, system health) and an optional away address, through Tailscale Funnel, that exposes only the launcher bridge.
- **Christmas fireplace on the TV picture frame**: the frame can show a looping animated Christmas room with a fire going (four rooms and an outdoor fire) with six carols playing one after another (Silent Night, Joy to the World, O Come All Ye Faithful, Hark the Herald, The First Noel, O Holy Night) over a quiet fire crackle, then start again; chosen for all TVs or per TV on card 11.
- **Movie Maker finishing tools** (Video Studio): characters can be kept for one series (a group) or shared by every film, saved as named versions you can go back to, and shown on one labelled character sheet; every scene has a stage direction and every shot can set its framing (headshot, upper body, full body) and whether the background stays sharp (sharp by default); the Settings tab sets picture precision (the model's own by default) and which computer does pictures, video and voices; models list their licence and must be accepted before use; the Export tab offers export sizes with a time estimate from your own past exports, a free sound-effect library, and a trailer cut from the latest export; the film review also checks that the finished file will play on TVs (AAC sound at 44.1 or 48 kHz).
- **Movie Maker** (from Video Studio) can be directed from the TV: describe a movie, approve the storyboard, review each take, narrate and export.
- **Morning Briefing**: a narrated program of about 10 minutes (3 to 20) made every morning on your own computer from your location's weather, your calendar, the news (you choose the topics and what matters most), a scripture reading and the markets. A local voice (Kokoro, no graphics card), starter background clips included, scheduled with automatic retries, and played by itself the first time each TV is turned on each day, then reopened from the home screen's "Good morning" heading. Free, with no payment gating; every household gets its own data and settings.

## Security and privacy by design

- **Local-first**: your agent conversations, credentials, and run history are stored in a local database on your own machine, not transmitted anywhere by default.
- On Linux and macOS, every local CLI agent runs inside an OS-level sandbox on top of its own native permission system (Windows has none, and says so) — a compromised or misled agent is contained by the operating system, not just asked nicely.
- **System Operations**: an agent can be granted time-boxed "privileged mode" to *propose* a system-level script (installing software, etc.), but nothing ever executes from the proposal itself — a human reviews the literal script text and explicitly approves or denies it before anything runs.
- **Agent Swap Groups** let a specifically authorized agent trigger a GPU/resource handoff mid-conversation — authorization is fail-closed: an agent can trigger nothing until a human has explicitly granted it access to that specific resource.
- Password-protected access with secure session cookies, CSRF protection, automatic lockout after repeated failed logins, and a complete audit log of every change made through the system.
- API keys, SSH credentials, and other secrets are encrypted at rest, never shown back in full once saved.

## Observability

- A **Dashboard** summarizing agents, providers, tools, and recent activity, with seven-day run/token trend charts.
- Full **run history** with search, status filtering, token counts, and estimated cost — click any past run to reopen and continue that exact conversation.
- **Evaluations**: run one prompt across several agents at once and score the results against an expected answer, to see which setup actually performs best.

## Licensing

- **Free**: up to 2 active agents, no account or payment required — you can still save as many agent configurations as you like.
- **JunctionBox Pro** ($49/year): unlimited active agents, the Claude, Codex and Grok, agents, terminals and screen-sharing screens on your TVs, and these plugins: Ring Security, Home Control, iMessage Chat, iCloud Mail Cleanup, Slack Desktop, Kubernetes, DeviceLab, Video Studio, Book Studio, Comic Studio and Historical Intelligence. Every install starts with a 7-day trial of all of it. Upgrade and manage your subscription entirely through a Stripe-hosted checkout and billing portal — JunctionBox itself never sees your payment details.
- Licensing is verified against a cryptographically signed token, not a value that can simply be edited locally, and it fails closed: anything that doesn't check out resolves to Free, never Pro.
- Works offline too: once activated, Pro stays active for up to 14 days without needing to reach the license server, refreshing automatically in the background the rest of the time.

---

For installation steps, see the Install Guide. For day-to-day usage, see the User & Admin Guide.
