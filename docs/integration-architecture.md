# How Oh My OpenCode Integrates with OpenCode

This document explains the technical architecture of how oh-my-opencode integrates on top of OpenCode to create a comprehensive AI agent development harness.

---

## Table of Contents

- [Overview](#overview)
- [Plugin System Integration](#plugin-system-integration)
- [Architecture Layers](#architecture-layers)
- [Lifecycle Hooks](#lifecycle-hooks)
- [Tool Registration](#tool-registration)
- [Configuration System](#configuration-system)
- [Installation & Loading](#installation--loading)
- [Integration Points](#integration-points)

---

## Overview

Oh My OpenCode is an **OpenCode plugin** - a JavaScript/TypeScript module that extends OpenCode's capabilities through a well-defined plugin API. Think of it as "oh-my-zsh for OpenCode" - a batteries-included configuration that transforms the base platform into a production-ready AI development environment.

**Key Integration Pattern:**
```
OpenCode (Base Platform)
    ↓
@opencode-ai/plugin API
    ↓
oh-my-opencode (Plugin Implementation)
    ↓
40+ Hooks + 25+ Tools + 11 Agents + MCPs
```

---

## Plugin System Integration

### 1. Plugin Contract

Oh My OpenCode implements the `Plugin` interface from `@opencode-ai/plugin`:

```typescript
// src/index.ts
import type { Plugin } from "@opencode-ai/plugin";

const OhMyOpenCodePlugin: Plugin = async (ctx) => {
  // Initialize hooks, tools, agents, MCPs
  
  return {
    tools: [...],      // Custom tools
    agents: [...],     // AI agents
    hooks: {           // Lifecycle hooks
      "session.create": async (input, output) => { ... },
      "session.stop": async (input, output) => { ... },
      "user-prompt.submit": async (input, output) => { ... },
      "tool.execute.before": async (input, output) => { ... },
      "tool.execute.after": async (input, output) => { ... },
      // ... 40+ hooks total
    }
  };
};

export default OhMyOpenCodePlugin;
```

### 2. NPM Package Structure

```json
// package.json
{
  "name": "oh-my-opencode",
  "main": "dist/index.js",        // Plugin entry point
  "types": "dist/index.d.ts",     // TypeScript definitions
  "bin": {
    "oh-my-opencode": "./bin/oh-my-opencode.js"  // CLI installer
  },
  "dependencies": {
    "@opencode-ai/plugin": "^1.1.19",  // Plugin SDK
    "@opencode-ai/sdk": "^1.1.19"      // Core SDK
  }
}
```

### 3. Registration

Users install the plugin via OpenCode's configuration:

```json
// ~/.config/opencode/opencode.json
{
  "plugin": [
    "oh-my-opencode"  // NPM package name
  ]
}
```

OpenCode automatically:
1. Resolves the NPM package
2. Loads `dist/index.js`
3. Calls the default export with context
4. Registers returned tools, agents, and hooks

---

## Architecture Layers

Oh My OpenCode extends OpenCode with multiple architectural layers:

```
┌─────────────────────────────────────────────────────────┐
│                     User Interface                       │
│              (OpenCode CLI/VSCode Extension)             │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                    OpenCode Core                         │
│  • Session Management  • Message Routing  • Tool Exec   │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│              Oh My OpenCode Plugin Layer                 │
├─────────────────────────────────────────────────────────┤
│  Lifecycle Hooks (40+)                                   │
│  ├─ session.create/stop                                  │
│  ├─ user-prompt.submit (context injection)              │
│  ├─ tool.execute.before/after (validation)              │
│  ├─ experimental.session.compacting                     │
│  └─ Claude Code compatibility hooks                     │
├─────────────────────────────────────────────────────────┤
│  Tools (25+)                                             │
│  ├─ delegate-task (multi-agent orchestration)           │
│  ├─ lsp (Language Server Protocol)                      │
│  ├─ ast-grep (AST-aware code search)                    │
│  ├─ background-task (parallel agents)                   │
│  ├─ session-manager (history search)                    │
│  └─ grep/glob (fast search)                             │
├─────────────────────────────────────────────────────────┤
│  Agents (11)                                             │
│  ├─ Sisyphus (orchestrator, Opus 4.6)                   │
│  ├─ Hephaestus (autonomous worker, GPT-5.3 Codex)       │
│  ├─ Atlas (master orchestrator, Sonnet 4.5)             │
│  ├─ Prometheus (planner, Opus 4.6)                      │
│  ├─ Oracle (debugging, GPT-5.2)                         │
│  ├─ Librarian (docs/GitHub, GLM-4.7)                    │
│  ├─ Explore (fast grep, Grok Code)                      │
│  └─ Multimodal Looker (PDF/images, Gemini 3 Flash)      │
├─────────────────────────────────────────────────────────┤
│  Features                                                │
│  ├─ Background Agent Manager (parallel execution)       │
│  ├─ Skill/MCP Manager (Claude Code compat)              │
│  ├─ Context Injector (AGENTS.md, README.md)             │
│  ├─ Todo Continuation Enforcer                          │
│  └─ Comment Checker (code quality)                      │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│              External Integrations                       │
│  ├─ LSP Servers (TypeScript, Python, Go, etc.)          │
│  ├─ MCPs (websearch, context7, grep_app)                │
│  └─ AST-Grep CLI                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Lifecycle Hooks

Oh My OpenCode taps into OpenCode's lifecycle through **40+ hooks** that intercept key events:

### Session Lifecycle

```typescript
hooks: {
  // When a new session starts
  "session.create": async (input, output) => {
    setMainSession(input.sessionID);
    initTaskToastManager(ctx);
    // Initialize background task manager, LSP, etc.
  },
  
  // When session ends
  "session.stop": async (input, output) => {
    await backgroundManager?.stopAll(input.sessionID);
    await skillMcpManager?.shutdown();
    clearSessionAgent(input.sessionID);
  }
}
```

### Message Processing

```typescript
hooks: {
  // Before user prompt is processed
  "user-prompt.submit": async (input, output) => {
    // Inject context (AGENTS.md, README.md, rules)
    contextCollector.collect();
    
    // Transform messages (add system prompts, context)
    output.messages = await transformMessages(output.messages);
    
    // Detect keywords ("ultrawork", "ulw")
    detectKeywords(input.text);
  }
}
```

### Tool Execution

```typescript
hooks: {
  // Before tool execution
  "tool.execute.before": async (input, output) => {
    // Validate inputs
    // Check for interactive bash sessions
    // Enforce continuation rules
  },
  
  // After tool execution
  "tool.execute.after": async (input, output) => {
    // Truncate large outputs
    // Check comments in generated code
    // Inject directory context
    // Monitor context window usage
  }
}
```

### Specialized Hooks

- **`experimental.session.compacting`** - Preserve TODOs during context compaction
- **`think-mode`** - Enable deep reasoning mode
- **`ralph-loop`** - Autonomous task iteration
- **`atlas`** - Master orchestration hook for work plans
- **`comment-checker`** - Prevent AI-generated comment slop

---

## Tool Registration

Oh My OpenCode registers **25+ custom tools** that become available to AI agents:

### Example: delegate-task Tool

```typescript
// src/tools/delegate-task/
const delegateTask: ToolDefinition = {
  name: "delegate-task",
  description: "Delegate tasks to specialized agents or categories",
  parameters: {
    type: "object",
    properties: {
      agent: { 
        type: "string",
        enum: ["oracle", "librarian", "explore", "frontend"]
      },
      category: {
        type: "string",
        enum: ["visual", "business-logic", "quick", "unspecified"]
      },
      prompt: { type: "string" }
    }
  },
  execute: async (args) => {
    // Route to specialized agent based on category/agent
    return await executor.execute(args);
  }
};
```

### Tool Categories

| Category | Tools |
|----------|-------|
| **Multi-Agent** | `delegate-task`, `call_omo_agent`, `background-task` |
| **LSP** | `lsp_references`, `lsp_rename`, `lsp_diagnostics`, `lsp_definitions` |
| **AST** | `ast_search`, `ast_replace`, `ast_match` |
| **Search** | `grep`, `glob`, `session_search` |
| **Session** | `session_list`, `session_read`, `session_exists` |
| **Tmux** | `interactive_bash` (tmux integration) |
| **Skills** | `skill`, `slashcommand` (Claude Code compat) |

---

## Configuration System

### Multi-Level Configuration

```
Project Config (.opencode/oh-my-opencode.json)
    ↓ (merges with)
User Config (~/.config/opencode/oh-my-opencode.json)
    ↓ (validates with)
Zod Schema (src/config/schema.ts)
    ↓ (loads via)
Plugin Handler (src/plugin-handlers/config-handler.ts)
```

### Configuration Loading

```typescript
// src/plugin-config.ts
export function loadPluginConfig(directory: string, ctx: PluginContext) {
  const configHandler = createConfigHandler(ctx);
  
  // Load and merge configs
  const merged = configHandler.load(directory);
  
  // Validate against schema
  const validated = configSchema.parse(merged);
  
  // Apply defaults
  return applyDefaults(validated);
}
```

### Example Configuration

```jsonc
// ~/.config/opencode/oh-my-opencode.json
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-opencode/master/assets/oh-my-opencode.schema.json",
  
  // Override specific agents
  "agents": {
    "sisyphus": { "model": "anthropic/claude-opus-4-6", "variant": "max" },
    "oracle": { "model": "openai/gpt-5.2" },
    "librarian": { "model": "zai-coding-plan/glm-4.7" }
  },
  
  // Configure task categories
  "categories": {
    "visual": { "model": "google/gemini-3-pro" },
    "quick": { "model": "xai/grok-code-fast-1" }
  },
  
  // Disable specific hooks
  "disabled_hooks": ["comment-checker"],
  
  // Enable experimental features
  "experimental": {
    "aggressive_truncation": true,
    "preemptive_compaction": true
  }
}
```

---

## Installation & Loading

### 1. User Runs Installer

```bash
bunx oh-my-opencode install
```

The CLI installer (`src/cli/install.ts`):
1. Detects available model providers (Claude, OpenAI, Gemini, etc.)
2. Generates optimal `oh-my-opencode.json` config
3. Updates `~/.config/opencode/opencode.json` to include plugin
4. Guides authentication setup

### 2. OpenCode Loads Plugin

When OpenCode starts, it:
1. Reads `opencode.json` → finds `"oh-my-opencode"` in plugins array
2. Resolves NPM package → `node_modules/oh-my-opencode/dist/index.js`
3. Imports and calls the default export
4. Receives plugin object with tools/agents/hooks

### 3. Plugin Initialization

```typescript
// src/index.ts (simplified)
const OhMyOpenCodePlugin: Plugin = async (ctx) => {
  // 1. Load configuration
  const config = loadPluginConfig(ctx.directory, ctx);
  
  // 2. Initialize managers
  const backgroundManager = new BackgroundManager(ctx);
  const skillMcpManager = new SkillMcpManager(ctx);
  const lspManager = new LSPManager(ctx);
  
  // 3. Create tools
  const tools = [
    createDelegateTask(config),
    createBackgroundTools(backgroundManager),
    lspManager.createTools(),
    createGrepTools(),
    createAstGrepTools(),
    // ... 25+ tools
  ];
  
  // 4. Create agents
  const agents = [
    createSisyphusAgent(config),
    createOracleAgent(config),
    createLibrarianAgent(config),
    // ... 11 agents
  ];
  
  // 5. Create hooks
  const hooks = {
    "session.create": createSessionCreateHook(),
    "user-prompt.submit": createPromptSubmitHook(),
    "tool.execute.after": createToolExecuteAfterHook(),
    // ... 40+ hooks
  };
  
  return { tools, agents, hooks };
};
```

---

## Integration Points

### 1. Session State Management

Oh My OpenCode integrates with OpenCode's session system:

```typescript
// src/features/claude-code-session-state.ts
export function setMainSession(sessionID: string) {
  mainSessionID = sessionID;
}

export function setSessionAgent(sessionID: string, agent: string) {
  sessionAgents.set(sessionID, agent);
}
```

### 2. Message Transformation

Intercepts and modifies message flow:

```typescript
// Hook: user-prompt.submit
async (input, output) => {
  // Inject AGENTS.md from current directory
  if (hasAgentsFile(ctx.directory)) {
    output.messages.unshift({
      role: "system",
      content: readAgentsFile(ctx.directory)
    });
  }
  
  // Inject project README
  if (hasReadme(ctx.directory)) {
    output.messages.push({
      role: "user", 
      content: `[README.md context]\n${readReadme()}`
    });
  }
}
```

### 3. Tool Wrapping

Enhances existing OpenCode tools:

```typescript
// Hook: tool.execute.after
async (input, output) => {
  // Truncate large outputs to save context
  if (output.content.length > 50000) {
    output.content = truncate(output.content);
    output.metadata = { truncated: true };
  }
  
  // Check for excessive comments in code
  if (input.tool === "edit") {
    const violations = checkComments(output.content);
    if (violations.length > 0) {
      output.metadata.commentViolations = violations;
    }
  }
}
```

### 4. MCP Integration

Loads and manages Model Context Protocol servers:

```typescript
// src/features/skill-mcp-manager/
export class SkillMcpManager {
  async start(mcpConfig: McpConfig) {
    // Launch MCP server as subprocess
    const client = await createMcpClient(mcpConfig);
    
    // Register MCP tools with OpenCode
    const tools = await client.listTools();
    return tools.map(t => wrapMcpTool(t, client));
  }
}
```

### 5. Background Agent Execution

Manages parallel agent execution:

```typescript
// src/features/background-agent/
export class BackgroundManager {
  async executeTask(task: BackgroundTask) {
    // Spawn agent in parallel
    const agent = await this.spawnAgent(task.agent);
    
    // Execute with timeout and concurrency limits
    const result = await this.execute(agent, task.prompt);
    
    // Return results to orchestrator
    return result;
  }
}
```

---

## Summary

Oh My OpenCode integrates with OpenCode through a clean plugin architecture:

1. **NPM Package**: Distributed as `oh-my-opencode` on NPM
2. **Plugin API**: Implements `@opencode-ai/plugin` interface
3. **Configuration**: JSONC files validated with Zod schema
4. **Lifecycle Hooks**: 40+ hooks intercept key events
5. **Custom Tools**: 25+ tools extend agent capabilities
6. **Agent Network**: 11 specialized agents with model fallbacks
7. **External Integration**: LSP servers, MCPs, AST-Grep CLI

The result is a "batteries-included" OpenCode setup that works out of the box while remaining fully customizable through configuration.

**Think of it as:**
- OpenCode = Vim/Emacs
- Oh My OpenCode = SpaceVim/Doom Emacs

Or:
- OpenCode = Debian/Arch
- Oh My OpenCode = Ubuntu/Omarchy

A curated, opinionated layer that dramatically improves the out-of-box experience while preserving the flexibility of the underlying platform.
