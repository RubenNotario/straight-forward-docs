# Use the Plugins with Your AI Agent

Your AI coding agent can set up SF plugins and call them from your own code, instead of writing the same system again. **SF Upscaler Toolkit** and **SF Steam Online Sessions** include a guide written for agents.

> **Tested with Claude Code:** given only a feature request, a new agent found each plugin in a C++ project, read its guide and called the plugin from the project's code, which compiled. The guides are plain Markdown that other agents can read too, but we have not tested those.

---

## 📘 What Is Included

- **A guide inside each plugin** (`Skills/<plugin>/SKILL.md`): the steps to set it up, the usual mistakes and how to check the result.
- **Full source code with commented headers** in `Source/<Module>/Public`: the exact API of the version you have installed. Every Blueprint node is also a public C++ function.
- **This documentation in formats agents read:** add `.md` to the address of any page, use the index at `https://docs.sfsolidsystems.com/llms.txt`, or connect the documentation MCP server below.

---

## 🎛️ Agent Connected to the Unreal Editor (Recommended)

Unreal Engine has its own MCP server, which lets an agent work with Blueprints, widgets and assets. It is experimental. See [Unreal MCP](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-mcp-in-unreal-editor) in Epic's documentation.

1. In **Edit > Plugins**, enable **Unreal MCP** and **All Toolsets**, and restart the editor.
2. Start the server. Unreal Engine 5.9 starts it with the editor. In 5.8, run `ModelContextProtocol.StartServer` in the console.
3. Run `ModelContextProtocol.GenerateClientConfig ClaudeCode` (or `Cursor`, `VSCode`, `Gemini`, `Codex`) and restart your agent.

With the SF plugin enabled, its guide appears in the agent's list of Unreal skills. You do not need to install anything else.

---

## 📁 Agent without a Connection to the Editor

An agent that only works with files can still edit the configuration and write C++. Plugins installed from Fab live in the engine folder, outside your project, so tell the agent where to look:

```
This project uses the plugin SF Steam Online Sessions, installed in the engine folder under
Engine/Plugins/Marketplace. Find its Skills/sf-steam-online-sessions/SKILL.md and read it before you start.
Use the plugin for multiplayer sessions. Do not write another session system.
```

For the other plugin, use **SF Upscaler Toolkit** and `Skills/sf-upscaler-toolkit/SKILL.md`. You can also paste that text into the `AGENTS.md` or `CLAUDE.md` of your project so you only write it once.

---

## 🔎 Documentation MCP Server

Lets an agent search these pages. In Claude Code:

```
claude mcp add --transport http sf-docs https://docs.sfsolidsystems.com/~gitbook/mcp
```

In other agents, add the same address as an HTTP MCP server.

---

## 💬 Examples of What to Ask

- "Set up SF Steam Online Sessions in this project and check the log to confirm that the configuration is right."
- "Write a C++ menu widget that hosts, finds and joins sessions with SF Steam Online Sessions."
- "Add a lobby with two maps using SF Steam Online Sessions, and test it with two players on LAN."
- "Add the SF Upscaler Toolkit settings menu to my pause menu and hide the lighting method row."

---

## 🙋 What Still Needs You

| Plugin | Step |
| :--- | :--- |
| SF Steam Online Sessions | Sign in to Steam, provide your own Steam App ID for release, and test with two Steam accounts on two PCs. |
| SF Upscaler Toolkit | Download the NVIDIA DLSS and AMD FSR plugins and accept their licences, and judge image quality on real GPUs. |

> ⚠️ Commit your project to source control before letting an agent edit it, and review its changes.
