# MCP Apps widget archive

This repository archives byte-preserved MCP Apps HTML resources retrieved from the GitHub and Asana MCP servers on 2026-09-08. Each provider directory includes a manifest with the original `ui://` resource URI, MIME type, UTF-8 byte size, SHA-256 digest, source, retrieval date, and MCP UI metadata.

## GitHub Pages URLs

After GitHub Pages is enabled with **GitHub Actions** as its source, the archive index is available at <https://hmohamme.github.io/mcp-apps/>. Direct widget URLs are:

| Provider | Tool | GitHub Pages URL |
| --- | --- | --- |
| GitHub | `get_me` | <https://hmohamme.github.io/mcp-apps/github/get-me.html> |
| GitHub | `issue_write` | <https://hmohamme.github.io/mcp-apps/github/issue-write.html> |
| GitHub | `create_pull_request` | <https://hmohamme.github.io/mcp-apps/github/create-pull-request.html> |
| GitHub | `update_pull_request` | <https://hmohamme.github.io/mcp-apps/github/update-pull-request.html> |
| Asana | `create_task_preview_v4` | <https://hmohamme.github.io/mcp-apps/asana/create-task-preview.html> |
| Asana | `search_tasks_preview` | <https://hmohamme.github.io/mcp-apps/asana/search-tasks-preview.html> |
| Asana | `create_project_preview_v3` | <https://hmohamme.github.io/mcp-apps/asana/create-project-preview.html> |

The stable path patterns are:

```text
https://hmohamme.github.io/mcp-apps/github/<filename>
https://hmohamme.github.io/mcp-apps/asana/<filename>
```

## CDN access

For a public repository, jsDelivr can serve a pinned revision directly:

```text
https://cdn.jsdelivr.net/gh/hmohamme/mcp-apps@<commit-sha>/github/<filename>
https://cdn.jsdelivr.net/gh/hmohamme/mcp-apps@<commit-sha>/asana/<filename>
```

For example:

```text
https://cdn.jsdelivr.net/gh/hmohamme/mcp-apps@<commit-sha>/github/get-me.html
https://cdn.jsdelivr.net/gh/hmohamme/mcp-apps@<commit-sha>/asana/create-task-preview.html
```

Replace `<commit-sha>` with the immutable publishing commit. Verify downloaded bytes against the provider manifest before use. `raw.githubusercontent.com` commonly serves repository HTML as `text/plain` with `X-Content-Type-Options: nosniff`, so it should not be used as an iframe document; GitHub Pages is preferable.

## MCP Apps architecture

Standard MCP Apps associate a tool with a `ui://` resource and expect the MCP host/client to obtain that HTML through `resources/read`. Publishing the same bytes at an HTTPS URL does not automatically replace the `ui://` resource. A service can fetch or store the Pages/CDN artifact and return its content from `resources/read`, or the MCP resource can be a thin loader whose external origins are declared in its CSP metadata.

Static hosting alone does not make these widgets functional. They require a conforming MCP Apps AppBridge and sandbox, including delivery of `toolInput` and `toolOutput`. Interactive `tools/call` callbacks must route to the original authenticated GitHub or Asana MCP server. OAuth tokens, personal access tokens, and other credentials must never be exposed to the widget or CDN.

For production use:

- Pin immutable commit-SHA URLs rather than mutable branch URLs.
- Verify content against the SHA-256 values in `github/manifest.json` or `asana/manifest.json`.
- Apply a restrictive CSP that permits only the origins required by the resource metadata.
- Review upstream widget updates before republishing them.

These bundles are approximately 0.9-1.6 MB each. Inline Bot Framework or TMP messages may exceed transport limits; use artifact references when a proprietary renderer supports them.

## Sources, attribution, and retrieval

The GitHub resources and their app-related tool definitions were retrieved from the [GitHub MCP Server](https://github.com/github/github-mcp-server) on 2026-09-08. GitHub's MIT license is preserved at [`licenses/github-mcp-server-MIT.txt`](licenses/github-mcp-server-MIT.txt); the upstream license was retrieved from <https://github.com/github/github-mcp-server/blob/main/LICENSE>.

The Asana resources and tool definitions were retrieved from the hosted [Asana MCP Server](https://mcp.asana.com/v2/mcp) on 2026-09-08. See Asana's [MCP integration documentation](https://developers.asana.com/docs/integrating-with-asanas-mcp-server). Redistribution here was performed based on the repository owner's explicit confirmation that they have Asana's authorization. This repository does not claim that Asana has released these files under a public license.

The manifests were computed from the exact archived files. No MCP tool output, user profile data, Asana workspace/task data, OAuth tokens, client secrets, personal access tokens, Inspector tokens, or session-state files are included.
