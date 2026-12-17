# funwithagents 🤖

**Open-source building blocks for agents that interact with people, on a computer or in a robot's body.**

At the core, [**wica-framework**](https://github.com/funwithagents/wica-framework) is a generic agent brain with multimodal inputs and outputs: any perception can flow in, and any capability can be exposed as an action. [**wica-interaction**](https://github.com/funwithagents/wica-interaction) gives that agent **capabilities** (hearing, a voice, hand signs, a robot's emotions, the people in front of it) and an **embodiment**, the body it is in (your computer, a Reachy Mini, a NAO or a Pepper), all chosen in one config file. The agent stays the same whichever body it is in. Around them, engines and bridges do the groundwork: speech recognition, streaming TTS, vision and the robots' APIs.

![A Reachy Mini telling a story stops when a hand is raised, then reads a number shown with fingers](https://raw.githubusercontent.com/funwithagents/.github/main/profile/demo.gif)

▶️ [Watch the full 2-minute demo on YouTube](https://www.youtube.com/watch?v=nxuDLT6y4A8)

## How the pieces fit

![How the pieces fit: the interaction layer (wica-interaction) gives the agent capabilities and an embodiment; it is built on the agentic framework (wica-framework: World, Inputs, Commands, Agent); the capabilities are hearing on asr-engine, speech on tts-engine, hand signs on vision-modules; the embodiments are the computer, the Reachy Mini on reachy-mini-bridge, NAO and Pepper on naoqi-bridge](https://raw.githubusercontent.com/funwithagents/.github/main/profile/architecture.png)

A **capability** is one thing the agent can perceive or do, with the instructions that teach the agent how to use it. An **embodiment** is the body the agent is in: it brings its hardware (microphone, speaker, camera, motors) and what only it can do, like a robot's emotions. An app can add its own: a game is one more capability.

Every block works on its own, and most ship an **MCP server** so you can plug them straight into an agent.

## Projects

### 🧠 Agentic framework & interaction
| Repo | What it does |
|---|---|
| [**wica-framework**](https://github.com/funwithagents/wica-framework) | Agent framework for multimodal, embodied interaction: a state-first World, reactive Inputs, cancellable Commands, provider-agnostic LLM loop (Anthropic, OpenAI, Gemini, Mistral, HF). |
| [**wica-interaction**](https://github.com/funwithagents/wica-interaction) | Gives a WICA agent capabilities and an embodiment, from one config file: a voice assistant on your computer, or a Reachy Mini, a NAO or a Pepper that listens, talks, sees hand signs and the people around it, and plays emotions. Also a library to build your own interaction app, and it can run a speech-to-speech agent (OpenAI Realtime protocol) in place of WICA's own. |

### 🎮 Apps
| Repo | What it does |
|---|---|
| [**pictionagent**](https://github.com/funwithagents/pictionagent) | A draw-and-guess game hosted by an AI agent: typed, spoken, or with a Reachy Mini as the host. The game is one more capability, added on top of wica-interaction's embodiments. |

### 🎙️ Senses & voice
| Repo | What it does |
|---|---|
| [**asr-engine**](https://github.com/funwithagents/asr-engine) | Async, real-time speech recognition with pluggable providers, segmentation and an optional MCP server. |
| [**tts-engine**](https://github.com/funwithagents/tts-engine) | Streaming text-to-speech: speak an LLM's answer while it's still being generated. Cloud (ElevenLabs, OpenAI, Gemini, Cartesia…) and local (Kokoro, Piper, Qwen3-TTS…) providers. |
| [**vision-modules**](https://github.com/funwithagents/vision-modules) | Composable perception over a live video stream: hand detection, gesture recognition, faces. |

### 🤖 Reachy Mini
| Repo | What it does |
|---|---|
| [**reachy-mini-bridge**](https://github.com/funwithagents/reachy-mini-bridge) | One async API for Reachy Mini: emotions, speech, face tracking, camera, mic. Same code on the robot, MuJoCo or an offline fake. |
| [**reachy-mini-lite-to-wireless-pi-setup**](https://github.com/funwithagents/reachy-mini-lite-to-wireless-pi-setup) | Turn a Reachy Mini Lite into a wireless robot with a Raspberry Pi — one-shot SD card setup. |

### 🤖 NAO toolkit
| Repo | What it does |
|---|---|
| [**naoqi-bridge**](https://github.com/funwithagents/naoqi-bridge) | Intent-level async API for NAO/Pepper, with MCP and WebSocket servers for agents and apps. |
| [**naoqi-sim**](https://github.com/funwithagents/naoqi-sim) | A NAO or a Pepper in a box: NAOqi 2.1 / 2.5 / 2.8 running in Docker, so you can develop without a robot. |
| [**naoqi-viewer**](https://github.com/funwithagents/naoqi-viewer) | Live 3D MuJoCo mirror of any NAOqi robot, and naoqi-sim's simulated world. |
| [**nao-unity**](https://github.com/funwithagents/nao-unity) | Unity scripts and a 3D NAO model to drive and visualize a NAO in real time. |
| [**naoqi-meshes**](https://github.com/funwithagents/naoqi-meshes) | NAO meshes converted for MuJoCo, license-gated for naoqi-viewer. |
| [**naoqi-apps**](https://github.com/funwithagents/naoqi-apps) | Practical apps for NAOqi robots, installed as ordinary robot packages. First one, in progress: a menu of the robot's apps on Pepper's tablet. |

### 🧰 Tooling
| Repo | What it does |
|---|---|
| [**app-setup**](https://github.com/funwithagents/app-setup) | The setup side of an app built from configurable libraries: pick a module, edit its config in a form, install what it needs and set its keys, without editing JSON by hand. |

### 🔧 Maintained forks
| Repo | What it does |
|---|---|
| [**libqi**](https://github.com/funwithagents/libqi) | NAOqi core framework (C++), the foundation the NAO toolkit talks to. |
| [**libqi-python**](https://github.com/funwithagents/libqi-python) | qi SDK Python bindings, with prebuilt wheels for macOS arm64, Linux x86_64 and Windows. |
| [**cozmo-python-sdk**](https://github.com/funwithagents/cozmo-python-sdk) | Anki Cozmo Python SDK, kept usable for Cozmo projects. |

## Where this is going

Today the body and the capabilities are set by the config file when the app starts. The work in progress in wica-interaction is to change them while the agent runs:

- **Capabilities turned on and off on request**, by the person or by the agent itself, so the agent's context holds only what it is using.
- **The agent changing body in one conversation**: "move to the robot", then "come back to the computer", with its memory intact.
- **Later, capabilities and bodies installed like apps**, each in its own environment.

## Get involved

⭐ Star what's useful to you
🐛 Open an issue if you try it on a robot we haven't tested (wireless Reachy Mini, NAO v6, Pepper…)
💬 Ideas and PRs welcome.

<sub>Unofficial projects, not affiliated with Aldebaran or Pollen Robotics.</sub>
