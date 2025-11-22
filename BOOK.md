# Claude Agent Desktop: A Comprehensive Guide

## Building a Production-Ready Desktop Application for AI Agents

---

**Author:** Technical Documentation Team
**Version:** 1.0
**Last Updated:** November 2025

---

## Table of Contents

1. [Introduction and Overview](#chapter-1-introduction-and-overview)
2. [Architecture and Technology Stack](#chapter-2-architecture-and-technology-stack)
3. [The Main Process](#chapter-3-the-main-process)
4. [Preload Scripts and IPC](#chapter-4-preload-scripts-and-ipc)
5. [The Renderer Process and UI](#chapter-5-the-renderer-process-and-ui)
6. [The Skills System](#chapter-6-the-skills-system)
7. [Build System and Scripts](#chapter-7-build-system-and-scripts)
8. [Configuration and Settings](#chapter-8-configuration-and-settings)
9. [Development Workflow](#chapter-9-development-workflow)
10. [Conclusion and Future Directions](#chapter-10-conclusion-and-future-directions)

---

# Chapter 1: Introduction and Overview

## 1.1 What is Claude Agent Desktop?

Claude Agent Desktop represents a significant milestone in making AI agent capabilities accessible to non-technical users. At its core, it is an Electron-based desktop application that wraps the powerful Claude Agent SDK, providing a polished, user-friendly interface for interacting with Claude's advanced agentic capabilities.

The application bridges the gap between the sophisticated, developer-focused Claude Agent SDK and everyday users who want to leverage AI assistance without dealing with command-line interfaces, API keys in environment variables, or complex configuration files. It's a desktop application that feels native to your operating system while providing the full power of Claude's agent capabilities.

## 1.2 The Problem It Solves

The Claude Agent SDK is a powerful tool that allows Claude to autonomously execute tasks by using various tools like file operations, web searches, code execution, and more. However, utilizing the SDK directly requires:

- Technical knowledge of Node.js, TypeScript, or Python
- Understanding of command-line interfaces
- Manual management of API keys and environment variables
- Configuration of runtime dependencies
- Knowledge of how to structure prompts and handle streaming responses

Claude Agent Desktop eliminates these barriers by:

1. **Providing a Native Interface**: A clean, intuitive chat interface that feels like any modern messaging application
2. **Managing Dependencies**: Bundling all necessary runtime binaries (Bun, UV, Git, MSYS2) so users don't need to install anything separately
3. **Handling Configuration**: Simple settings panel for API keys, workspace location, and preferences
4. **Enabling Skills**: Pre-configured capabilities (PDF manipulation, spreadsheet handling, document processing) that work out of the box
5. **Persisting Conversations**: Automatic saving and loading of chat history
6. **Supporting Attachments**: Drag-and-drop file sharing with preview capabilities
7. **Real-time Streaming**: Live updates as Claude thinks, uses tools, and generates responses

## 1.3 Key Features

### Conversational Interface

The application provides a modern chat interface where users can:
- Type messages naturally
- Attach files by dragging and dropping
- See Claude's thinking process in real-time
- View tool usage with detailed visualizations
- Switch between different conversations
- Choose between fast (Haiku) and smart (Sonnet) models

### Complete Dependency Management

Unlike other AI chat applications, Claude Agent Desktop bundles everything Claude needs:
- **Bun**: A fast JavaScript/TypeScript runtime for executing code
- **UV**: Python's package manager for Python-based skills
- **Git** (Windows): Portable Git with Unix tools
- **MSYS2** (Windows): BASH and Unix utilities for Windows compatibility

Users don't need to install Node.js, Python, or any development tools. Everything works right out of the box.

### Skills System

The application comes with pre-built skills that extend Claude's capabilities:

- **workspace-tools**: Directory exploration and file listing
- **pdf**: Extract text, merge PDFs, fill forms, OCR documents
- **xlsx**: Create and manipulate spreadsheets with formulas
- **docx**: Work with Word documents, track changes, add comments
- **frontend-design**: Generate production-quality UI components

These skills are compiled TypeScript programs that run as standalone binaries, ensuring fast execution and platform independence.

### Intelligent Configuration

The configuration system is layered and intelligent:
- Environment variables take precedence (for temporary overrides)
- User settings are persisted locally (for permanent preferences)
- Sensible defaults ensure the app works immediately

API keys are stored securely, and sensitive environment variables are masked in the UI to prevent accidental exposure.

### Cross-Platform Compatibility

Claude Agent Desktop runs on:
- **macOS**: Native .app bundle with notarization support
- **Windows**: NSIS installer with custom installation paths
- **Linux**: AppImage or deb/rpm packages

The application handles platform-specific quirks automatically, ensuring consistent behavior across all operating systems.

## 1.4 Who Is This Book For?

This book is designed for multiple audiences:

### Software Developers

If you're building Electron applications or working with AI SDKs, this book provides:
- Deep architectural insights into structuring complex Electron apps
- Patterns for handling streaming AI responses in desktop applications
- Techniques for bundling runtime dependencies
- Best practices for IPC communication and security
- Examples of type-safe development with TypeScript

### Technical Architects

For those designing systems that integrate AI capabilities:
- Understanding of how to wrap SDKs in user-friendly interfaces
- Patterns for managing configuration and environment consistency
- Approaches to skills/plugin systems
- Strategies for cross-platform compatibility

### AI Engineers

If you work with AI agents and want to understand desktop integration:
- How to handle streaming responses in desktop applications
- Techniques for visualizing tool usage and agent reasoning
- Patterns for conversation persistence and session management
- Methods for providing context through attachments and workspace

### Open Source Contributors

For those who want to contribute to or fork the project:
- Complete codebase walkthrough
- Explanation of every major component
- Guidelines for adding new features
- Understanding of the build and deployment process

## 1.5 How This Book Is Organized

This book follows the natural architecture of the application:

**Chapters 2-4** cover the foundation: the overall architecture, the main Electron process, and the IPC bridge that connects different parts of the application.

**Chapters 5-6** explore the user-facing components: the React-based UI and the skills system that extends Claude's capabilities.

**Chapters 7-8** dive into the build system and configuration management, showing how everything comes together.

**Chapters 9-10** provide practical guidance on development workflows and future directions for the project.

Each chapter includes:
- Conceptual overview of the component
- Detailed code walkthroughs
- Architectural decisions and their rationale
- Common patterns and anti-patterns
- Real-world examples and use cases

## 1.6 Setting the Stage

Claude Agent Desktop is more than just an Electron wrapper around an SDK. It's a thoughtfully designed application that balances:

- **User Experience**: Simple enough for non-technical users
- **Power**: Full access to Claude's agent capabilities
- **Performance**: Streaming responses and efficient rendering
- **Security**: Sandboxed execution and careful API exposure
- **Extensibility**: Easy to add new skills and features
- **Maintainability**: Clean architecture with strong typing

The journey through this codebase will reveal patterns and techniques applicable far beyond AI chat applications. Whether you're building developer tools, creative applications, or enterprise software, the architectural decisions and implementation details in Claude Agent Desktop offer valuable lessons.

Let's begin our deep dive into this fascinating intersection of AI, desktop applications, and user experience design.

---

# Chapter 2: Architecture and Technology Stack

## 2.1 The Big Picture

Claude Agent Desktop is built on a multi-process architecture that cleanly separates concerns while maintaining type safety throughout. Understanding this architecture is crucial for working with the codebase effectively.

### The Three-Process Model

Electron applications fundamentally operate with three types of processes:

1. **Main Process**: The Node.js backend that manages application lifecycle, windows, and system-level operations
2. **Renderer Process**: The browser-based frontend that displays the UI
3. **Preload Scripts**: The secure bridge between main and renderer

This separation is not just architectural—it's a security boundary. The renderer process runs in a sandboxed browser context with no direct access to Node.js APIs, while the main process has full system access. The preload script acts as a carefully controlled gateway between these two worlds.

```
┌─────────────────────────────────────────────────────────┐
│                    Main Process                          │
│  (Node.js + Electron APIs + Full System Access)         │
│                                                          │
│  • Application lifecycle management                      │
│  • Window creation and management                        │
│  • Claude Agent SDK integration                          │
│  • File system operations                                │
│  • Configuration persistence                             │
│  • IPC handlers                                          │
└─────────────────┬───────────────────────────────────────┘
                  │
                  │ IPC (Inter-Process Communication)
                  │
┌─────────────────┴───────────────────────────────────────┐
│                 Preload Script                           │
│       (Secure bridge with contextBridge API)             │
│                                                          │
│  • Expose safe IPC methods to renderer                   │
│  • Type-safe API definitions                             │
│  • Event listener registration                           │
└─────────────────┬───────────────────────────────────────┘
                  │
                  │ Context Bridge
                  │
┌─────────────────┴───────────────────────────────────────┐
│               Renderer Process                           │
│    (Chromium browser + React + No Node.js access)        │
│                                                          │
│  • User interface (React components)                     │
│  • Chat message display and input                        │
│  • Settings management UI                                │
│  • Real-time streaming updates                           │
│  • Local state management                                │
└──────────────────────────────────────────────────────────┘
```

## 2.2 Technology Stack Deep Dive

### Core Framework: Electron 39

Electron is the foundation that makes Claude Agent Desktop possible. Version 39 brings several important features:

- **Modern Chromium**: Latest web technologies and performance improvements
- **Node.js Integration**: Full access to system APIs in the main process
- **Security Model**: Context isolation and sandboxing by default
- **Cross-Platform**: Single codebase for macOS, Windows, and Linux

The application is configured with strict security settings:
```typescript
webPreferences: {
  nodeIntegration: false,      // No Node.js in renderer
  contextIsolation: true,       // Separate JavaScript contexts
  preload: preloadPath         // Only controlled bridge
}
```

This ensures that even if the renderer process is compromised (e.g., through XSS), it cannot access system resources directly.

### Build System: Vite 7 + electron-vite

Traditional Electron apps often use Webpack, which can be slow and complex to configure. This project uses Vite through electron-vite, offering:

- **Fast Hot Module Replacement (HMR)**: Sub-second refresh during development
- **Optimized Production Builds**: Tree-shaking and code splitting
- **ESM Support**: Modern JavaScript module system
- **TypeScript Integration**: No additional build step needed

The configuration is split for each process:
```typescript
// Main process: ESM, externalize dependencies
// Preload: CommonJS output for Electron compatibility
// Renderer: React plugin + Tailwind CSS
```

### Runtime: Bun

Bun serves multiple roles in this project:

1. **Package Manager**: Faster than npm/yarn, compatible lockfile
2. **Script Runner**: Executes build scripts and development tasks
3. **TypeScript Compiler**: Compiles skills directly to binaries
4. **Test Runner**: Built-in testing framework

Example skill compilation:
```bash
bun build --compile --outfile out/list-directory scripts/list-directory.ts
```

This produces a standalone executable with no runtime dependencies—crucial for distributing skills with the application.

### UI Framework: React 19

React 19 brings several features leveraged by Claude Agent Desktop:

- **Automatic Batching**: Multiple state updates batched automatically
- **Transitions**: Smooth updates during streaming responses
- **Improved Hooks**: Better developer experience and performance
- **Suspense**: Loading states for async data

The application uses functional components exclusively with hooks for state management:
```typescript
const [messages, setMessages] = useState<Message[]>([])
const [isStreaming, setIsStreaming] = useState(false)
```

### Styling: Tailwind CSS 4

Tailwind CSS 4 is integrated via Vite plugin, offering:

- **Just-in-Time Compilation**: Only used classes are included
- **Custom Design System**: Consistent spacing, colors, typography
- **Responsive Design**: Mobile-first responsive utilities
- **Dark Mode Support**: (Ready for future implementation)

Example component styling:
```tsx
<div className="flex flex-col h-screen bg-white">
  <div className="flex-1 overflow-y-auto px-4 py-6">
    {/* Messages */}
  </div>
</div>
```

### Type System: TypeScript

TypeScript is not optional—it's fundamental to the architecture. Every file uses strict mode:

```typescript
{
  "strict": true,
  "noImplicitAny": true,
  "strictNullChecks": true,
  "strictFunctionTypes": true
}
```

This catches errors at compile time that would otherwise manifest as runtime bugs. The type system extends across the IPC boundary:

```typescript
// Shared types ensure consistency
interface SendMessagePayload {
  text: string
  attachments: { name: string; path: string; bytes: number }[]
}

// Main process handler knows the exact shape
ipcMain.handle('chat:send-message', async (_, payload: SendMessagePayload) => {
  // TypeScript ensures payload matches interface
})

// Renderer knows what to send
window.electron.chat.sendMessage({
  text: 'Hello',
  attachments: []
})
```

## 2.3 Directory Structure and Organization

The codebase is organized to reflect the Electron architecture:

```
claude-agent-desktop/
├── src/
│   ├── main/              # Main process (Node.js backend)
│   │   ├── index.ts       # Entry point, window management
│   │   ├── menu.ts        # Application menu
│   │   ├── handlers/      # IPC request handlers
│   │   └── lib/           # Core logic libraries
│   │       ├── claude-session.ts    # SDK integration
│   │       ├── config.ts            # Configuration management
│   │       ├── conversation-db.ts   # Conversation persistence
│   │       ├── message-queue.ts     # Message streaming
│   │       ├── updater.ts           # Auto-update system
│   │       └── window-state.ts      # Window bounds persistence
│   │
│   ├── preload/           # Secure IPC bridge
│   │   └── index.ts       # Context bridge API
│   │
│   ├── renderer/          # React UI application
│   │   ├── App.tsx        # Root component
│   │   ├── pages/         # Main views (Chat, Settings)
│   │   ├── components/    # Reusable UI components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── types/         # Frontend type definitions
│   │   └── utils/         # Utility functions
│   │
│   └── shared/            # Code shared between processes
│       ├── types/         # IPC and domain types
│       └── constants.ts   # Shared constants
│
├── .claude/               # Skills system
│   └── skills/
│       ├── workspace-tools/
│       ├── pdf/
│       ├── xlsx/
│       └── docx/
│
├── scripts/               # Build automation
│   ├── preDev.js          # Pre-development setup
│   ├── beforeBuild.js     # Pre-production build
│   ├── afterPack.js       # Post-packaging validation
│   ├── buildSkills.js     # Skill compilation
│   └── downloadRuntimeBinaries.js  # Binary fetching
│
├── resources/             # Bundled runtime binaries
│   ├── bun/
│   ├── uv/
│   ├── git-portable/      # Windows only
│   └── msys2/             # Windows only
│
└── static/                # Static assets
    └── icons/             # Application icons
```

This structure enforces clear boundaries:
- Main process code cannot accidentally import React
- Renderer code cannot accidentally use Node.js APIs
- Shared types ensure consistency across boundaries

## 2.4 Data Flow Architecture

Understanding how data flows through the application is key to grasping its architecture.

### User Input Flow

```
User types message
    ↓
React state update (ChatInput.tsx)
    ↓
IPC call via preload bridge
    ↓
Main process handler validates
    ↓
Message queued in MessageQueue
    ↓
Claude SDK processes via async generator
    ↓
Stream events emitted
    ↓
IPC events sent to renderer
    ↓
React hooks update state
    ↓
UI re-renders with new content
```

### Configuration Flow

```
User changes setting in UI
    ↓
IPC call to config handler
    ↓
Main process updates config file
    ↓
Config cached in memory
    ↓
Confirmation sent to renderer
    ↓
UI shows success state
```

### Streaming Response Flow

The streaming architecture is particularly sophisticated:

```
SDK emits chunk
    ↓
Main process receives in claude-session.ts
    ↓
Categorize event type (text, thinking, tool use)
    ↓
Send appropriate IPC event
    ↓
Renderer hook receives event
    ↓
Update message array state
    ↓
React renders delta
    ↓
Auto-scroll if at bottom
```

This happens 10-100 times per second during active streaming, making performance critical.

## 2.5 Security Architecture

Security is built into every layer:

### Process Isolation

The renderer runs in a sandbox with:
- No Node.js access (`nodeIntegration: false`)
- Isolated context (`contextIsolation: true`)
- Only preload-exposed APIs available

Even if an attacker injects JavaScript into the renderer (via XSS or other means), they cannot:
- Access the file system
- Execute arbitrary system commands
- Read environment variables
- Modify application configuration directly

### API Surface Minimization

The preload script exposes only what's necessary:
```typescript
contextBridge.exposeInMainWorld('electron', {
  chat: { /* only chat methods */ },
  config: { /* only config methods */ },
  // NO: fs, child_process, or other dangerous APIs
})
```

### Input Validation

Every IPC handler validates inputs:
```typescript
if (!apiKey || typeof apiKey !== 'string') {
  throw new Error('Invalid API key')
}
```

### Output Sanitization

Sensitive data is masked before display:
```typescript
// API key: only show last 4 characters
const masked = `••••${apiKey.slice(-4)}`

// Environment variables: mask sensitive names
if (key.match(/KEY|SECRET|PASSWORD|TOKEN|AUTH/i)) {
  return '********'
}
```

## 2.6 Performance Considerations

Several design decisions optimize performance:

### Dependency Externalization

Production builds externalize dependencies instead of bundling them:
```typescript
// Main process doesn't bundle node_modules
build: {
  rollupOptions: {
    external: [/^[^./]|^\\.\\/node_modules/]
  }
}
```

This reduces build time and bundle size significantly.

### Streaming Over Batching

Rather than waiting for complete responses, the application streams:
- Lower perceived latency (users see content immediately)
- Better memory usage (no need to buffer large responses)
- Ability to interrupt mid-response

### Component Memoization

Expensive components use React.memo:
```typescript
const ToolUse = React.memo(({ tool }) => {
  // Only re-renders if tool changes
})
```

### Efficient Re-renders

State is structured to minimize re-renders:
```typescript
// Bad: entire message array changes on each chunk
setMessages([...messages, newChunk])

// Good: update only the last message
setMessages(prev => {
  const copy = [...prev]
  copy[copy.length - 1] = { ...copy[copy.length - 1], content: newContent }
  return copy
})
```

## 2.7 Why These Technologies?

Each technology choice addresses specific requirements:

### Why Electron?
- **Cross-platform**: Single codebase for all operating systems
- **Web technologies**: Leverage React ecosystem
- **System access**: Can bundle binaries and access file system
- **Mature**: Well-established with large community

### Why Bun over Node.js?
- **Speed**: 3-4x faster than npm for package management
- **TypeScript**: Native TypeScript support, no transpilation needed
- **Compilation**: Can create standalone binaries from TypeScript
- **Modern**: Built for modern JavaScript/TypeScript workflows

### Why Vite over Webpack?
- **Development speed**: Sub-second HMR
- **Simpler configuration**: Sensible defaults
- **Modern**: Embraces ESM and modern web standards
- **Growing ecosystem**: Rapidly becoming the standard

### Why React 19?
- **Stability**: Battle-tested in production
- **Ecosystem**: Largest component library ecosystem
- **Performance**: Excellent with virtual DOM diffing
- **Hooks**: Clean state management patterns

### Why Tailwind CSS?
- **Productivity**: Rapid UI development
- **Consistency**: Design system built-in
- **Performance**: Only used classes included
- **Flexibility**: Utility-first approach scales well

## 2.8 Architecture Trade-offs

Every architecture involves trade-offs. Understanding them helps make informed decisions:

### Electron vs Native

**Chosen**: Electron
**Trade-off**: Larger bundle size (~150MB) vs rapid development and code reuse

**Rationale**: The benefits of cross-platform development and web technologies outweigh the disk space cost on modern systems.

### File-based vs Database Storage

**Chosen**: JSON files for conversations
**Trade-off**: Simpler implementation vs scalability to millions of conversations

**Rationale**: For typical usage (hundreds of conversations), JSON files are simpler, more debuggable, and eliminate database dependencies.

### Bundled vs System Dependencies

**Chosen**: Bundle bun, uv, git, msys2
**Trade-off**: Larger app size vs guaranteed compatibility

**Rationale**: Users shouldn't need to install development tools. Bundling ensures the app works immediately after installation.

### Streaming vs Request-Response

**Chosen**: Streaming architecture
**Trade-off**: Complexity vs user experience

**Rationale**: The superior UX of seeing Claude "think" in real-time justifies the implementation complexity.

## 2.9 Architectural Patterns

Several key patterns emerge throughout the codebase:

### Bridge Pattern

The preload script implements a bridge pattern, providing a safe API between renderer and main:
```typescript
// Renderer calls through bridge
window.electron.chat.sendMessage(...)
    ↓
// Preload safely forwards
ipcRenderer.invoke('chat:send-message', ...)
    ↓
// Main handles request
ipcMain.handle('chat:send-message', handler)
```

### Observer Pattern

The streaming system uses observers for real-time updates:
```typescript
// Main emits events
window.webContents.send('chat:message-chunk', chunk)

// Renderer observes
electron.chat.onMessageChunk((chunk) => {
  // Update UI
})
```

### Repository Pattern

Configuration and conversation storage abstract data persistence:
```typescript
// Interface hides implementation details
interface ConversationDB {
  create(messages): Promise<Conversation>
  get(id): Promise<Conversation>
  update(id, data): Promise<void>
}

// Implementation can change without affecting consumers
```

### Factory Pattern

The window creation and configuration use factories:
```typescript
function createWindow() {
  const bounds = loadWindowBounds() ?? defaultBounds
  const window = new BrowserWindow({
    ...bounds,
    webPreferences: createWebPreferences()
  })
  return window
}
```

## 2.10 Conclusion

The architecture of Claude Agent Desktop balances multiple concerns:
- **Security**: Through process isolation and API minimization
- **Performance**: Via streaming, externalization, and efficient rendering
- **Developer Experience**: With TypeScript, HMR, and clean separation
- **User Experience**: Through bundled dependencies and polished UI
- **Maintainability**: Via clear structure and strong typing

This foundation enables rapid feature development while maintaining code quality and security. The next chapters will dive deep into each layer, revealing the implementation details that bring this architecture to life.

---

# Chapter 3: The Main Process

## 3.1 Introduction to the Main Process

The main process is the heart of Claude Agent Desktop. It's a Node.js process that runs continuously while the application is open, managing everything from window creation to Claude SDK integration. Unlike the renderer process, which displays the UI, the main process has unrestricted access to Node.js APIs and system resources.

The main process is responsible for:
- Creating and managing application windows
- Handling Inter-Process Communication (IPC) from the renderer
- Integrating with the Claude Agent SDK
- Managing configuration and persistent storage
- Coordinating file system operations
- Handling application lifecycle events

Located in `src/main/`, this code never runs in the browser context. It's pure Node.js, enhanced with Electron's APIs for desktop integration.

## 3.2 Application Entry Point: index.ts

The journey begins in `src/main/index.ts`, the main process entry point. Let's walk through its responsibilities:

### Window Creation and Management

The `createWindow()` function is called when the app is ready:

```typescript
function createWindow() {
  // Load persisted window bounds or use defaults
  const bounds = loadWindowBounds() ?? {
    width: 1200,
    height: 800
  }

  // Create browser window with security settings
  mainWindow = new BrowserWindow({
    ...bounds,
    show: false,  // Don't show until ready-to-show
    autoHideMenuBar: true,
    webPreferences: {
      preload: join(__dirname, '../preload/index.js'),
      nodeIntegration: false,
      contextIsolation: true,
      sandbox: false  // Needed for some Electron features
    }
  })

  // Load the app (development URL or production file)
  if (is.dev && process.env['ELECTRON_RENDERER_URL']) {
    mainWindow.loadURL(process.env['ELECTRON_RENDERER_URL'])
  } else {
    mainWindow.loadFile(join(__dirname, '../renderer/index.html'))
  }

  // Show window when ready (prevents flash of white)
  mainWindow.on('ready-to-show', () => {
    mainWindow?.show()
  })

  // Save bounds whenever window is moved or resized
  mainWindow.on('moved', () => saveWindowBounds(mainWindow!.getBounds()))
  mainWindow.on('resized', () => saveWindowBounds(mainWindow!.getBounds()))
}
```

This code demonstrates several best practices:

**Lazy Showing**: The window is created hidden (`show: false`) and only revealed after content loads. This prevents the jarring white flash users often see when launching Electron apps.

**Bounds Persistence**: Window position and size are saved and restored. Users expect apps to remember where they placed windows.

**Security First**: `nodeIntegration: false` and `contextIsolation: true` ensure the renderer can't directly access Node.js, protecting against XSS attacks.

### Application Lifecycle

Electron apps must handle platform-specific lifecycle quirks:

```typescript
app.whenReady().then(() => {
  // Set app user model ID for Windows (needed for notifications)
  electronApp.setAppUserModelId('com.electron')

  // Enhance PATH with bundled binaries
  const enhancedPath = buildEnhancedPath()
  process.env.PATH = enhancedPath

  // Initialize IPC handlers
  registerChatHandlers()
  registerConfigHandlers()
  registerConversationHandlers()
  registerShellHandlers()

  // Create window
  createWindow()

  // Setup menu
  const menu = createMenu(mainWindow!)
  Menu.setApplicationMenu(menu)

  // Initialize auto-updater
  initUpdater(mainWindow!)

  // Ensure workspace directory exists and sync skills
  ensureWorkspaceDir().catch(console.error)

  // macOS: Create window if none exist when app activated
  app.on('activate', () => {
    if (BrowserWindow.getAllWindows().length === 0) {
      createWindow()
    }
  })
})
```

The `whenReady()` promise ensures Electron is fully initialized before we start creating windows or accessing app-specific APIs.

**PATH Enhancement** is crucial: The bundled Bun, UV, Git, and MSYS2 binaries must be in the PATH before Claude SDK starts using them. This happens early, setting up the environment for all subsequent operations.

**macOS Activation**: On macOS, closing all windows doesn't quit the app. Users can reactivate it from the Dock, expecting a new window to appear. This event handler provides that behavior.

### Window State Persistence

The window bounds are persisted to disk so the app reopens in the same position:

```typescript
// src/main/lib/window-state.ts
const BOUNDS_FILE = join(app.getPath('userData'), 'window-bounds.json')

export function loadWindowBounds(): Electron.Rectangle | null {
  try {
    const data = fs.readFileSync(BOUNDS_FILE, 'utf8')
    return JSON.parse(data)
  } catch {
    return null
  }
}

export function saveWindowBounds(bounds: Electron.Rectangle): void {
  try {
    fs.writeFileSync(BOUNDS_FILE, JSON.stringify(bounds))
  } catch (error) {
    console.error('Failed to save window bounds:', error)
  }
}
```

Simple, but effective. The bounds are saved synchronously since they're small and this operation is non-critical (failures are logged but don't affect functionality).

### Electron V8 Workaround

You might notice this code in index.ts:

```typescript
// Workaround for Electron issue that can crash on startup
const originalEmit = process.emit
process.emit = function (event: any, ...args: any[]) {
  if (event === 'warning' &&
      args[0]?.message?.includes('V8::EnableWebAssemblyTrapHandler')) {
    return false
  }
  return originalEmit.apply(process, [event, ...args] as any)
} as any
```

This prevents a spurious warning that can crash some Electron versions. It's a temporary workaround for an upstream bug—exactly the kind of platform-specific detail main processes must handle.

## 3.3 Configuration Management: lib/config.ts

Configuration is complex in Claude Agent Desktop because it must:
1. Support environment variable overrides (for CI/deployment flexibility)
2. Persist user preferences locally
3. Provide sensible defaults
4. Build consistent environments for Claude SDK

The `config.ts` module manages all of this through a layered approach.

### Configuration File Structure

```typescript
interface Config {
  workspaceDir?: string
  apiKey?: string
  debugMode?: boolean
  modelPreference?: 'fast' | 'smart'
  // Future: theme, language, etc.
}
```

The config file lives in the app's user data directory (platform-specific):
- **macOS**: `~/Library/Application Support/electron/config.json`
- **Windows**: `%APPDATA%\electron\config.json`
- **Linux**: `~/.config/electron/config.json`

### Layered Configuration

Each setting checks multiple sources in priority order:

```typescript
export function getApiKey(): string | null {
  // 1. Environment variable (highest priority, temporary)
  if (process.env.ANTHROPIC_API_KEY) {
    return process.env.ANTHROPIC_API_KEY
  }

  // 2. Config file (persistent user setting)
  const config = loadConfig()
  if (config.apiKey) {
    return config.apiKey
  }

  // 3. No API key available
  return null
}

export function getWorkspaceDir(): string {
  // Check config first
  const config = loadConfig()
  if (config.workspaceDir) {
    return config.workspaceDir
  }

  // Default: ~/Desktop/claude-agent
  return join(os.homedir(), 'Desktop', 'claude-agent')
}
```

This pattern appears throughout: environment variables for deployment flexibility, config file for user preferences, hardcoded defaults as fallback.

### Building the Claude SDK Environment

The SDK needs a carefully constructed environment to work correctly:

```typescript
export function buildClaudeSessionEnv(): Record<string, string> {
  const env = { ...process.env } as Record<string, string>

  // Use enhanced PATH with bundled binaries
  env.PATH = buildEnhancedPath()

  // Add API key if available
  const apiKey = getApiKey()
  if (apiKey) {
    env.ANTHROPIC_API_KEY = apiKey
  }

  // Windows-specific: setup MSYS2 environment
  if (process.platform === 'win32') {
    env.MSYSTEM = 'MSYS'
    env.MSYS2_PATH_TYPE = 'inherit'

    // Set HOME to workspace (MSYS2 expects this)
    env.HOME = getWorkspaceDir()
  }

  // Enable debug logging if configured
  const config = loadConfig()
  if (config.debugMode) {
    env.DEBUG = '*'
  }

  return env
}
```

This function is called every time a Claude SDK session starts, ensuring consistent execution environments.

**PATH Enhancement** is critical:

```typescript
export function buildEnhancedPath(): string {
  const paths: string[] = []

  // Add bundled binaries
  const bunPath = getBunPath()
  if (bunPath) paths.push(dirname(bunPath))

  const uvPath = getUvPath()
  if (uvPath) paths.push(dirname(uvPath))

  // Windows: add git-portable and msys2
  if (process.platform === 'win32') {
    const gitPath = getGitPath()
    if (gitPath) {
      paths.push(dirname(gitPath))
      // Add git's bin directory for Unix utilities
      paths.push(join(dirname(gitPath), 'bin'))
      paths.push(join(dirname(gitPath), 'usr', 'bin'))
    }

    const msys2Path = getMsys2Path()
    if (msys2Path) {
      paths.push(dirname(msys2Path))
    }
  }

  // Append user's existing PATH
  if (process.env.PATH) {
    paths.push(process.env.PATH)
  }

  return paths.join(process.platform === 'win32' ? ';' : ':')
}
```

By prepending bundled binary paths, we ensure Claude uses our controlled versions rather than potentially incompatible system installations.

### Workspace Sync

When the app starts, it syncs the bundled `.claude` directory to the workspace:

```typescript
export async function ensureWorkspaceDir(): Promise<void> {
  const workspaceDir = getWorkspaceDir()

  // Create workspace if it doesn't exist
  await fs.promises.mkdir(workspaceDir, { recursive: true })

  // Determine bundled .claude location (dev vs production)
  const bundledClaudeDir = is.dev
    ? join(process.cwd(), 'out', '.claude')
    : join(process.resourcesPath, 'app.asar.unpacked', 'out', '.claude')

  // Check if bundled .claude exists
  const bundledExists = await fs.promises.access(bundledClaudeDir)
    .then(() => true)
    .catch(() => false)

  if (!bundledExists) {
    console.warn('Bundled .claude directory not found')
    return
  }

  const workspaceClaudeDir = join(workspaceDir, '.claude')

  // Remove existing workspace .claude (full re-sync each launch)
  await fs.promises.rm(workspaceClaudeDir, { recursive: true, force: true })

  // Copy bundled .claude to workspace
  await fs.promises.cp(bundledClaudeDir, workspaceClaudeDir, { recursive: true })

  console.log('Synced .claude directory to workspace')
}
```

This ensures users always have the latest skills, even after app updates. The full re-sync approach is simple and reliable—workspace `.claude` directories are never manually edited.

## 3.4 Claude SDK Integration: lib/claude-session.ts

This is where the magic happens. The `claude-session.ts` module integrates the Claude Agent SDK, managing the streaming conversation with Claude.

### Session Lifecycle

```typescript
let currentGenerator: AsyncGenerator | null = null
let currentSession: Query | null = null

export async function startStreamingSession(): Promise<void> {
  // Get workspace and environment
  const workspaceDir = getWorkspaceDir()
  const env = buildClaudeSessionEnv()

  // Determine model based on user preference
  const config = loadConfig()
  const model = config.modelPreference === 'fast'
    ? 'claude-haiku-4-5-20251001'
    : 'claude-sonnet-4-5-20250929'

  // Build system prompt with workspace context
  const systemPrompt = getSystemPrompt() + `\n\nWorkspace: ${workspaceDir}`

  // Create message generator (yields user messages as they arrive)
  currentGenerator = messageGenerator()

  // Create Query session
  currentSession = new Query({
    cwd: workspaceDir,
    env,
    model,
    systemPrompt,
    messages: currentGenerator,  // Async generator for streaming input
    tools: ['Bash', 'WebFetch', 'WebSearch', 'Skill'],
    maxThinkingTokens: 32000,
    includePartialMessages: true  // Important for streaming
  })

  // Start processing stream
  processStream()
}
```

The key insight here is **async generator for input**. Rather than providing all messages upfront, we give Claude SDK a generator that yields messages as users send them. This enables continuous conversation without restarting the session.

### Message Generator Pattern

```typescript
// lib/message-queue.ts
let messageQueue: SDKMessage[] = []
let resolveNextMessage: ((value: SDKMessage) => void) | null = null
let isAborted = false

export async function* messageGenerator(): AsyncGenerator<SDKMessage> {
  while (!isAborted) {
    if (messageQueue.length > 0) {
      yield messageQueue.shift()!
    } else {
      // Wait for next message to arrive
      const message = await new Promise<SDKMessage>((resolve) => {
        resolveNextMessage = resolve
      })
      yield message
    }
  }
}

export function queueMessage(message: SDKMessage): void {
  if (messageQueue.length === 0 && resolveNextMessage) {
    // Generator is waiting, resolve immediately
    resolveNextMessage(message)
    resolveNextMessage = null
  } else {
    // Generator is busy, queue for later
    messageQueue.push(message)
  }
}
```

This elegant pattern enables:
- **Instant delivery** when Claude is waiting
- **Buffering** when multiple messages arrive while Claude is processing
- **Interruption** via the abort flag
- **Session resumption** by preserving the generator

### Stream Event Processing

The SDK emits a variety of events as Claude thinks and acts:

```typescript
async function processStream(): Promise<void> {
  if (!currentSession) return

  try {
    for await (const event of currentSession) {
      if (event.type === 'text_delta') {
        // Claude is generating text
        mainWindow?.webContents.send('chat:message-chunk', {
          text: event.delta
        })
      } else if (event.type === 'thinking_start') {
        // Claude starts thinking
        mainWindow?.webContents.send('chat:thinking-start', {
          streamIndex: event.streamIndex
        })
      } else if (event.type === 'thinking_delta') {
        // Claude's thinking content streams
        mainWindow?.webContents.send('chat:thinking-chunk', {
          streamIndex: event.streamIndex,
          delta: event.delta
        })
      } else if (event.type === 'tool_use_start') {
        // Claude starts using a tool
        const tool: ToolUse = {
          id: event.toolUseId,
          type: event.toolName,
          input: {}
        }

        // Track stream index -> tool ID mapping
        streamIndexToToolId.set(event.streamIndex, event.toolUseId)

        mainWindow?.webContents.send('chat:tool-use-start', { tool })
      } else if (event.type === 'tool_input_delta') {
        // Tool input JSON streams
        const toolId = streamIndexToToolId.get(event.streamIndex)
        if (toolId) {
          mainWindow?.webContents.send('chat:tool-input-delta', {
            toolId,
            delta: event.delta
          })
        }
      } else if (event.type === 'tool_result_start') {
        // Tool execution complete, result incoming
        const toolId = event.toolUseId
        mainWindow?.webContents.send('chat:tool-result-start', {
          toolId
        })
      } else if (event.type === 'tool_result_delta') {
        // Tool result streams
        mainWindow?.webContents.send('chat:tool-result-delta', {
          toolId: event.toolUseId,
          delta: event.delta
        })
      } else if (event.type === 'content_block_stop') {
        // A content block (text, thinking, or tool) finished
        mainWindow?.webContents.send('chat:content-block-stop', {
          streamIndex: event.streamIndex
        })
      }
    }

    // Stream completed
    mainWindow?.webContents.send('chat:message-complete')
  } catch (error) {
    // Stream errored
    mainWindow?.webContents.send('chat:message-error', {
      error: error.message
    })
  }
}
```

This event handling enables real-time UI updates. As Claude thinks, uses tools, and generates text, the renderer sees everything immediately.

**Stream Index Tracking** is subtle but important: Tool usage events use stream indices, but later events reference tool IDs. The `streamIndexToToolId` map bridges this gap, ensuring UI can match deltas to the correct tool.

### Interruption and Reset

Users must be able to stop Claude mid-response:

```typescript
export async function interruptCurrentResponse(): Promise<void> {
  isAborted = true

  if (currentSession) {
    await currentSession.stop()
  }

  currentSession = null
  currentGenerator = null
  messageQueue = []
}

export async function resetSession(resumeSessionId?: string): Promise<void> {
  await interruptCurrentResponse()

  isAborted = false

  if (resumeSessionId) {
    // Resume previous session by reusing its ID
    // This preserves context and tool state
    sessionId = resumeSessionId
  } else {
    // Generate new session ID
    sessionId = `session-${Date.now()}`
  }

  // Ready for new messages
  await startStreamingSession()
}
```

Session resumption is a powerful feature: When loading a previous conversation, we can resume its session ID. This tells the SDK to restore context from that session, maintaining continuity.

## 3.5 Conversation Persistence: lib/conversation-db.ts

Conversations are stored as JSON files in the user data directory.

### Storage Structure

```
~/.config/electron/conversations/
├── 1699564832123.json  # Timestamp-based filenames
├── 1699565123456.json
└── 1699567890123.json
```

Each file contains:

```json
{
  "id": "1699564832123",
  "title": "Help with Python script",
  "messages": [ /* full message history */ ],
  "createdAt": 1699564832123,
  "updatedAt": 1699565000000,
  "sessionId": "session-1699564832123"
}
```

### CRUD Operations

```typescript
// Create new conversation
export async function createConversation(
  messages: unknown[],
  sessionId?: string
): Promise<Conversation> {
  const timestamp = Date.now()
  const id = timestamp.toString()

  const conversation: Conversation = {
    id,
    title: generateTitleFromMessages(messages),
    messages,
    createdAt: timestamp,
    updatedAt: timestamp,
    sessionId
  }

  const filePath = join(CONVERSATIONS_DIR, `${id}.json`)
  await fs.promises.writeFile(filePath, JSON.stringify(conversation, null, 2))

  return conversation
}

// Update existing conversation
export async function updateConversation(
  id: string,
  updates: Partial<Conversation>
): Promise<void> {
  const conversation = await getConversation(id)

  // Merge updates
  const updated = {
    ...conversation,
    ...updates,
    updatedAt: Date.now()  // Always update timestamp
  }

  const filePath = join(CONVERSATIONS_DIR, `${id}.json`)
  await fs.promises.writeFile(filePath, JSON.stringify(updated, null, 2))
}

// List recent conversations
export async function listConversations(limit = 100): Promise<Conversation[]> {
  await ensureConversationsDir()

  const files = await fs.promises.readdir(CONVERSATIONS_DIR)
  const jsonFiles = files.filter(f => f.endsWith('.json'))

  // Sort by filename (timestamp) descending
  jsonFiles.sort().reverse()

  // Load first N conversations
  const conversations = await Promise.all(
    jsonFiles.slice(0, limit).map(async (file) => {
      const data = await fs.promises.readFile(
        join(CONVERSATIONS_DIR, file),
        'utf8'
      )
      return JSON.parse(data) as Conversation
    })
  )

  return conversations
}
```

### Title Generation

Titles are automatically generated from the first user message:

```typescript
function generateTitleFromMessages(messages: unknown[]): string {
  // Find first user message
  const firstUserMessage = messages.find(
    (m: any) => m.role === 'user'
  ) as any

  if (!firstUserMessage) {
    return 'New Conversation'
  }

  // Extract text content
  let text = ''
  if (typeof firstUserMessage.content === 'string') {
    text = firstUserMessage.content
  } else if (Array.isArray(firstUserMessage.content)) {
    // Content blocks: find first text block
    const textBlock = firstUserMessage.content.find(
      (block: any) => block.type === 'text'
    )
    text = textBlock?.text || ''
  }

  // Truncate to 60 characters
  return text.slice(0, 60).trim() || 'New Conversation'
}
```

This provides reasonable defaults without requiring user input. Titles can be manually edited later if desired.

## 3.6 Auto-Update System: lib/updater.ts

Electron apps should update automatically to deliver security patches and new features.

### Update Architecture

```typescript
import { autoUpdater } from 'electron-updater'

let updateStatus: UpdateStatus = 'idle'
let updateInfo: UpdateInfo | null = null

export function initUpdater(window: BrowserWindow): void {
  // Only enable updates if feed URL is configured
  if (!process.env.UPDATE_FEED_URL) {
    console.log('Updates disabled (no UPDATE_FEED_URL)')
    return
  }

  // Configure updater
  autoUpdater.setFeedURL({
    provider: 'generic',
    url: process.env.UPDATE_FEED_URL
  })

  // Auto-download disabled (user decides when to download)
  autoUpdater.autoDownload = false

  // Auto-install on quit enabled (seamless updates)
  autoUpdater.autoInstallOnAppQuit = true

  // Event handlers
  autoUpdater.on('checking-for-update', () => {
    updateStatus = 'checking'
    notifyRenderer(window)
  })

  autoUpdater.on('update-available', (info) => {
    updateStatus = 'available'
    updateInfo = info
    notifyRenderer(window)
  })

  autoUpdater.on('update-not-available', () => {
    updateStatus = 'up-to-date'
    notifyRenderer(window)
  })

  autoUpdater.on('download-progress', (progress) => {
    updateStatus = 'downloading'
    // Could send progress percentage to renderer
    notifyRenderer(window)
  })

  autoUpdater.on('update-downloaded', (info) => {
    updateStatus = 'ready'
    updateInfo = info
    notifyRenderer(window)
  })

  // Check for updates every 4 hours
  setInterval(() => {
    autoUpdater.checkForUpdates()
  }, 4 * 60 * 60 * 1000)

  // Initial check
  autoUpdater.checkForUpdates()
}

// Manual operations (called from renderer via IPC)
export async function checkForUpdates(): Promise<void> {
  await autoUpdater.checkForUpdates()
}

export async function downloadUpdate(): Promise<void> {
  await autoUpdater.downloadUpdate()
}

export function installUpdate(): void {
  autoUpdater.quitAndInstall()
}
```

### Update User Experience

The update flow is designed to be non-intrusive:

1. **Periodic Checks**: Every 4 hours, silently check for updates
2. **Notification**: If available, show a notification banner in the UI
3. **User Decision**: User decides when to download
4. **Background Download**: Download happens in the background
5. **Install on Quit**: Update installs next time app quits

This respects user agency—updates don't interrupt work, but security patches are delivered promptly.

### Update Feed

The `UPDATE_FEED_URL` environment variable points to a server providing update metadata:

```json
{
  "version": "1.2.0",
  "releaseDate": "2025-01-15",
  "url": "https://example.com/releases/claude-agent-desktop-1.2.0-mac.zip",
  "sha512": "...",
  "releaseNotes": "- Feature X\n- Bug fix Y"
}
```

The generic provider supports any static file server—no need for GitHub Releases or proprietary services.

## 3.7 Application Menu: menu.ts

Desktop apps need native menus for familiar keyboard shortcuts and discoverability.

### Menu Structure

```typescript
export function createMenu(window: BrowserWindow): Menu {
  const template: MenuItemConstructorOptions[] = []

  // macOS: App menu
  if (process.platform === 'darwin') {
    template.push({
      label: app.name,
      submenu: [
        { role: 'about' },
        { type: 'separator' },
        {
          label: 'Settings',
          accelerator: 'Cmd+,',
          click: () => {
            window.webContents.send('navigate', 'settings')
          }
        },
        { type: 'separator' },
        { role: 'services' },
        { type: 'separator' },
        { role: 'hide' },
        { role: 'hideOthers' },
        { role: 'unhide' },
        { type: 'separator' },
        { role: 'quit' }
      ]
    })
  }

  // File menu (Windows/Linux)
  if (process.platform !== 'darwin') {
    template.push({
      label: 'File',
      submenu: [
        {
          label: 'Settings',
          accelerator: 'Ctrl+,',
          click: () => {
            window.webContents.send('navigate', 'settings')
          }
        },
        { type: 'separator' },
        { role: 'quit' }
      ]
    })
  }

  // Edit menu (standard shortcuts)
  template.push({
    label: 'Edit',
    submenu: [
      { role: 'undo' },
      { role: 'redo' },
      { type: 'separator' },
      { role: 'cut' },
      { role: 'copy' },
      { role: 'paste' },
      { role: 'selectAll' }
    ]
  })

  // View menu
  template.push({
    label: 'View',
    submenu: [
      { role: 'reload' },
      { role: 'forceReload' },
      { role: 'toggleDevTools' },
      { type: 'separator' },
      { role: 'resetZoom' },
      { role: 'zoomIn' },
      { role: 'zoomOut' },
      { type: 'separator' },
      { role: 'togglefullscreen' }
    ]
  })

  // Window menu
  template.push({
    label: 'Window',
    submenu: [
      { role: 'minimize' },
      { role: 'zoom' },
      ...(process.platform === 'darwin'
        ? [
            { type: 'separator' },
            { role: 'front' }
          ]
        : [
            { role: 'close' }
          ])
    ]
  })

  // Help menu
  template.push({
    label: 'Help',
    submenu: [
      {
        label: 'Check for Updates',
        click: () => {
          checkForUpdates()
        }
      }
    ]
  })

  return Menu.buildFromTemplate(template as any)
}
```

The menu adapts to platform conventions:
- **macOS**: App menu with "About" and "Services"
- **Windows/Linux**: File menu with "Exit"

Settings are accessible via familiar keyboard shortcuts: `Cmd+,` on macOS, `Ctrl+,` on Windows/Linux.

## 3.8 IPC Handlers Overview

The main process exposes functionality to the renderer through IPC handlers. These are organized by domain:

### Chat Handlers (handlers/chat-handlers.ts)

- `chat:send-message`: Queue user message for Claude
- `chat:stop-message`: Interrupt current response
- `chat:reset-session`: Clear state and optionally resume previous session
- `chat:get-model-preference`: Get user's model choice
- `chat:set-model-preference`: Change model (fast/smart)

### Config Handlers (handlers/config-handlers.ts)

- `config:get-workspace-dir`: Get workspace location
- `config:set-workspace-dir`: Change workspace location
- `config:get-api-key-status`: Get masked API key (last 4 chars)
- `config:set-api-key`: Store API key securely
- `config:get-debug-mode`: Check if debug logging enabled
- `config:set-debug-mode`: Toggle debug logging
- `config:get-path-info`: Get PATH breakdown for debugging
- `config:get-env-vars`: Get masked environment variables
- `config:get-diagnostic-metadata`: Get app version and platform info

### Conversation Handlers (handlers/conversation-handlers.ts)

- `conversation:list`: Get all saved conversations
- `conversation:create`: Create new conversation
- `conversation:get`: Load specific conversation
- `conversation:update`: Update conversation (title, messages, session ID)
- `conversation:delete`: Delete conversation

### Shell Handlers (handlers/shell-handlers.ts)

- `shell:open-external`: Open URLs in default browser (safely)

Each handler validates inputs, performs the operation, and returns results or throws errors. Type safety extends across the IPC boundary through shared type definitions.

## 3.9 Security Considerations

The main process has unrestricted system access, making security critical.

### Input Validation

Every IPC handler validates inputs:

```typescript
ipcMain.handle('chat:send-message', async (_, payload: SendMessagePayload) => {
  // Validate structure
  if (!payload || typeof payload !== 'object') {
    throw new Error('Invalid payload')
  }

  // Validate text
  if (typeof payload.text !== 'string') {
    throw new Error('Message text must be a string')
  }

  // Validate attachments
  if (!Array.isArray(payload.attachments)) {
    throw new Error('Attachments must be an array')
  }

  for (const attachment of payload.attachments) {
    if (!attachment.name || !attachment.path || !attachment.bytes) {
      throw new Error('Invalid attachment')
    }

    if (attachment.bytes > MAX_ATTACHMENT_BYTES) {
      throw new Error(`Attachment too large: ${attachment.name}`)
    }
  }

  // Proceed with validated data
  // ...
})
```

Never trust renderer input—it could be compromised.

### File System Operations

File operations use workspace-relative paths when possible:

```typescript
// Bad: Arbitrary path from renderer
const filePath = payload.path
fs.writeFileSync(filePath, data)

// Good: Constrain to workspace
const workspaceDir = getWorkspaceDir()
const fileName = sanitizeFilename(payload.name)
const filePath = join(workspaceDir, '.attachments', fileName)
fs.writeFileSync(filePath, data)
```

### Filename Sanitization

User-provided filenames must be sanitized:

```typescript
function sanitizeFilename(name: string): string {
  // Remove path separators
  let sanitized = name.replace(/[/\\]/g, '_')

  // Remove illegal characters
  sanitized = sanitized.replace(/[<>:"|?*\x00-\x1F]/g, '')

  // Remove leading/trailing dots and spaces
  sanitized = sanitized.replace(/^[.\s]+|[.\s]+$/g, '')

  // Ensure not empty
  if (!sanitized) {
    sanitized = 'unnamed'
  }

  return sanitized
}
```

This prevents path traversal attacks and ensures filenames work on all platforms.

### API Key Storage

API keys are stored in the config file with appropriate permissions:

```typescript
export function setApiKey(apiKey: string): void {
  const config = loadConfig()
  config.apiKey = apiKey
  saveConfig(config)

  // On Unix, restrict permissions to owner-only
  if (process.platform !== 'win32') {
    fs.chmodSync(CONFIG_FILE, 0o600)  // rw-------
  }
}
```

The config file is readable only by the user, preventing other accounts from accessing API keys.

## 3.10 Conclusion

The main process orchestrates Claude Agent Desktop's core functionality:

- **Window Management**: Creating, positioning, and persisting window state
- **SDK Integration**: Streaming conversations with Claude using async generators
- **Configuration**: Layered settings with environment consistency
- **Persistence**: File-based conversation storage
- **Updates**: Automatic update checks and installation
- **Security**: Input validation, output sanitization, and filesystem constraints

Understanding the main process is key to understanding Claude Agent Desktop. It's the trusted core that everything else builds upon. In the next chapter, we'll explore the preload script—the secure bridge that connects this backend to the React frontend.

---

# Chapter 4: Preload Scripts and IPC

## 4.1 The Role of the Preload Script

The preload script (`src/preload/index.ts`) is Electron's security gatekeeper. It runs in a privileged context with access to both Node.js and browser APIs, acting as the sole communication bridge between the untrusted renderer process and the trusted main process.

Think of it as an API gateway: the renderer can only call functions explicitly exposed through the preload script, and the preload script carefully validates and forwards these requests to the main process.

## 4.2 Context Bridge Architecture

Electron's `contextBridge` API allows safe exposure of functions to the renderer:

```typescript
import { contextBridge, ipcRenderer } from 'electron'

// Expose API to window.electron in renderer
contextBridge.exposeInMainWorld('electron', {
  // Chat operations
  chat: {
    sendMessage: (payload: SendMessagePayload) =>
      ipcRenderer.invoke('chat:send-message', payload),

    stopMessage: () =>
      ipcRenderer.invoke('chat:stop-message'),

    resetSession: (resumeSessionId?: string) =>
      ipcRenderer.invoke('chat:reset-session', resumeSessionId),

    getModelPreference: () =>
      ipcRenderer.invoke('chat:get-model-preference'),

    setModelPreference: (preference: ChatModelPreference) =>
      ipcRenderer.invoke('chat:set-model-preference', preference),

    // Event listeners for streaming
    onMessageChunk: (callback: (data: { text: string }) => void) => {
      const handler = (_: any, data: any) => callback(data)
      ipcRenderer.on('chat:message-chunk', handler)
      return () => ipcRenderer.removeListener('chat:message-chunk', handler)
    },

    onThinkingStart: (callback: (data: { streamIndex: number }) => void) => {
      const handler = (_: any, data: any) => callback(data)
      ipcRenderer.on('chat:thinking-start', handler)
      return () => ipcRenderer.removeListener('chat:thinking-start', handler)
    },

    // ... more event listeners
  },

  // Configuration operations
  config: {
    getWorkspaceDir: () => ipcRenderer.invoke('config:get-workspace-dir'),
    setWorkspaceDir: (dir: string) =>
      ipcRenderer.invoke('config:set-workspace-dir', dir),
    getApiKeyStatus: () => ipcRenderer.invoke('config:get-api-key-status'),
    setApiKey: (key: string) => ipcRenderer.invoke('config:set-api-key', key),
    // ... more config methods
  },

  // Conversation operations
  conversation: {
    list: () => ipcRenderer.invoke('conversation:list'),
    create: (messages: unknown[], sessionId?: string) =>
      ipcRenderer.invoke('conversation:create', messages, sessionId),
    get: (id: string) => ipcRenderer.invoke('conversation:get', id),
    update: (id: string, title?: string, messages?: unknown[], sessionId?: string) =>
      ipcRenderer.invoke('conversation:update', id, { title, messages, sessionId }),
    delete: (id: string) => ipcRenderer.invoke('conversation:delete', id),
  },

  // Navigation events from main
  onNavigate: (callback: (view: string) => void) => {
    const handler = (_: any, view: string) => callback(view)
    ipcRenderer.on('navigate', handler)
    return () => ipcRenderer.removeListener('navigate', handler)
  }
})
```

## 4.3 Type Safety Across the Bridge

The preload bridge maintains end-to-end type safety. TypeScript types defined in `src/shared/types/` ensure both sides of the bridge agree on data structures:

```typescript
// src/shared/types/ipc.ts
export interface SendMessagePayload {
  text: string
  attachments: Array<{
    name: string
    path: string
    bytes: number
  }>
}

export interface ToolUse {
  id: string
  type: string
  input: Record<string, unknown>
}

export type ChatModelPreference = 'fast' | 'smart'
```

These types are used everywhere:
- **Renderer**: TypeScript knows what `window.electron.chat.sendMessage()` expects
- **Preload**: TypeScript validates the payload forwarded to main
- **Main**: Handler receives properly typed data

## 4.4 Event Listener Pattern

The streaming architecture requires bidirectional communication. While `ipcRenderer.invoke()` handles request-response, `ipcRenderer.on()` handles server-to-client events.

The pattern returns an unsubscribe function for cleanup:

```typescript
onMessageChunk: (callback) => {
  const handler = (_: any, data: any) => callback(data)
  ipcRenderer.on('chat:message-chunk', handler)

  // Return cleanup function
  return () => ipcRenderer.removeListener('chat:message-chunk', handler)
}
```

React components use this in `useEffect`:

```typescript
useEffect(() => {
  const unsubscribe = window.electron.chat.onMessageChunk((data) => {
    // Handle chunk
  })

  return unsubscribe  // Cleanup on unmount
}, [])
```

## 4.5 Security Benefits

The preload's context isolation provides defense in depth:

**What's Exposed:**
- Specific, typed function calls
- Event listeners for known channels
- No direct access to `ipcRenderer` or `require()`

**What's Protected:**
- Filesystem access (only through approved handlers)
- Process spawning (cannot execute arbitrary commands)
- Environment variables (cannot read `process.env` directly)
- Native modules (cannot load arbitrary .node files)

Even if an attacker compromises the renderer through XSS:
- They cannot call `ipcRenderer.invoke()` directly
- They cannot listen to arbitrary IPC channels
- They can only use the explicitly exposed API

This makes exploit chains significantly harder.

---

# Chapter 5: The Renderer Process and UI

## 5.1 React Application Structure

The renderer process (`src/renderer/`) is a standard React 19 application with TypeScript and Tailwind CSS. It's architected as a single-page application with two main views: Chat and Settings.

### Application Root

```typescript
// src/renderer/App.tsx
export default function App() {
  const [currentView, setCurrentView] = useState<'chat' | 'settings'>('chat')

  useEffect(() => {
    // Listen for navigation from main process (menu clicks)
    const unsubscribe = window.electron.onNavigate((view) => {
      setCurrentView(view as 'chat' | 'settings')
    })
    return unsubscribe
  }, [])

  return (
    <div className="h-screen">
      {currentView === 'chat' ? <Chat /> : <Settings />}
    </div>
  )
}
```

## 5.2 The Chat Page

The Chat page (`src/renderer/pages/Chat.tsx`) is the heart of the UI. It manages:
- Message history display
- User input and file attachments
- Real-time streaming updates
- Conversation loading and saving
- Model selection

### State Management

```typescript
const Chat: React.FC = () => {
  const [messages, setMessages] = useState<Message[]>([])
  const [inputText, setInputText] = useState('')
  const [pendingAttachments, setPendingAttachments] = useState<PendingAttachment[]>([])
  const [currentConversationId, setCurrentConversationId] = useState<string | null>(null)
  const [sessionId, setSessionId] = useState<string | null>(null)
  const [modelPreference, setModelPreference] = useState<ChatModelPreference>('smart')
  const [workspaceDir, setWorkspaceDir] = useState('')

  // Custom hook handles streaming
  const { isLoading } = useClaudeChat(messages, setMessages, sessionId, setSessionId)

  // ... component logic
}
```

### Sending Messages

```typescript
const handleSend = async () => {
  if (!inputText.trim() && pendingAttachments.length === 0) return

  // Build user message
  const userMessage: Message = {
    id: generateId(),
    role: 'user',
    content: inputText,
    timestamp: new Date(),
    attachments: pendingAttachments.map(a => ({
      name: a.name,
      path: a.path,
      bytes: a.bytes
    }))
  }

  // Optimistically add to UI
  setMessages(prev => [...prev, userMessage])

  // Clear input
  setInputText('')
  setPendingAttachments([])

  // Send to main process
  try {
    await window.electron.chat.sendMessage({
      text: inputText,
      attachments: pendingAttachments
    })
  } catch (error) {
    console.error('Failed to send message:', error)
    // Could show error UI
  }
}
```

### File Attachment Handling

```typescript
const handleFileSelect = async (files: File[]) => {
  for (const file of files) {
    // Validate size
    if (file.size > MAX_ATTACHMENT_BYTES) {
      alert(`File too large: ${file.name}`)
      continue
    }

    // Generate preview for images
    let previewUrl: string | undefined
    if (file.type.startsWith('image/')) {
      previewUrl = await generateImagePreview(file)
    }

    // Add to pending attachments
    setPendingAttachments(prev => [...prev, {
      name: file.name,
      path: file.path,  // Electron provides file.path
      bytes: file.size,
      previewUrl
    }])
  }
}

const generateImagePreview = (file: File): Promise<string> => {
  return new Promise((resolve) => {
    const reader = new FileReader()
    reader.onload = () => resolve(reader.result as string)
    reader.readAsDataURL(file)
  })
}
```

### Conversation Persistence

Messages are automatically saved to the conversation database:

```typescript
// Debounced save function
const debouncedSave = useMemo(
  () => debounce(async (msgs: Message[], convId: string | null, sessId: string | null) => {
    if (msgs.length === 0) return

    if (convId) {
      // Update existing conversation
      await window.electron.conversation.update(convId, undefined, msgs, sessId)
    } else {
      // Create new conversation
      const conv = await window.electron.conversation.create(msgs, sessId)
      setCurrentConversationId(conv.id)
    }
  }, 1000),
  []
)

// Trigger save on message changes
useEffect(() => {
  debouncedSave(messages, currentConversationId, sessionId)
}, [messages, currentConversationId, sessionId, debouncedSave])
```

## 5.3 The useClaudeChat Hook

This custom hook (`src/renderer/hooks/useClaudeChat.ts`) manages the streaming conversation state:

```typescript
export function useClaudeChat(
  messages: Message[],
  setMessages: React.Dispatch<React.SetStateAction<Message[]>>,
  sessionId: string | null,
  setSessionId: React.Dispatch<React.SetStateAction<string | null>>
) {
  const [isLoading, setIsLoading] = useState(false)

  useEffect(() => {
    // Subscribe to message chunks
    const unsubChunk = window.electron.chat.onMessageChunk(({ text }) => {
      setMessages(prev => {
        const lastMsg = prev[prev.length - 1]
        if (lastMsg?.role !== 'assistant') {
          // Create new assistant message
          return [...prev, {
            id: generateId(),
            role: 'assistant',
            content: [{ type: 'text', text }],
            timestamp: new Date()
          }]
        } else {
          // Append to existing message
          const updated = [...prev]
          const content = updated[updated.length - 1].content as ContentBlock[]
          const lastBlock = content[content.length - 1]

          if (lastBlock?.type === 'text') {
            lastBlock.text += text
          } else {
            content.push({ type: 'text', text })
          }

          return updated
        }
      })
    })

    // Subscribe to thinking
    const unsubThinking = window.electron.chat.onThinkingChunk(({ streamIndex, delta }) => {
      setMessages(prev => {
        // Find or create thinking block
        // ... complex state update logic
      })
    })

    // Subscribe to tool usage
    const unsubToolStart = window.electron.chat.onToolUseStart(({ tool }) => {
      setMessages(prev => {
        // Add tool_use content block
        // ...
      })
    })

    // Subscribe to completion
    const unsubComplete = window.electron.chat.onMessageComplete(() => {
      setIsLoading(false)
    })

    // Subscribe to session updates
    const unsubSession = window.electron.chat.onSessionUpdated(({ sessionId: newSessionId }) => {
      setSessionId(newSessionId)
    })

    // Cleanup all subscriptions
    return () => {
      unsubChunk()
      unsubThinking()
      unsubToolStart()
      unsubComplete()
      unsubSession()
      // ... more unsubscribes
    }
  }, [setMessages, setSessionId])

  return { isLoading }
}
```

## 5.4 Tool Visualizations

Each tool Claude uses has a custom React component for visualization:

```typescript
// src/renderer/components/tools/BashTool.tsx
export const BashTool: React.FC<{ tool: ToolUseSimple }> = ({ tool }) => {
  const input = tool.parsedInput as { command?: string }

  return (
    <CollapsibleTool
      title="Bash"
      icon={Terminal}
      badge={getBadge('Bash')}
      input={tool.inputJson}
      result={tool.result}
      isLoading={tool.isLoading}
      isError={tool.isError}
    >
      {input.command && (
        <div className="font-mono text-sm bg-gray-900 text-green-400 p-3 rounded">
          $ {input.command}
        </div>
      )}
    </CollapsibleTool>
  )
}
```

Tool components provide:
- **Visual Identity**: Icon and color scheme per tool type
- **Input Display**: Formatted display of tool parameters
- **Result Display**: Syntax-highlighted output
- **Loading States**: Spinners while tools execute
- **Error States**: Red highlighting for failures

## 5.5 Settings Page

The Settings page (`src/renderer/pages/Settings.tsx`) provides a clean interface for configuration:

```typescript
const Settings: React.FC = () => {
  const [workspaceDir, setWorkspaceDir] = useState('')
  const [apiKeyMasked, setApiKeyMasked] = useState('')
  const [newApiKey, setNewApiKey] = useState('')
  const [modelPreference, setModelPreference] = useState<ChatModelPreference>('smart')
  const [debugMode, setDebugMode] = useState(false)
  const [saveStatus, setSaveStatus] = useState<'idle' | 'saving' | 'saved' | 'error'>('idle')

  // Load settings on mount
  useEffect(() => {
    loadSettings()
  }, [])

  const loadSettings = async () => {
    const [ws, apiStatus, model, debug] = await Promise.all([
      window.electron.config.getWorkspaceDir(),
      window.electron.config.getApiKeyStatus(),
      window.electron.chat.getModelPreference(),
      window.electron.config.getDebugMode()
    ])

    setWorkspaceDir(ws)
    setApiKeyMasked(apiStatus.maskedKey || '')
    setModelPreference(model)
    setDebugMode(debug)
  }

  const handleSaveWorkspace = async () => {
    try {
      setSaveStatus('saving')
      await window.electron.config.setWorkspaceDir(workspaceDir)
      setSaveStatus('saved')
      setTimeout(() => setSaveStatus('idle'), 2000)
    } catch (error) {
      setSaveStatus('error')
    }
  }

  // ... more handlers

  return (
    <div className="h-screen bg-gray-50 overflow-y-auto">
      <div className="max-w-2xl mx-auto py-8 px-4">
        <h1 className="text-2xl font-semibold mb-6">Settings</h1>

        {/* Workspace Directory */}
        <section className="bg-white rounded-lg p-6 mb-4">
          <h2 className="text-lg font-medium mb-2">Workspace Directory</h2>
          <p className="text-sm text-gray-600 mb-4">
            Location where Claude Agent will store files and execute commands.
          </p>
          <input
            type="text"
            value={workspaceDir}
            onChange={(e) => setWorkspaceDir(e.target.value)}
            className="w-full border rounded px-3 py-2 mb-2"
          />
          <button onClick={handleSaveWorkspace} className="btn-primary">
            Save
          </button>
          {saveStatus === 'saved' && <span className="text-green-600 ml-2">✓ Saved</span>}
        </section>

        {/* API Key */}
        <section className="bg-white rounded-lg p-6 mb-4">
          <h2 className="text-lg font-medium mb-2">Anthropic API Key</h2>
          <p className="text-sm text-gray-600 mb-4">
            Your API key is stored locally and never sent anywhere except Anthropic.
          </p>
          {apiKeyMasked ? (
            <div className="text-sm mb-2">Current key: {apiKeyMasked}</div>
          ) : (
            <div className="text-sm text-gray-500 mb-2">No API key set</div>
          )}
          <input
            type="password"
            value={newApiKey}
            onChange={(e) => setNewApiKey(e.target.value)}
            placeholder="sk-ant-..."
            className="w-full border rounded px-3 py-2 mb-2"
          />
          <button onClick={handleSaveApiKey} className="btn-primary">
            Update API Key
          </button>
        </section>

        {/* Model Preference */}
        <section className="bg-white rounded-lg p-6 mb-4">
          <h2 className="text-lg font-medium mb-2">Model Preference</h2>
          <div className="space-y-2">
            <label className="flex items-center">
              <input
                type="radio"
                checked={modelPreference === 'fast'}
                onChange={() => handleModelChange('fast')}
                className="mr-2"
              />
              Fast (Claude Haiku) - Quick responses
            </label>
            <label className="flex items-center">
              <input
                type="radio"
                checked={modelPreference === 'smart'}
                onChange={() => handleModelChange('smart')}
                className="mr-2"
              />
              Smart (Claude Sonnet) - More capable
            </label>
          </div>
        </section>
      </div>
    </div>
  )
}
```

---

# Chapter 6: The Skills System

## 6.1 What Are Skills?

Skills are pre-packaged agent capabilities that extend what Claude can do. Each skill is a self-contained unit with:
- Metadata describing its purpose
- Executable tools (compiled TypeScript binaries)
- Documentation and examples
- Resource files (templates, schemas, etc.)

Skills live in `.claude/skills/` and are synced to the workspace at app launch.

## 6.2 Built-in Skills

### workspace-tools

A simple skill demonstrating the pattern:

```
.claude/skills/workspace-tools/
├── SKILL.md           # Metadata
└── scripts/
    └── list-directory.ts  # Tool implementation
```

The tool is a TypeScript file compiled to a standalone binary:

```typescript
// list-directory.ts
import { readdir, stat } from 'fs/promises'
import { join } from 'path'

interface Options {
  path: string
  depth: number
  json: boolean
}

async function listDirectory(path: string, depth: number, currentDepth = 0): Promise<any> {
  if (currentDepth >= depth) return null

  const entries = await readdir(path)
  const result = []

  for (const entry of entries) {
    const fullPath = join(path, entry)
    const stats = await stat(fullPath)

    if (stats.isDirectory()) {
      const children = await listDirectory(fullPath, depth, currentDepth + 1)
      result.push({ name: entry, type: 'directory', children })
    } else {
      result.push({ name: entry, type: 'file', size: stats.size })
    }
  }

  return result
}

// CLI interface
const args = process.argv.slice(2)
const options: Options = {
  path: args.find(a => a.startsWith('--path='))?.split('=')[1] || '.',
  depth: parseInt(args.find(a => a.startsWith('--depth='))?.split('=')[1] || '2'),
  json: args.includes('--json')
}

const tree = await listDirectory(options.path, options.depth)
console.log(JSON.stringify(tree, null, 2))
```

### Advanced Skills: pdf, xlsx, docx

These skills provide sophisticated document manipulation:

- **PDF**: Extract text/tables, merge/split PDFs, fill forms, OCR
- **XLSX**: Create spreadsheets, manipulate formulas, analyze data
- **DOCX**: Edit Word documents, track changes, manage comments

Each includes comprehensive documentation and multiple tools.

## 6.3 Skill Compilation

Skills are compiled by `scripts/buildSkills.js`:

```javascript
// Find all TypeScript files in skills
const skillFiles = glob.sync('.claude/skills/*/scripts/*.ts')

for (const file of skillFiles) {
  const outFile = file.replace('.ts', '').replace('.claude', 'out/.claude')

  // Compile with Bun
  execSync(`bun build --compile --outfile ${outFile} ${file}`, {
    stdio: 'inherit'
  })

  // On Windows, add .exe extension
  if (process.platform === 'win32') {
    fs.renameSync(outFile, outFile + '.exe')
  }

  // Make executable on Unix
  if (process.platform !== 'win32') {
    fs.chmodSync(outFile, 0o755)
  }
}

// Copy non-TypeScript files (docs, templates, etc.)
const resourceFiles = glob.sync('.claude/skills/**/*', {
  ignore: ['.claude/skills/**/scripts/*.ts']
})

for (const file of resourceFiles) {
  const dest = file.replace('.claude', 'out/.claude')
  fs.copyFileSync(file, dest)
}
```

## 6.4 Using Skills

Claude uses skills through the Skill tool:

```
User: "Extract text from report.pdf"

Claude: <thinking>
I need to extract text from a PDF. I'll use the pdf skill.
</thinking>

<tool_use>
{
  "type": "Skill",
  "input": {
    "skill": "pdf",
    "tool": "extract-text",
    "args": ["--file=report.pdf", "--output=text.txt"]
  }
}
</tool_use>
```

The Claude Agent SDK:
1. Locates `.claude/skills/pdf/scripts/extract-text` in the workspace
2. Executes the binary with provided arguments
3. Captures stdout/stderr
4. Returns result to Claude

---

# Chapter 7: Build System and Scripts

## 7.1 Development vs Production

The build system handles two environments:

**Development** (`bun run dev`):
- Vite dev server with HMR
- Main process rebuilds on changes
- Skills compiled once at startup
- Binaries loaded from `resources/`

**Production** (`bun run build`):
- Optimized bundles for all processes
- All dependencies copied to output
- Skills compiled and bundled
- Binaries included in installer

## 7.2 Build Scripts

### preDev.js

Runs before development:

```javascript
// Download runtime binaries (bun, uv, git, msys2)
await downloadRuntimeBinaries()

// Create output directory
fs.mkdirSync('out', { recursive: true })

// Compile skills
await buildSkills()

console.log('Development environment ready')
```

### beforeBuild.js

Runs before production build:

```javascript
// Download binaries for target platform
await downloadRuntimeBinaries()

// Copy ALL runtime dependencies to out/node_modules
// This ensures production build has everything
const rootPackageJson = JSON.parse(fs.readFileSync('package.json'))
const deps = Object.keys(rootPackageJson.dependencies || {})

for (const dep of deps) {
  const src = `node_modules/${dep}`
  const dest = `out/node_modules/${dep}`
  fs.cpSync(src, dest, { recursive: true })
}

// Handle optional platform-specific sharp binaries
// These are large and platform-specific
if (fs.existsSync('node_modules/@img/sharp-darwin-arm64')) {
  fs.cpSync(
    'node_modules/@img/sharp-darwin-arm64',
    'out/node_modules/@img/sharp-darwin-arm64',
    { recursive: true }
  )
}

// Compile skills
await buildSkills()
```

### afterPack.js

Post-packaging validation:

```javascript
// Confirm .claude directory present
const claudePath = join(appOutDir, 'resources', 'app.asar.unpacked', 'out', '.claude')
if (!fs.existsSync(claudePath)) {
  throw new Error('.claude directory missing from build!')
}

// Trim unused vendor assets
const vendorPath = join(appOutDir, 'resources', 'app.asar.unpacked', 'node_modules')
// Remove unused platform-specific binaries, docs, etc.
```

## 7.3 Runtime Binary Downloads

`downloadRuntimeBinaries.js` fetches platform-specific tools:

```javascript
const BINARIES = {
  bun: {
    version: '1.0.22',
    urls: {
      darwin: 'https://github.com/oven-sh/bun/releases/download/...',
      linux: '...',
      win32: '...'
    }
  },
  uv: {
    version: '0.1.6',
    urls: { /* ... */ }
  },
  // Windows-only
  'git-portable': {
    version: '2.43.0',
    urls: { win32: '...' }
  },
  msys2: {
    version: '20231026',
    urls: { win32: '...' }
  }
}

for (const [name, config] of Object.entries(BINARIES)) {
  // Check if version already downloaded
  const versionFile = `resources/.${name}-version`
  const currentVersion = fs.existsSync(versionFile)
    ? fs.readFileSync(versionFile, 'utf8').trim()
    : null

  if (currentVersion === config.version) {
    console.log(`${name} already at version ${config.version}`)
    continue
  }

  // Download and extract
  const url = config.urls[process.platform]
  if (!url) {
    console.log(`${name} not available for ${process.platform}`)
    continue
  }

  console.log(`Downloading ${name} ${config.version}...`)
  await downloadAndExtract(url, `resources/${name}`)

  // Save version
  fs.writeFileSync(versionFile, config.version)
}
```

---

# Chapter 8: Configuration and Settings

## 8.1 Configuration Layers

Claude Agent Desktop uses a three-tier configuration system:

1. **Environment Variables** (highest priority)
   - Temporary overrides
   - CI/CD flexibility
   - No persistence

2. **Config File** (middle priority)
   - User preferences
   - Persisted across sessions
   - Platform-specific location

3. **Hardcoded Defaults** (lowest priority)
   - Fallback values
   - Ensure app always works

## 8.2 Configuration File

Location: `{userData}/config.json`

```json
{
  "workspaceDir": "/Users/username/Desktop/my-workspace",
  "apiKey": "sk-ant-...",
  "modelPreference": "smart",
  "debugMode": false
}
```

## 8.3 Security Considerations

- **File Permissions**: Config file set to 0600 (owner read/write only) on Unix
- **API Key Masking**: UI shows only last 4 characters
- **Env Var Masking**: Sensitive variables hidden in diagnostics
- **No Logging**: API keys never logged to console

---

# Chapter 9: Development Workflow

## 9.1 Getting Started

```bash
# Clone repository
git clone https://github.com/anthropics/claude-agent-desktop

# Install dependencies
bun install

# Run development server
bun run dev
```

## 9.2 Development Commands

```bash
bun run dev         # Start dev server with HMR
bun run build       # Production build
bun run typecheck   # TypeScript validation
bun run lint        # ESLint checks
bun run format      # Prettier formatting
bun run test        # Run tests
```

## 9.3 Adding Features

### Adding a New IPC Handler

1. Define types in `src/shared/types/ipc.ts`
2. Create handler in `src/main/handlers/`
3. Register in `src/main/index.ts`
4. Expose in `src/preload/index.ts`
5. Use in renderer components

### Adding a New Skill

1. Create `.claude/skills/{skill-name}/SKILL.md`
2. Add TypeScript tools in `.claude/skills/{skill-name}/scripts/`
3. Run `bun run dev` to compile
4. Skills available immediately in app

### Adding a Tool Visualization

1. Create component in `src/renderer/components/tools/`
2. Add to `toolBadgeConfig.tsx` for icon/color
3. Use in `Message.tsx` for rendering

## 9.4 Code Quality

The codebase enforces quality through:

- **TypeScript Strict Mode**: Catches errors at compile time
- **ESLint**: Enforces consistent code style
- **Prettier**: Auto-formats code
- **Pre-commit Hooks**: Could be added for automatic checks

---

# Chapter 10: Conclusion and Future Directions

## 10.1 What We've Built

Claude Agent Desktop represents a complete, production-ready desktop application that:

- Wraps a powerful AI SDK in an accessible interface
- Handles real-time streaming with complex state management
- Bundles all dependencies for zero-config installation
- Maintains security through process isolation
- Provides extensibility via skills system
- Delivers updates automatically
- Works consistently across platforms

## 10.2 Architectural Lessons

Key takeaways from this project:

**Process Isolation Works**: The Electron security model (main/preload/renderer) effectively separates trusted and untrusted code.

**TypeScript Everywhere**: End-to-end typing catches bugs before they reach users.

**Streaming is Worth It**: The complexity of streaming architecture pays off in superior UX.

**Bundle Dependencies**: Users shouldn't install development tools. Bundle everything.

**Skills Pattern Scales**: The skills system makes extending functionality easy.

## 10.3 Future Enhancements

Potential directions for evolution:

### Enhanced UI

- **Dark Mode**: Tailwind CSS already supports it
- **Syntax Highlighting**: Better code display in messages
- **Rich Attachments**: Preview more file types inline
- **Conversation Search**: Full-text search across history

### Advanced Features

- **Multi-Workspace**: Switch between different projects
- **Custom Skills**: UI for installing community skills
- **Collaboration**: Share conversations with teammates
- **Prompt Library**: Save and reuse common prompts

### Performance

- **Virtual Scrolling**: Handle thousands of messages efficiently
- **Lazy Loading**: Load conversations on demand
- **Worker Threads**: Offload heavy processing

### Platform Integration

- **System Tray**: Run in background, quick access
- **URL Handlers**: Open `claude://` links
- **Context Menu**: Right-click to send files to Claude

## 10.4 Contributing

The architecture is designed for contribution:

- **Clear Boundaries**: Main/Preload/Renderer separation is obvious
- **Strong Typing**: TypeScript prevents many integration bugs
- **Modular Skills**: Easy to add without touching core
- **Good Documentation**: This book plus inline comments

## 10.5 Final Thoughts

Building Claude Agent Desktop involved navigating the intersection of:
- Desktop application development (Electron)
- Modern web technologies (React, TypeScript, Vite)
- AI integration (Claude Agent SDK)
- Cross-platform compatibility (macOS, Windows, Linux)
- Build systems (Bun, electron-builder)
- Security (IPC isolation, input validation)

The result is an application that makes powerful AI capabilities accessible to everyone, not just developers comfortable with command-line tools and APIs.

The patterns and techniques demonstrated here—streaming architecture, process isolation, dependency bundling, skills systems—are applicable far beyond AI chat applications. Whether building developer tools, creative software, or enterprise applications, the lessons from Claude Agent Desktop can inform better architectural decisions.

As AI continues to evolve, applications like this will bridge the gap between cutting-edge capabilities and everyday users. The future of software is increasingly about orchestrating AI agents to accomplish complex tasks, and desktop applications provide the perfect environment for this interaction.

---

## Appendix: Key Files Reference

### Main Process
- `src/main/index.ts` - Entry point, window management
- `src/main/lib/config.ts` - Configuration management
- `src/main/lib/claude-session.ts` - SDK integration
- `src/main/lib/conversation-db.ts` - Persistence
- `src/main/handlers/` - IPC handlers

### Preload
- `src/preload/index.ts` - Context bridge

### Renderer
- `src/renderer/App.tsx` - Root component
- `src/renderer/pages/Chat.tsx` - Main interface
- `src/renderer/pages/Settings.tsx` - Configuration UI
- `src/renderer/hooks/useClaudeChat.ts` - Streaming logic

### Build
- `scripts/preDev.js` - Development setup
- `scripts/beforeBuild.js` - Production build prep
- `scripts/buildSkills.js` - Skill compilation
- `scripts/downloadRuntimeBinaries.js` - Binary fetching

### Configuration
- `electron.vite.config.ts` - Build configuration
- `tsconfig.json` - TypeScript configuration
- `package.json` - Dependencies and scripts

---

**End of Book**

This comprehensive guide has covered every major aspect of Claude Agent Desktop, from high-level architecture to implementation details. Armed with this knowledge, you can confidently explore the codebase, add features, fix bugs, or use these patterns in your own applications.

Happy coding!
