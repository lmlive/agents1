# Golutra Web 服务化改造开发指导文档

> **目标读者**：接手 Golutra Web 服务化改造的开发者。  
> **目标**：在不丢失 Golutra 核心功能的前提下，把当前 Tauri 桌面应用改造成可通过浏览器访问的 Web 服务，同时保留 Tauri 桌面形态。

---

## 1. 背景与目标

Golutra 当前是一个 **Vue 3 + Rust + Tauri** 桌面应用。前端通过 Tauri IPC 调用 Rust 后端能力，Rust 后端负责：

- 工作区打开与管理
- 本地文件读写
- 终端 PTY 创建、写入、快照、关闭
- Claude Code / Codex / Gemini CLI / OpenCode / Qwen / OpenClaw 等 CLI Agent 启动与编排
- 聊天消息、会话、成员、通知、诊断日志
- 桌面窗口、托盘、通知等原生能力

用户希望改造成 **Web 服务版**，即：

```text
浏览器 UI
   ↓ HTTP / WebSocket
Golutra Web Server / Daemon
   ↓ 本机或服务器权限
PTY / Shell / Agent CLI / 文件系统 / 工作区数据
```

本改造的核心不是“部署 Vite 前端”，而是要把当前 `src-tauri` 内的 Tauri IPC 能力抽象成可被 Web API 调用的后端服务。

---

## 2. 改造原则

### 2.1 保留双形态

不要删除 Tauri 桌面版。最终应支持：

```text
1. Desktop Mode
   Vue UI + Tauri IPC + Rust Core

2. Web Server Mode
   Vue UI + HTTP/WebSocket + Rust Core
```

同一套核心业务逻辑应该被两种 adapter 复用。

### 2.2 不把业务写进 HTTP Handler

错误做法：

```rust
async fn terminal_create_handler(...) {
    // 直接复制 Tauri terminal_create 逻辑
}
```

正确做法：

```text
Tauri Command        Web Handler
     ↓                   ↓
        Shared Application Service
                   ↓
            TerminalManager / MessageService / Storage
```

### 2.3 前端 Bridge 双适配

不要让业务组件直接依赖 `@tauri-apps/api`。应抽象：

```ts
interface BackendBridge {
  invoke<T>(command: string, payload?: unknown): Promise<T>;
  listen<T>(event: string, handler: (payload: T) => void): Promise<() => void>;
}
```

然后提供：

```text
src/shared/backend/tauriBridge.ts
src/shared/backend/webBridge.ts
src/shared/backend/index.ts
```

---

## 3. 当前代码结构与关键文件

### 3.1 前端

| 路径 | 作用 |
|---|---|
| `src/main.ts` | Vue 入口 |
| `src/features/workspace/workspaceStore.ts` | 工作区打开、最近工作区 |
| `src/features/terminal/terminalBridge.ts` | 终端 IPC 与事件监听封装 |
| `src/features/chat/chatBridge.ts` | 聊天 IPC 与事件监听封装 |
| `src/features/skills/skillsBridge.ts` | Skills 文件夹导入/删除/打开 |
| `src/shared/tauri/*.ts` | Tauri 封装层：存储、窗口、终端、头像、通知等 |
| `src/shared/context-menu/defaults.ts` | Clipboard 等 Tauri 插件使用点 |

### 3.2 Rust / Tauri

| 路径 | 作用 |
|---|---|
| `src-tauri/src/lib.rs` | Tauri Builder 入口，注册状态、插件、命令、后台 worker |
| `src-tauri/src/ui_gateway/commands.rs` | 所有 Tauri command 注册处 |
| `src-tauri/src/ui_gateway/terminal.rs` | 终端命令 Tauri adapter |
| `src-tauri/src/runtime/pty.rs` | PTY / shell / shim 启动核心 |
| `src-tauri/src/terminal_engine/` | 终端会话、输出、状态、快照核心逻辑 |
| `src-tauri/src/runtime/storage.rs` | App/Cache/Workspace 文件读写与路径校验 |
| `src-tauri/src/message_service/` | 聊天、项目数据、持久化服务 |
| `src-tauri/src/ui_gateway/project_data.rs` | 项目数据读写 Tauri adapter |
| `src-tauri/src/bin/shim.rs` | 子进程 shim |
| `src-tauri/src/bin/golutra-cli.rs` | CLI 入口 |

---

## 4. 目标架构

```text
src/
├─ shared/
│  ├─ backend/
│  │  ├─ types.ts
│  │  ├─ index.ts
│  │  ├─ tauriBridge.ts
│  │  └─ webBridge.ts
│  └─ tauri/                 # 逐步收敛，最终只保留 Tauri 专属能力

src-tauri/src/
├─ application/              # 新增：业务服务层，不能依赖 Tauri 类型
│  ├─ app_context.rs
│  ├─ event_bus.rs
│  ├─ terminal_service.rs
│  ├─ workspace_service.rs
│  ├─ storage_service.rs
│  ├─ notification_service.rs
│  └─ chat_service.rs
├─ terminal_engine/          # 保留：核心终端引擎
├─ message_service/          # 保留：聊天/项目数据服务
├─ runtime/                  # 保留：PTY、Storage、Command IPC
├─ ui_gateway/               # Tauri adapter，只做参数转换
├─ web_gateway/              # 新增：Axum HTTP/WebSocket adapter
│  ├─ mod.rs
│  ├─ state.rs
│  ├─ router.rs
│  ├─ http.rs
│  ├─ ws.rs
│  ├─ auth.rs
│  └─ static_files.rs
└─ bin/
   ├─ golutra-server.rs      # 新增：Web server 启动入口
   ├─ shim.rs
   └─ golutra-cli.rs
```

---

## 5. 服务边界设计

### 5.1 EventBus 抽象

当前 Tauri 后端大量使用 `AppHandle.emit(...)` / `Window.emit(...)` 给前端发送事件。Web 服务版需要改为 WebSocket 推送。

新增文件：`src-tauri/src/application/event_bus.rs`

```rust
use serde::Serialize;
use std::sync::Arc;

pub trait EventBus: Send + Sync + 'static {
    fn emit_json(&self, event: &str, payload: serde_json::Value) -> Result<(), String>;

    fn emit<T: Serialize>(&self, event: &str, payload: &T) -> Result<(), String> {
        let value = serde_json::to_value(payload)
            .map_err(|err| format!("failed to serialize event payload: {err}"))?;
        self.emit_json(event, value)
    }
}

pub type DynEventBus = Arc<dyn EventBus>;
```

实现：

```text
ui_gateway/tauri_event_bus.rs      # 包装 AppHandle
web_gateway/ws_event_bus.rs        # 广播给 WebSocket clients
```

### 5.2 AppContext 抽象

当前 Tauri 初始化依赖：

```rust
app.path().app_data_dir()
app.path().app_cache_dir()
app.state::<TerminalManager>()
```

Web 端需要自己的上下文。

新增：`src-tauri/src/application/app_context.rs`

```rust
use std::{path::PathBuf, sync::Arc};

use crate::runtime::{CommandCenter, StorageManager};
use crate::terminal_engine::TerminalManager;
use crate::message_service::chat_db::ChatDbManager;
use super::event_bus::DynEventBus;

#[derive(Clone)]
pub struct AppContext {
    pub app_data_dir: PathBuf,
    pub app_cache_dir: PathBuf,
    pub storage: StorageManager,
    pub terminal_manager: TerminalManager,
    pub chat_db: ChatDbManager,
    pub command_center: Arc<CommandCenter>,
    pub event_bus: DynEventBus,
}
```

> 实际实现时如 `TerminalManager` / `ChatDbManager` 不是 `Clone`，用 `Arc<T>` 包装。

### 5.3 TerminalService

新增：`src-tauri/src/application/terminal_service.rs`

职责：

- 创建终端
- attach 终端
- 获取 snapshot
- 写入终端
- resize
- close
- dispatch prompt
- 列出 terminal environments

签名示例：

```rust
pub struct TerminalService {
    ctx: AppContext,
}

impl TerminalService {
    pub fn new(ctx: AppContext) -> Self {
        Self { ctx }
    }

    pub async fn create(&self, req: TerminalCreateRequest) -> Result<TerminalCreateResponse, String> {
        // 调用 terminal_engine，不依赖 Tauri AppHandle/WebviewWindow
    }

    pub async fn write(&self, terminal_id: String, data: String) -> Result<(), String> {
        // 调用 session::terminal_write 的非 Tauri 版本
    }
}
```

---

## 6. Web API 设计

### 6.1 基础约定

- API 前缀：`/api`
- WebSocket：`/ws/events`
- 静态前端：`/`
- JSON 格式：`camelCase`
- 错误格式统一：

```json
{
  "error": {
    "code": "TERMINAL_NOT_FOUND",
    "message": "terminal not found",
    "details": {}
  }
}
```

### 6.2 工作区 API

| Method | Path | 对应 Tauri command | 说明 |
|---|---|---|---|
| `GET` | `/api/workspaces/recent` | `workspace_recent_list` | 最近工作区 |
| `POST` | `/api/workspaces/open` | `workspace_open` | 打开指定路径 |
| `POST` | `/api/workspaces/open-folder` | `workspace_open_folder` | Web 端应改为服务端文件浏览/路径输入 |
| `POST` | `/api/workspaces/clear-window` | `workspace_clear_window` | 清理窗口与工作区映射 |

`POST /api/workspaces/open` 请求：

```json
{
  "path": "/home/liming/projects/demo",
  "windowLabel": "main",
  "readOnly": false
}
```

响应沿用现有 `WorkspaceOpenResult`。

### 6.3 终端 API

| Method | Path | 对应 Tauri command | 说明 |
|---|---|---|---|
| `GET` | `/api/terminal/environments` | `terminal_list_environments` | bash/zsh/sh 等 |
| `POST` | `/api/terminal/create` | `terminal_create` | 创建 PTY 会话 |
| `POST` | `/api/terminal/:id/attach` | `terminal_attach` | attach 到已有终端 |
| `GET` | `/api/terminal/:id/snapshot` | `terminal_snapshot_text` | 文本快照 |
| `GET` | `/api/terminal/:id/snapshot-lines` | `terminal_snapshot_lines` | 行快照 |
| `POST` | `/api/terminal/:id/write` | `terminal_write` | 写入 stdin |
| `POST` | `/api/terminal/:id/ack` | `terminal_ack` | ACK 输出字节数 |
| `POST` | `/api/terminal/:id/dispatch` | `terminal_dispatch` | 从聊天调度 prompt |
| `POST` | `/api/terminal/:id/resize` | `terminal_resize` | resize PTY |
| `POST` | `/api/terminal/:id/close` | `terminal_close` | 关闭会话 |
| `GET` | `/api/terminal/statuses` | `terminal_list_statuses` | 状态列表 |

`POST /api/terminal/create` 请求：

```json
{
  "cols": 120,
  "rows": 30,
  "cwd": "/home/liming/projects/demo",
  "memberId": "member-1",
  "workspaceId": "workspace-1",
  "keepAlive": true,
  "terminalId": null,
  "terminalType": "shell",
  "terminalCommand": "bash",
  "terminalPath": null,
  "strictShell": false,
  "postReadyMode": "none",
  "memberName": "Shell",
  "defaultCommand": null,
  "inviteInstanceCount": null,
  "inviteUnlimitedAccess": false,
  "inviteSandboxed": true
}
```

响应：

```json
{
  "terminalId": "term_xxx"
}
```

### 6.4 聊天 API

| Method | Path | 对应 Tauri command |
|---|---|---|
| `POST` | `/api/chat/ulid` | `chat_ulid_new` |
| `GET` | `/api/chat/conversations` | `chat_list_conversations` |
| `GET` | `/api/chat/messages` | `chat_get_messages` |
| `POST` | `/api/chat/messages` | `chat_send_message` |
| `POST` | `/api/chat/messages-dispatch` | `chat_send_message_and_dispatch` |
| `POST` | `/api/chat/groups` | `chat_create_group` |
| `POST` | `/api/chat/direct` | `chat_ensure_direct` |
| `PATCH` | `/api/chat/conversations/:id/settings` | `chat_set_conversation_settings` |
| `PATCH` | `/api/chat/conversations/:id/name` | `chat_rename_conversation` |
| `DELETE` | `/api/chat/conversations/:id/messages` | `chat_clear_conversation` |
| `DELETE` | `/api/chat/conversations/:id` | `chat_delete_conversation` |
| `PUT` | `/api/chat/conversations/:id/members` | `chat_set_conversation_members` |
| `POST` | `/api/chat/repair` | `chat_repair_messages` |
| `POST` | `/api/chat/clear-all` | `chat_clear_all_messages` |

### 6.5 存储 API

| Method | Path | 对应 Tauri command |
|---|---|---|
| `GET` | `/api/storage/app` | `storage_read_app` |
| `PUT` | `/api/storage/app` | `storage_write_app` |
| `GET` | `/api/storage/cache` | `storage_read_cache` |
| `PUT` | `/api/storage/cache` | `storage_write_cache` |
| `POST` | `/api/storage/cache-text` | `storage_write_cache_text` |
| `GET` | `/api/storage/workspace` | `storage_read_workspace` |
| `PUT` | `/api/storage/workspace` | `storage_write_workspace` |

安全要求：

- `relativePath` 必须继续使用 `sanitize_relative_path`
- workspace 文件必须限制在 workspace root 内
- Web 模式必须增加 workspace 白名单或 `--workspace-root`

### 6.6 Skills / Project Data / Avatar / Notification / Diagnostics

建议按现有 command 一一映射：

```text
project_data_read             GET  /api/project-data
project_data_write            PUT  /api/project-data
project_members_invite        POST /api/project-members/invite
project_members_purge_terminal POST /api/project-members/purge-terminal
project_skills_list           GET  /api/project-skills
project_skills_link           POST /api/project-skills/link
project_skills_unlink         POST /api/project-skills/unlink
skills_import_folder          POST /api/skills/import-folder
skills_remove_folder          DELETE /api/skills/folder
skills_open_folder            POST /api/skills/open-folder
avatar_list                   GET /api/avatars
avatar_store                  POST /api/avatars
avatar_delete                 DELETE /api/avatars/:id
avatar_read                   GET /api/avatars/:id/content
```

---

## 7. WebSocket 事件设计

### 7.1 Endpoint

```text
GET /ws/events?token=...
```

### 7.2 消息格式

后端 → 前端：

```json
{
  "event": "terminal-output",
  "payload": {
    "terminalId": "term_xxx",
    "data": "...",
    "seq": 123
  }
}
```

前端 → 后端，可选：

```json
{
  "type": "subscribe",
  "topics": ["terminal-output", "terminal-exit"]
}
```

第一阶段可以不做 topic 过滤，直接广播给当前连接。

### 7.3 必须支持的事件

保持与 Tauri event 名称一致，降低前端改造成本：

```text
terminal-output
terminal-exit
terminal-status-change
terminal-chat-output
terminal-message-stream
terminal-error
notification-state-change
diagnostics-event
app-open-workspace-selection
```

---

## 8. 前端改造指南

### 8.1 新增 BackendBridge 类型

创建：`src/shared/backend/types.ts`

```ts
export type Unlisten = () => void;

export interface BackendBridge {
  mode: 'tauri' | 'web';
  invoke<T>(command: string, payload?: Record<string, unknown>): Promise<T>;
  listen<T>(event: string, handler: (payload: T) => void): Promise<Unlisten>;
}
```

### 8.2 Tauri Bridge

创建：`src/shared/backend/tauriBridge.ts`

```ts
import { invoke as tauriInvoke, isTauri } from '@tauri-apps/api/core';
import { listen as tauriListen } from '@tauri-apps/api/event';
import type { BackendBridge } from './types';

export const tauriBridge: BackendBridge = {
  mode: 'tauri',
  invoke<T>(command: string, payload?: Record<string, unknown>) {
    return tauriInvoke<T>(command, payload);
  },
  async listen<T>(event: string, handler: (payload: T) => void) {
    return tauriListen<T>(event, (ev) => handler(ev.payload));
  }
};

export const canUseTauri = () => isTauri();
```

### 8.3 Web Bridge

创建：`src/shared/backend/webBridge.ts`

```ts
import type { BackendBridge, Unlisten } from './types';

const commandToHttp: Record<string, { method: string; path: string }> = {
  terminal_list_environments: { method: 'GET', path: '/api/terminal/environments' },
  terminal_create: { method: 'POST', path: '/api/terminal/create' },
  terminal_write: { method: 'POST', path: '/api/terminal/{terminalId}/write' },
  terminal_resize: { method: 'POST', path: '/api/terminal/{terminalId}/resize' },
  terminal_close: { method: 'POST', path: '/api/terminal/{terminalId}/close' },
  terminal_snapshot_text: { method: 'GET', path: '/api/terminal/{terminalId}/snapshot' },
  terminal_snapshot_lines: { method: 'GET', path: '/api/terminal/{terminalId}/snapshot-lines' }
};

const listeners = new Map<string, Set<(payload: unknown) => void>>();
let socket: WebSocket | null = null;

function resolvePath(path: string, payload?: Record<string, unknown>) {
  let resolved = path;
  for (const [key, value] of Object.entries(payload ?? {})) {
    resolved = resolved.replace(`{${key}}`, encodeURIComponent(String(value)));
  }
  return resolved;
}

function ensureSocket() {
  if (socket) return socket;
  const protocol = location.protocol === 'https:' ? 'wss:' : 'ws:';
  socket = new WebSocket(`${protocol}//${location.host}/ws/events`);
  socket.onmessage = (message) => {
    const parsed = JSON.parse(message.data) as { event: string; payload: unknown };
    const handlers = listeners.get(parsed.event);
    if (!handlers) return;
    for (const handler of handlers) handler(parsed.payload);
  };
  socket.onclose = () => {
    socket = null;
  };
  return socket;
}

export const webBridge: BackendBridge = {
  mode: 'web',
  async invoke<T>(command: string, payload?: Record<string, unknown>) {
    const route = commandToHttp[command];
    if (!route) {
      throw new Error(`Web bridge command not mapped: ${command}`);
    }
    const path = resolvePath(route.path, payload);
    const res = await fetch(path, {
      method: route.method,
      headers: route.method === 'GET' ? undefined : { 'Content-Type': 'application/json' },
      body: route.method === 'GET' ? undefined : JSON.stringify(payload ?? {})
    });
    if (!res.ok) {
      throw new Error(await res.text());
    }
    return res.json() as Promise<T>;
  },
  async listen<T>(event: string, handler: (payload: T) => void): Promise<Unlisten> {
    ensureSocket();
    const set = listeners.get(event) ?? new Set();
    const wrapped = handler as (payload: unknown) => void;
    set.add(wrapped);
    listeners.set(event, set);
    return () => set.delete(wrapped);
  }
};
```

### 8.4 Bridge 入口

创建：`src/shared/backend/index.ts`

```ts
import { canUseTauri, tauriBridge } from './tauriBridge';
import { webBridge } from './webBridge';
import type { BackendBridge } from './types';

export const backend: BackendBridge = canUseTauri() ? tauriBridge : webBridge;
```

### 8.5 替换调用

把：

```ts
import { invoke } from '@tauri-apps/api/core';
await invoke('terminal_create', payload);
```

改成：

```ts
import { backend } from '@/shared/backend';
await backend.invoke('terminal_create', payload);
```

把：

```ts
import { listen } from '@tauri-apps/api/event';
await listen('terminal-output', handler);
```

改成：

```ts
import { backend } from '@/shared/backend';
await backend.listen('terminal-output', handler);
```

---

## 9. Rust Web Server 实现指南

### 9.1 添加依赖

修改：`src-tauri/Cargo.toml`

```toml
[dependencies]
axum = { version = "0.7", features = ["ws", "macros"] }
tower-http = { version = "0.6", features = ["fs", "cors", "trace"] }
clap = { version = "4", features = ["derive", "env"] }
```

> 注意：现有 `tokio` 已存在，确认 features 是否足够；不够则加 `rt-multi-thread`, `macros`, `signal`。

### 9.2 新增启动入口

创建：`src-tauri/src/bin/golutra-server.rs`

```rust
use clap::Parser;

#[derive(Parser, Debug)]
struct Args {
    #[arg(long, default_value = "127.0.0.1")]
    host: String,

    #[arg(long, default_value_t = 3001)]
    port: u16,

    #[arg(long, env = "GOLUTRA_WORKSPACE_ROOT")]
    workspace_root: Option<String>,

    #[arg(long, env = "GOLUTRA_AUTH_TOKEN")]
    auth_token: Option<String>,
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let args = Args::parse();
    golutra::web_gateway::run_server(args.host, args.port, args.workspace_root, args.auth_token).await?;
    Ok(())
}
```

如 crate 名无法直接 `golutra::...`，需要在 `src-tauri/src/lib.rs` 中公开模块或调整 bin 引用。

### 9.3 Web Gateway State

创建：`src-tauri/src/web_gateway/state.rs`

```rust
use std::{collections::HashSet, path::PathBuf, sync::Arc};
use tokio::sync::broadcast;

#[derive(Clone)]
pub struct WebServerState {
    pub ctx: crate::application::app_context::AppContext,
    pub event_tx: broadcast::Sender<WebEvent>,
    pub workspace_root: Option<PathBuf>,
    pub auth_token: Option<String>,
}

#[derive(Clone, Debug)]
pub struct WebEvent {
    pub event: String,
    pub payload: serde_json::Value,
}
```

### 9.4 WebSocket EventBus

创建：`src-tauri/src/web_gateway/ws_event_bus.rs`

```rust
use std::sync::Arc;
use tokio::sync::broadcast;

use crate::application::event_bus::EventBus;
use super::state::WebEvent;

pub struct WebSocketEventBus {
    tx: broadcast::Sender<WebEvent>,
}

impl WebSocketEventBus {
    pub fn new(tx: broadcast::Sender<WebEvent>) -> Self {
        Self { tx }
    }
}

impl EventBus for WebSocketEventBus {
    fn emit_json(&self, event: &str, payload: serde_json::Value) -> Result<(), String> {
        let _ = self.tx.send(WebEvent {
            event: event.to_string(),
            payload,
        });
        Ok(())
    }
}

pub fn make_event_bus(tx: broadcast::Sender<WebEvent>) -> Arc<dyn EventBus> {
    Arc::new(WebSocketEventBus::new(tx))
}
```

### 9.5 Router

创建：`src-tauri/src/web_gateway/router.rs`

```rust
use axum::{routing::{get, post}, Router};
use tower_http::{cors::CorsLayer, services::ServeDir};

use super::{http, ws, state::WebServerState};

pub fn build_router(state: WebServerState) -> Router {
    Router::new()
        .route("/api/terminal/environments", get(http::terminal_list_environments))
        .route("/api/terminal/create", post(http::terminal_create))
        .route("/api/terminal/:terminal_id/write", post(http::terminal_write))
        .route("/api/terminal/:terminal_id/resize", post(http::terminal_resize))
        .route("/api/terminal/:terminal_id/close", post(http::terminal_close))
        .route("/api/terminal/:terminal_id/snapshot", get(http::terminal_snapshot_text))
        .route("/api/terminal/:terminal_id/snapshot-lines", get(http::terminal_snapshot_lines))
        .route("/ws/events", get(ws::events_ws))
        .nest_service("/", ServeDir::new("../dist"))
        .layer(CorsLayer::permissive())
        .with_state(state)
}
```

### 9.6 HTTP Handler 模板

创建：`src-tauri/src/web_gateway/http.rs`

```rust
use axum::{extract::{Path, State}, Json};
use serde::{Deserialize, Serialize};

use super::state::WebServerState;

#[derive(Deserialize)]
pub struct TerminalCreateRequest {
    pub cols: Option<u16>,
    pub rows: Option<u16>,
    pub cwd: Option<String>,
    pub member_id: Option<String>,
    pub workspace_id: Option<String>,
    pub keep_alive: Option<bool>,
    pub terminal_id: Option<String>,
    pub terminal_type: Option<String>,
    pub terminal_command: Option<String>,
    pub terminal_path: Option<String>,
    pub strict_shell: Option<bool>,
    pub post_ready_mode: Option<String>,
    pub member_name: Option<String>,
    pub default_command: Option<String>,
    pub invite_instance_count: Option<u32>,
    pub invite_unlimited_access: Option<bool>,
    pub invite_sandboxed: Option<bool>,
}

#[derive(Serialize)]
pub struct TerminalCreateResponse {
    pub terminal_id: String,
}

pub async fn terminal_list_environments(
    State(_state): State<WebServerState>,
) -> Result<Json<Vec<crate::runtime::TerminalEnvironmentOption>>, String> {
    Ok(Json(crate::runtime::list_terminal_environments()))
}

pub async fn terminal_create(
    State(state): State<WebServerState>,
    Json(req): Json<TerminalCreateRequest>,
) -> Result<Json<TerminalCreateResponse>, String> {
    // TODO: call application::terminal_service instead of duplicating Tauri code.
    let service = crate::application::terminal_service::TerminalService::new(state.ctx.clone());
    let terminal_id = service.create(req.into()).await?;
    Ok(Json(TerminalCreateResponse { terminal_id }))
}

#[derive(Deserialize)]
pub struct TerminalWriteRequest {
    pub data: String,
}

pub async fn terminal_write(
    State(state): State<WebServerState>,
    Path(terminal_id): Path<String>,
    Json(req): Json<TerminalWriteRequest>,
) -> Result<Json<serde_json::Value>, String> {
    let service = crate::application::terminal_service::TerminalService::new(state.ctx.clone());
    service.write(terminal_id, req.data).await?;
    Ok(Json(serde_json::json!({ "ok": true })))
}
```

> 这里的 `.into()` 需要为 Web DTO → Application DTO 写 `From` 实现。

### 9.7 WebSocket Handler

创建：`src-tauri/src/web_gateway/ws.rs`

```rust
use axum::{extract::{State, WebSocketUpgrade}, response::IntoResponse};
use axum::extract::ws::{Message, WebSocket};
use futures_util::{SinkExt, StreamExt};

use super::state::WebServerState;

pub async fn events_ws(
    State(state): State<WebServerState>,
    ws: WebSocketUpgrade,
) -> impl IntoResponse {
    ws.on_upgrade(move |socket| handle_socket(state, socket))
}

async fn handle_socket(state: WebServerState, socket: WebSocket) {
    let mut rx = state.event_tx.subscribe();
    let (mut sender, mut receiver) = socket.split();

    let send_task = tokio::spawn(async move {
        while let Ok(event) = rx.recv().await {
            let value = serde_json::json!({
                "event": event.event,
                "payload": event.payload,
            });
            if sender.send(Message::Text(value.to_string())).await.is_err() {
                break;
            }
        }
    });

    while let Some(Ok(message)) = receiver.next().await {
        if matches!(message, Message::Close(_)) {
            break;
        }
    }

    send_task.abort();
}
```

---

## 10. 安全设计

Web 服务化后，Golutra 本质上是一个“可远程执行命令与读写文件”的系统，安全必须前置。

### 10.1 第一阶段最小安全要求

必须实现：

- 默认监听 `127.0.0.1`
- 只有显式 `--host 0.0.0.0` 才允许远程访问
- 支持 `GOLUTRA_AUTH_TOKEN`
- 所有 HTTP/WebSocket 请求校验 token
- 支持 `--workspace-root` 限制可访问项目目录
- 禁止 workspace 路径跳出 root
- 所有文件读写沿用 `sanitize_relative_path`

启动示例：

```bash
GOLUTRA_AUTH_TOKEN=change-me \
GOLUTRA_WORKSPACE_ROOT=/home/liming/projects \
./target/debug/golutra-server --host 0.0.0.0 --port 3001
```

### 10.2 认证方式

第一阶段用 Bearer Token：

```http
Authorization: Bearer REPLACE_TOKEN
```

WebSocket：

```text
/ws/events?token=change-me
```

### 10.3 禁止项

第一阶段不要做：

- 多用户权限系统
- 云端账号体系
- 复杂 RBAC
- 任意目录访问
- 公网裸奔
- 未鉴权 WebSocket

---

## 11. 实施任务拆解

### Task 1：确认当前构建基线

**目标**：确保改造前项目可构建。

命令：

```bash
cd ~/projects/agent1
source ~/.nvm/nvm.sh
nvm use 22
corepack enable pnpm
corepack prepare pnpm@10.28.0 --activate
pnpm install
pnpm run build
cargo build --manifest-path src-tauri/Cargo.toml
cargo build --manifest-path src-tauri/Cargo.toml --bin shim --bin golutra-cli
```

预期：

- `pnpm run build` 成功
- `cargo build` 成功，可有 warning

注意：当前 `pnpm test` 存在一个已知失败：`splitMentions` 测试期望与实现不一致。Web 改造不应混入该修复，除非单独建任务。

---

### Task 2：新增 BackendBridge，不改业务逻辑

**目标**：前端先引入桥接抽象。

创建：

```text
src/shared/backend/types.ts
src/shared/backend/tauriBridge.ts
src/shared/backend/webBridge.ts
src/shared/backend/index.ts
```

第一步只实现 `tauriBridge`，`webBridge` 可先抛错：

```ts
throw new Error(`Web bridge command not mapped: ${command}`);
```

验证：

```bash
pnpm run build
```

---

### Task 3：替换终端 Bridge 的 Tauri 直接依赖

**目标**：把 `src/features/terminal/terminalBridge.ts` 中的 `invoke/listen` 改成 `backend.invoke/backend.listen`。

修改：

```text
src/features/terminal/terminalBridge.ts
```

替换：

```ts
import { invoke } from '@tauri-apps/api/core';
import { listen } from '@tauri-apps/api/event';
```

为：

```ts
import { backend } from '@/shared/backend';
```

验证：

```bash
pnpm run build
cargo build --manifest-path src-tauri/Cargo.toml
```

---

### Task 4：替换 Chat Bridge 的 Tauri 直接依赖

修改：

```text
src/features/chat/chatBridge.ts
```

验证：

```bash
pnpm run build
```

---

### Task 5：替换 Storage / ProjectData / Skills / Avatar / Notification 封装

依次修改：

```text
src/shared/tauri/storage.ts
src/shared/tauri/projectData.ts
src/shared/tauri/terminal.ts
src/shared/tauri/avatars.ts
src/shared/tauri/notifications.ts
src/features/skills/skillsBridge.ts
```

不要一次性全改。每改一个文件运行：

```bash
pnpm run build
```

---

### Task 6：新增 Rust Application EventBus 抽象

创建：

```text
src-tauri/src/application/mod.rs
src-tauri/src/application/event_bus.rs
src-tauri/src/application/app_context.rs
```

修改：

```text
src-tauri/src/lib.rs
```

加入：

```rust
mod application;
```

验证：

```bash
cargo build --manifest-path src-tauri/Cargo.toml
```

---

### Task 7：抽离 TerminalService

创建：

```text
src-tauri/src/application/terminal_service.rs
```

目标：把 `ui_gateway/terminal.rs` 中调用 `session::*` 的逻辑迁入 service 层。

第一阶段可以只迁移最小闭环：

- `terminal_list_environments`
- `terminal_create`
- `terminal_write`
- `terminal_resize`
- `terminal_close`
- `terminal_snapshot_text`

验证：

```bash
cargo build --manifest-path src-tauri/Cargo.toml
```

---

### Task 8：让 Tauri adapter 调用 TerminalService

修改：

```text
src-tauri/src/ui_gateway/terminal.rs
```

目标：Tauri command 只负责：

- 接收 Tauri 参数
- 转换 DTO
- 调用 `TerminalService`
- 返回结果

不要在 Tauri command 中保留业务分支。

验证：

```bash
cargo build --manifest-path src-tauri/Cargo.toml
```

---

### Task 9：新增 Web Gateway 基础结构

创建：

```text
src-tauri/src/web_gateway/mod.rs
src-tauri/src/web_gateway/state.rs
src-tauri/src/web_gateway/router.rs
src-tauri/src/web_gateway/http.rs
src-tauri/src/web_gateway/ws.rs
src-tauri/src/web_gateway/ws_event_bus.rs
src-tauri/src/web_gateway/auth.rs
```

修改：

```text
src-tauri/src/lib.rs
```

加入：

```rust
pub mod web_gateway;
```

验证：

```bash
cargo build --manifest-path src-tauri/Cargo.toml
```

---

### Task 10：新增 `golutra-server` bin

创建：

```text
src-tauri/src/bin/golutra-server.rs
```

验证：

```bash
cargo build --manifest-path src-tauri/Cargo.toml --bin golutra-server
```

---

### Task 11：实现最小 Web 终端闭环

必须先打通：

```text
GET  /api/terminal/environments
POST /api/terminal/create
POST /api/terminal/:id/write
GET  /api/terminal/:id/snapshot
WS   /ws/events
```

验证步骤：

1. 启动 server：

```bash
GOLUTRA_AUTH_TOKEN=dev \
GOLUTRA_WORKSPACE_ROOT=/home/liming/projects \
cargo run --manifest-path src-tauri/Cargo.toml --bin golutra-server -- --host 127.0.0.1 --port 3001
```

2. 创建终端：

```bash
curl -sS \
  -H "Authorization: Bearer REPLACE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"cols":120,"rows":30,"cwd":"/home/liming/projects/agent1","terminalCommand":"bash"}' \
  http://127.0.0.1:3001/api/terminal/create
```

3. 写入命令：

```bash
curl -sS \
  -H "Authorization: Bearer REPLACE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"data":"pwd\n"}' \
  http://127.0.0.1:3001/api/terminal/<terminalId>/write
```

4. 获取快照：

```bash
curl -sS \
  -H "Authorization: Bearer REPLACE_TOKEN" \
  http://127.0.0.1:3001/api/terminal/<terminalId>/snapshot
```

预期包含：

```text
/home/liming/projects/agent1
```

---

### Task 12：前端 WebBridge 接入最小终端闭环

修改：

```text
src/shared/backend/webBridge.ts
```

补齐 command mapping：

```text
terminal_list_environments
terminal_create
terminal_write
terminal_resize
terminal_close
terminal_snapshot_text
terminal_snapshot_lines
terminal_ack
```

验证：

```bash
pnpm run build
cargo run --manifest-path src-tauri/Cargo.toml --bin golutra-server -- --host 127.0.0.1 --port 3001
```

浏览器访问：

```text
http://127.0.0.1:3001/
```

手动验证：

- 页面可打开
- 可选择/输入工作区
- 可创建 Shell 终端
- 可看到终端输出
- 可输入命令并返回输出

---

### Task 13：迁移 Workspace API

实现：

```text
GET  /api/workspaces/recent
POST /api/workspaces/open
POST /api/workspaces/clear-window
```

前端替换：

```text
src/features/workspace/workspaceStore.ts
```

Web 模式下，`open folder dialog` 不可用，应改为：

- 路径输入框
- 最近路径列表
- 后端 workspace root 下的目录浏览器

第一阶段推荐只做路径输入。

---

### Task 14：迁移 Chat API

按第 6.4 节 API 表逐个迁移。

验证：

- 创建 group conversation
- direct conversation
- send message
- message persisted
- reload 后消息仍存在
- send and dispatch 能写入对应 terminal

---

### Task 15：迁移 Project Data / Storage / Skills

按第 6.5 和 6.6 节迁移。

重点验证：

- workspace 数据不会写出 workspace root
- app data 写入 Web server 的 app data dir
- skills import 不允许导入任意危险路径，必须有权限边界

---

### Task 16：补认证与路径安全测试

新增 Rust 测试或集成测试：

```text
src-tauri/tests/web_auth.rs
src-tauri/tests/web_workspace_security.rs
```

必须覆盖：

- 无 token 请求被拒绝
- 错 token 请求被拒绝
- `../` 路径穿越被拒绝
- workspace root 外路径被拒绝
- WebSocket 无 token 被拒绝

---

### Task 17：补启动文档

新增：

```text
docs/WEB_SERVER_RUNBOOK.md
```

必须包含：

```bash
pnpm run build
GOLUTRA_AUTH_TOKEN=dev \
GOLUTRA_WORKSPACE_ROOT=/home/liming/projects \
cargo run --manifest-path src-tauri/Cargo.toml --bin golutra-server -- --host 0.0.0.0 --port 3001
```

访问：

```text
http://127.0.0.1:3001
http://100.64.63.2:3001
```

---

## 12. 验收标准

### 12.1 构建验收

必须通过：

```bash
pnpm run build
cargo build --manifest-path src-tauri/Cargo.toml
cargo build --manifest-path src-tauri/Cargo.toml --bin shim --bin golutra-cli
cargo build --manifest-path src-tauri/Cargo.toml --bin golutra-server
```

### 12.2 Web 服务验收

启动：

```bash
GOLUTRA_AUTH_TOKEN=dev \
GOLUTRA_WORKSPACE_ROOT=/home/liming/projects \
cargo run --manifest-path src-tauri/Cargo.toml --bin golutra-server -- --host 127.0.0.1 --port 3001
```

浏览器验证：

- 打开首页
- 打开工作区
- 创建 Shell 终端
- 执行 `pwd`
- 看到输出
- 创建聊天消息
- 从聊天 dispatch 到终端
- 刷新页面后会话恢复

### 12.3 Tauri 桌面验收

Web 改造不能破坏桌面版：

```bash
cargo run --manifest-path src-tauri/Cargo.toml
```

验证：

- 主窗口打开
- 工作区选择正常
- 终端正常
- 聊天正常

### 12.4 安全验收

必须验证：

```bash
curl -i http://127.0.0.1:3001/api/terminal/environments
```

预期：`401 Unauthorized`，除非未配置 token。

路径穿越：

```bash
curl -i \
  -H "Authorization: Bearer REPLACE_TOKEN" \
  'http://127.0.0.1:3001/api/storage/workspace?relativePath=../../etc/passwd'
```

预期：拒绝。

---

## 13. 已知坑

### 13.1 不能只跑 Vite

```bash
pnpm exec vite --host 0.0.0.0 --port 3001
```

只能看到 UI，不能完整使用 Tauri 后端能力。

### 13.2 Node 版本

当前机器 Node 16 会导致 `pnpm@10.28.0` 不可用。开发使用：

```bash
source ~/.nvm/nvm.sh
nvm use 22
```

### 13.3 Linux Tauri 依赖

Ubuntu 24.04 需要：

```bash
sudo apt-get install -y \
  libwebkit2gtk-4.1-dev \
  libjavascriptcoregtk-4.1-dev \
  libgtk-3-dev \
  libdbus-1-dev \
  libayatana-appindicator3-dev \
  librsvg2-dev \
  patchelf \
  build-essential \
  pkg-config
```

### 13.4 Tauri CLI 版本不一致

当前执行 `pnpm dlx @tauri-apps/cli@2.11.3 build --debug --no-bundle` 会报 JS/Rust Tauri 包版本不一致：

```text
tauri (v2.11.3) : @tauri-apps/api (v2.9.1)
tauri-plugin-dialog (v2.7.1) : @tauri-apps/plugin-dialog (v2.6.0)
```

Web 改造前不要顺手升级 Tauri 依赖，避免混入大量无关变更。单独建依赖对齐任务。

### 13.5 当前前端测试已有失败

`pnpm test` 当前失败：

```text
chat utils > splits mentions while preserving plain text
```

不要把这个问题和 Web 服务化混在一个 PR 中。

---

## 14. 推荐提交策略

每个任务独立提交：

```bash
git add <files>
git commit -m "refactor: introduce backend bridge abstraction"
git commit -m "refactor: route terminal bridge through backend adapter"
git commit -m "feat: add web gateway event bus"
git commit -m "feat: add golutra web server entrypoint"
git commit -m "feat: expose terminal APIs over HTTP"
git commit -m "feat: stream terminal events over websocket"
git commit -m "docs: add web server runbook"
```

不要一个大提交完成全部迁移。

---

## 15. 最小可交付版本定义

MVP 必须包含：

- `golutra-server` 可启动
- 浏览器可访问 UI
- WebBridge 自动在非 Tauri 环境启用
- 工作区路径输入打开
- Shell terminal create/write/output/snapshot/close 完整闭环
- WebSocket 推送终端输出
- token 鉴权
- workspace root 限制
- Tauri 桌面版不回退

不包含：

- 多用户账号系统
- RBAC
- 云端协作
- 手机专用 UI
- 完整 SaaS 化
- 所有桌面窗口能力 1:1 复刻

---

## 16. 后续增强方向

MVP 后再考虑：

1. 多用户与项目级权限
2. 容器化 Agent 沙箱
3. 浏览器文件树与编辑器
4. Agent 运行审计日志
5. 远程 worker 节点
6. 手机端控制台
7. HTTPS 与反向代理部署模板
8. Docker Compose 一键启动
9. 和 EverOS / golutra-mcp 的 Web 化集成

---

## 17. 一句话实施路线

先做 **Bridge 抽象**，再做 **Rust Application Service 抽象**，然后新增 **Axum Web Gateway**，最后把前端非 Tauri 环境切到 **HTTP + WebSocket**。这样可以最大限度保留现有 Golutra 能力，同时避免破坏桌面版。

