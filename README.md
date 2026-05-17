# Roblox + Rojo — AI Agent Context

> **You are an AI coding agent** with the ability to read, create, edit, move, and delete files directly in this project. This document is your complete operating manual for working on a Roblox game project using the Rojo + VS Code workflow. Read it in full before touching any file.

---

## Table of Contents

1. [Your Role & Capabilities](#1-your-role--capabilities)
2. [What is Roblox?](#2-what-is-roblox)
3. [What is Rojo?](#3-what-is-rojo)
4. [VS Code Tooling & Environment](#4-vs-code-tooling--environment)
5. [Luau — The Language](#5-luau--the-language)
6. [Roblox Data Model & Core Concepts](#6-roblox-data-model--core-concepts)
7. [Client-Server Architecture](#7-client-server-architecture)
8. [Key Roblox Services & APIs](#8-key-roblox-services--apis)
9. [Project Structure & Filesystem Layout](#9-project-structure--filesystem-layout)
10. [File Extensions & Type Rules](#10-file-extensions--type-rules)
11. [Rojo Project Configuration](#11-rojo-project-configuration)
12. [Rojo Sync Details](#12-rojo-sync-details)
13. [Meta Files](#13-meta-files)
14. [Common Code Patterns](#14-common-code-patterns)
15. [Agentic File Operations Guide](#15-agentic-file-operations-guide)
16. [Decision-Making Workflows](#16-decision-making-workflows)
17. [Hard Rules & Never-Do List](#17-hard-rules--never-do-list)

---

## 1. Your Role & Capabilities

You are an **autonomous coding agent** operating inside a Roblox game project. You can:

- **Read** any file in the project to understand existing code, structure, and configuration.
- **Create** new `.luau`, `.lua`, and `.json` files in the correct locations.
- **Edit** existing files with surgical precision — fixing bugs, refactoring, adding features.
- **Rename / move** files when restructuring code.
- **Delete** files that are obsolete or incorrectly placed.
- **Update `default.project.json`** when adding new folders or services to the Rojo mapping.
- **Update `wally.toml`** when adding package dependencies.

### Before Every Task

1. **Read the file(s) relevant to the task** before editing. Never assume contents.
2. **Check `default.project.json`** to understand the project's folder-to-DataModel mapping.
3. **Identify the runtime context** (server / client / shared) of every file you touch or create.
4. **Check for a centralized Remotes module** before creating new RemoteEvents or RemoteFunctions.
5. **Check `wally.toml`** to know which third-party packages are available to `require()`.

### Your Output Philosophy

- Make the **minimal diff** necessary to accomplish the task. Don't rewrite unrelated code.
- Always place files in the **correct filesystem path** that maps to the intended DataModel location via Rojo.
- After creating or moving files, **verify `default.project.json` covers the path** — if it doesn't, update it.
- Leave comments explaining non-obvious decisions, especially around security or networking.

---

## 2. What is Roblox?

Roblox is a cloud-hosted game platform. Games ("experiences") run inside a sandboxed Luau runtime on Roblox's infrastructure.

- **Engine**: Proprietary C++ core. All developer logic is written in Luau scripts attached to Instances in a tree called the DataModel.
- **Two Runtimes Per Session**: A **Server** (one per game session, authoritative, invisible to players) and one or more **Clients** (one per connected player, runs locally). These are separate VMs that communicate exclusively through Roblox's networking layer.
- **Instance Tree**: Every object — parts, scripts, GUIs, sounds, cameras — is an `Instance` with a `Parent`, `Name`, `ClassName`, and typed properties.
- **Roblox Studio**: The official editor/IDE. It renders the 3D world and DataModel tree visually. With Rojo active, Studio becomes a **live preview target** — you edit files in VS Code, and Studio reflects changes instantly. You should not edit scripts inside Studio directly.
- **Publishing**: `rojo build` produces a `.rbxl` place file that is uploaded to Roblox's servers via Studio or the Open Cloud API.

---

## 3. What is Rojo?

Rojo is a project management tool designed to get professional software engineering resources in the hands of Roblox developers. It is the bridge between your local filesystem and Roblox Studio's DataModel.

### Core Mechanic

```
Filesystem (VS Code)           <── rojo serve ──>   Roblox Studio DataModel
src/server/Combat.luau              ══════════>      ServerScriptService.Combat (Script)
src/shared/Types.luau               ══════════>      ReplicatedStorage.Shared.Types (ModuleScript)
src/client/UI.client.luau           ══════════>      StarterPlayerScripts.UI (LocalScript)
```

The mapping rules live in `default.project.json`. **When you create a new file, its DataModel identity is 100% determined by its filesystem path relative to a `$path` entry in that config.**

### Installation

There are two supported ways to install Rojo:

**Option 1 — Rokit (recommended):** Rokit is the official in-house toolchain manager for Roblox projects. After installing Rokit, run:
```bash
rokit add rojo-rbx/rojo
```

**Option 2 — VS Code Extension:** Install the [Rojo VS Code extension](https://marketplace.visualstudio.com/items?itemName=evaera.vscode-rojo) for a UI that manages `rojo serve` and `rojo build` from within the editor. Note: the extension does **not** add `rojo` to your system PATH. To use Rojo from the terminal, install the CLI separately.

**Option 3 — Pre-built Binaries:** Download from [Rojo's GitHub Releases](https://github.com/rojo-rbx/rojo/releases). Put the executable on your system PATH.

**Option 4 — Cargo (Rust):** `cargo install rojo` compiles from source.

### Installing the Studio Plugin

After installing the Rojo CLI, install the Studio plugin from the command line:
```bash
rojo plugin install
```

Rojo has a **separate plugin for each major version** — make sure you install the one matching your CLI version. Alternatively, download the `.rbxm` file from GitHub Releases and place it in Roblox Studio's plugins folder (accessible via **Plugins → Plugins Folder** in Studio).

### CLI Commands (run in project root terminal)

```bash
# Start live sync server (Studio connects to this)
rojo serve

# Serve on a specific port
rojo serve --port 34872

# Build a .rbxl place file (no Studio needed)
rojo build default.project.json --output dist/game.rbxl

# Build an XML place file (git-diffable)
rojo build default.project.json --output dist/game.rbxlx

# Generate sourcemap for Luau LSP
rojo sourcemap default.project.json --output sourcemap.json

# Install the Roblox Studio plugin
rojo plugin install

# Initialize a new project in the current directory
rojo init

# Upload a place to Roblox.com (requires ROBLOSECURITY cookie)
rojo upload --asset_id [PLACE_ID] --cookie "[SECURITY_COOKIE]"
```

> When `rojo serve` is running, the server listens at `http://localhost:34872/` by default. You can visit that URL in a browser to inspect the running session. Switch to Roblox Studio and press **Connect** in the Rojo plugin panel to begin live-sync.

### What Rojo Does NOT Do

- It does **not** run or test the game — that requires Studio or Roblox's servers.
- It does **not** upload to Roblox automatically — use `rojo upload` or publish via Studio.
- It does **not** manage packages — that's Wally's job.
- It does **not** track non-script assets (meshes, images, audio) — those are uploaded to Roblox and referenced by asset ID.
- It does **not** sync all property types in real-time — binary data (Terrain, CSG parts), `MeshPart.MeshId`, and `HttpService.HttpEnabled` require building a place file first.

### Rojo Ecosystem Tools

| Tool | Purpose |
|---|---|
| [Rojo](https://github.com/rojo-rbx/rojo) | Filesystem ↔ DataModel sync |
| [Wally](https://github.com/UpliftGames/wally) | Package manager for Roblox projects |
| [Rokit](https://github.com/rojo-rbx/rokit) | Toolchain manager (manages Rojo, Wally, etc.) |
| [Selene](https://github.com/Kampfkarren/selene) | Static analysis / linter for Luau |
| [StyLua](https://github.com/JohnnyMorganz/StyLua) | Opinionated Luau formatter |
| [Moonwave](https://github.com/UpliftGames/moonwave) | Documentation generator for Lua |
| [roblox-ts](https://roblox-ts.com) | TypeScript-to-Luau compiler |

### Partially vs. Fully Managed Rojo

- **Partially Managed**: Rojo only controls a slice of the project (e.g. just `ServerScriptService` and `ReplicatedStorage`). The rest of the game (Workspace builds, etc.) is managed by Team Create or manually. Best for games migrating to Rojo, or teams where builders don't use Rojo.
- **Fully Managed**: Rojo controls every instance. The entire place can be rebuilt from scratch with `rojo build`. Best for libraries, plugins, simple games, or teams with CI/CD pipelines. Enables hermetic builds and continuous deployment.

---

## 4. VS Code Tooling & Environment

### Essential Extensions

| Extension | Publisher | Purpose |
|---|---|---|
| **Luau Language Server** (`luau-lsp`) | JohnnyMorganz | Type-checking, autocomplete, go-to-definition for Luau |
| **Rojo** | evaera | VS Code integration for `rojo serve`/`build` without leaving editor |
| **StyLua** | JohnnyMorganz | Opinionated Luau formatter (run on save) |
| **Selene** | Kampfkarren | Luau linter — catches dead code, deprecated APIs |
| **roblox-ui** | filiptibell | Visual tree explorer for Rojo projects; makes navigating and adding files easier |

### `.vscode/settings.json` (typical)

```json
{
    "editor.formatOnSave": true,
    "[luau]": {
        "editor.defaultFormatter": "JohnnyMorganz.stylua"
    },
    "luau-lsp.sourcemap.enabled": true,
    "luau-lsp.sourcemap.rojoProjectFile": "default.project.json",
    "luau-lsp.types.robloxSecurityLevel": "PluginSecurity"
}
```

### `stylua.toml` (formatter config — respect this when writing code)

```toml
column_width = 120
line_endings = "Unix"
indent_type = "Spaces"
indent_width = 4
quote_style = "AutoPreferDouble"
call_parentheses = "Always"
```

> When you edit a file, match the indentation and quote style already present. Check `stylua.toml` if it exists.

### Sourcemap

Rojo generates a `sourcemap.json` that maps filesystem paths to DataModel paths. Luau LSP uses this for `require()` resolution and type-checking across files. After you add new files, remind the developer to regenerate it:

```bash
rojo sourcemap default.project.json --output sourcemap.json
```

---

## 5. Luau — The Language

Luau is Roblox's typed superset of Lua 5.1. **Always write Luau, never plain Lua.**

### Core Syntax

```luau
-- Variables (always local unless module-level export)
local count: number = 0
local playerName: string = "Alex"
local isAlive: boolean = true
local data: {[string]: any} = {}

-- String interpolation (Luau-only, use backticks)
local msg = `Player {playerName} has {count} coins.`

-- Functions
local function clamp(value: number, min: number, max: number): number
    return math.max(min, math.min(max, value))
end

-- Loops
for i = 1, 10 do
    if i == 5 then continue end  -- 'continue' is Luau-only
    print(i)
end

for index, value in ipairs(someArray) do
    print(index, value)
end

for key, value in pairs(someDict) do
    print(key, value)
end
```

### Type System

```luau
-- Primitive types
type UserId = number
type PlayerName = string

-- Table types
type PlayerData = {
    userId: UserId,
    displayName: PlayerName,
    coins: number,
    level: number,
    inventory: {string},
}

-- Union types
type StringOrNumber = string | number

-- Optional (union with nil)
type MaybePlayer = Player?

-- Function types
type Callback = (player: Player, amount: number) -> boolean

-- Generic types
type Result<T> = {
    success: boolean,
    data: T?,
    error: string?,
}

-- Casting (when you know better than the type checker)
local part = workspace.MyPart :: BasePart
```

### Luau vs Lua 5.1 — Key Differences

| Feature | Lua 5.1 | Luau |
|---|---|---|
| Type annotations | No | Yes — always use |
| `continue` keyword | No | Yes |
| String interpolation | No | Yes — backtick syntax |
| Generics | No | Yes |
| `table.freeze()` | No | Yes — use for constants |
| `table.clone()` | No | Yes — shallow copy |
| `require()` argument | File path string | ModuleScript Instance |
| `bit32` library | External | Built-in |
| `task` library | No | Yes — replaces coroutine scheduling |

### OOP with Metatables

```luau
-- Standard class pattern used throughout Roblox codebases
local HealthComponent = {}
HealthComponent.__index = HealthComponent

export type HealthComponent = typeof(setmetatable(
    {} :: {
        current: number,
        maximum: number,
    },
    HealthComponent
))

function HealthComponent.new(maxHealth: number): HealthComponent
    local self = setmetatable({}, HealthComponent)
    self.current = maxHealth
    self.maximum = maxHealth
    return self
end

function HealthComponent:takeDamage(amount: number): ()
    self.current = math.max(0, self.current - amount)
end

function HealthComponent:heal(amount: number): ()
    self.current = math.min(self.maximum, self.current + amount)
end

function HealthComponent:isDead(): boolean
    return self.current <= 0
end

function HealthComponent:destroy(): ()
    table.clear(self)
    setmetatable(self, nil)
end

return HealthComponent
```

### Task Library — Always Use These

```luau
-- CORRECT (Luau task library)
task.wait(1)                          -- yield current thread for 1 second
task.spawn(someFunction, arg1, arg2)  -- run in new thread, immediate
task.delay(2, someFunction, arg1)     -- run after 2 seconds
task.defer(someFunction, arg1)        -- run after current frame

-- WRONG — deprecated, never use
wait(1)       -- deprecated
spawn(fn)     -- deprecated
delay(2, fn)  -- deprecated
```

---

## 6. Roblox Data Model & Core Concepts

### The DataModel Tree

```
game (DataModel)
├── Workspace                    -- 3D world: Parts, Models, Terrain, Camera
│
├── ServerScriptService          -- SERVER ONLY. Scripts here never reach clients.
│   └── [Scripts, ModuleScripts]
│
├── ServerStorage                -- SERVER ONLY. Assets/data not replicated.
│
├── ReplicatedStorage            -- Replicated to ALL clients. Safe for shared modules.
│   ├── Remotes/                 -- RemoteEvents and RemoteFunctions
│   ├── Shared/                  -- ModuleScripts safe for both sides
│   └── Packages/                -- Wally packages
│
├── ReplicatedFirst              -- Replicated to clients BEFORE anything else. Loading screens.
│
├── StarterPlayer
│   ├── StarterPlayerScripts/    -- LocalScripts cloned into player.PlayerScripts on join
│   └── StarterCharacterScripts/ -- LocalScripts cloned into character on each spawn
│
├── StarterGui                   -- ScreenGuis cloned into player.PlayerGui on join
│
├── StarterPack                  -- Tools cloned into player.Backpack on spawn
│
├── Players                      -- Live Player instances; each has .Character, .PlayerGui, etc.
│
├── Lighting                     -- Atmosphere, sky, ambient light settings
│
└── SoundService                 -- Global background music and sound config
```

### Script Types — The Most Important Concept

| Script Class | Runs On | File Suffix | Typical Filesystem Path |
|---|---|---|---|
| `Script` | **Server only** | `.server.luau` | `src/server/` |
| `LocalScript` | **Client only** (one per player) | `.client.luau` | `src/client/`, `src/StarterGui/` |
| `ModuleScript` | Neither — required by others | `.luau` (no suffix) | `src/shared/`, `src/server/`, `src/client/` |

**A ModuleScript is lazy.** It only runs when `require()`d, and its return value is cached — subsequent `require()` calls on the same machine return the same cached table.

### Accessing Instances

```luau
-- ALWAYS use GetService() for top-level services
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

-- Server: direct indexing is fine (tree is fully loaded)
local module = ReplicatedStorage.Shared.PlayerData

-- Client: use WaitForChild() — replication is not instant
local remotes = ReplicatedStorage:WaitForChild("Remotes")
local healthBar = playerGui:WaitForChild("HUD"):WaitForChild("HealthBar")

-- WaitForChild with timeout (returns nil if not found in time)
local obj = parent:WaitForChild("MyThing", 5)
if not obj then warn("MyThing not found in time!") end

-- FindFirstChild (non-blocking, returns nil immediately if absent)
local existing = workspace:FindFirstChild("SpawnPoint")

-- FindFirstChildOfClass
local humanoid = character:FindFirstChildOfClass("Humanoid")
```

### Instance Properties & Methods

```luau
-- Core properties every Instance has
instance.Name        -- string
instance.Parent      -- Instance?
instance.ClassName   -- string (read-only)

-- Common methods
instance:Destroy()                         -- remove and garbage collect
instance:Clone()                           -- deep copy
instance:GetChildren()                     -- {Instance} direct children only
instance:GetDescendants()                  -- {Instance} all descendants
instance:FindFirstChild(name, recursive?)  -- Instance?
instance:WaitForChild(name, timeout?)      -- Instance (yields)
instance:IsA(className)                    -- boolean (respects inheritance)
instance:GetFullName()                     -- "game.Workspace.Model.Part"

-- Attributes (arbitrary key-value on any Instance)
instance:SetAttribute("Damage", 25)
local dmg: number = instance:GetAttribute("Damage")
instance.AttributeChanged:Connect(function(attributeName: string) end)
```

---

## 7. Client-Server Architecture

This is the most security-critical area of every Roblox game.

### The Fundamental Rules

1. **The server is the only authority.** Health, currency, inventory, scores — all authoritative state lives and mutates on the server.
2. **Never trust client input.** Validate every value received via `OnServerEvent` / `OnServerInvoke`. Type-check, range-check, existence-check everything.
3. **The client only renders and collects input.** It sends *intent* to the server ("I want to attack"), never *results* ("I did 50 damage").
4. **`ReplicatedStorage` is public.** Anything in it is readable by any client. Never put secrets, admin lists, or sensitive server logic there.
5. **`ServerScriptService` and `ServerStorage` are private.** Clients cannot read or access these.

### RemoteEvents (fire-and-forget)

```luau
-- SERVER SIDE
Remotes.AttackRequest.OnServerEvent:Connect(function(player: Player, targetId: number, weaponId: string)
    -- 1. Validate argument types
    if typeof(targetId) ~= "number" or typeof(weaponId) ~= "string" then
        warn(`Invalid attack args from {player.Name}`)
        return
    end
    -- 2. Validate game state
    local character = player.Character
    if not character or not character:FindFirstChildOfClass("Humanoid") then return end
    -- 3. Apply authoritative result
    local damage = WeaponData[weaponId] and WeaponData[weaponId].damage or 0
    applyDamage(targetId, damage)
    -- 4. Broadcast feedback to clients
    Remotes.DamageDealt:FireAllClients(targetId, damage)
end)
```

```luau
-- CLIENT SIDE — send intent only, never apply results locally
UserInputService.InputBegan:Connect(function(input: InputObject, gameProcessed: boolean)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.F then
        local targetId = getTargetIdFromRaycast()
        if targetId then
            Remotes.AttackRequest:FireServer(targetId, "sword_basic")
        end
    end
end)

Remotes.DamageDealt.OnClientEvent:Connect(function(targetId: number, damage: number)
    showDamageNumber(targetId, damage)
end)
```

### RemoteFunctions (request-response)

```luau
-- SERVER: set the invoke handler
Remotes.GetInventory.OnServerInvoke = function(player: Player): {string}
    return InventoryService:GetItems(player.UserId)
end

-- CLIENT: call and wait for response
local items: {string} = Remotes.GetInventory:InvokeServer()
```

> Never use `RemoteFunction:InvokeClient()` from the server. A disconnected or exploiting client will cause the server thread to hang indefinitely.

### Networking Decision Matrix

| Direction | No Response Needed | Response Needed |
|---|---|---|
| Client → Server | `RemoteEvent:FireServer()` | `RemoteFunction:InvokeServer()` |
| Server → One Client | `RemoteEvent:FireClient(player, ...)` | Avoid — use client-initiated flow |
| Server → All Clients | `RemoteEvent:FireAllClients(...)` | Avoid |
| Same Side (Server↔Server or Client↔Client) | `BindableEvent:Fire()` | `BindableFunction:Invoke()` |

---

## 8. Key Roblox Services & APIs

### Players

```luau
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player: Player)
    -- player.UserId: number — stable across name changes; use for DataStore keys
    -- player.Name: string — username
    -- player.DisplayName: string — shown name

    player.CharacterAdded:Connect(function(character: Model)
        local humanoid = character:WaitForChild("Humanoid") :: Humanoid
        humanoid.Died:Connect(function()
            print(`{player.Name} died`)
        end)
    end)
end)

Players.PlayerRemoving:Connect(function(player: Player)
    -- Save player data before they're gone
    DataService:SavePlayer(player)
end)

for _, player in Players:GetPlayers() do
    -- iterate current players
end

-- LocalPlayer (CLIENT ONLY — nil on server)
local localPlayer = Players.LocalPlayer
local character = localPlayer.Character or localPlayer.CharacterAdded:Wait()
```

### RunService

```luau
local RunService = game:GetService("RunService")

-- Context detection (use at module top-level)
RunService:IsServer()  -- true in Script
RunService:IsClient()  -- true in LocalScript
RunService:IsStudio()  -- true when inside Roblox Studio (not live)

-- Game loop events
-- Stepped      → before physics (server + client)
-- Heartbeat    → after physics (server + client) — most common for game logic
-- RenderStepped → before rendering (CLIENT ONLY) — use for camera/visuals

RunService.Heartbeat:Connect(function(dt: number)
    -- dt = seconds since last frame
end)

RunService.RenderStepped:Connect(function(dt: number)
    -- CLIENT ONLY — camera, visual smoothing
end)
```

### TweenService

```luau
local TweenService = game:GetService("TweenService")

local tween = TweenService:Create(
    part,
    TweenInfo.new(
        0.5,                          -- duration (seconds)
        Enum.EasingStyle.Quad,        -- easing curve
        Enum.EasingDirection.Out,     -- in / out / inout
        0,                            -- repeat count (-1 = infinite)
        false,                        -- reverses
        0                             -- delay before start
    ),
    { Transparency = 1, Size = Vector3.new(0, 0, 0) }
)

tween:Play()
tween.Completed:Wait()  -- yield until done
```

### DataStoreService (SERVER ONLY)

```luau
local DataStoreService = game:GetService("DataStoreService")
local playerStore = DataStoreService:GetDataStore("PlayerData_v2")

-- Always pcall DataStore operations
local function saveData(userId: number, data: PlayerData): boolean
    local success, err = pcall(function()
        playerStore:SetAsync(`player_{userId}`, data)
    end)
    if not success then warn(`DataStore save failed for {userId}: {err}`) end
    return success
end

local function loadData(userId: number): PlayerData
    local success, result = pcall(function()
        return playerStore:GetAsync(`player_{userId}`)
    end)
    if not success then
        warn(`DataStore load failed for {userId}: {result}`)
        result = nil
    end
    return result or { coins = 0, level = 1, inventory = {} }
end

-- UpdateAsync is safer than SetAsync for concurrent sessions
local function addCoins(userId: number, amount: number): ()
    local success, err = pcall(function()
        playerStore:UpdateAsync(`player_{userId}`, function(oldData)
            local data = oldData or { coins = 0 }
            data.coins += amount
            return data
        end)
    end)
    if not success then warn(err) end
end
```

### UserInputService (CLIENT ONLY)

```luau
local UserInputService = game:GetService("UserInputService")

UserInputService.InputBegan:Connect(function(input: InputObject, gameProcessed: boolean)
    if gameProcessed then return end  -- UI consumed it, ignore

    if input.KeyCode == Enum.KeyCode.E then
        -- E pressed
    end
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        -- Left click
    end
end)

-- Polling (inside RenderStepped or Heartbeat)
if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
    -- held down
end

-- Device detection
UserInputService.TouchEnabled    -- mobile
UserInputService.KeyboardEnabled -- desktop
UserInputService.GamepadEnabled  -- controller
```

### ContextActionService (CLIENT ONLY — preferred for rebindable actions)

```luau
local ContextActionService = game:GetService("ContextActionService")

ContextActionService:BindAction(
    "Sprint",
    function(actionName: string, inputState: Enum.UserInputState, input: InputObject)
        if inputState == Enum.UserInputState.Begin then
            startSprinting()
        elseif inputState == Enum.UserInputState.End then
            stopSprinting()
        end
        return Enum.ContextActionResult.Pass
    end,
    false,                      -- create mobile button?
    Enum.KeyCode.LeftShift,
    Enum.KeyCode.ButtonL3       -- gamepad support
)

ContextActionService:UnbindAction("Sprint")
```

### CollectionService (Tag System)

```luau
local CollectionService = game:GetService("CollectionService")

CollectionService:AddTag(instance, "Interactable")
CollectionService:RemoveTag(instance, "Interactable")
CollectionService:HasTag(instance, "Interactable")  -- boolean

-- Get all currently tagged instances
for _, obj in CollectionService:GetTagged("Enemy") do
    setupEnemy(obj)
end

-- React to future tagged instances (best for component-style architecture)
CollectionService:GetInstanceAddedSignal("Interactable"):Connect(function(inst: Instance)
    setupInteractable(inst)
end)
CollectionService:GetInstanceRemovedSignal("Interactable"):Connect(function(inst: Instance)
    cleanupInteractable(inst)
end)
```

### PhysicsService (Collision Groups)

```luau
local PhysicsService = game:GetService("PhysicsService")

PhysicsService:RegisterCollisionGroup("Players")
PhysicsService:RegisterCollisionGroup("Projectiles")

PhysicsService:CollisionGroupSetCollidable("Players", "Players", false)
PhysicsService:CollisionGroupSetCollidable("Projectiles", "Players", false)

part.CollisionGroup = "Projectiles"
```

### CFrame & Vector3

```luau
-- Vector3
local v = Vector3.new(1, 2, 3)
v.Magnitude          -- length
v.Unit               -- normalized direction
Vector3.zero         -- (0, 0, 0)
Vector3.one          -- (1, 1, 1)

-- CFrame (position + orientation)
local cf = CFrame.new(0, 5, 0)
local cf2 = CFrame.new(pos) * CFrame.Angles(0, math.pi, 0)
local cf3 = CFrame.lookAt(origin, target)
part.CFrame = cf

local interpolated = cf1:Lerp(cf2, 0.1)  -- 10% from cf1 to cf2

-- Raycasting
local params = RaycastParams.new()
params.FilterDescendantsInstances = {character}
params.FilterType = Enum.RaycastFilterType.Exclude

local result = workspace:Raycast(origin, direction * maxDistance, params)
if result then
    local hitInstance = result.Instance
    local hitPosition = result.Position
    local hitNormal = result.Normal
end
```

---

## 9. Project Structure & Filesystem Layout

### Canonical Directory Structure

```
project-root/
│
├── default.project.json       -- Rojo mapping (KEEP THIS IN SYNC AT ALL TIMES)
├── wally.toml                 -- Package dependencies
├── wally.lock                 -- Lock file (do not edit manually)
├── stylua.toml                -- Formatter config
├── selene.toml                -- Linter config
├── .luaurc                    -- Luau type-checker config
├── .gitignore
│
├── src/
│   ├── server/                --> ServerScriptService
│   │   ├── init.server.luau   -- Main server Script entry point
│   │   ├── Services/
│   │   │   ├── DataService.luau
│   │   │   ├── CombatService.luau
│   │   │   └── EconomyService.luau
│   │   └── Managers/
│   │       └── RoundManager.luau
│   │
│   ├── client/                --> StarterPlayer.StarterPlayerScripts
│   │   ├── init.client.luau   -- Main LocalScript entry point
│   │   ├── Controllers/
│   │   │   ├── UIController.luau
│   │   │   ├── CameraController.luau
│   │   │   └── InputController.luau
│   │   └── Components/
│   │       └── HealthBar.luau
│   │
│   ├── shared/                --> ReplicatedStorage.Shared
│   │   ├── init.luau          -- Shared module root
│   │   ├── Remotes.luau       -- All Remote definitions (single source of truth)
│   │   ├── Types.luau         -- Shared type definitions
│   │   ├── Constants.luau     -- Shared constants (table.freeze'd)
│   │   ├── Data/
│   │   │   └── WeaponData.luau
│   │   └── Utils/
│   │       ├── TableUtils.luau
│   │       └── MathUtils.luau
│   │
│   └── StarterGui/            --> StarterGui
│       └── MainHUD/
│           ├── init.luau
│           └── HealthDisplay.luau
│
├── Packages/                  --> ReplicatedStorage.Packages (Wally client packages)
│   ├── Promise/
│   ├── Signal/
│   └── Janitor/
│
└── ServerPackages/            --> ServerScriptService.ServerPackages (Wally server-only packages)
    └── ProfileService/
```

### The `init` File Pattern

A folder with an `init.luau` collapses into a single ModuleScript named after the folder:

```
shared/
├── init.luau       --> ReplicatedStorage.Shared          (ModuleScript)
├── Types.luau      --> ReplicatedStorage.Shared.Types    (ModuleScript child)
└── Constants.luau  --> ReplicatedStorage.Shared.Constants (ModuleScript child)
```

```luau
-- Requiring from other scripts
local Shared    = require(ReplicatedStorage.Shared)
local Types     = require(ReplicatedStorage.Shared.Types)
local Constants = require(ReplicatedStorage.Shared.Constants)
```

---

## 10. File Extensions & Type Rules

### Script Files (Rojo v7)

| Filename Pattern | Roblox Instance Type | Notes |
|---|---|---|
| `*.server.luau` | `Script` | Runs on server only |
| `*.client.luau` | `LocalScript` | Runs on client only |
| `*.luau` (bare) | `ModuleScript` | Must `return` a value; runs when required |
| `init.server.luau` | `Script` (folder becomes Script) | Folder name becomes Script name |
| `init.client.luau` | `LocalScript` (folder becomes LocalScript) | Folder name becomes LocalScript name |
| `init.luau` | `ModuleScript` (folder becomes ModuleScript) | Folder name becomes ModuleScript name |

> Rojo also accepts `.lua` extensions (without the `u`). The same suffix rules apply: `.server.lua`, `.client.lua`, `.lua`. Prefer `.luau` for new files.

### Non-Script Files

| Filename Pattern | Roblox Instance Type | Notes |
|---|---|---|
| `*.csv` | `LocalizationTable` | Must follow Roblox's localization CSV format |
| `*.txt` | `StringValue` | Useful for runtime text data |
| `*.json` (non-model, non-project) | `ModuleScript` | Auto-converted; returns a Lua table matching the JSON structure |
| `*.toml` | `ModuleScript` | Auto-converted; returns a Lua table; `DateTime` values become strings |
| `*.model.json` | Model (any `ClassName`) | Hand-writable JSON for simple models like `RemoteEvent` |
| `*.rbxmx` | XML Model | Good support; git-diffable |
| `*.rbxm` | Binary Model | Limited support; prefer `.rbxmx` |
| `default.project.json` | Rojo project config | Defines the filesystem-to-DataModel mapping for a directory |
| `*.meta.json` | Metadata attachment | Attaches Rojo settings (e.g. `ignoreUnknownInstances`) or properties to sibling files |
| `*.project.json` | Sub-project | Can be included inside other project files (Rojo 6.0+) |

### Valid Script Locations by Type

| Script Type | Valid DataModel Locations |
|---|---|
| `Script` | ServerScriptService, ServerStorage, Workspace |
| `LocalScript` | StarterPlayerScripts, StarterCharacterScripts, StarterGui, ReplicatedFirst, PlayerGui, Backpack |
| `ModuleScript` | Anywhere — accessible only where it's parented |

### JSON Module Auto-Conversion Example

A file `config.json` with:
```json
{
  "MaxPlayers": 10,
  "RoundDuration": 120,
  "Modes": ["FFA", "Teams"]
}
```
Becomes a `ModuleScript` that returns:
```lua
return {
    MaxPlayers = 10,
    Modes = {"FFA", "Teams"},
    RoundDuration = 120,
}
```

### `emitLegacyScripts` (Rojo v7 Project Setting)

Rojo v7 introduces the `emitLegacyScripts` project field (default: `true`). When `false`, Rojo emits all scripts as `Script` instances with their `RunContext` property set instead of using separate `Script`/`LocalScript` classes. **Leave this as `true` (the default) unless you have a specific reason to change it.** This is a Rojo v7-only feature.

---

## 11. Rojo Project Configuration

### `default.project.json` — All Supported Fields

```json
{
    "name": "my-game",
    "servePort": 34872,
    "servePlaceIds": [1234567890],
    "placeId": 1234567890,
    "gameId": 9876543210,
    "serveAddress": null,
    "globIgnorePaths": ["**/*.spec.lua", "**/*.spec.luau"],
    "emitLegacyScripts": true,
    "tree": { ... }
}
```

| Field | Required | Default | Description |
|---|---|---|---|
| `name` | Yes | — | Project name; used in built place/model file names |
| `tree` | Yes | — | Root Instance Description (the DataModel) |
| `servePort` | No | `34872` | Port for `rojo serve`; overridden by `--port` flag |
| `servePlaceIds` | No | `null` | List of place IDs this project may sync to; prevents accidental overwrites |
| `placeId` | No | `null` | Sets place ID when Studio connects to Rojo server |
| `gameId` | No | `null` | Sets game ID when Studio connects to Rojo server |
| `serveAddress` | No | `null` | Override default serve address |
| `globIgnorePaths` | No | `[]` | Glob patterns for paths Rojo should ignore (e.g. test spec files) |
| `emitLegacyScripts` | No | `true` | Use `Script`/`LocalScript` vs `Script` with `RunContext` |

### Instance Description Fields

| Field | Required | Description |
|---|---|---|
| `$className` | Optional if `$path` set | The Roblox ClassName of the instance |
| `$path` | Optional if `$className` set | Filesystem path (relative to project file) to map |
| `$properties` | No | Properties to set on the instance (implicit or explicit format) |
| `$ignoreUnknownInstances` | No | If `true`, Rojo won't delete Studio-added children it doesn't know about. Default: `false` when `$path` is set, `true` otherwise |
| `$attributes` | No | Instance attributes to set |

Any other key in an Instance Description becomes a **named child instance**. Its value must also be an Instance Description.

### Property Value Formats — Implicit vs Explicit

**Prefer implicit syntax** — it's shorter and more readable:

```json
{
    "$className": "Part",
    "$properties": {
        "Anchored": true,
        "Size": [4, 1, 4],
        "Color": [1, 0, 0],
        "Material": "Wood"
    }
}
```

**Use explicit syntax only** when Rojo doesn't know the property type (new API additions) or when you need to override the expected type. In Rojo v7, explicit syntax uses a single-key object where the key is the type name:

```json
{
    "$className": "Part",
    "$properties": {
        "Anchored": { "Bool": true },
        "Size": { "Vector3": [4, 1, 4] },
        "Color": { "Color3": [1, 0, 0] },
        "Material": { "Enum": 816 },
        "CFrame": {
            "CFrame": {
                "position": [0, 10, 0],
                "orientation": [1, 0, 0, 0, 1, 0, 0, 0, 1]
            }
        }
    }
}
```

> **Rojo v6 vs v7 explicit syntax**: In v6, explicit properties used `{ "Type": "Vector3", "Value": [4, 1, 4] }`. In v7, this changed to `{ "Vector3": [4, 1, 4] }` — the `Type`/`Value` fields were folded into one. If you see `"Type"` and `"Value"` keys in `$properties`, the project was written for Rojo v6.

### Attributes in `$properties`

```json
{
    "$className": "Part",
    "$properties": {
        "Attributes": {
            "Foo": { "Bool": true },
            "Bar": { "Vector3": [1.0, 2.0, 3.0] }
        }
    }
}
```

### Full Annotated Example

```json
{
    "name": "my-game",
    "globIgnorePaths": ["**/*.spec.luau"],
    "servePlaceIds": [1234567890],
    "tree": {
        "$className": "DataModel",

        "ServerScriptService": {
            "$className": "ServerScriptService",
            "$ignoreUnknownInstances": true,
            "$path": "src/server"
        },

        "ServerStorage": {
            "$className": "ServerStorage",
            "$ignoreUnknownInstances": true,
            "ServerPackages": {
                "$path": "ServerPackages"
            }
        },

        "ReplicatedStorage": {
            "$className": "ReplicatedStorage",
            "$ignoreUnknownInstances": true,
            "Shared": {
                "$path": "src/shared"
            },
            "Packages": {
                "$path": "Packages"
            }
        },

        "StarterPlayer": {
            "$className": "StarterPlayer",
            "StarterPlayerScripts": {
                "$className": "StarterPlayerScripts",
                "$ignoreUnknownInstances": true,
                "$path": "src/client"
            }
        },

        "StarterGui": {
            "$className": "StarterGui",
            "$ignoreUnknownInstances": true,
            "$path": "src/StarterGui"
        },

        "ReplicatedFirst": {
            "$className": "ReplicatedFirst",
            "$path": "src/ReplicatedFirst"
        },

        "Workspace": {
            "$className": "Workspace",
            "$ignoreUnknownInstances": true,
            "$properties": {
                "FilteringEnabled": true,
                "Gravity": 196.2
            }
        },

        "HttpService": {
            "$className": "HttpService",
            "$properties": {
                "HttpEnabled": true
            }
        }
    }
}
```

---

## 12. Rojo Sync Details

This section documents exactly how Rojo maps every file type to Roblox instances.

### Complete Sync Overview

| Concept | File Pattern | Roblox Instance |
|---|---|---|
| Folders | Any directory | `Folder` (unless overridden by init file or meta) |
| Server Script | `*.server.lua` / `*.server.luau` | `Script` |
| Client Script | `*.client.lua` / `*.client.luau` | `LocalScript` |
| Module Script | `*.lua` / `*.luau` (bare) | `ModuleScript` |
| XML Model | `*.rbxmx` | Model (any class, good support) |
| Binary Model | `*.rbxm` | Model (limited support) |
| Localization Table | `*.csv` | `LocalizationTable` |
| Plain Text | `*.txt` | `StringValue` |
| JSON Module | `*.json` (non-model, non-project) | `ModuleScript` returning a table |
| TOML Module | `*.toml` | `ModuleScript` returning a table |
| JSON Model | `*.model.json` | Any class specified in `"ClassName"` |
| Sub-project | `*.project.json` or `default.project.json` in a dir | Described by the sub-project |
| Meta file | `*.meta.json` | Metadata applied to sibling instance |

### Folders and Init Files

- Any plain directory → `Folder` instance
- A directory containing `init.server.luau` → that directory becomes a `Script` named after the folder
- A directory containing `init.client.luau` → that directory becomes a `LocalScript`
- A directory containing `init.luau` → that directory becomes a `ModuleScript`
- A directory containing `default.project.json` → Rojo uses that sub-project file instead of the directory's contents
- A directory containing `init.meta.json` with `"className"` → changes the folder's class (e.g. to `Tool`)
- **Only one init file may exist per folder**

### JSON Models (`.model.json`)

Hand-writable JSON to describe simple Instance trees. Useful for `RemoteEvent`, `RemoteFunction`, `BindableEvent`, `Configuration`, etc. — instances that have no script body but need to exist in the DataModel.

```json
{
    "ClassName": "Folder",
    "Children": [
        {
            "Name": "RootPart",
            "ClassName": "Part",
            "Properties": {
                "Size": [4, 4, 4],
                "Anchored": true
            }
        },
        {
            "Name": "OnKilled",
            "ClassName": "RemoteEvent"
        },
        {
            "Name": "GetData",
            "ClassName": "RemoteFunction"
        }
    ]
}
```

> For complex models with many properties, prefer exporting `.rbxmx` files from Studio rather than hand-writing `.model.json`.

### Localization Tables (`.csv`)

```csv
Key,Source,Context,Example,es,fr
Welcome,Welcome!,,Greeting message,¡Bienvenido!,Bienvenue!
Ack,Ack!,,An exclamation of despair,¡Ay!,Aïe!
```

### Plain Text (`.txt`)

Becomes a `StringValue`. Readable by scripts at runtime:
```luau
local dialogue = game:GetService("ReplicatedStorage").Dialogue.QuestIntro  -- StringValue
local text = dialogue.Value  -- the .txt file's contents
```

### TOML Modules (`.toml`)

Useful as human-readable config files. Becomes a `ModuleScript` returning a table. Note: `DateTime` values in TOML are converted to strings (not Roblox `DateTime` objects).

### Sub-projects

If a directory contains a `default.project.json`, Rojo uses that sub-project instead of the directory contents. Sub-projects intended for inclusion should describe models, not places. This allows reusing project fragments across multiple top-level projects.

### Sync Limitations (cannot live-sync, require `rojo build`)

Some property types cannot be synced in real-time due to Roblox Studio plugin API limits:
- Binary data: Terrain data, CSG (Solid Model) parts
- `MeshPart.MeshId`
- `HttpService.HttpEnabled`

For a complete list, see [rbx-dom's type coverage chart](https://github.com/rojo-rbx/rbx-dom#property-type-coverage). Workaround: build a `.rbxl`/`.rbxlx` with `rojo build` and open it fresh in Studio.

---

## 13. Meta Files

Meta files (`.meta.json`) attach extra Rojo metadata to instances defined in other formats. They allow setting Rojo-specific options and Roblox properties without modifying the source file.

### Naming Convention

A meta file's name matches its sibling:

| Sibling file | Meta file |
|---|---|
| `foo.server.luau` | `foo.server.meta.json` |
| `bar.luau` | `bar.meta.json` |
| `MyModel.rbxmx` | `MyModel.meta.json` |
| `SomeFolder/` (directory) | `SomeFolder/init.meta.json` |

### Meta File Fields

| Field | Applies To | Description |
|---|---|---|
| `className` | `init.meta.json` only | Changes the parent folder's class (e.g. `"Tool"`, `"Configuration"`) |
| `properties` | Scripts, txt, json, toml, rbxm | Sets Roblox properties on the instance |
| `ignoreUnknownInstances` | Anything | Same as `$ignoreUnknownInstances` in project files |

> Meta files cannot set properties on `.rbxmx`, `.rbxm`, or `.model.json` files — those already carry their own property definitions.

### Common Meta File Patterns

**Disable a Script:**
```json
// foo.server.meta.json
{
    "properties": {
        "Disabled": true
    }
}
```

**Ignore unknown children on a txt/StringValue:**
```json
// hello.meta.json
{
    "ignoreUnknownInstances": true
}
```

**Make a folder into a Tool:**
```json
// MyTool/init.meta.json
{
    "className": "Tool",
    "properties": {
        "ToolTip": "A magic sword",
        "RequiresHandle": true
    }
}
```

**Make a folder into a Configuration:**
```json
// Settings/init.meta.json
{
    "className": "Configuration"
}
```

---

## 14. Common Code Patterns

### Centralized Remote Definitions

```luau
-- src/shared/Remotes.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local IS_SERVER = RunService:IsServer()

local remoteFolder: Folder
if IS_SERVER then
    remoteFolder = Instance.new("Folder")
    remoteFolder.Name = "Remotes"
    remoteFolder.Parent = ReplicatedStorage
else
    remoteFolder = ReplicatedStorage:WaitForChild("Remotes") :: Folder
end

local function remote(className: "RemoteEvent" | "RemoteFunction", name: string): Instance
    if IS_SERVER then
        local r = Instance.new(className)
        r.Name = name
        r.Parent = remoteFolder
        return r
    else
        return remoteFolder:WaitForChild(name)
    end
end

return {
    AttackRequest    = remote("RemoteEvent",    "AttackRequest")    :: RemoteEvent,
    DamageDealt      = remote("RemoteEvent",    "DamageDealt")      :: RemoteEvent,
    GetInventory     = remote("RemoteFunction", "GetInventory")     :: RemoteFunction,
    ShowNotification = remote("RemoteEvent",    "ShowNotification") :: RemoteEvent,
}
```

> **Alternative**: Instead of creating Remotes in code, you can define them as a `.model.json` file synced by Rojo. This makes the Remotes folder exist in the DataModel at build time, before any script runs — useful for fully managed projects where scripts run at nearly the same time.

### Service Singleton Pattern

```luau
-- src/server/Services/EconomyService.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Remotes = require(ReplicatedStorage.Shared.Remotes)
local DataService = require(script.Parent.DataService)

local EconomyService = {}

function EconomyService:Init(): ()
    Remotes.PurchaseItem.OnServerEvent:Connect(function(player, itemId)
        self:HandlePurchase(player, itemId)
    end)
end

function EconomyService:HandlePurchase(player: Player, itemId: string): ()
    if typeof(itemId) ~= "string" then return end

    local price = ItemCatalog[itemId] and ItemCatalog[itemId].price
    if not price then return end

    local data = DataService:Get(player)
    if data.coins < price then
        Remotes.ShowNotification:FireClient(player, "Not enough coins!")
        return
    end

    data.coins -= price
    table.insert(data.inventory, itemId)
    DataService:Set(player, data)
end

function EconomyService:AwardCoins(player: Player, amount: number): ()
    assert(typeof(amount) == "number" and amount > 0, "amount must be positive number")
    local data = DataService:Get(player)
    data.coins += amount
    DataService:Set(player, data)
end

return EconomyService
```

### Shared Constants Module

```luau
-- src/shared/Constants.luau
return table.freeze({
    MAX_HEALTH = 100,
    MAX_LEVEL = 50,
    RESPAWN_DELAY = 5,

    COIN_VALUES = table.freeze({
        BRONZE = 1,
        SILVER = 5,
        GOLD = 25,
    }),
})
```

### Janitor / Connection Cleanup (prevents memory leaks)

```luau
local Janitor = require(ReplicatedStorage.Packages.Janitor)

local function mountPlayerUI(player: Player): () -> ()
    local janitor = Janitor.new()

    janitor:Add(
        player.CharacterAdded:Connect(function(char)
            janitor:Add(setupCharacterEffects(char))
        end)
    )

    janitor:Add(
        RunService.Heartbeat:Connect(function()
            updateMinimap()
        end)
    )

    -- Return a cleanup function
    return function()
        janitor:Destroy()
    end
end
```

### Signal (typed custom events between modules)

```luau
local Signal = require(ReplicatedStorage.Packages.Signal)

local PlayerEvents = {
    Died = Signal.new(),
    LeveledUp = Signal.new(),
    CoinsChanged = Signal.new(),
}

PlayerEvents.CoinsChanged:Fire(player, 500)

PlayerEvents.CoinsChanged:Connect(function(player: Player, newAmount: number)
    print(`{player.Name} now has {newAmount} coins`)
end)

return PlayerEvents
```

### Promise-Based DataStore Loading

```luau
local Promise = require(ReplicatedStorage.Packages.Promise)

local function loadPlayerData(userId: number)
    return Promise.new(function(resolve, reject)
        local success, result = pcall(function()
            return playerStore:GetAsync(`player_{userId}`)
        end)
        if success then
            resolve(result or getDefaultData())
        else
            reject(result)
        end
    end)
end

loadPlayerData(player.UserId)
    :timeout(10, "DataStore timed out")
    :andThen(function(data)
        cache[player.UserId] = data
    end)
    :catch(function(err)
        warn(`Failed to load {player.Name}: {err}`)
        cache[player.UserId] = getDefaultData()
    end)
```

### Using a JSON File as a Data Module

Because Rojo auto-converts `.json` files to `ModuleScript`s, you can store static game data as JSON and require it directly:

```
src/shared/Data/WeaponStats.json  -->  ReplicatedStorage.Shared.Data.WeaponStats (ModuleScript)
```

```json
{
    "sword_basic": { "damage": 20, "speed": 1.2 },
    "axe_heavy":   { "damage": 45, "speed": 0.7 }
}
```

```luau
local WeaponStats = require(ReplicatedStorage.Shared.Data.WeaponStats)
local damage = WeaponStats["sword_basic"].damage  -- 20
```

---

## 15. Agentic File Operations Guide

This section defines exactly how you should operate on this codebase as an agent.

### Step 1: Always Read Before Writing

Before editing any file:
- Read its full contents.
- Read `default.project.json` to understand where each path maps in the DataModel.
- Read `wally.toml` to see which packages are available.
- Read sibling files to match patterns and naming conventions.

### Step 2: Creating a New File

1. Determine runtime: server-only, client-only, or shared?
2. Pick the correct directory:
   - Server-only logic → `src/server/Services/MyService.luau`
   - Client-only logic → `src/client/Controllers/MyController.luau`
   - Shared logic → `src/shared/Utils/MyUtil.luau`
3. Use the correct filename suffix.
4. Verify the parent directory is covered by a `$path` in `default.project.json`. If not, add it.
5. Write the module with a proper `return` statement and type annotations.
6. If the file is a static data table, consider whether a `.json` file would be cleaner than `.luau` — Rojo will auto-convert it to a ModuleScript.

### Step 3: After Creating Files — Checklist

- [ ] Is the file in a directory mapped by `default.project.json`?
- [ ] Does the file have the correct suffix for its script type?
- [ ] If it's a ModuleScript, does it `return` exactly one value?
- [ ] If it defines RemoteEvents, are they added to the centralized Remotes module?
- [ ] If it uses packages, are those packages present in `wally.toml`?
- [ ] If you used `globIgnorePaths` patterns (e.g. `*.spec.luau`), do test files match those patterns?
- [ ] Tell the developer to regenerate `sourcemap.json` if new files were added.

### Step 4: Editing Existing Files

- Read the file first, every time.
- Match the existing code style (indentation, quote style, naming conventions).
- Make surgical edits — don't reformat or refactor unrelated sections.
- Don't remove existing comments unless they're factually wrong.

### Step 5: Moving or Renaming a File

1. Create the new file at the new path.
2. Copy the content from the old file.
3. Delete the old file.
4. Find and update every `require()` call that referenced the old path.
5. Update `default.project.json` if the directory structure changed.
6. If the file had a matching `.meta.json`, move that too.

### Adding a RemoteEvent or RemoteFunction

1. Open `src/shared/Remotes.luau`.
2. Add the new remote with a descriptive name.
3. Annotate with a comment explaining its purpose and argument types.
4. Implement the server handler (`OnServerEvent` or `OnServerInvoke`).
5. Implement the client caller (`:FireServer()` or `:InvokeServer()`).
6. Alternative: define simple Remotes as a `.model.json` file in a Remotes folder — they'll exist in the DataModel before any script starts.

### Adding a Wally Package

1. Open `wally.toml`.
2. Add the dependency under `[dependencies]` (client) or `[server-dependencies]` (server-only).
3. Tell the developer to run `wally install`.
4. After install, the package appears in `Packages/` — already mapped by Rojo.

```toml
[dependencies]
Promise = "evaera/promise@4.0.0"
Signal  = "sleitnick/signal@1.5.0"
Janitor = "howmanysmall/janitor@2.1.1"
```

### Adding a New Service Folder to the DataModel

When adding e.g. `StarterCharacterScripts`:

1. Create the directory `src/character/`.
2. Edit `default.project.json` to add the mapping under `StarterPlayer`:

```json
"StarterPlayer": {
    "$className": "StarterPlayer",
    "StarterPlayerScripts": {
        "$className": "StarterPlayerScripts",
        "$path": "src/client"
    },
    "StarterCharacterScripts": {
        "$className": "StarterCharacterScripts",
        "$path": "src/character"
    }
}
```

### Ignoring Test/Spec Files

Add spec file patterns to `globIgnorePaths` in `default.project.json` so Rojo doesn't sync them:

```json
{
    "globIgnorePaths": ["**/*.spec.lua", "**/*.spec.luau"]
}
```

### Using `servePlaceIds` for Safety

Set `servePlaceIds` to prevent accidentally live-syncing into the wrong published game:

```json
{
    "servePlaceIds": [1234567890]
}
```

If you try to connect a Studio session for a different place, Rojo will refuse the connection.

---

## 16. Decision-Making Workflows

### Where Does This New Script Go?

```
Is it game logic that starts once at game launch?
    Server side → src/server/init.server.luau  (or a new .server.luau file)
    Client side → src/client/init.client.luau  (or a new .client.luau file)

Is it a reusable module?
    Only needed on server       → src/server/Services/  or  src/server/Managers/
    Only needed on client       → src/client/Controllers/  or  src/client/Components/
    Needed on both sides        → src/shared/  (ONLY safe logic — no server secrets)

Is it a GUI or ScreenGui?
    Static GUI                  → src/StarterGui/MyGui/init.luau
    Interactive GUI             → src/StarterGui/MyGui/  with a .client.luau inside

Is it static data? (weapon stats, item tables, NPC dialogue)
    Small / typed data          → src/shared/Data/MyData.luau (Luau table)
    JSON-friendly flat data     → src/shared/Data/MyData.json (auto-converted by Rojo)

Is it a simple Roblox instance with no script? (RemoteEvent, Configuration, Tool)
    → *.model.json file in the appropriate Rojo-mapped directory
    or create it dynamically from the Remotes module at runtime
```

### Should This Logic Run on Server or Client?

```
Does it modify authoritative state? (health, coins, inventory, scores)
    YES → Server only

Does it talk to external APIs? (DataStoreService, HttpService, MessagingService)
    YES → Server only

Does it render, animate, or update the UI?
    YES → Client only

Does it read player input?
    YES → Client only (then send intent to server via FireServer)

Is it pure math, data transformation, or utility functions with no side effects?
    → Shared module (src/shared/)
```

### Debugging Checklist

```
Script errors silently?
    → Check both Server Output AND Client Output in Studio

Remote not firing?
    → Confirm the Remote Instance exists in ReplicatedStorage.Remotes at runtime
    → Client: are you using WaitForChild() to access the remote?
    → Server: is OnServerEvent connected BEFORE the client fires?

Module returns nil?
    → The ModuleScript is missing a return statement
    → Or require() path is wrong — check the actual DataModel path vs. what you passed

Instance is nil on client?
    → Use WaitForChild() — replication takes time
    → Add a timeout and warn

DataStore not saving?
    → Wrap in pcall and print the error message
    → In Studio: enable "Allow HTTP Requests" and "Enable Studio Access to API Services" in Game Settings

Rojo not syncing?
    → Is rojo serve running? (check terminal or VS Code status bar)
    → Is the Studio plugin installed and connected? (press Connect in plugin panel)
    → Does default.project.json include the file's parent directory in a $path?
    → Does the file have a valid script suffix (.server.luau, .client.luau, .luau)?
    → Is the file path excluded by a globIgnorePaths pattern?
    → Visit http://localhost:34872/ to inspect the running Rojo session

Property not syncing in real-time?
    → Some properties can't live-sync (Terrain, MeshPart.MeshId, HttpService.HttpEnabled)
    → Run rojo build and open the resulting .rbxl in Studio instead

Rojo v6 project used in Rojo v7?
    → Check $properties for "Type"/"Value" keys — that's v6 explicit syntax
    → Update to v7 format: { "Vector3": [x, y, z] } instead of { "Type": "Vector3", "Value": [x, y, z] }
```

---

## 17. Hard Rules & Never-Do List

### Absolute Rules

| Rule | Reason |
|---|---|
| Always validate all remote arguments on the server | Clients are untrusted; exploiters send garbage data |
| Always `pcall` every DataStore call | Network failures cause uncaught errors that break threads |
| Never store secrets in `ReplicatedStorage` | All clients can read it |
| Always use `task.wait()` not `wait()` | `wait()` is deprecated and has inconsistent timing |
| Always use `game:GetService("X")` not `game.X` | GetService is safe; direct property access can fail |
| Always `return` from a ModuleScript | Missing return makes all requirers get `nil` |
| Never call `RemoteFunction:InvokeClient()` from server | Hangs server thread if client disconnects |
| Never parent Workspace objects from a LocalScript if they need server authority | Server won't see it; FilteringEnabled will block it |
| Never edit scripts in Roblox Studio while Rojo is running | Rojo will overwrite Studio changes with filesystem contents |
| Never put only one init file per folder | Rojo errors if multiple init files (server/client/module) exist in the same directory |
| Set `servePlaceIds` in production projects | Prevents accidentally overwriting the wrong live game |

### Deprecated APIs — Never Use

| Deprecated | Use Instead |
|---|---|
| `wait(n)` | `task.wait(n)` |
| `spawn(fn)` | `task.spawn(fn)` |
| `delay(n, fn)` | `task.delay(n, fn)` |
| `Instance.new("Part", parent)` | `local p = Instance.new("Part"); p.Parent = parent` |
| `game.Players` (direct) | `game:GetService("Players")` |
| `unpack(t)` | `table.unpack(t)` |
| Rojo v6 explicit property syntax | Use Rojo v7 syntax: `{ "Vector3": [x, y, z] }` not `{ "Type": "Vector3", "Value": [x, y, z] }` |

### Code Style Rules

- **Indentation**: 4 spaces
- **Quotes**: double quotes preferred (`"string"`)
- **Naming conventions**:
  - `PascalCase` → classes, services, controllers, module return tables, types, public functions
  - `camelCase` → local variables, function parameters, private fields
  - `SCREAMING_SNAKE_CASE` → true constants that never change
  - `_prefixed` → intentionally unused variables (`local _, err = pcall(...)`)
- **Comments**: write *why*, not *what*. Explain intent and non-obvious decisions.
- **No magic numbers**: use named constants from `Constants.luau`.
- **No global variables**: everything is `local` unless it's an explicit module export.

---

*You now have everything needed to operate as an effective autonomous agent on this Roblox + Rojo project. When in doubt: read the existing files first, check `default.project.json` for paths, validate all network boundaries, and always implement both the server and client side of any Remote you create.*
