# 🎮 Vibe Code Arena - Project Plan

> A collaborative web platform where users modify a shared web app/game using AI-powered prompts in real-time.

---

## 📋 Table of Contents

1. [Vision & Overview](#vision--overview)
2. [Core Concepts](#core-concepts)
3. [Technical Architecture](#technical-architecture)
4. [MVP Scope (Phase 1)](#mvp-scope-phase-1)
5. [Feature Roadmap](#feature-roadmap)
6. [Technical Stack](#technical-stack)
7. [Data Models](#data-models)
8. [API Design](#api-design)
9. [Security Considerations](#security-considerations)
10. [Success Metrics](#success-metrics)

---

## 🎯 Vision & Overview

**Vibe Code Arena** is an online collaborative platform where multiple users simultaneously interact with and modify a shared web application using natural language prompts. Think of it as a "multiplayer code editor" where AI agents execute user intentions in real-time.

### Core Value Proposition

- **Democratize Creation**: Anyone can create/modify apps without coding knowledge
- **Collaborative Chaos**: Watch as multiple users shape (or break) applications together
- **Emergent Creativity**: See what emerges when multiple creative minds work on the same canvas
- **Learn by Doing**: Observe AI-generated code and learn development patterns

---

## 🧠 Core Concepts

### The Arena

A shared sandbox environment where the current state of the web application lives. All users see and interact with the same instance.

### Prompts as Actions

Users submit natural language prompts like:
- "Add a bouncing ball animation"
- "Change the background to a starry night sky"
- "Add a click counter in the corner"
- "Remove all buttons"

### AI Agent

A Cursor-like agent that:
1. Interprets user prompts
2. Generates/modifies code (HTML, CSS, JS)
3. Applies changes to the shared sandbox
4. Broadcasts updates to all connected users

### Versions (Snapshots)

Significant moments captured for posterity:
- Community-voted "hall of fame" versions
- Auto-saved checkpoints
- User-bookmarked states

---

## 🏗️ Technical Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                           FRONTEND                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │
│  │   Prompt    │  │   Sandbox   │  │   Version   │                 │
│  │   Input     │  │   Viewer    │  │   Gallery   │                 │
│  │   Panel     │  │  (iframe)   │  │             │                 │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                 │
│         │                │                │                         │
│         └────────────────┼────────────────┘                         │
│                          │                                          │
│                    WebSocket Connection                             │
└──────────────────────────┼──────────────────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────────────┐
│                          │        BACKEND                           │
│                    ┌─────▼─────┐                                    │
│                    │  Gateway  │                                    │
│                    │  Server   │                                    │
│                    └─────┬─────┘                                    │
│                          │                                          │
│         ┌────────────────┼────────────────┐                         │
│         │                │                │                         │
│   ┌─────▼─────┐    ┌─────▼─────┐    ┌─────▼─────┐                  │
│   │  Prompt   │    │   State   │    │  Version  │                  │
│   │  Queue    │    │  Manager  │    │  Store    │                  │
│   └─────┬─────┘    └─────┬─────┘    └───────────┘                  │
│         │                │                                          │
│   ┌─────▼─────┐    ┌─────▼─────┐                                   │
│   │    AI     │    │  Sandbox  │                                   │
│   │  Agent    │    │  Runtime  │                                   │
│   └───────────┘    └───────────┘                                   │
└─────────────────────────────────────────────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────────────┐
│                     STORAGE                                         │
│   ┌───────────┐    ┌───────────┐    ┌───────────┐                  │
│   │  Redis    │    │ PostgreSQL│    │   S3/R2   │                  │
│   │  (Queue)  │    │ (Versions)│    │ (Assets)  │                  │
│   └───────────┘    └───────────┘    └───────────┘                  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 MVP Scope (Phase 1)

### Goal
A working prototype where multiple users can submit prompts and see an iframe sandbox update in real-time.

### MVP Features

#### 1. **Sandbox Viewer**
- [ ] Single shared iframe sandbox
- [ ] Real-time updates via WebSocket
- [ ] Basic HTML/CSS/JS rendering
- [ ] Sandbox isolation (security)

#### 2. **Prompt System**
- [ ] Text input for prompts
- [ ] Prompt queue (FIFO processing)
- [ ] Visual feedback on prompt status (pending → processing → applied)
- [ ] Prompt history log (visible to all users)

#### 3. **AI Agent Integration**
- [ ] OpenAI/Anthropic API integration
- [ ] Code generation from prompts
- [ ] Code diff/patch application
- [ ] Error handling & recovery

#### 4. **Real-time Sync**
- [ ] WebSocket server for live updates
- [ ] Broadcast state changes to all clients
- [ ] User presence indicators
- [ ] Connection status handling

#### 5. **Basic UI**
- [ ] Split-panel layout (prompt input | sandbox | history)
- [ ] Dark/light theme
- [ ] Responsive design
- [ ] User count display

### MVP Non-Goals (Deferred)
- User authentication
- Voting system
- Version persistence/gallery
- Database connectors
- Custom domains
- Multiple arenas/rooms

---

## 🗺️ Feature Roadmap

### Phase 2: Persistence & Identity
- [ ] User authentication (OAuth: GitHub, Google)
- [ ] Version snapshots with metadata
- [ ] Version gallery (browse past creations)
- [ ] Personal prompt history
- [ ] User profiles

### Phase 3: Community & Voting
- [ ] Upvote/downvote versions
- [ ] "Hall of Fame" for top-voted creations
- [ ] Comments on versions
- [ ] Share links for specific versions
- [ ] Leaderboard for contributors

### Phase 4: Enhanced Sandbox
- [ ] NPM package support (bundler integration)
- [ ] Asset uploads (images, fonts)
- [ ] External API access (with allowlist)
- [ ] Multiple file support (project structure)
- [ ] Code editor view (optional)

### Phase 5: Advanced Features
- [ ] Database connector (SQLite in-browser / Supabase)
- [ ] Persistent state across sessions
- [ ] Multiple arena rooms (themed/topic-based)
- [ ] Private arenas
- [ ] AI agent customization
- [ ] Collaboration roles (admin, moderator, viewer)

### Phase 6: Gamification
- [ ] Challenges/competitions
- [ ] Timed arena sessions
- [ ] Achievement badges
- [ ] XP/leveling system
- [ ] Streaks and rewards

---

## 🛠️ Technical Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **React 18+** | UI framework |
| **Vite** | Build tool & dev server |
| **TypeScript** | Type safety |
| **Tailwind CSS** | Styling |
| **NextUI** | Component library |
| **Zustand** | State management |
| **Socket.io-client** | Real-time communication |
| **Monaco Editor** | Code viewing (optional) |

### Backend
| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime |
| **Fastify/Express** | HTTP server |
| **Socket.io** | WebSocket server |
| **BullMQ** | Prompt queue management |
| **Redis** | Queue backend & caching |
| **PostgreSQL** | Persistent storage |

### AI/LLM
| Technology | Purpose |
|------------|---------|
| **OpenAI API** | Primary code generation |
| **Anthropic Claude** | Alternative/backup |
| **LangChain** | Agent orchestration (optional) |

### Infrastructure
| Technology | Purpose |
|------------|---------|
| **Docker** | Containerization |
| **Vercel/Railway** | Deployment |
| **Cloudflare R2** | Asset storage |
| **Upstash Redis** | Serverless Redis |

---

## 📊 Data Models

### Prompt
```typescript
interface Prompt {
  id: string
  userId: string | null  // null for anonymous
  content: string
  status: 'pending' | 'processing' | 'applied' | 'failed'
  createdAt: Date
  processedAt: Date | null
  error: string | null
  codeChanges: CodeChange[]
}
```

### CodeChange
```typescript
interface CodeChange {
  id: string
  promptId: string
  type: 'html' | 'css' | 'js'
  operation: 'create' | 'update' | 'delete'
  content: string
  appliedAt: Date
}
```

### Version
```typescript
interface Version {
  id: string
  name: string
  description: string | null
  htmlContent: string
  cssContent: string
  jsContent: string
  createdAt: Date
  createdBy: string | null
  votes: number
  isBookmarked: boolean
  thumbnail: string | null
}
```

### User (Phase 2+)
```typescript
interface User {
  id: string
  email: string
  displayName: string
  avatarUrl: string | null
  provider: 'github' | 'google'
  createdAt: Date
  promptCount: number
  versionsCreated: number
}
```

---

## 🔌 API Design

### REST Endpoints

```
GET    /api/health              # Health check
GET    /api/state               # Current sandbox state
POST   /api/prompts             # Submit a new prompt
GET    /api/prompts             # List recent prompts
GET    /api/versions            # List saved versions
POST   /api/versions            # Save current state as version
GET    /api/versions/:id        # Get specific version
DELETE /api/versions/:id        # Delete version (admin)
```

### WebSocket Events

```
# Client → Server
prompt:submit      # Submit a new prompt
version:save       # Save current as version

# Server → Client
state:update       # Sandbox state changed
prompt:status      # Prompt status update
prompt:new         # New prompt received
users:count        # Connected user count
error              # Error occurred
```

---

## 🔒 Security Considerations

### Sandbox Isolation
- **iframe sandbox** attributes: `allow-scripts` only (no `allow-same-origin`)
- Content Security Policy (CSP) headers
- No access to parent window
- No external network requests (MVP)

### Prompt Sanitization
- Rate limiting per IP/user
- Content filtering (no malicious prompts)
- Code output validation
- Maximum code size limits

### Infrastructure
- HTTPS everywhere
- WebSocket authentication (Phase 2)
- API rate limiting
- DDoS protection (Cloudflare)

### Future Considerations
- Sandboxed database access
- Allowlisted external APIs
- Code execution timeouts
- Resource usage limits (CPU, memory)

---

## 📈 Success Metrics

### MVP Success Criteria
- [ ] 10+ concurrent users without issues
- [ ] <3 second prompt processing time
- [ ] 99% uptime during testing
- [ ] Positive initial user feedback

### Growth Metrics (Post-MVP)
- Daily Active Users (DAU)
- Prompts per session
- Session duration
- Versions saved
- Return user rate
- Social shares

---

## 📁 Suggested Project Structure

```
vibecoderarena/
├── apps/
│   ├── web/                    # Frontend React app
│   │   ├── src/
│   │   │   ├── components/
│   │   │   │   ├── prompt-input/
│   │   │   │   ├── sandbox-viewer/
│   │   │   │   ├── prompt-history/
│   │   │   │   ├── version-gallery/
│   │   │   │   └── ui/
│   │   │   ├── hooks/
│   │   │   ├── stores/
│   │   │   ├── lib/
│   │   │   ├── types/
│   │   │   └── App.tsx
│   │   └── package.json
│   │
│   └── server/                 # Backend Node.js app
│       ├── src/
│       │   ├── routes/
│       │   ├── services/
│       │   │   ├── ai-agent/
│       │   │   ├── sandbox/
│       │   │   └── queue/
│       │   ├── websocket/
│       │   ├── db/
│       │   └── index.ts
│       └── package.json
│
├── packages/
│   └── shared/                 # Shared types & utilities
│       ├── src/
│       │   ├── types/
│       │   └── utils/
│       └── package.json
│
├── docker-compose.yml
├── turbo.json                  # Turborepo config
├── package.json                # Root package.json
└── README.md
```

---

## 🏃 Getting Started (MVP Development)

### Week 1: Foundation
1. Set up monorepo structure (Turborepo)
2. Initialize React frontend with Vite
3. Initialize Node.js backend
4. Set up WebSocket communication
5. Create basic UI layout

### Week 2: Core Features
1. Implement iframe sandbox
2. Build prompt input system
3. Integrate AI API for code generation
4. Implement real-time state sync
5. Build prompt history view

### Week 3: Polish & Deploy
1. Error handling & edge cases
2. UI/UX improvements
3. Performance optimization
4. Deployment setup
5. Testing with real users

---

## 🎨 UI/UX Concepts

### Layout
```
┌─────────────────────────────────────────────────────────────────┐
│  🎮 Vibe Code Arena                    👥 12 online    [Theme]  │
├─────────────────────────────────────────────────────────────────┤
│                                │                                │
│                                │      ┌─────────────────┐      │
│                                │      │                 │      │
│      SANDBOX VIEWER            │      │  Prompt History │      │
│      (iframe)                  │      │                 │      │
│                                │      │  > Add button   │      │
│                                │      │  > Change color │      │
│                                │      │  > Add counter  │      │
│                                │      │                 │      │
│                                │      └─────────────────┘      │
│                                │                                │
├────────────────────────────────┴────────────────────────────────┤
│  ┌────────────────────────────────────────────────────┐  [Send] │
│  │  Type your prompt here...                          │         │
│  └────────────────────────────────────────────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

### Color Palette (Dark Theme)
- Background: `#0a0a0f` (deep space)
- Surface: `#12121a`
- Accent: `#6366f1` (indigo)
- Success: `#10b981`
- Warning: `#f59e0b`
- Text: `#e2e8f0`

---

## 🤔 Open Questions

1. **Conflict Resolution**: How to handle multiple prompts modifying the same element?
   - Option A: Queue-based (strict FIFO)
   - Option B: AI merges changes intelligently

2. **Rate Limiting**: How many prompts per user per minute?
   - Needs testing to find balance

3. **Content Moderation**: How to prevent inappropriate content?
   - AI-based filtering?
   - Community reporting?

4. **Monetization** (Future):
   - Premium features (private arenas)?
   - Subscription for unlimited prompts?

---

## 📚 References & Inspiration

- [Cursor](https://cursor.sh) - AI-powered code editor
- [Figma](https://figma.com) - Real-time collaboration
- [CodePen](https://codepen.io) - Code sandbox sharing
- [Replit](https://replit.com) - Collaborative coding
- [StackBlitz](https://stackblitz.com) - In-browser development

---

*Last updated: December 29, 2024*

