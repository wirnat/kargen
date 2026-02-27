# Kargen SDK v1

Implementasi SDK Go embeddable untuk arsitektur 3 node receptionist sesuai `PRD.md`.

## Yang sudah diimplementasikan

1. Pipeline **3 node**:
   - Node A `Intent Identifier` (planner, retry local 1x, cloud fallback)
   - Node B `Tool Call Executor` deterministic + guard booking
   - Node C `Final Response Composer` + template/exact/takeover bypass
2. Batas **maksimal 2 hit LLM per turn** (`LLMHitsPerTurn` divalidasi).
3. Konteks ke planner/composer berbasis memory:
   - `conversation_summary`
   - `structured_state`
   - `tool_facts`
   - `open_questions`
   Tanpa kirim transcript penuh.
4. API publik kompatibel nama kontrak:
   - `Exec`
   - `ExecWithToolCodes`
   - `ExecWithToolCodesAndIntents`
   - `GetSessionMessages`
   - `AddMessageToSession`
   - `ClearSession`
   - `DeleteMessageFromSession`
   - `GetSessionMessageCount`
5. Storage:
   - in-memory session store
   - Mongo session store (`sessions`) + index:
     - unique `session_id`
     - TTL `expires_at` (`expireAfterSeconds=0`)
     - secondary `{ user_id: 1, timestamp: -1 }`
6. Validator wajib `usage` untuk semua assistant message (non-LLM diisi token 0).
7. Unit/integration test utama PRD.

## Quick Start

```go
package main

import (
	"context"
	"fmt"

	"kargen"
)

func main() {
	sdk, err := kargen.NewSDK(kargen.Config{})
	if err != nil {
		panic(err)
	}

	res, err := sdk.Exec(context.Background(), "session-1", "saya mau booking 12/03 jam 10:00")
	if err != nil {
		panic(err)
	}

	fmt.Println(res.AssistantMessage.Content)
	fmt.Println("llm hits:", res.LLMHitsPerTurn)
}
```

## Menjalankan test

```bash
go test ./...
```
