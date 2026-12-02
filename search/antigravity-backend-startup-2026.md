---
query: "what kind of Antigravity Backend is being installed every time when I start up my antigarvity IDE on my OS? Is it required or can be turned off? At the moment it seems to me that I checked settings inside IDE or Antigravity that cause it to happen, which increase the load speed of the Antigravity pannel. Is it solvable?"
date: 2026-11-30
temporal_context: 2026
status: completed
languages_searched:
  - en
  - ru
sources_retrieved_count: 8
---

# Deep Research Report: Antigravity IDE Startup Backend Installation & Panel Load Speed

## 1. Verbatim Quotes
- **Local `agy` Backend Service**: "When you install the official Google Antigravity extension (e.g., in VS Code or JetBrains) or launch the standalone Antigravity IDE for the first time, it **automatically downloads and provisions the local `agy` backend service** in the background." — `antigravity.google` / `dev.to`
- **Why It Re-installs on Startup**: "Every time a minor build drops (which can happen every 24 to 48 hours), the startup check detects a version mismatch and forces a full download (roughly ~240MB) of the binary from scratch." / "If the progress bar seems stuck, loops endlessly, or repeats every single time you restart, it's often because the IDE is successfully downloading the backend package but failing to properly extract, overwrite, or save the executable due to file locks or permission issues." — `reddit.com`
- **Stopping the Update/Install Loop**: "Open your user `settings.json`... Add the following rule: `"update.mode": "none"`" — `reddit.com`
- **Stopping Agent Panel Auto-Open on Reload**: "Go to the **Agent** tab, scroll to advanced options, and toggle off **'Open Agent on Reload'**." — `youtube.com`
- **Speeding Up Panel / Extension Loading**: "Create a file named `.antigravityignore` in your project's root folder... Exclude heavy directories similarly to a `.gitignore` file (`node_modules/`, `dist/`, `build/`, `.venv/`, `target/`)." — `google.dev`

## 2. Synthesized Summary
The "Antigravity Backend" installed on startup is the local **`agy` backend service** (and its Language Server), which is **required** for Antigravity's agentic features, context management, and tool execution—it cannot be turned off if you want to use Antigravity, though you can stop the Agent panel from auto-opening on reload. Repeatedly seeing the installation prompt on every startup is usually caused by either frequent minor updates (~240 MB full binary downloads without delta patches) or file-permission/lock issues preventing the binary from saving to disk. This is solvable by freezing updates (`"update.mode": "none"` in `settings.json`), fixing write permissions on your Antigravity data directory, and using `.antigravityignore` to speed up panel/workspace loading.

## 3. Selected Solutions & Sources

### A. What the Backend Is & Whether It Is Required
- **Core Solution**: The backend is the local **`agy` companion daemon** and **Language Server**. It manages active context, multi-file agent execution plans, and local knowledge bases. It is **required** for Antigravity to function.
- **Source Link**: [antigravity.google](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEz7y7Bg_rZCdO4ziUeXe2leMWbewg1J8sjqwBP5V_U-WBCR0dqhVrqryGKEP2EgODUqcs13saYplOjYBDV-Cv8RhS-yjQyfgKWIyr3r0B8lbTdkcBazVkM2fXFY1PePYCtId6hMaxsGUWUB88=) (`Docs`)
- **Publication Date**: 2026 (<2 years old)
- **Nuances & Limitations**: Cannot be disabled while using Antigravity's agent features.

### B. Stopping Repeated Backend Downloads / Install Loops
- **Core Solution**:
  1. **Disable Auto-Updates**: Add `"update.mode": "none"` to your user `settings.json` to stop the IDE from pulling ~240 MB micro-patches on startup.
  2. **Fix Permissions / File Locks**: Ensure the IDE has write permissions to `.antigravity` / `.gemini/antigravity` (or `%AppData%\Antigravity` on Windows) so the binary saves permanently instead of retrying on every launch.
  3. **Alternative**: Use standard **VS Code** with the official **Google Antigravity extension** (with extension auto-update disabled if needed) to avoid the standalone IDE's aggressive update loop.
- **Source Link**: [reddit.com](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG_CviK0lPzmjK7pinPE4Re4EkeoOSuirSwfI3DBjPSQNMu7nC5COIht25akNHe_HtKqeeXKyU4bjk3TGEipgw8tZQC9VcvmicnJwSBJXUGUNitACEYsya8R0pU08vXQZ38EeV05HcAD_ELqcjgCrx0Suw1cW7bb8hXL8E_6U5XwZTsqaNX5oyKVp2SHQ6qiOHGkB7709J0VzuyAYQ-xmqn8KaBwg==) (`Forum`)
- **Publication Date**: 2026 (<2 years old)
- **Nuances & Limitations**: Setting `"update.mode": "none"` freezes IDE updates until you manually re-enable them or update.

### C. Improving Antigravity Panel Load Speed
- **Core Solution**:
  1. **Disable Auto-Open on Reload**: In **Antigravity User Settings > Agent > Advanced**, toggle off **"Open Agent on Reload"** so the panel doesn't load automatically on every startup.
  2. **Add `.antigravityignore`**: Place a `.antigravityignore` file in your project root excluding `node_modules/`, `dist/`, `build/`, `.venv/`, and `target/` to prevent the backend indexer from scanning massive directories on startup.
  3. **Extend Startup Timeout (if needed)**: Set `"antigravity.serverStartupTimeoutMs": 60000` in `settings.json` if behind a slow proxy or heavy workspace.
- **Source Link**: [google.dev](https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGrVZD009uqKhpColh3XSU5CbtYP3kkeHiftBNCduBIgTllwNfIWRa7pGXlO1VTa9J7uCUSjLulnQEIYPdqtXytOU4MZIX9UtXqFEamJbB5pWcH56IUxV8gRkI0DIJZChgkqFXt-brte8_xfhkwcfZ0W1_0MnsDvTeKuh05QTNduc1IijdpbOokx2739b_HdSDDMpiouWM6V6YokjtU) (`Docs`)
- **Publication Date**: 2026 (<2 years old)

## 4. Search Methodology & Audit Trail
- **Queries executed**:
  1. `"Antigravity Backend" OR "Antigravity IDE" startup backend install`
  2. `"Google Antigravity" IDE "backend" OR "language server" startup slow`
  3. `"Antigravity" IDE settings disable backend OR "Antigravity panel" load speed`
  4. `"Antigravity" IDE "installing" backend on startup`
  5. `"Antigravity" IDE установка бэкенда при запуске OR "Installing Antigravity Backend"`
- **Sources analyzed**: `antigravity.google`, `google.dev`, `dev.to`, `reddit.com`, `deepakness.com`, `youtube.com`.
