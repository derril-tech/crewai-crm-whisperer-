# # 🎯 CRM Whisperer
**Powered by CrewAI + OpenAI**

🌐 **[View Live Application](https://crewai-crm-whisperer.vercel.app/)**

> **Walk into every sales call knowing the account already.** Enter a company name and LinkedIn URL, and get a research-backed briefing with stakeholder maps, discovery agendas, and strategic talking points—in under a minute. ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi--Agent-purple.svg)](https://crewai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

CRM Whisperer is an intelligent sales call preparation platform that uses a **multi-agent CrewAI workflow** to:

1. **🔍 Research** — Gather comprehensive company intelligence from web sources using GPT-4.1
2. **📊 Strategize** — Identify opportunities, risks, and strategic angles for engagement
3. **✍️ Brief** — Create a polished, call-ready briefing with discovery agendas and stakeholder maps

All in a single, beautiful interface with smooth animations and no page reloads.

---

## 🎯 Core Features

### 🤖 **AI-Powered Research Crew**
- **Three Specialized Agents** — Researcher, Strategist, and Writer work in sequence
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, personalized analysis
- **Live Web Search** — SerpAPI integration for real-time company intelligence
- **Multi-Language Support** — Generate briefings in 8+ languages

### 📋 **Comprehensive Briefings**
- **Executive Summary** — 2-3 sentence overview of the company and opportunity
- **Opportunity Analysis** — 3-5 specific opportunities with context and evidence
- **Risk Assessment** — Potential challenges with mitigation strategies
- **Discovery Agenda** — 5-7 prioritized questions with rationale
- **Stakeholder Map** — Key decision-makers and their concerns

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions, no reloads
- **Dark/Light Mode** — Beautiful theme with system preference support
- **Mobile-First** — Responsive design with 44px+ touch targets
- **Glass Morphism** — Modern visual effects and micro-animations
- **Real-Time Progress** — Animated agent pipeline showing each stage

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 📋 **Call Briefings** | Structured, actionable account summaries |
| 📊 **Tabbed Interface** | Summary, Org Map, Agenda, Notes views |
| 🔊 **Voice Narration** | Listen to briefings with Web Speech API |
| 📅 **Calendar Integration** | Track upcoming calls and prep status |
| ⚙️ **Agent Configuration** | Customize research depth, tone, and focus |
| 🌍 **Multi-Language** | Briefings in English, Spanish, French, German, and more |
| 🔗 **CRM Connections** | Connect Salesforce, HubSpot, Pipedrive (simulated) |
| 📥 **Export Options** | PDF, Markdown, JSON, and email |
| 📋 **Copy to Clipboard** | Quick sharing with toast notifications |
| 📜 **Briefing History** | Access and compare past briefings |
| ⌨️ **Keyboard Shortcuts** | Power user productivity features |
| 🔄 **Batch Processing** | Process multiple companies at once |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **Radix UI** | Accessible primitives |
| **Lucide Icons** | Modern icon set |
| **jsPDF** | Client-side PDF generation |
| **Sonner** | Toast notifications |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **CrewAI** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1** | Intelligent research & writing |
| **Pydantic v2** | Data validation |
| **SSE Streaming** | Real-time progress updates |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & caching |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **SerpAPI** | Real-time web search |
| **OpenAI** | GPT-4.1-mini for agents |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT                               │
│       Company Name + LinkedIn URL + Notes (optional)        │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   CREWAI WORKFLOW                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Researcher  │  │  Strategist  │  │    Writer    │      │
│  │    Agent     │──▶│    Agent     │──▶│    Agent     │      │
│  │   (GPT-4.1)  │  │   (GPT-4.1)  │  │   (GPT-4.1)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                                                   │
│         ▼                                                   │
│  ┌──────────────┐                                          │
│  │  Web Search  │  ← Real-time company intelligence        │
│  │   (SerpAPI)  │                                          │
│  └──────────────┘                                          │
└─────────────────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│  • Executive Summary (company + opportunity overview)       │
│  • Company Overview (size, industry, recent news)           │
│  • Opportunities (3-5 specific with evidence)               │
│  • Risks (2-4 with mitigation approaches)                   │
│  • Discovery Agenda (5-7 prioritized questions)             │
│  • Stakeholder Map (roles + concerns)                       │
│  • Strategic Angles (positioning + talking points)          │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Enter Company Name** — e.g., "Stripe", "Notion", "Figma"
2. **Add LinkedIn/Website URL** — Optional but improves research quality
3. **Configure Options** — Language, research depth, tone (via Settings)
4. **Run CrewAI** — Watch the agents work through the pipeline
5. **Explore Briefing** — Use tabs to navigate Summary, Org Map, Agenda, Notes

### Understanding Your Briefing

| Section | What It Shows |
|---------|---------------|
| **Executive Summary** | 2-3 sentence overview of company and opportunity |
| **Company Overview** | Key facts, recent news, market position |
| **Opportunities** | 3-5 specific opportunities with evidence |
| **Risks** | 2-4 risks with mitigation approaches |
| **Discovery Agenda** | 5-7 prioritized questions with context |
| **Stakeholder Map** | Key roles and what they care about |
| **Strategic Angles** | Positioning and talking points |

### Pro Tips

- 💡 **Add LinkedIn URLs** for better stakeholder intelligence
- 💡 **Use Notes** to focus research (e.g., "focus on security concerns")
- 💡 **Try Deep Mode** for exhaustive research on important accounts
- 💡 **Use Batch Mode** to prep multiple calls at once
- 💡 **Export as PDF** for offline review before calls
- 💡 **Use Keyboard Shortcuts** (`Ctrl+K` to view all)

---


## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes with cyan accents
- 🖥️ **System** — Follows OS preference automatically

### Research Options
| Option | Values | Description |
|--------|--------|-------------|
| **Language** | English, Spanish, French, German, etc. | Briefing output language |
| **Depth** | Shallow, Standard, Deep | Research thoroughness |
| **Tone** | Professional, Casual, Formal | Writing style |
| **Competitors** | On/Off | Include competitive analysis |
| **Pricing** | On/Off | Include pricing context |

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Research Time | ~20-40 seconds |
| Frontend Bundle | ~150 kB gzipped |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes |
| Touch Targets | 44px+ (WCAG compliant) |

---

## 🛡️ Security

- ✅ No company data stored permanently (ephemeral processing)
- ✅ API rate limiting ready (Redis-based)
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation
- ✅ Safe area support for mobile devices

---

## 🔧 Advanced Features

### Keyboard Shortcuts
| Shortcut | Action |
|----------|--------|
| `Ctrl/⌘ + K` | Open shortcuts help |
| `Ctrl/⌘ + H` | Open history |
| `Ctrl/⌘ + ,` | Open settings |
| `Ctrl/⌘ + Enter` | Run CrewAI |
| `Ctrl/⌘ + B` | Toggle batch mode |
| `1-4` | Switch briefing tabs |
| `Escape` | Close dialogs / Stop speech |

### Batch Processing
Process 2-10 companies in sequence with individual progress tracking. All briefings are automatically saved to history.

### Voice Narration
Listen to briefings hands-free using Web Speech API. Supports multiple languages based on briefing language selection.

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — CrewAI multi-agent orchestration, OpenAI GPT-4 prompt engineering
- ⚛️ **Modern React** — Next.js 16, React 19.2, Server Components, App Router
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic, SSE streaming
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility, glass morphism
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 🔧 **DevOps** — CI/CD, environment management, production deployment

---

## 🙏 Acknowledgments

- **[CrewAI](https://crewai.com/)** — Multi-agent AI orchestration
- **[OpenAI](https://openai.com/)** — GPT-4.1 API
- **[SerpAPI](https://serpapi.com/)** — Web search integration
- **[Supabase](https://supabase.com/)** — Database & auth
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful components
- **[Radix UI](https://radix-ui.com/)** — Accessible primitives

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**⭐ Star this repo if you find it useful!**

[Live Demo](https://crewai-crm-whisperer.vercel.app/)
Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
