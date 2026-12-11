# Native Windows development

OpenCommand starts from [Beszel v0.21.2](https://github.com/henrygd/beszel/releases/tag/v0.21.2), published November 12, 2026. GitHub verifies the signed tag. The tag object is `f6d11d65698fe8586296e53360c7d6d0a0409cdb` and the source commit is `c97759f0ca4badc824ab0ff43f1571cc3c8f3a72`.

Build a local checkout of the tag. Keep `origin` pointed at OpenCommand and `upstream` at `https://github.com/henrygd/beszel.git`. Fetch upstream updates, compare changes and verify the baseline before integrating updates. Keep the upstream agent protocol and migrations intact where practical.

Use Windows x64 PowerShell, Go 1.27.3, Bun 1.4.5 and .NET SDK 9.0.321. Set `GOCACHE`, `GOMODCACHE`, `NUGET_PACKAGES` and `BUN_INSTALL_CACHE_DIR` to paths in a disposable local build workspace. These commands follow the Makefile in the pinned tag.

```powershell
git switch --detach v0.21.2
git rev-parse HEAD
$env:GOTOOLCHAIN = 'local'
$env:CGO_ENABLED = '0'
Push-Location internal/site
bun install --frozen-lockfile
bun run build
Pop-Location
dotnet build -c Release ./agent/lhm/beszel_lhm.csproj
go mod download
go generate -run fetchsmartctl ./agent
New-Item -ItemType Directory -Force build | Out-Null
go build -p 4 -mod=readonly -ldflags '-w -s' -o build/beszel.exe ./internal/cmd/hub
go build -p 4 -mod=readonly -ldflags '-w -s' -o build/beszel-agent.exe ./internal/cmd/agent
```

Check each exit status. The frontend build regenerates translation catalogs and embeds `internal/site/dist` in the hub. The Windows agent embeds the .NET Framework 4.8 helper and checksum-pinned smartctl binary. Keep build outputs and generated catalog churn out of downstream commits.

For a smoke test, serve on `127.0.0.1` with a throwaway `--dir`, make a first-run account, add a loopback system and run the agent with its issued token, public key and loopback `LISTEN` and `HUB_URL`. Check the rendered UI and latest one-minute telemetry. Measure working set and CPU over a fixed interval. Record binary sizes and SHA-256. Compare temperature with and without `LHM=true` and record the effective Windows privilege level.

The hub is Go with PocketBase/SQLite for local data. Its React/TypeScript interface compiles with Vite. Agents exchange telemetry over WebSocket or SSH. Keep the live database on the hub host's local disk. Retain the embedded web UI as the primary interface. Prototype a WebView2 shell after the baseline. Limit it to the configured private hub, preserve normal authentication and avoid a privileged JavaScript bridge. Benchmark it against the browser before adopting it.

Preserve the root MIT license and the LibreHardwareMonitor and smartmontools notices under `supplemental/licenses`. Before distributing Windows installers, inventory the exact Go, frontend, .NET, executable and font artifacts, bundle applicable notices, and review the smartmontools redistribution and source obligations for the exact binary.
