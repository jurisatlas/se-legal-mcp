[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Svenska**

# Officiell juridisk sökning för din AI-assistent — Sverige (`se-legal-mcp`)

Denna kostnadsfria, skrivskyddade Model Context Protocol (MCP)-server ansluter din AI-applikation (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) direkt till officiella författningssamlingar och rättsfallsdatabaser för **Sverige** (första instans, hovrätter / kammarrätter samt högsta domstolar).

**Gratis & Öppen källkod (MIT) · Skrivskyddad mot officiella portaler · Inga API-nycklar · Rör aldrig personliga filer · 1-klicks avinstallation**

---

## Enkel installation (Utan kodning, utan ZIP)

> [!TIP]
> **1-fils installationsprogram (Ingen ZIP behövs):** Ladda bara ned den enda filen nedan och dubbelklicka — den hämtar automatiskt alla nödvändiga filer från GitHub i bakgrunden och öppnar det grafiska installationsfönstret. Fullständig ZIP (`<> Code` → `Download ZIP`) finns även som tillval.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/se-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/se-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Behöver du flera länder? Använd **[Unified Multi-Country Installer (jurisatlas/cli)](https://github.com/jurisatlas/cli)** eller **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Ladda ned 1 fil:** Klicka på Windows- (`.bat`) eller macOS-länken (`.command`) ovan (eller ladda ned full ZIP som tillval).
2. **Dubbelklicka för att starta:** Startfilen hämtar automatiskt alla aktuella filer från GitHub i bakgrunden och öppnar guiden.
3. **Anslut dina AI-appar:** Kontrollera automatiskt upptäckta AI-program (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), klicka på **Install to Selected AI Clients** och starta om AI-appen.

**Obs för ChatGPT Desktop / Web & Claude Web:** Dessa appar använder en fjärransluten HTTPS MCP-URL (`--transport streamable-http`, se nedan).

### Anslut via MCP-länk eller JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `se-legal-mcp` via `https://github.com/jurisatlas/se-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `se-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Ser du en varning från Windows SmartScreen eller macOS Gatekeeper? (Normalt & Säkert)</b></summary>

- **Windows (SmartScreen):** Klicka på **Mer information** → **Kör ändå**.
- **macOS (Gatekeeper / Sequoia):** Öppna **Systeminställningar → Integritet och säkerhet**, skrolla ned och klicka på **Öppna ändå**.

</details>

**Säkerhet & 1-klicks avinstallation:** Arbetar enbart i skrivskyddat läge mot offentliga myndighetsportaler och rör aldrig dina privata filer. Öppna guiden igen och klicka på **Uninstall / Remove** för att avinstallera helt.

---

## Prova direkt: 3 exempelprompter

1. > Verifiera hänvisningen `NJA 2024 s. 10 or SFS 2024:12` i officiella register för Sverige, ange om den är officiellt verifierad och sammanfatta huvudregeln.
2. > Sök tillämplig lagstiftning och vägledande praxis i Sverige kring en juridisk frågeställning och inkludera officiella länkar.
3. > Kartlägg domstolshierarkin i tre instanser för Sverige och sök färska avgöranden från andra instans.

---

## Domstolshierarki och officiella källor

| Instans | Domstolar som omfattas |
|:---|:---|
| **1:a instans (Underrätter)** | 48 Tingsrätter (District Courts), 12 Förvaltningsrätter (Administrative Courts) & Mark- och miljödomstolar |
| **2:a instans (Överrätter / Appellationsdomstolar)** | 6 Hovrätter (Svea, Göta, Skåne och Blekinge, Västra Sverige, Nedre Norrland, Övre Norrland) & 4 Kammarrätter (Stockholm, Göteborg, Sundsvall, Jönköping) |
| **Högsta instans (Högsta domstolar)** | Högsta domstolen (HD), Högsta förvaltningsdomstolen (HFD), Arbetsdomstolen & Mark- och miljööverdomstolen |

- **Riksdagen Open Data JSON API (data.riksdagen.se - Svensk författningssamling SFS):** [https://www.riksdagen.se](https://www.riksdagen.se) (`riksdagen.se`, `lagrummet.se`, `regeringen.se`)
- **Domstolsverket Vägledande avgöranden (rattspraxis.etjanst.domstol.se — HD, HFD, Hovrätter & Kammarrätter):** [https://rattspraxis.etjanst.domstol.se](https://rattspraxis.etjanst.domstol.se) (`domstol.se`, `hogstadomstolen.se`, `lagrummet.se`)

---

<details>
<summary><b>Teknisk referens för utvecklare (6 MCP-verktyg, 3 prompter, uvx, manuell JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Sweden. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Sweden, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Courts of Appeal (Hovrätter & Kammarrätter), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Sweden. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Sweden citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/se-legal-mcp/archive/refs/heads/main.zip se-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/se-legal-mcp/archive/refs/heads/main.zip se-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "se-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/se-legal-mcp/archive/refs/heads/main.zip",
        "se-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "se-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/se-legal-mcp/archive/refs/heads/main.zip",
        "se-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Inte juridisk rådgivning:** JurisAtlas är ett forskningsstöd. Kontrollera alltid lagtext och domar mot officiella källor. Endast `VERIFIED_OFFICIAL_RECORD` kommer från ett officiellt API; `UNCONFIRMED_WEB_MATCH` kräver manuell kontroll. ([MIT License](../LICENSE))
