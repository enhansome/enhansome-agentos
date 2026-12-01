# Awesome AgentOS with stars

> Platforms that coordinate AI agents with tools, voice, vision, and memory.

## Contents

* [Agent Frameworks & Orchestrators](#agent-frameworks--orchestrators)
* [Computer-Use & Desktop Automation](#computer-use--desktop-automation)
* [Web Agents & Browser Automation](#web-agents--browser-automation)
* [Voice & Conversational AI](#voice--conversational-ai)
* [Visual & Creative AI](#visual--creative-ai)
* [Developer Tools & Code Assistants](#developer-tools--code-assistants)
* [LLM Infrastructure & Model Serving](#llm-infrastructure--model-serving)
* [Security & Offensive AI](#security--offensive-ai)
* [Data, Memory & Knowledge](#data-memory--knowledge)
* [Datasets & Benchmarks](#datasets--benchmarks)
* [Productivity & Personal Assistants](#productivity--personal-assistants)
* [MCP & Tool Integration](#mcp--tool-integration)

## Agent Frameworks & Orchestrators

Frameworks for building, deploying, and managing multi-agent systems.

* [Hermes Agent](https://github.com/NousResearch/hermes-agent) ⭐ 267,484 | 🐛 54,191 | 🌐 Python | 📅 2026-12-01 - Adaptive AI agent platform built on the Hermes model family.
* [n8n](https://github.com/n8n-io/n8n) ⭐ 212,747 | 🐛 1,320 | 🌐 TypeScript | 📅 2026-12-01 - Fair-code workflow automation platform with native AI capabilities and 400+ integrations.
* [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) ⭐ 188,244 | 🐛 826 | 🌐 Python | 📅 2026-12-01 - Experimental open-source application showcasing GPT-4 capabilities for autonomous tasks.
* [Langflow](https://github.com/langflow-ai/langflow) ⭐ 157,054 | 🐛 1,379 | 🌐 Python | 📅 2026-12-01 - Low-code platform for building and deploying AI-powered agents and workflows.
* [Pi](https://github.com/earendil-works/pi) ⭐ 125,069 | 🐛 320 | 🌐 TypeScript | 📅 2026-12-01 - Agent toolkit providing a unified multi-provider LLM API, an agent runtime with tool calling, a terminal UI, and a self-extensible coding agent CLI.
* [autoresearch](https://github.com/karpathy/autoresearch) ⭐ 100,883 | 🐛 193 | 🌐 Python | 📅 2026-03-26 - AI agents that run research on single-GPU training automatically.
* [MiroFish](https://github.com/666ghj/MiroFish) ⭐ 87,271 | 🐛 257 | 🌐 Python | 📅 2026-10-16 - Swarm-intelligence engine that builds multi-agent simulated worlds from seed data to explore predictions and social dynamics.
* [DeerFlow](https://github.com/bytedance/deer-flow) ⭐ 86,039 | 🐛 992 | 🌐 Python | 📅 2026-12-01 - Open-source SuperAgent harness with sandboxes, memories, tools, and subagents.
* [Open Interpreter](https://github.com/openinterpreter/openinterpreter) ⭐ 69,014 | 🐛 32 | 🌐 Rust | 📅 2026-12-01 - Open-source AI agent that executes code on your computer to perform tasks.
* [OpenManus](https://github.com/FoundationAgents/OpenManus) ⭐ 59,071 | 🐛 459 | 🌐 Python | 📅 2026-11-02 - Open-source implementation of an autonomous AI agent.
* [Goose](https://github.com/block/goose) ⭐ 57,201 | 🐛 572 | 🌐 Rust | 📅 2026-12-01 - On-machine AI agent that automates development tasks with MCP support.
* [Huginn](https://github.com/huginn/huginn) ⭐ 50,682 | 🐛 689 | 🌐 Ruby | 📅 2026-12-01 - System for creating agents that monitor and act on your behalf across the web.
* [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) ⭐ 41,149 | 🐛 30 | 🌐 TypeScript | 📅 2026-12-01 - Teams-first multi-agent orchestration layer for Claude Code with parallel execution.
* [Sim](https://github.com/simstudioai/sim) ⭐ 30,248 | 🐛 345 | 🌐 TypeScript | 📅 2026-12-01 - Open-source platform to build and deploy AI agent workflows.
* [Mastra](https://github.com/mastra-ai/mastra) ⭐ 29,944 | 🐛 900 | 🌐 TypeScript | 📅 2026-12-01 - TypeScript framework for building AI-powered applications and agents.
* [Activepieces](https://github.com/activepieces/activepieces) ⭐ 25,824 | 🐛 925 | 🌐 TypeScript | 📅 2026-12-01 - Open-source AI automation framework with MCP server support.
* [Letta](https://github.com/letta-ai/letta) ⭐ 25,614 | 🐛 1 | 📅 2026-10-18 - Platform for building stateful agents with memory that learn over time.
* [Eliza](https://github.com/elizaOS/eliza) ⭐ 19,941 | 🐛 10 | 🌐 Java | 📅 2026-12-01 - Multi-agent simulation framework with Discord, Telegram, and Twitter integration.
* [RowBoat](https://github.com/rowboatlabs/rowboat) ⭐ 18,342 | 🐛 222 | 🌐 TypeScript | 📅 2026-12-01 - Open-source AI coworker with persistent memory for long-running tasks.
* [OpenHarness](https://github.com/HKUDS/OpenHarness) ⭐ 16,262 | 🐛 80 | 🌐 Python | 📅 2026-11-23 - Open agent harness with a built-in personal agent called Ohmo.
* [ironclaw](https://github.com/nearai/ironclaw) ⭐ 12,719 | 🐛 1,576 | 🌐 Rust | 📅 2026-11-09 - Agent OS focused on privacy, security, and extensibility with Rust and WASM.
* [Atomic Agents](https://github.com/Eigenwise/atomic-agents) ⭐ 6,350 | 🐛 25 | 🌐 Python | 📅 2026-11-22 - Lightweight Python framework for building agentic pipelines from composable, single-purpose components built on Pydantic and Instructor.
* [SwarmForge](https://github.com/unclebob/swarm-forge) ⭐ 4,131 | 🐛 53 | 🌐 Clojure | 📅 2026-09-07 - Coordinates AI coding agents in isolated git worktrees and tmux sessions, with durable handoffs and an operator dashboard for approvals and oversight.
* [Auto-Company](https://github.com/MaxMiksa/Auto-Company) ⭐ 3,225 | 🐛 0 | 🌐 Python | 📅 2026-11-30 - Multi-agent system that operates autonomously on your own PC across Windows, Linux, and macOS.
* [NextPy](https://github.com/dot-agent/nextpy) ⭐ 2,345 | 🐛 23 | 🌐 Python | 📅 2024-05-01 - Self-modifying framework for building agentic modular systems.
* [Ouroboros](https://github.com/razzant/ouroboros) ⭐ 1,741 | 🐛 400 | 🌐 Python | 📅 2026-12-01 - Runs general-purpose tasks through a desktop app or headless CLI, coordinates specialist agents, preserves identity and memory across restarts, and can modify its own implementation through reviewed Git commits.
* [SmythOS](https://github.com/SmythOS/sre) ⭐ 1,309 | 🐛 36 | 🌐 TypeScript | 📅 2026-04-03 - Cloud-native runtime for building, running, and managing agentic AI systems.
* [Open Agent](https://github.com/AFK-surf/open-agent) ⭐ 1,069 | 🐛 9 | 🌐 TypeScript | 📅 2025-10-10 - Open-source alternative to Claude Agent SDK, ChatGPT Agents, and Manus.
* [nodetool](https://github.com/nodetool-ai/nodetool) ⭐ 674 | 🐛 70 | 🌐 TypeScript | 📅 2026-12-01 - Open-source, agent-first creative workspace with node-based workflows and multi-provider LLM support.
* [Kitaru](https://github.com/zenml-io/kitaru) ⭐ 326 | 🐛 94 | 🌐 Python | 📅 2026-12-01 - Durable execution layer for AI agents with checkpoints, replay, resume, and memory.
* [kami](https://github.com/kami-community/kami) ⭐ 65 | 🐛 0 | 🌐 TypeScript | 📅 2026-10-09 - Automating content and outreach with multi-agent coordination for early-stage startups.
* [Shire](https://github.com/victor36max/shire) ⭐ 41 | 🐛 2 | 🌐 TypeScript | 📅 2026-05-03 - Persistent workspaces for AI agent teams with inter-agent mailboxes and shared drive.

## Computer-Use & Desktop Automation

Agents that control desktops, interact with operating systems, and automate computer tasks.

* [Project NOMAD](https://github.com/Crosstalk-Solutions/project-nomad) ⭐ 44,783 | 🐛 231 | 🌐 TypeScript | 📅 2026-11-24 - Self-contained, offline survival computer with tools, knowledge, and AI.
* [Puter](https://github.com/HeyPuter/puter) ⭐ 44,305 | 🐛 36 | 🌐 TypeScript | 📅 2026-12-01 - Open-source, self-hostable cloud desktop operating system.
* [UI-TARS Desktop](https://github.com/bytedance/UI-TARS-desktop) ⚠️ Archived - Open-source multimodal AI agent stack for desktop automation.
* [CUA](https://github.com/trycua/cua) ⭐ 33,630 | 🐛 1,651 | 🌐 Rust | 📅 2026-12-01 - Open-source infrastructure for Computer-Use Agents with sandboxes, SDKs, and benchmarks.
* [Agent-S](https://github.com/simular-ai/Agent-S) ⭐ 13,091 | 🐛 86 | 🌐 Python | 📅 2026-12-01 - Open agentic framework designed to use computers like a human.
* [HolaOS](https://github.com/holaboss-ai/holaOS) ⭐ 11,328 | 🐛 12 | 🌐 TypeScript | 📅 2026-11-21 - Local-first agent for work that learns your working context and retains it.
* [Coworker](https://github.com/accomplish-ai/coworker) ⭐ 10,774 | 🐛 13 | 📅 2026-08-13 - Open-source AI coworker that lives on your desktop.
* [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) ⭐ 9,800 | 🐛 18 | 🌐 Python | 📅 2026-12-01 - Framework for bypassing AI restrictions and enabling unrestricted model operation.
* [Skales](https://github.com/skalesapp/skales) ⭐ 2,246 | 🐛 8 | 📅 2026-11-24 - Local-first desktop AI agent that runs offline via Ollama or 15+ providers.
* [Autonomous Computer](https://github.com/autonomous-ai/autonomous-computer) ⭐ 1,619 | 🐛 2 | 📅 2026-11-05 - Toolkit for building a personal AI computer.

## Web Agents & Browser Automation

Browser control, web scraping, and internet interaction agents.

* [browser-use](https://github.com/browser-use/browser-use) ⭐ 122,500 | 🐛 599 | 🌐 Python | 📅 2026-11-30 - Library for building agents that see, navigate, and interact with web browsers.
* [Agent Reach](https://github.com/Panniantong/Agent-Reach) ⭐ 116,420 | 🐛 177 | 🌐 Python | 📅 2026-11-24 - Tool for giving AI agents access to Twitter, Reddit, YouTube, GitHub, and more.
* [Crawl4AI](https://github.com/unclecode/crawl4ai) ⭐ 88,289 | 🐛 374 | 🌐 Python | 📅 2026-11-30 - Open-source, LLM-friendly web crawler and scraper for AI data gathering.
* [Lightpanda](https://github.com/lightpanda-io/browser) ⭐ 42,813 | 🐛 104 | 🌐 Zig | 📅 2026-12-01 - Headless browser written in Zig, built for AI and automation, compatible with CDP, Playwright, and Puppeteer.
* [AIHawk](https://github.com/feder-cr/AIHawk) ⭐ 32,708 | 🐛 1 | 🌐 Python | 📅 2026-11-24 - Open-source AI browser agent that browses, clicks, types, and reads the web from plain-English instructions, available as an MCP server (Claude Code, Codex, Gemini CLI) or a standalone web UI.
* [Stagehand](https://github.com/browserbase/stagehand) ⭐ 26,211 | 🐛 483 | 🌐 TypeScript | 📅 2026-12-01 - SDK built on Playwright for authoring browser agents that extract data and interact with websites.
* [Browser Harness](https://github.com/browser-use/browser-harness) ⭐ 19,323 | 🐛 474 | 🌐 Python | 📅 2026-11-30 - Self-healing harness that enables LLMs to complete browser tasks.
* [Web UI](https://github.com/browser-use/web-ui) ⭐ 16,671 | 🐛 329 | 🌐 Python | 📅 2026-11-30 - Web interface for running and managing AI agents in your browser.
* [BrowserOS](https://github.com/browseros-ai/BrowserOS) ⭐ 14,550 | 🐛 147 | 🌐 Rust | 📅 2026-12-01 - Open-source agentic browser as an alternative to proprietary AI browsing tools.
* [Nanobrowser](https://github.com/nanobrowser/nanobrowser) ⭐ 14,448 | 🐛 65 | 🌐 TypeScript | 📅 2026-11-23 - Open-source Chrome extension for AI-powered web automation with multi-agent workflows.
* [Browserless](https://github.com/browserless/browserless) ⭐ 13,973 | 🐛 14 | 🌐 TypeScript | 📅 2026-12-01 - Headless browser deployment platform for Docker and cloud environments.
* [WebVoyager](https://github.com/MinorJerry/WebVoyager) ⭐ 1,129 | 🐛 12 | 🌐 Python | 📅 2024-03-04 - End-to-end web agent framework powered by large multimodal models.
* [Agentic AI Browser](https://github.com/esinecan/agentic-ai-browser) ⭐ 163 | 🐛 0 | 🌐 TypeScript | 📅 2025-06-04 - AI-driven web automation agent using Playwright for decision-making.
* [Vibe Eyes](https://github.com/monteslu/vibe-eyes) ⭐ 54 | 🐛 2 | 🌐 JavaScript | 📅 2026-02-04 - MCP server that enables LLMs to see and interact with browser-based applications.

## Voice & Conversational AI

Text-to-speech, speech-to-text, voice assistants, and real-time audio systems.

* [VibeVoice](https://github.com/microsoft/VibeVoice) ⭐ 57,657 | 🐛 211 | 🌐 Python | 📅 2026-10-08 - Open-source voice AI for audio synthesis.
* [Fish Speech](https://github.com/fishaudio/fish-speech) ⭐ 33,953 | 🐛 32 | 🌐 Python | 📅 2026-11-14 - Open-source text-to-speech engine with multilingual voice cloning.
* [Chatterbox](https://github.com/resemble-ai/chatterbox) ⭐ 28,322 | 🐛 389 | 🌐 Python | 📅 2026-11-04 - Open-source text-to-speech engine for realistic voices.
* [LiveKit](https://github.com/livekit/livekit) ⭐ 22,466 | 🐛 236 | 🌐 Go | 📅 2026-12-01 - End-to-end realtime stack for connecting humans and AI with low-latency audio/video.
* [Dia](https://github.com/nari-labs/dia) ⭐ 19,433 | 🐛 93 | 🌐 Python | 📅 2025-11-19 - TTS model capable of generating realistic dialogue in a single pass.
* [KittenTTS](https://github.com/KittenML/KittenTTS) ⭐ 17,152 | 🐛 154 | 🌐 Python | 📅 2026-11-19 - TTS model under 25MB for compact, high-quality voice synthesis.
* [LiveKit Agents](https://github.com/livekit/agents) ⭐ 15,430 | 🐛 1,045 | 🌐 Python | 📅 2026-12-01 - Framework for building realtime voice AI agents with audio and video pipelines.
* [YuE](https://github.com/multimodal-art-projection/YuE) ⭐ 13,835 | 🐛 50 | 🌐 Python | 📅 2026-11-01 - Open full-song music generation foundation model.
* [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) ⭐ 10,466 | 🐛 79 | 🌐 Python | 📅 2026-12-01 - Text-to-speech model designed to run efficiently on consumer CPUs.
* [MLX Audio](https://github.com/Blaizzy/mlx-audio) ⭐ 8,364 | 🐛 82 | 🌐 Python | 📅 2026-11-30 - Text-to-speech, speech-to-text, and speech-to-speech library built on Apple's MLX framework.
* [Piper](https://github.com/OHF-Voice/piper1-gpl) ⭐ 6,492 | 🐛 77 | 🌐 C++ | 📅 2026-11-30 - Fast and local neural text-to-speech engine for low-latency applications.
* [NeuTTS](https://github.com/neuphonic/neutts) ⭐ 6,348 | 🐛 37 | 🌐 Python | 📅 2026-07-30 - On-device text-to-speech model by Neuphonic for private voice synthesis.
* [MisoTTS](https://github.com/MisoLabsAI/MisoTTS) ⭐ 3,249 | 🐛 22 | 🌐 Python | 📅 2026-06-09 - 8-billion parameter text-to-speech model for highly emotive voice generation.
* [Jarvis](https://github.com/isair/jarvis) ⭐ 2,458 | 🐛 195 | 🌐 Python | 📅 2026-11-19 - Private AI voice assistant that runs offline on your computer.
* [Kokoro TTS](https://github.com/nazdridoy/kokoro-tts) ⭐ 2,059 | 🐛 19 | 🌐 Python | 📅 2026-08-22 - CLI-based text-to-speech tool utilizing the Kokoro model for multiple languages.
* [Tada](https://github.com/HumeAI/tada) ⭐ 1,020 | 🐛 19 | 🌐 Jupyter Notebook | 📅 2026-05-11 - Open-source speech language model for expressive, emotionally-aware audio generation.
* [Fun Audio Chat](https://github.com/QwenAudio/Fun-Audio-Chat) ⭐ 1,016 | 🐛 19 | 🌐 Python | 📅 2026-09-24 - Large audio language model for natural, low-latency voice interactions.
* [Confucius4-TTS](https://github.com/netease-youdao/Confucius4-TTS) ⭐ 865 | 🐛 12 | 🌐 Python | 📅 2026-11-04 - TTS model optimized for long-form Chinese and English content with strong emotion control.
* [Liquid Audio](https://github.com/Liquid4All/liquid-audio) ⭐ 607 | 🐛 14 | 🌐 Python | 📅 2026-10-03 - Speech-to-speech audio models developed by Liquid AI.
* [Audio2Face 3D](https://github.com/NVIDIA/Audio2Face-3D-Samples) ⭐ 344 | 🐛 24 | 🌐 Python | 📅 2026-03-11 - Service for converting audio to facial blendshapes for lipsync and real-time facial performances.
* [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) ⭐ 109 | 🐛 0 | 📅 2026-11-11 - Few-shot voice cloning and text-to-speech model training framework.

## Visual & Creative AI

Image generation, video creation, 3D modeling, and visual manipulation tools.

* [DragGAN](https://github.com/XingangPan/DragGAN) ⭐ 35,830 | 🐛 153 | 🌐 Python | 📅 2024-05-18 - Interactive point-based manipulation for precise control over generative images.
* [Open-Sora](https://github.com/hpcaitech/Open-Sora) ⭐ 29,969 | 🐛 15 | 🌐 Python | 📅 2026-04-09 - Open-source video generation models for efficient video production.
* [InvokeAI](https://github.com/invoke-ai/InvokeAI) ⭐ 29,201 | 🐛 312 | 🌐 TypeScript | 📅 2026-12-01 - Creative engine for Stable Diffusion models to generate visual media.
* [Duix Avatar](https://github.com/duixcom/Duix-Avatar) ⭐ 16,520 | 🐛 425 | 🌐 C | 📅 2026-04-21 - Open-source toolkit for AI avatar creation and digital human cloning.
* [Z-Image](https://github.com/Tongyi-MAI/Z-Image) ⭐ 12,199 | 🐛 114 | 🌐 Python | 📅 2026-02-09 - Open-source image generation model from Alibaba's Tongyi team.
* [Sana](https://github.com/NVlabs/Sana) ⭐ 9,944 | 🐛 137 | 🌐 Python | 📅 2026-12-01 - High-resolution image synthesis using Linear Diffusion Transformers.
* [Modly](https://github.com/lightningpixel/modly) ⭐ 8,849 | 🐛 101 | 🌐 TypeScript | 📅 2026-11-19 - Desktop app for generating 3D models from images using local AI.
* [SkyReels V2](https://github.com/SkyworkAI/SkyReels-V2) ⭐ 7,858 | 🐛 406 | 🌐 Python | 📅 2026-01-29 - Generative model for creating infinite-length AI films.
* [TripoSR](https://github.com/VAST-AI-Research/TripoSR) ⭐ 7,536 | 🐛 109 | 🌐 Python | 📅 2026-06-04 - Fast 3D object reconstruction from a single image using AI.
* [HunyuanVideo 1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) ⭐ 4,627 | 🐛 42 | 🌐 Python | 📅 2026-04-10 - Lightweight video generation model for high-quality output.
* [Helios](https://github.com/PKU-YuanGroup/Helios) ⭐ 2,289 | 🐛 55 | 🌐 Python | 📅 2026-11-01 - Real-time long video generation model for streaming video synthesis.
* [Node Banana](https://github.com/shrimbly/node-banana) ⭐ 1,698 | 🐛 24 | 🌐 TypeScript | 📅 2026-11-07 - Free and open-source node-based generative workflow platform.
* [Short Video Maker](https://github.com/gyoridavid/short-video-maker) ⚠️ Archived - Creates short videos for TikTok, Instagram Reels, and YouTube Shorts using MCP.
* [FlashWorld](https://github.com/imlixinyang/FlashWorld) ⭐ 887 | 🐛 18 | 🌐 Python | 📅 2026-03-24 - High-quality 3D scene generation framework that works within seconds.
* [Realtime Video](https://github.com/krea-ai/realtime-video) ⭐ 604 | 🐛 19 | 🌐 Python | 📅 2025-11-13 - Open-source model for high-quality, realtime AI video generation.
* [RealWonder](https://github.com/liuwei283/RealWonder) ⭐ 235 | 🐛 3 | 🌐 Python | 📅 2026-03-06 - Real-time physical action-conditioned video generation model.
* [EditThinker](https://github.com/appletea233/EditThinker) ⭐ 113 | 🐛 5 | 🌐 Python | 📅 2026-01-18 - Iterative reasoning framework for step-by-step thinking in image editing.
* [Streamo](https://github.com/maifoundations/Streamo) ⭐ 96 | 🐛 10 | 🌐 Python | 📅 2026-11-12 - Streaming video instruction tuning framework for continuous video understanding.
* [Cutalyst](https://github.com/MamtaRajpurohit/Cutalyst) ⭐ 2 | 🐛 0 | 🌐 JavaScript | 📅 2025-09-04 - Automated video editing AI that cuts, syncs, and subtitles videos.

## Developer Tools & Code Assistants

Code editors, coding agents, and development tools.

* [Ponytail](https://github.com/DietrichGebert/ponytail) ⭐ 202,783 | 🐛 372 | 🌐 JavaScript | 📅 2026-11-22 - Agent skill and rules package that steers coding agents toward writing minimal code.
* [CodeGraph](https://github.com/colbymchenry/codegraph) ⭐ 79,347 | 🐛 247 | 🌐 TypeScript | 📅 2026-12-01 - Pre-indexed code knowledge graph that auto-syncs on code changes for multiple AI coding tools.
* [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) ⭐ 71,250 | 🐛 2,871 | 🌐 TypeScript | 📅 2026-12-01 - Batteries-included agent harness for complex codebases.
* [OpenClaude](https://github.com/Twigpine/openclaude) ⭐ 34,616 | 🐛 36 | 🌐 TypeScript | 📅 2026-12-01 - Open-source coding-agent CLI that works with cloud and local model providers, with tools, agents, and MCP support.
* [Open Lovable](https://github.com/firecrawl/open-lovable) ⭐ 28,981 | 🐛 152 | 🌐 TypeScript | 📅 2026-10-09 - Tool for cloning and recreating websites as modern React apps using AI.
* [Dyad](https://github.com/dyad-sh/dyad) ⭐ 22,499 | 🐛 379 | 🌐 TypeScript | 📅 2026-12-01 - Local, open-source AI app builder for power users.
* [DeepCode](https://github.com/HKUDS/DeepCode) ⭐ 16,888 | 🐛 45 | 🌐 Python | 📅 2026-12-01 - Open agentic coding framework for paper-to-code and web development tasks.
* [OpenBot](https://github.com/CopilotKit/OpenBot) ⭐ 14,336 | 🐛 231 | 🌐 TypeScript | 📅 2026-12-01 - Open-source coding agent for VS Code powered by CopilotKit.
* [sandcastle](https://github.com/mattpocock/sandcastle) ⭐ 9,357 | 🐛 162 | 🌐 TypeScript | 📅 2026-12-01 - TypeScript library for orchestrating sandboxed coding agents.
* [ClawX](https://github.com/ValueCell-ai/ClawX) ⭐ 7,581 | 🐛 49 | 🌐 TypeScript | 📅 2026-12-01 - Desktop app providing a graphical interface for OpenClaw AI agents.
* [Emdash](https://github.com/generalaction/emdash) ⭐ 6,330 | 🐛 88 | 🌐 TypeScript | 📅 2026-12-01 - Open-source agentic development environment for running multiple coding agents in parallel.
* [CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) ⭐ 2,683 | 🐛 6 | 🌐 TypeScript | 📅 2026-12-01 - Multi-agent coding orchestration platform for parallel AI-assisted development.
* [Mysti](https://github.com/DeepMyst/Mysti) ⭐ 1,163 | 🐛 4 | 🌐 TypeScript | 📅 2026-12-01 - AI coding dream team of agents for VS Code that debate and synthesize solutions.
* [Clawmetry](https://github.com/vivekchand/clawmetry) ⭐ 440 | 🐛 71 | 🌐 Python | 📅 2026-12-01 - Real-time observability dashboard for OpenClaw AI agents.
* [Persona](https://github.com/runtypelabs/persona) ⭐ 266 | 🐛 10 | 🌐 TypeScript | 📅 2026-11-29 - Toolkit for creating agentic front-end experiences for the web with WebMCP support.

## LLM Infrastructure & Model Serving

Model hosting, fine-tuning, API gateways, and inference optimization.

* [RTK](https://github.com/rtk-ai/rtk) ⭐ 88,418 | 🐛 1,729 | 🌐 Rust | 📅 2026-12-01 - Rust CLI proxy that filters and compresses command output before it reaches the LLM context.
* [Headroom](https://github.com/headroomlabs-ai/headroom) ⭐ 81,255 | 🐛 349 | 🌐 Python | 📅 2026-12-01 - Tool for compressing tool outputs, logs, files, and RAG chunks before they reach the LLM.
* [Unsloth](https://github.com/unslothai/unsloth) ⭐ 80,594 | 🐛 636 | 🌐 Python | 📅 2026-12-01 - Fine-tuning and reinforcement learning framework for LLMs.
* [LiteLLM](https://github.com/BerriAI/litellm) ⭐ 64,265 | 🐛 5,759 | 🌐 Python | 📅 2026-12-01 - Python SDK and proxy server to call 100+ LLM APIs in a unified OpenAI format.
* [freellmapi](https://github.com/tashfeenahmed/freellmapi) ⭐ 61,009 | 🐛 27 | 🌐 TypeScript | 📅 2026-12-01 - OpenAI-compatible proxy that stacks free tiers of 28 LLM providers behind a single endpoint with smart routing and failover.
* [LocalAI](https://github.com/mudler/LocalAI) ⭐ 50,644 | 🐛 112 | 🌐 Go | 📅 2026-12-01 - Self-hosted, local-first open-source alternative to OpenAI and Claude APIs.
* [LLMFit](https://github.com/AlexsJones/llmfit) ⭐ 39,526 | 🐛 66 | 🌐 Rust | 📅 2026-12-01 - Tool for discovering hundreds of models across providers to find what runs on your hardware.
* [PowerInfer](https://github.com/Tiiny-AI/PowerInfer) ⭐ 9,902 | 🐛 135 | 🌐 C++ | 📅 2026-05-11 - High-speed LLM serving for local deployment with CPU/GPU heterogeneous inference.

## Security & Offensive AI

Penetration testing, red teaming, vulnerability scanning, and security tools.

* [Strix](https://github.com/usestrix/strix) ⭐ 78,572 | 🐛 686 | 🌐 Python | 📅 2026-12-01 - Open-source AI tool for finding and fixing application vulnerabilities.
* [Shannon](https://github.com/KeygraphHQ/shannon) ⭐ 52,551 | 🐛 27 | 🌐 TypeScript | 📅 2026-11-25 - Autonomous AI pentester for web applications and APIs that analyzes source code and executes exploits.
* [Pentagi](https://github.com/vxcontrol/pentagi) ⭐ 35,404 | 🐛 85 | 🌐 Go | 📅 2026-11-13 - Fully autonomous AI agents system for complex penetration testing tasks end-to-end.
* [SkillSpector](https://github.com/NVIDIA/SkillSpector) ⭐ 28,414 | 🐛 191 | 🌐 Python | 📅 2026-11-29 - Security scanner for AI agent skills that detects vulnerabilities and malicious patterns.
* [OneCLI](https://github.com/onecli/onecli) ⭐ 3,662 | 🐛 199 | 🌐 TypeScript | 📅 2026-11-09 - Open-source credential vault for AI agents that injects API keys transparently.
* [RedAMon](https://github.com/samugit83/redamon) ⭐ 3,560 | 🐛 3 | 🌐 Python | 📅 2026-11-29 - AI-powered agentic red team framework for offensive security operations from recon to post-exploitation.
* [Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) ⭐ 3,359 | 🐛 20 | 🌐 Go | 📅 2026-11-23 - Autonomous penetration testing using a swarm of AI agents with specialized roles.
* [Azazel](https://github.com/beelzebub-labs/azazel) ⭐ 111 | 🐛 3 | 🌐 C | 📅 2026-11-30 - eBPF-powered observer for containerized runtimes, built for malware analysis and AI monitoring.

## Data, Memory & Knowledge

OCR, knowledge graphs, memory systems, and data infrastructure.

* [Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) ⭐ 95,087 | 🐛 385 | 🌐 TypeScript | 📅 2026-11-25 - Turns codebases into interactive knowledge graphs for AI agents to explore, search, and query.
* [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) ⭐ 93,570 | 🐛 301 | 🌐 Python | 📅 2026-09-16 - Comprehensive OCR toolkit supporting 100+ languages and complex layouts.
* [Docling](https://github.com/docling-project/docling) ⭐ 71,277 | 🐛 1,154 | 🌐 Python | 📅 2026-12-01 - Tool for converting various document formats into AI-ready structured data.
* [Pathway](https://github.com/pathwaycom/pathway) ⭐ 61,934 | 🐛 39 | 🌐 Python | 📅 2026-12-01 - Python ETL framework for real-time analytics, stream processing, and RAG.
* [Graphiti](https://github.com/getzep/graphiti) ⭐ 33,224 | 🐛 578 | 🌐 Python | 📅 2026-12-01 - Tool for building real-time knowledge graphs to power AI agent memory.
* [OLMocr](https://github.com/allenai/olmocr) ⭐ 19,871 | 🐛 94 | 🌐 Python | 📅 2026-03-25 - Toolkit for linearizing PDFs to prepare datasets for LLM training.
* [Memori](https://github.com/MemoriLabs/Memori) ⭐ 17,858 | 🐛 62 | 🌐 Python | 📅 2026-10-03 - SQL-native memory layer for LLMs, AI agents, and multi-agent systems.
* [memU](https://github.com/NevaMind-AI/memU) ⭐ 14,647 | 🐛 130 | 🌐 Python | 📅 2026-12-01 - Memory system designed for 24/7 proactive agents.
* [Chandra](https://github.com/datalab-to/chandra) ⭐ 12,787 | 🐛 10 | 🌐 Python | 📅 2026-11-16 - Specialized OCR model for parsing complex tables, forms, and handwriting.
* [MemOS](https://github.com/MemTensor/MemOS) ⭐ 12,552 | 🐛 111 | 🌐 TypeScript | 📅 2026-12-01 - AI memory operating system for persistent skill storage in agent systems.
* [FalkorDB](https://github.com/FalkorDB/FalkorDB) ⭐ 10,575 | 🐛 898 | 🌐 Rust | 📅 2026-12-01 - Fast graph database using GraphBLAS for GraphRAG and knowledge graphs for LLMs.
* [Dolphin](https://github.com/bytedance/Dolphin) ⭐ 9,064 | 🐛 78 | 🌐 Python | 📅 2026-03-25 - Document image parsing framework using heterogeneous anchor prompting.
* [OpenMed](https://github.com/maziyarpanahi/openmed) ⭐ 5,872 | 🐛 1,271 | 🌐 Python | 📅 2026-11-30 - Local-first clinical NLP toolkit for medical entity recognition and HIPAA PII de-identification that runs entirely on-device.
* [PageLM](https://github.com/CaviraOSS/PageLM) ⭐ 2,077 | 🐛 7 | 🌐 TypeScript | 📅 2026-11-15 - Community-driven education platform for transforming study materials into interactive resources.
* [Unbody](https://github.com/unbody-io/unbody) ⭐ 524 | 🐛 3 | 🌐 TypeScript | 📅 2026-04-14 - Modular, open-source backend for building AI-native software designed for knowledge.
* [Myriade](https://github.com/myriade-ai/myriade) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-12-01 - AI-native data platform for exploring and transforming data warehouses.

## Datasets & Benchmarks

Open datasets, evaluation benchmarks, and reference collections for agent systems.

* [System Prompts and Models of AI Tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) ⭐ 144,953 | 🐛 161 | 📅 2026-10-12 - Collection of system prompts and models for various AI tools.
* [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) ⭐ 27,515 | 🐛 29 | 🌐 TypeScript | 📅 2025-09-21 - Principles for building LLM-powered software that is production-ready.
* [Open LLMs](https://github.com/eugeneyan/open-llms) ⭐ 12,885 | 🐛 12 | 📅 2025-02-13 - Curated list of open LLMs available for commercial and research use.
* [Harness Engineering](https://github.com/lopopolo/harness-engineering) ⭐ 2,776 | 🐛 1 | 🌐 Python | 📅 2026-07-18 - Field guide and anthology on harness engineering: improving agent output by curating the context, tools, and environment around a model.

## Productivity & Personal Assistants

Chat interfaces, personal AI assistants, and productivity tools.

* [OpenClaw](https://github.com/openclaw/openclaw) ⭐ 395,518 | 🐛 9,604 | 🌐 TypeScript | 📅 2026-12-01 - Personal AI assistant that runs on any OS and any platform.
* [Open WebUI](https://github.com/open-webui/open-webui) ⭐ 159,974 | 🐛 235 | 🌐 Svelte | 📅 2026-12-01 - Self-hosted web interface for interacting with various LLMs.
* [Airi](https://github.com/moeru-ai/airi) ⭐ 51,966 | 🐛 310 | 🌐 TypeScript | 📅 2026-12-01 - Self-hosted AI companion and VTuber platform with voice chat and real-time interaction.
* [LibreChat](https://github.com/danny-avila/LibreChat) ⭐ 47,730 | 🐛 1,106 | 🌐 TypeScript | 📅 2026-12-01 - Enhanced ChatGPT clone with Agents, MCP, multi-model support, and enterprise features.
* [Jan](https://github.com/janhq/jan) ⭐ 46,322 | 🐛 581 | 🌐 Rust | 📅 2026-11-23 - Open-source alternative to ChatGPT that runs offline on your machine.
* [Khoj](https://github.com/khoj-ai/khoj) ⭐ 38,315 | 🐛 181 | 🌐 Python | 📅 2026-08-02 - AI second brain for searching documents, the web, and building custom agents.
* [Eigent](https://github.com/eigent-ai/eigent) ⭐ 15,945 | 🐛 264 | 🌐 TypeScript | 📅 2026-12-01 - Open-source coworker desktop application for individual productivity.
* [Omi](https://github.com/BasedHardware/omi) ⭐ 14,070 | 🐛 1,486 | 🌐 Python | 📅 2026-12-01 - AI wearable device for real-time transcription and speech processing.
* [Chat UI](https://github.com/huggingface/chat-ui) ⭐ 11,070 | 🐛 338 | 🌐 TypeScript | 📅 2026-11-30 - Open source codebase powering Hugging Face Chat with multi-model support.
* [Rakazo](https://github.com/elie222/rakazo) ⭐ 10,636 | 🐛 513 | 🌐 TypeScript | 📅 2026-12-01 - Self-hostable platform for running persistent AI teammates with memory, routines, voice mode, and browser, terminal, and desktop access across web, desktop, and mobile apps.
* [Feynman](https://github.com/Companion-Inc/feynman) ⭐ 10,162 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-01 - CLI research agent for literature review, deep research, paper critique, and replication planning with citation tracking.
* [Agentic Inbox](https://github.com/cloudflare/agentic-inbox) ⭐ 8,890 | 🐛 66 | 🌐 TypeScript | 📅 2026-04-23 - Self-hosted email client with an AI agent, running on Cloudflare Workers.
* [ClaraVerse](https://github.com/claraverse-space/ClaraVerse) ⭐ 3,896 | 🐛 10 | 🌐 TypeScript | 📅 2026-08-03 - Open-source multimodal AI platform with local LLM, voice, vision, and code execution.
* [Ovi](https://github.com/character-ai/Ovi) ⭐ 1,763 | 🐛 46 | 🌐 Python | 📅 2025-11-15 - Experimental AI character interaction tool from the Character.ai team.
* [Newelle](https://github.com/qwersyk/Newelle) ⭐ 1,509 | 🐛 19 | 🌐 Python | 📅 2026-11-27 - Virtual assistant application for desktop environments.
* [Osaurus](https://github.com/dinoki-ai/osaurus) ⭐ 40 | 🐛 1 | 🌐 HTML | 📅 2026-02-24 - AI edge infrastructure for macOS that runs local or cloud models with MCP tool sharing.

## MCP & Tool Integration

Model Context Protocol servers, tool integrations, and API connectivity.

* [JSON Render](https://github.com/vercel-labs/json-render) ⭐ 19,932 | 🐛 142 | 🌐 TypeScript | 📅 2026-11-23 - Tool for dynamically rendering AI-generated JSON data into user interfaces.
* [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) ⭐ 18,077 | 🐛 255 | 🌐 Go | 📅 2026-12-01 - General-purpose sandbox platform for AI applications with multi-language SDKs.
* [Claude Context](https://github.com/zilliztech/claude-context) ⭐ 12,748 | 🐛 147 | 🌐 TypeScript | 📅 2026-11-24 - Code search MCP that makes entire codebases accessible to AI agents.
* [Klavis](https://github.com/Klavis-AI/klavis) ⚠️ Archived - MCP integration platform for reliable tool use by AI agents at scale.
* [Monid](https://github.com/monid-ai/monid) ⭐ 5,804 | 🐛 237 | 🌐 TypeScript | 📅 2026-11-30 - Unified gateway giving agents access to 2,000+ tools across multiple providers, with endpoint discovery and per-call metering.
* [Metorial](https://github.com/metorial/metorial) ⭐ 3,380 | 🐛 13 | 🌐 TypeScript | 📅 2026-11-28 - Platform for connecting any AI model to 600+ integrations via MCP.
* [Interactive MCP](https://github.com/ttommyth/interactive-mcp) ⭐ 351 | 🐛 10 | 🌐 TypeScript | 📅 2025-11-20 - Local, cross-platform MCP server for human-in-the-loop interaction with AI agents.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## Footnotes

* For a table view of this list with star counts, see [TABLE\_VIEW.md](TABLE_VIEW.md).

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-01._
