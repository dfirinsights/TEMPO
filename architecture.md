TEMPO — A Personal Operating Engine
I've written the recommendations in many DFIR reports. I didn't want to become one of the statistics.

**The Background**

In my day job I deal with hacking attacks, incidents, alerts, breaches, and potential breaches. And in the investigations I've done, when I've been writing recommendations and executive summaries, there's an overwhelming feeling of: this could have been prevented. So when I decided to build an app that was going to track so much of my personal life - health, mood, nutrition, finances, journal entries — I didn't want to become a statistic. I should know better. I do know better.

But I also wanted to understand what it's actually like when you're implementing a system with security built in. How hard is it to turn on encryption by default? What do you have to go through? Does it block you from shipping, or are there challenges where it's just easier to let it go?

Those are the questions I put to myself. This project is the answer.


**Why Local**

That's an easy one! I made a conscious decision to run everything on hardware I own, processed by a local LLM.

Part of it is cost. Moving away from a subscription model for something this personal made sense. But more than that, I don't want this information living in the cloud. Health data, mood tracking, journal entries, financial context. I made a deliberate choice that this stays on my network.

I'm aware of the tradeoff. Maybe my system breaks. Maybe there's a data loss event and I'm restoring from backup. I don't get the same resilience you'd get from a managed cloud service. I accept that. The goal was to prove to myself that it can be done this way, and to start building real experience with local LLM in a production context - even if that production context is just my own life.


What TEMPO Is

TEMPO is a self-hosted personal operating system. A web dashboard that connects every domain of my life into a single interface:


Health metrics, macros, exercise
Mood and supplement tracking
Voice journal entries (transcribed locally with Whisper)
Meal planning and shopping, integrated with Home Assistant
Relationships, finances, and work tasks
Mentor check-in

It runs on a home server. It's accessible from my Android and desktop PC. It's installable as a PWA — no app store, no external distribution. Everything sensitive stays local.

Architecture

Android PWA  ──┐
               ├── Tailscale (encrypted tunnel, no open ports)
Desktop PC   ──┘
                        │
                        ▼
              ┌─────────────────────┐
              │   FastAPI Backend   │
              │   (Home Server)     │
              └────────┬────────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
     SQLite DB      Ollama      Home Assistant
  (encrypted at   (local LLM)   (MCP bridge)
      rest)

Stack: FastAPI · SQLite · Vanilla JS · PWA · Ollama · Whisper · Home Assistant · Tailscale

Security Decisions - and What I Learned Making Them

Database Encryption at Rest

I've written this recommendation in breach reports so many times. I've read about it more times I can remember (and you probably have as well). Plaintext storage of personal data - especially health-adjacent data is a finding that shows up in investigation after investigation. The fix is always framed as straightforward.

So I wanted to find out if it actually is.

The honest answer: the tooling exists, the overhead is manageable, and it didn't stop me from shipping code. The hard part is key management. Where does the key live, how does it get rotated, what happens if you lose it. Those are the questions I now have answers to. I'm pleased to say when I write that recommendation next time, I'm not speculating.

**Local LLM with Hard Privacy Controls on Sensitive Functions**

TEMPO has a model router. The default is a locally-running Ollama instance. Cloud LLM (Claude API) is available but opt-in, and only for functions where I've decided it's acceptable.

Four functions are hard-pinned to local and cannot be changed:

Capture — journal, voice notes
Mind — mood, mental health tracking
Finance
Body — health metrics, supplements, macros

If the local model is unavailable, these functions fail. They do not silently fall back to cloud. That's a deliberate choice. I'd rather the feature be unavailable than have that data leave my network without me knowing.

This is just data classification applied to a personal project. Not all data carries the same risk. The controls should reflect that.

Tailscale — No Open Ports

I access TEMPO remotely via Tailscale on both my Android and desktop. There is no public-facing port. No reverse proxy exposed to the internet. The server isn't visible unless you're on the Tailscale network.

The attack surface is small by design. That's the point.

Three Bounded Data Contexts

TEMPO operates across three contexts that don't share data with each other:


Personal — private, local only
Home — Home Assistant, home automation
Work — professional context, completely isolated

If the Work context were ever compromised, it contains nothing about my health or personal life. That separation is enforced at the architecture level, not by policy.

Integrations

Home Assistant

TEMPO talks to Home Assistant over MCP. This is where the "connected to my whole life" part becomes real — the meal plan for the week is visible on the dashboard, the shopping list updates automatically, and the calendar syncs through. TEMPO can cross-reference what I've been eating against my macro targets and tell me whether I'm on track. It's a feedback loop that actually uses the data I'm generating rather than just storing it.

Voice Journal with Local Whisper

Journal entries are recorded as voice notes, transcribed by a local Whisper instance, and stored in the encrypted database. Nothing leaves the server.

This was non-negotiable. Unfiltered daily reflection is exactly the kind of data I most want kept private, and exactly the kind of data that would be most valuable for profiling. Local transcription was the only acceptable approach.

PWA on Android

TEMPO installs as a Progressive Web App. No app store approval process, no third-party distribution, no vendor in between. It works on mobile as a first-class experience, not a scaled-down version of the desktop interface. (Add to home screen is all you need to do to make this work)


The Agentic Layer

TEMPO uses an orchestrator pattern with seven function workers covering capture, home systems, relationships, finance, mind, work, and body. Each function routes through the model router and operates within its bounded data context.


What This Actually Proved

Building this taught me things I couldn't have learned just by writing about them:


Encryption at rest is implementable easily. Do it once during setup and backup the keys offline.
Key management is valid, and it deserves more space in breach recommendations than it usually gets.
Local LLM in a production context is viable today and it doesn't mean significant cost.
Data classification only works if it's enforced by the system, not just documented in a policy. Running your own llm and server infrastructure means the buck stops with me. Governance aren't doing a pre-deployment audit of the environment.


I built TEMPO to prove these things to myself, and to get ahead of the gap between writing a recommendation and understanding what it actually costs to follow it.


Stack

ComponentTechnologyBackendFastAPI (Python)DatabaseSQLite (encrypted at rest)FrontendVanilla JS, PWA, Service WorkerLocal LLMOllamaCloud LLMClaude API (non-sensitive functions, opt-in only)Voice TranscriptionWhisper (local)Home AutomationHome Assistant (MCP)Remote AccessTailscaleHostingSelf-hosted home server


Clint Marsden — Senior SOC Analyst, Brisbane AU
