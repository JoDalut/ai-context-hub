# Context Compiler — modular representation (v1)

The compiler makes a lossless, deterministic derivative of an approved canonical Markdown snapshot. It does not summarize, infer implementation facts, or publish a project revision by itself.

## Layout

```text
projects/<project-id>.md                # authoritative full context; stable URL
projects/<project-id>/MANIFEST.json    # optional derived module manifest
projects/<project-id>/000-document-header.md
projects/<project-id>/001-overview.md  # examples; names depend on actual headings
projects/<project-id>/...
```

## Manifest contract

- `format: ai-context-compiler`, `schema: 1`.
- `project_id`, `revision`, `source_commit`, `canonical_path`, `canonical_sha256`, `canonical_bytes`, `coverage`, `encoding`, `reconstruct`.
- `modules`: ordered entries with `order`, `title`, `category`, `path`, `sha256`, and UTF-8 byte length (`bytes`).
- Every module is a verbatim slice of the canonical Markdown. Concatenate in manifest order, without inserting separators, and verify the resulting SHA-256 and byte length against the canonical file. Treat categories as heading-based hints, not facts.
- Resolve relative links against the original canonical path. Read linked appendices and relevant authorized sources separately: modules cover the canonical file only unless another format explicitly documents additional coverage.

## Reading and publishing

The canonical project file remains the default entry point for full context. For a focused task, an AI may read selected modules after confirming their source revision and manifest integrity. Never assume a partial module contains the entire project. Fall back to the canonical file if a manifest is absent, stale or invalid.

A compiled local ZIP is not automatically published. If the owner requests publication of the derived modules, include the exact manifest and files in the publication review, verify them against the canonical revision, and commit atomically with any canonical/index changes. For existing approved snapshots, adding derived files alone must not change the canonical revision or imply new project progress. Any canonical update must regenerate or remove stale modules in the same reviewed update. Never publish private supplements or credentials. Do not rewrite existing canonical URLs.

## Implementation note

Personal AI OS compiles the selected published revision locally using Markdown section boundaries, including a fence-aware parser and checksum verification. It offers individual module access and ZIP export. There is no model call or summarization. Browser, transport and ZIP format limits may affect individual exports; these do not change the context interchange protocol's lack of a word-count cap.
