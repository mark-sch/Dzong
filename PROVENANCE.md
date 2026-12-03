# Provenance

This repository continues **Dzong Mail** by People of Product
([`peopleofproduct/dzong-mail`](https://github.com/peopleofproduct/dzong-mail)), which is MIT
licensed and Copyright (c) 2026 Kapil Pawar. [`LICENSE`](./LICENSE) is that project's license file,
kept unchanged, and it also covers the code in this repository.

- **Imported base:** upstream commit `f0880d5` (2026-10-22).
- **History:** deliberately none. This repository starts from a single initial commit holding the
  imported sources plus the changes listed below. There are no upstream commits and no upstream
  git remote.

## Changes in this continuation

| Area     | Change                                                                                                                                                                                  | Files                                                                                                   |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Local AI | Reasoning output is switched off at request time for self-hosted OpenAI-compatible servers (llama.cpp, vLLM, …) and stripped defensively from completions, so draft replies stay usable | `packages/ai-engine/src/providers/openai.ts`, `packages/ai-engine/src/providers/base.ts`, `…/ollama.ts` |
| Drafts   | Sign-off placeholders are replaced in German drafts too (`[Ihr Name]`, `[Dein Name]`, `[Vorname]`)                                                                                      | `packages/sync-engine/src/drafts.ts`                                                                    |

## Note on the upstream state

Upstream `main` at commit `a564a55` (2026-10-22, the child of the imported base) adds `init`,
`apps/web/init` and `packages/mcp-server/init`, and runs them first from the `dev`, `build` and
`start` npm scripts. Each file opens with ordinary code and continues with a large obfuscated
block. A review of that block concluded that it fetches and executes remote code; the block was
not executed during the review. The imported base used here contains none of those files, and its
npm scripts call `turbo` directly.

When you run Dzong, check which revision you checked out.
