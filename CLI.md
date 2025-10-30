# Cline CLI API Integration Guide

This document describes how Cline's CLI integrates with the main Cline API and provides guidance for third-party applications looking to integrate with Cline.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [CLI Structure](#cli-structure)
3. [gRPC API Services](#grpc-api-services)
4. [Integration Pattern](#integration-pattern)
5. [Third-Party Integration Guide](#third-party-integration-guide)
6. [Code Examples](#code-examples)

---

## Architecture Overview

Cline uses a **three-layer architecture** that separates concerns between presentation, business logic, and environment integration:

```
┌─────────────────────┐
│   CLI / VSCode /    │  ← Presentation Layer
│   JetBrains         │     (User Interface)
└──────────┬──────────┘
           │ gRPC (Port 50051)
           ▼
┌─────────────────────┐
│    Cline Core       │  ← Business Logic Layer
│   (cline-core.js)   │     (AI Agent Service)
└──────────┬──────────┘
           │ gRPC (Port 51052)
           ▼
┌─────────────────────┐
│   Host Bridge       │  ← Environment Layer
│  (cline-host)       │     (File I/O, Terminal, Diff)
└─────────────────────┘
```

### Component Breakdown

1. **Presentation Layer** (CLI, VSCode Extension, JetBrains Plugin)
   - User interaction and display
   - Task creation and management
   - Authentication and configuration

2. **Cline Core** (Node.js gRPC Server)
   - AI agent orchestration
   - Task execution logic
   - State management
   - Model provider integration

3. **Host Bridge** (Go gRPC Server)
   - Environment-specific operations (file system, terminal, diff)
   - Provides abstraction over different host environments
   - Shared by CLI, VSCode, and JetBrains implementations

**Location in Codebase:**
- CLI: [`cli/`](cli/)
- Cline Core: [`src/standalone/cline-core.ts`](src/standalone/cline-core.ts:1)
- Host Bridge: [`cli/pkg/hostbridge/`](cli/pkg/hostbridge/)
- Proto definitions: [`proto/`](proto/)

---

## CLI Structure

The Cline CLI is written in **Go** and organized as follows:

```
cli/
├── cmd/
│   ├── cline/              # Main CLI binary
│   │   └── main.go         # Entry point - command structure
│   └── cline-host/         # Host bridge service binary
│       └── main.go         # Host bridge gRPC server
├── pkg/
│   ├── cli/                # CLI application logic
│   │   ├── auth/           # Authentication & provider setup
│   │   ├── config/         # Configuration management
│   │   ├── display/        # UI rendering (terminal output)
│   │   ├── handlers/       # Request/response handlers
│   │   ├── task/           # Task management & gRPC client usage
│   │   ├── global/         # Global state & client registry
│   │   └── ...
│   ├── hostbridge/         # Host bridge implementation
│   │   ├── grpc_server.go  # gRPC server for host operations
│   │   ├── env.go          # Environment service (clipboard, etc.)
│   │   ├── workspace.go    # Workspace operations
│   │   ├── diff.go         # Diff view operations
│   │   └── window.go       # Window/UI operations
│   └── common/             # Shared utilities
├── go.mod                  # Go module dependencies
└── package.json            # NPM package metadata
```

**Key Entry Points:**
- CLI binary: [`cli/cmd/cline/main.go`](cli/cmd/cline/main.go:1)
- Host bridge: [`cli/cmd/cline-host/main.go`](cli/cmd/cline-host/main.go:1)
- Task manager (gRPC client): [`cli/pkg/cli/task/manager.go`](cli/pkg/cli/task/manager.go:1)

---

## gRPC API Services

Cline's API is defined using **Protocol Buffers** (proto3) and exposed via **gRPC**. All proto definitions are in [`proto/`](proto/).

### Core Services (Cline Core Layer)

#### 1. TaskService
**Definition:** [`proto/cline/task.proto`](proto/cline/task.proto:1)

Manages task lifecycle and execution:

```protobuf
service TaskService {
  rpc newTask(NewTaskRequest) returns (String);
  rpc cancelTask(EmptyRequest) returns (Empty);
  rpc clearTask(EmptyRequest) returns (Empty);
  rpc showTaskWithId(StringRequest) returns (TaskResponse);
  rpc getTaskHistory(GetTaskHistoryRequest) returns (TaskHistoryArray);
  rpc askResponse(AskResponseRequest) returns (Empty);
  rpc deleteTasksWithIds(StringArrayRequest) returns (Empty);
  // ... more methods
}
```

**CLI Usage Example:** [`cli/pkg/cli/task/manager.go:129`](cli/pkg/cli/task/manager.go:129)
```go
// Create task request
req := &cline.NewTaskRequest{
    Text:         prompt,
    Images:       images,
    Files:        files,
    TaskSettings: taskSettings,
}

resp, err := m.client.Task.NewTask(ctx, req)
```

---

#### 2. StateService
**Definition:** [`proto/cline/state.proto`](proto/cline/state.proto:1)

Manages application state and settings:

```protobuf
service StateService {
  rpc getLatestState(EmptyRequest) returns (State);
  rpc subscribeToState(EmptyRequest) returns (stream State);
  rpc updateSettings(UpdateSettingsRequest) returns (Empty);
  rpc updateSettingsCli(UpdateSettingsRequestCli) returns (Empty);
  rpc togglePlanActModeProto(TogglePlanActModeRequest) returns (Boolean);
  rpc getProcessInfo(EmptyRequest) returns (ProcessInfo);
  // ... more methods
}
```

**State Structure:**
```protobuf
message State {
  string state_json = 1;  // JSON-serialized application state
}
```

**CLI Usage Example:** [`cli/cmd/cline/main.go:287`](cli/cmd/cline/main.go:287)
```go
state, err := manager.GetClient().State.GetLatestState(ctx, &cline.EmptyRequest{})
if err != nil {
    return false
}

// Parse state JSON
stateMap := make(map[string]interface{})
json.Unmarshal([]byte(state.StateJson), &stateMap)
```

---

#### 3. AccountService
**Definition:** [`proto/cline/account.proto`](proto/cline/account.proto:1)

Handles authentication and user management:

```protobuf
service AccountService {
  rpc accountLoginClicked(EmptyRequest) returns (String);
  rpc accountLogoutClicked(EmptyRequest) returns (Empty);
  rpc subscribeToAuthStatusUpdate(EmptyRequest) returns (stream AuthState);
  rpc getUserCredits(EmptyRequest) returns (UserCreditsData);
  rpc getUserOrganizations(EmptyRequest) returns (UserOrganizationsResponse);
  // ... more methods
}
```

---

#### 4. ModelsService
**Definition:** [`proto/cline/models.proto`](proto/cline/models.proto:1)

Manages AI model configurations:

```protobuf
service ModelsService {
  rpc updateApiConfigurationProto(UpdateApiConfigurationRequest) returns (Empty);
  rpc getOllamaModels(StringRequest) returns (StringArray);
  rpc refreshOpenRouterModelsRpc(EmptyRequest) returns (OpenRouterCompatibleModelInfo);
  // ... more methods
}
```

---

### Host Services (Host Bridge Layer)

#### 5. EnvService
**Definition:** [`proto/host/env.proto`](proto/host/env.proto:1)

Environment and system operations:

```protobuf
service EnvService {
  rpc clipboardWriteText(StringRequest) returns (Empty);
  rpc clipboardReadText(EmptyRequest) returns (String);
  rpc getHostVersion(EmptyRequest) returns (GetHostVersionResponse);
  rpc shutdown(EmptyRequest) returns (Empty);
}
```

**Host Bridge Implementation:** [`cli/pkg/hostbridge/env.go`](cli/pkg/hostbridge/env.go)

---

#### 6. WorkspaceService
**Definition:** [`proto/host/workspace.proto`](proto/host/workspace.proto)

File system and workspace operations:

```protobuf
service WorkspaceService {
  rpc readFile(ReadFileRequest) returns (ReadFileResponse);
  rpc writeFile(WriteFileRequest) returns (Empty);
  rpc listFiles(ListFilesRequest) returns (ListFilesResponse);
  rpc deleteFile(DeleteFileRequest) returns (Empty);
  // ... more methods
}
```

---

#### 7. DiffService
**Definition:** [`proto/host/diff.proto`](proto/host/diff.proto)

Code diff and comparison operations:

```protobuf
service DiffService {
  rpc showDiff(ShowDiffRequest) returns (Empty);
  rpc closeDiff(CloseDiffRequest) returns (Empty);
}
```

---

### Additional Services

- **BrowserService** ([`proto/cline/browser.proto`](proto/cline/browser.proto)) - Browser automation
- **CommandsService** ([`proto/cline/commands.proto`](proto/cline/commands.proto)) - Shell command execution
- **McpService** ([`proto/cline/mcp.proto`](proto/cline/mcp.proto)) - Model Context Protocol integration
- **UIService** ([`proto/cline/ui.proto`](proto/cline/ui.proto)) - UI events and interactions
- **WindowService** ([`proto/host/window.proto`](proto/host/window.proto)) - Window management

---

## Integration Pattern

### How the CLI Integrates with Cline Core

The CLI follows this integration pattern:

#### 1. Process Lifecycle Management

**Starting Instances:** [`cli/pkg/cli/global/cline-clients.go:39`](cli/pkg/cli/global/cline-clients.go:39)

```go
// 1. Find available ports
corePort, hostPort, err := common.FindAvailablePortPair()

// 2. Start cline-host first (Go binary)
hostCmd, err := startClineHost(hostPort, corePort)

// 3. Start cline-core (Node.js process)
coreCmd, err := startClineCore(corePort, hostPort)

// 4. Wait for self-registration in SQLite
// (cline-core registers itself when ready)
instance, err := c.registry.GetInstance(fullAddress)
```

**Starting Cline Core:** [`cli/pkg/cli/global/cline-clients.go:366`](cli/pkg/cli/global/cline-clients.go:366)

```go
func startClineCore(corePort, hostPort int) (*exec.Cmd, error) {
    // Resolve binary path (handles npm global installs)
    execPath, _ := os.Executable()
    realPath, _ := filepath.EvalSymlinks(execPath)
    binDir := path.Dir(realPath)
    installDir := path.Dir(binDir)
    clineCorePath := path.Join(installDir, "cline-core.js")

    // Start with Node.js
    cmd := exec.Command("node", clineCorePath,
        "--port", fmt.Sprintf("%d", corePort),
        "--host-bridge-port", fmt.Sprintf("%d", hostPort),
        "--config", Config.ConfigPath)

    // Set environment for Node.js modules
    env := os.Environ()
    nodePath := fmt.Sprintf("%s%c%s", realNodeModules, os.PathListSeparator, fakeNodeModules)
    env = append(env, fmt.Sprintf("NODE_PATH=%s", nodePath))
    cmd.Env = env

    return cmd, cmd.Start()
}
```

---

#### 2. gRPC Client Initialization

**Client Registry:** [`cli/pkg/cli/global/cline-clients.go:17`](cli/pkg/cli/global/cline-clients.go:17)

The CLI maintains a registry of running Cline instances and their gRPC clients:

```go
type ClineClients struct {
    registry *ClientRegistry  // Manages multiple instances
}

// Get client for specific instance
client, err := global.GetClientForAddress(ctx, "localhost:50051")

// Get default instance client
client, err := global.GetDefaultClient(ctx)
```

**Task Manager Creation:** [`cli/pkg/cli/task/manager.go:70`](cli/pkg/cli/task/manager.go:70)

```go
func NewManagerForAddress(ctx context.Context, address string) (*Manager, error) {
    // Get gRPC client for the instance
    client, err := global.GetClientForAddress(ctx, address)

    manager := &Manager{
        client:        client,
        clientAddress: address,
        state:         types.NewConversationState(),
        renderer:      display.NewRenderer(global.Config.OutputFormat),
        // ... more initialization
    }
    return manager, nil
}
```

---

#### 3. Making API Calls

**Creating a Task:** [`cli/pkg/cli/task/manager.go:129`](cli/pkg/cli/task/manager.go:129)

```go
func (m *Manager) CreateTask(ctx context.Context, prompt string,
    images, files []string, settingsFlags []string) (string, error) {

    // 1. Parse task settings
    var taskSettings *cline.Settings
    if len(settingsFlags) > 0 {
        taskSettings, _, err = ParseTaskSettings(settingsFlags)
    }

    // 2. Create gRPC request
    req := &cline.NewTaskRequest{
        Text:         prompt,
        Images:       images,
        Files:        files,
        TaskSettings: taskSettings,
    }

    // 3. Call gRPC service
    resp, err := m.client.Task.NewTask(ctx, req)
    if err != nil {
        return "", fmt.Errorf("failed to create task: %w", err)
    }

    return resp.Value, nil  // Task ID
}
```

**Updating Settings:** [`cli/pkg/cli/config/manager.go`](cli/pkg/cli/config/)

```go
func (m *ConfigManager) UpdateSettings(ctx context.Context,
    settings *cline.Settings, secrets *cline.Secrets) error {

    // Update via gRPC
    _, err := m.client.State.UpdateSettingsCli(ctx, &cline.UpdateSettingsRequestCli{
        Settings:    settings,
        Secrets:     secrets,
        Environment: m.environment,
    })

    return err
}
```

---

#### 4. Streaming Responses

**Following Task Conversation:** [`cli/pkg/cli/task/follow.go`](cli/pkg/cli/task/)

```go
// Subscribe to UI events stream
stream, err := m.client.UI.SubscribeToUiEvents(ctx, &cline.EmptyRequest{})

// Process events
for {
    event, err := stream.Recv()
    if err == io.EOF {
        break
    }

    // Handle different event types
    switch event.Type {
    case "task":
        // Handle task messages
    case "ask":
        // Handle user prompts
    case "completion":
        // Handle task completion
    }
}
```

---

## Third-Party Integration Guide

### Option 1: Use the gRPC API Directly

Third-party applications can integrate with Cline by:

1. **Starting Cline Core and Host Bridge processes**
2. **Connecting to the gRPC API**
3. **Using proto definitions to generate client code**

#### Step-by-Step Integration

##### 1. Generate gRPC Client Code

```bash
# Install dependencies
npm install

# Generate gRPC code for your language
npm run protos        # TypeScript/JavaScript
npm run protos-go     # Go
npm run protos-python # Python
```

**Proto files location:** [`proto/`](proto/)

Generated code will be in:
- TypeScript: `src/generated/proto/`
- Go: `src/generated/grpc-go/`
- Python: `src/generated/python/`

##### 2. Start Cline Core

```typescript
import { spawn } from 'child_process';

// Start cline-host
const hostProcess = spawn('cline-host', [
    '--port', '51052',
    '--verbose'
]);

// Start cline-core
const coreProcess = spawn('node', [
    '/path/to/cline-core.js',
    '--port', '50051',
    '--host-bridge-port', '51052',
    '--config', '~/.cline'
]);
```

##### 3. Connect to gRPC Services

**Example in Node.js:**

```typescript
import * as grpc from '@grpc/grpc-js';
import * as protoLoader from '@grpc/proto-loader';

// Load proto definitions
const packageDefinition = protoLoader.loadSync(
    'proto/cline/task.proto',
    { includeDirs: ['proto/'] }
);

const proto = grpc.loadPackageDefinition(packageDefinition);

// Create client
const client = new proto.cline.TaskService(
    'localhost:50051',
    grpc.credentials.createInsecure()
);

// Create a task
client.newTask({
    text: 'Create a hello world program',
    images: [],
    files: []
}, (err, response) => {
    console.log('Task ID:', response.value);
});
```

**Example in Go:**

```go
import (
    "context"
    "google.golang.org/grpc"
    "github.com/cline/grpc-go/cline"
    "github.com/cline/grpc-go/client"
)

// Connect to Cline Core
conn, err := grpc.Dial("localhost:50051", grpc.WithInsecure())
client := cline.NewTaskServiceClient(conn)

// Create task
resp, err := client.NewTask(context.Background(), &cline.NewTaskRequest{
    Text:   "Create a hello world program",
    Images: []string{},
    Files:  []string{},
})

fmt.Println("Task ID:", resp.Value)
```

**Example in Python:**

```python
import grpc
from generated.python import task_pb2, task_pb2_grpc

# Connect to Cline Core
channel = grpc.insecure_channel('localhost:50051')
stub = task_pb2_grpc.TaskServiceStub(channel)

# Create task
response = stub.newTask(task_pb2.NewTaskRequest(
    text='Create a hello world program',
    images=[],
    files=[]
))

print('Task ID:', response.value)
```

##### 4. Subscribe to Events

```typescript
// Subscribe to UI events (streaming)
const stream = client.uiService.subscribeToUiEvents({});

stream.on('data', (event) => {
    console.log('Event type:', event.type);
    console.log('Event data:', event.data);
});

stream.on('end', () => {
    console.log('Stream ended');
});
```

---

### Option 2: Use the Standalone Package

Cline can be embedded directly in Node.js applications:

```typescript
import { ClineController } from 'cline/dist/standalone';

// Create controller instance
const controller = new ClineController({
    configPath: '~/.cline',
    port: 50051,
    hostBridgePort: 51052
});

// Start services
await controller.start();

// Access gRPC services
const taskId = await controller.createTask({
    text: 'Create a hello world program'
});
```

---

## Code Examples

### Complete Integration Example

Here's a complete example showing how to integrate with Cline:

```typescript
import * as grpc from '@grpc/grpc-js';
import { spawn, ChildProcess } from 'child_process';
import { TaskServiceClient } from './generated/cline/task_grpc_pb';
import { UIServiceClient } from './generated/cline/ui_grpc_pb';
import { NewTaskRequest, EmptyRequest } from './generated/cline/task_pb';

class ClineIntegration {
    private coreProcess?: ChildProcess;
    private hostProcess?: ChildProcess;
    private taskClient?: TaskServiceClient;
    private uiClient?: UIServiceClient;

    async start(corePort = 50051, hostPort = 51052) {
        // 1. Start host bridge
        this.hostProcess = spawn('cline-host', [
            '--port', String(hostPort),
            '--verbose'
        ]);

        // 2. Start cline-core
        this.coreProcess = spawn('node', [
            '/usr/local/lib/node_modules/cline/cline-core.js',
            '--port', String(corePort),
            '--host-bridge-port', String(hostPort),
            '--config', process.env.HOME + '/.cline'
        ]);

        // 3. Wait for services to be ready
        await this.waitForReady(corePort);

        // 4. Create gRPC clients
        const credentials = grpc.credentials.createInsecure();
        const address = `localhost:${corePort}`;

        this.taskClient = new TaskServiceClient(address, credentials);
        this.uiClient = new UIServiceClient(address, credentials);
    }

    async createTask(prompt: string, files: string[] = []): Promise<string> {
        return new Promise((resolve, reject) => {
            const request = new NewTaskRequest();
            request.setText(prompt);
            request.setFilesList(files);

            this.taskClient!.newTask(request, (err, response) => {
                if (err) reject(err);
                else resolve(response!.getValue());
            });
        });
    }

    async *followTask() {
        const stream = this.uiClient!.subscribeToUiEvents(new EmptyRequest());

        for await (const event of stream) {
            yield {
                type: event.getType(),
                data: JSON.parse(event.getData())
            };
        }
    }

    async stop() {
        this.coreProcess?.kill();
        this.hostProcess?.kill();
    }

    private async waitForReady(port: number, maxAttempts = 30): Promise<void> {
        for (let i = 0; i < maxAttempts; i++) {
            try {
                // Try to connect
                const client = new grpc.Client(
                    `localhost:${port}`,
                    grpc.credentials.createInsecure()
                );

                await new Promise((resolve, reject) => {
                    client.waitForReady(Date.now() + 1000, (err) => {
                        if (err) reject(err);
                        else resolve(undefined);
                    });
                });

                return; // Success
            } catch (err) {
                if (i === maxAttempts - 1) throw err;
                await new Promise(resolve => setTimeout(resolve, 1000));
            }
        }
    }
}

// Usage
const cline = new ClineIntegration();
await cline.start();

// Create a task
const taskId = await cline.createTask('Create a REST API with authentication');

// Follow task execution
for await (const event of cline.followTask()) {
    console.log('Event:', event.type);
    if (event.type === 'ask') {
        // Handle user prompt
        console.log('Question:', event.data.question);
    } else if (event.type === 'completion') {
        console.log('Task completed!');
        break;
    }
}

await cline.stop();
```

---

### CLI Command Line Integration Example

The CLI itself provides an excellent example of integration. Here's how the root command works:

**From [`cli/cmd/cline/main.go:68`](cli/cmd/cline/main.go:68):**

```go
RunE: func(cmd *cobra.Command, args []string) error {
    ctx := cmd.Context()

    // 1. Start Cline instance if needed
    if !cmd.Flags().Changed("address") {
        instance, err := global.Clients.StartNewInstance(ctx)
        if err != nil {
            return fmt.Errorf("failed to start new instance: %w", err)
        }
        instanceAddress = instance.Address

        // Setup cleanup on exit
        defer func() {
            global.KillInstanceByAddress(context.Background(),
                registry, instanceAddress)
        }()

        // 2. Check/setup authentication
        if !isUserReadyToUse(ctx, instanceAddress) {
            if err := auth.HandleAuthMenuNoArgs(ctx); err != nil {
                return err
            }
        }
    }

    // 3. Get task prompt from user
    prompt, err := getContentFromStdinAndArgs(args)
    if err != nil {
        return err
    }

    // 4. Create and follow task
    return cli.CreateAndFollowTask(ctx, prompt, cli.TaskOptions{
        Images:   images,
        Files:    files,
        Mode:     mode,
        Settings: settings,
        Yolo:     yolo,
        Address:  instanceAddress,
    })
}
```

---

## Key Takeaways for Third-Party Integration

### ✅ What You Should Do

1. **Use the gRPC API** - It's the official, stable integration point
2. **Generate client code from protos** - Ensures type safety and compatibility
3. **Manage process lifecycle** - Start/stop cline-core and cline-host properly
4. **Handle streaming events** - Subscribe to UI events for real-time updates
5. **Implement retry logic** - Network issues can occur, handle them gracefully

### ⚠️ What to Avoid

1. **Don't bypass the API** - Don't try to directly access internal state files
2. **Don't assume single instance** - Support multiple concurrent Cline instances
3. **Don't ignore authentication** - Respect API keys and user credentials
4. **Don't hardcode ports** - Use dynamic port allocation like the CLI does

### 📚 Resources

- **Proto Definitions**: [`proto/`](proto/)
- **CLI Source Code**: [`cli/`](cli/)
- **Cline Core**: [`src/standalone/cline-core.ts`](src/standalone/cline-core.ts:1)
- **Host Bridge**: [`cli/pkg/hostbridge/`](cli/pkg/hostbridge/)
- **Generated Clients**: Build with `npm run protos-{language}`

---

## Summary

The Cline CLI demonstrates a clean integration pattern:

1. **Process Management**: Spawn cline-core (Node.js) and cline-host (Go) processes
2. **gRPC Communication**: Use generated clients to call Cline's API services
3. **Event Streaming**: Subscribe to real-time updates via gRPC streams
4. **State Management**: Track multiple instances via SQLite registry

Third-party applications can follow the same pattern to integrate Cline into their workflows, whether building new CLI tools, IDE plugins, or automated systems.

The gRPC API provides a language-agnostic, type-safe interface that works across platforms and can be consumed from any language with gRPC support (Go, Python, Java, C++, Rust, etc.).
