# Argus

**A [Sage](https://github.com/sagelang/sage) program that reads your repository and files GitHub Issues about what it finds.**

Named after the hundred-eyed giant of Greek mythology, Argus fans out across your codebase in parallel — one agent per batch of files — reading source code through the GitHub API and using an LLM to identify real bugs, security issues, and missing error handling. It then deduplicates against existing open issues and files only what's new.

```
=== Argus: sagelang/sage ===

Phase 1: Mapping repository...
Found 54 total path(s), 54 new since last run.

Phase 2: Analysing 54 file(s) in batches of 8...
  [batch 0] analysing 8 file(s)...
  [batch 3] analysing 8 file(s)...
  [batch 1] analysing 8 file(s)...
  [batch 5] analysing 8 file(s)...
  ...

Phase 3: Deduplicating against existing issues...
Phase 4: Filing issues...
  Filed: https://github.com/sagelang/sage/issues/42

Done. 54 file(s) analysed, state saved.
```

## How it works

Argus is written entirely in Sage — a language where agents are first-class primitives. The program is five agents working together:

| Agent | Role |
|-------|------|
| `RepoMapper` | Lists source files in a directory via the GitHub API |
| `FileAnalyser` | Reads a batch of files and asks an LLM to find real issues |
| `IssueSentinel` | Fetches existing open issues to prevent duplicates |
| `Triage` | Picks the top N most impactful findings not already covered |
| `IssueFiler` | Files a single GitHub issue with a well-formatted report |
| `Argus` | Coordinator — orchestrates everything and persists state |

All GitHub access goes through the [GitHub MCP server](https://github.com/modelcontextprotocol/servers/tree/main/src/github) via Sage's MCP client integration. One shared connection, multiple concurrent agents.

**Argus remembers what it has already seen.** State is persisted to a local SQLite database (`.argus/state.db`), so re-running only analyses files that are new or haven't been seen before.

## Requirements

- [Sage](https://github.com/sagelang/sage) v2.2.0+
- Node.js (for `npx` — used to launch the GitHub MCP server)
- A GitHub personal access token with `repo` scope
- A running LLM endpoint (set via `SAGE_API_KEY` / `SAGE_LLM_URL`)

## Usage

```bash
GITHUB_TOKEN=your_token sage run .
```

To target a different repository, edit the `ArgusRunner` supervisor block at the bottom of `src/main.sg`:

```sage
supervisor ArgusRunner {
    strategy: OneForOne
    children {
        Argus {
            restart: Transient
            owner: "your-org"
            repo: "your-repo"
            dirs: "src,lib"          // comma-separated leaf source directories
            extensions: "rs,go,py"   // comma-separated file extensions to scan
            batch_size: 8
            max_issues: 5
        }
    }
}
```

**Tip:** The `dirs` field should list actual source directories (not top-level dirs that only contain subdirectories). For example, use `crates/sage-cli/src,crates/sage-runtime/src` rather than just `crates/` — this keeps the first phase fast by avoiding recursive directory listing.

## Configuration

`grove.toml` configures the GitHub MCP server and the SQLite persistence backend:

```toml
[tools.github]
transport = "stdio"
command   = "npx"
args      = ["-y", "@modelcontextprotocol/server-github"]
timeout_ms = 60000

[tools.github.env]
GITHUB_PERSONAL_ACCESS_TOKEN = "$GITHUB_TOKEN"

[persistence]
backend = "sqlite"
path    = ".argus/state.db"
```

The `$GITHUB_TOKEN` value is resolved from your environment at runtime.

## Why Sage?

This program would be awkward in most languages. In Sage, parallelism is structural — you `summon` agents and `await` their results. The batch analysis phase spawns all `FileAnalyser` agents at once and collects results as they complete, with no explicit thread management or async plumbing.

The MCP integration means zero boilerplate for GitHub access: declare the tool, use it, done.

```sage
tool Github {
    fn get_file_contents(owner: String, repo: String, path: String) -> String
    fn list_issues(owner: String, repo: String, state: String) -> String
    fn create_issue(owner: String, repo: String, title: String, body: String) -> String
}

agent FileAnalyser {
    use Github
    // ...
    on start {
        let raw = try Github.get_file_contents(self.owner, self.repo, path);
        // ...
    }
}
```

## License

MIT
