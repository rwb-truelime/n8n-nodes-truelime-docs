# Copilot Instructions for n8n-nodes-truelime-docs

Purpose: Help AI coding agents work productively in this repository by documenting architecture, workflows, project conventions, and integration points specific to this codebase.

## Big Picture
- Node package: Custom n8n community node providing OCR & AI-driven document extraction via `limescape-docs`.
- Primary components:
  - `nodes/LimescapeDocs/LimescapeDocs.node.ts`: Versioned entry node (Full Versioning for majors); parameters, execution, and data shaping live in `v2/LimescapeDocsV2.node.ts` (and frozen `v1/LimescapeDocsV1.node.ts`).
  - `credentials/LimescapeDocsApi.credentials.ts`: Credentials schema (shared by all node versions) mapped to multiple model providers.
  - `icons/` + `gulpfile.js`: Icon build pipeline (`gulp build:icons`).
  - `package.json`: Scripts, n8n manifest (`n8n.credentials` and `n8n.nodes`), dependency on local tarballs in the repo root: `limescape-docs-2.0.0.tgz` (V2) and `limescape-docs-1.23.0.tgz` installed as the alias `limescape-docs-v1` (V1).
- Key external libs: `n8n-workflow` and `limescape-docs` (local tgz). The node delegates heavy lifting to `limescape-docs`.

## Execution Flow
- Input: Binary or file path from upstream node/workflow.
- The node constructs `LimescapeDocsArgs` using helpers:
  - `parsePages(...)`: Convert comma-separated ranges → numeric arrays.
  - `buildLLMParams(...)`: Convert the LLM Parameters collection → `LLMParams` (only `maxTokens`; the library rejects sampling params).
  - `parseSchema(...)`: Parse JSON schema string → object; errors become `NodeOperationError`.
  - `mapCredentialsForProvider(...)`: Translate n8n credential properties to `ModelCredentials` for provider.
  - `buildLimescapeArgsForItem(...)`: Assemble `filePath`, model/provider, extraction options, `llmParams`.
- Processing: Calls `limescapeDocs(args)` (from `limescape-docs`) with constructed options; returns structured data and optionally binary artifacts.
- Outputs: Single main output; success pathway only. Errors use `NodeOperationError` with `itemIndex` context.

## Versioning Conventions
- Hybrid versioning model matching n8n core:
  - Light versioning for minor increments inside a major implementation: use version arrays in the version implementation file, e.g. `version: [1, 1.21, 1.22, 1.23]` in `v1`, `version: [2]` in `v2`.
  - Full versioning for breaking changes: use `VersionedNodeType` entry with `nodeVersions` mapping majors (and their minors) to implementations, e.g. `1/1.21/1.22/1.23 → V1`, `2 → V2`. Never remove a version: saved workflows keep the version they were created with.
- Default version selection:
  - Set `defaultVersion` in the entry node to control what new nodes use by default without breaking existing workflows.
- DisplayOptions and `@version`:
  - Use `@version` checks inside properties to show/hide fields across minor versions in the same major implementation.

## Project Conventions
- Provider selection: `modelProvider` is an enum from `limescape-docs` (V2: `OPENAI`, `AZURE`, `AZURE_AIF`, `GOOGLE`, `GEMINI_ENTERPRISE`, `BEDROCK`; V1 uses `VERTEX` instead of `GEMINI_ENTERPRISE`). Choose model via `model` or override via `customModel` (except `AZURE` and `AZURE_AIF` in V2, which use `deploymentName` / `extractionDeploymentName` instead).
- Credentials mapping rules (examples):
  - OpenAI → `apiKey` from `openaiApiKey`.
  - Azure → `apiKey`, `endpoint`, optional `azureApiVersion`.
  - Azure AI Foundry → `baseURL`, `apiKey`.
  - Google (direct) → `apiKey`.
  - Gemini Enterprise (V2) / Vertex (V1) → `serviceAccount` from `vertexServiceAccount`, `location` from `vertexLocation` (shared stored fields).
  - Bedrock → required `region`, optional `apiKey` (Bedrock API key, takes precedence over IAM keys) or `accessKeyId` + `secretAccessKey` (+ `sessionToken`); none set = AWS SDK default chain.
- Credentials are not versioned in n8n: one credential type `limescapeDocsApi` serves every node version, so only add fields; never rename or remove stored ones.
- Schema input: Accepts stringified JSON. Empty (`""` or `{}`) treated as undefined. Parsing failure throws `NodeOperationError`.
- Pages input: Use `"1,3-5"` style for `pagesToConvertAsImages` (converts to `number[]`).
- Extract Per Page Keys: `multiOptions` field populated dynamically from schema properties via `loadOptionsMethod: 'getSchemaPropertyKeys'`. Accepts top-level schema keys (e.g., `["lineItems", "transactions"]`) to extract per page. The library splits schema into per-page and full-document portions.
- Icons: Use `file:limescape-logo-square.svg` and keep icon build via gulp consistent.
- Outputs: One `main` output only; inputs configured explicitly as `main`.

## Build & Dev Workflows
- Package manager: pnpm (pinned via `packageManager` in `package.json`). Use pnpm for all commands.
- Preferred dev via n8n-node CLI:
  - Install globally: `npm install --global @n8n/node-cli` then verify with `n8n-node --version`.
  - Run local preview: `n8n-node dev` (starts n8n at `http://localhost:5678`, auto-rebuilds on changes).
  - Build: `n8n-node build` (compiles TS and bundles assets).
  - Lint: `n8n-node lint` or `n8n-node lint --fix`.
- Repo scripts (pnpm):
  - `pnpm build`: Compile TS and generate icons (`tsc && gulp build:icons`). Produces `dist/` consumed by n8n.
  - `pnpm dev`: Starts n8n locally with this node hot-reloaded (`n8n-node dev`).
  - `pnpm build:watch`: Continuous build via `n8n-node build --watch`.
  - `pnpm lint`: ESLint over `nodes`, `credentials`, `package.json` with `eslint-plugin-n8n-nodes-base`.
  - `pnpm lintfix`: Same with `--fix`.
  - `pnpm format`: Prettier format `nodes` and `credentials`.
  - `pnpm prepublishOnly`: Build and lint before publish.
- Node/TS versions: Node `>=22.12` in `engines` (required by limescape-docs 2.x); repo dev deps reference latest ESLint/TS. Types require the `n8n-workflow` dev dep.
- n8n manifest:
  - Ensure node and credentials point to compiled JS files under `dist/**` in `package.json` `n8n` section.

## Integration Points
- `limescape-docs`: Imported from local tarball listed in `devDependencies` (and declared in `peerDependencies`). If updating API, align types imported (`LimescapeDocsArgs`, `ModelCredentials`, `LLMParams`, enums).
- Binary handling: `IBinaryData` available; if returning files, use n8n’s binary item format. Respect `outputDir/tempDir/cleanup` options.
- Error handling: Use `NodeOperationError` with meaningful messages and `itemIndex` when item-specific; avoid generic throws.

## Common Patterns to Follow
- Parameter hygiene: Coerce numbers via `Number(...)`, booleans via presence checks; skip undefined/empty values to avoid noisy args.
- Serializable schema: Accept string or object; normalize once per item; never double-parse.
- Provider-specific validations: Enforce required creds per provider early via `mapCredentialsForProvider(...)`.
- Minimal outputs: Keep one main output; adhere to n8n linter hints noted in comments.

## Example: Adding a New Provider Field
- Extend `LimescapeDocsApi.credentials.ts` with new `INodeProperties` entries.
- Update `mapCredentialsForProvider(...)` to construct `ModelCredentials` for the new provider.
- Add the provider to `PROVIDER_OPTIONS`. Model dropdowns come from the library catalog (`getModelsForProvider`); never hardcode models in the node.
- Wire through `buildLimescapeArgsForItem(...)` if special args required.

## Local Testing Tips
- Build, then load `dist/` into n8n:
  - Link this package into an n8n instance or place it in community nodes. Ensure `package.json` `n8n.nodes` points to `dist/nodes/...`.
- Validate credentials and schema behavior using minimal PDFs and JSON schema strings.
- Use `pnpm lint` and `eslint-plugin-n8n-nodes-base` rules to catch n8n-specific issues.

## Key Files
- `nodes/LimescapeDocs/LimescapeDocs.node.ts`: Versioned entry (Full Versioning) with `nodeVersions` map and `defaultVersion`.
- `credentials/LimescapeDocsApi.credentials.ts`: Provider credentials inputs.
- `package.json`: Scripts, `n8n` manifest, dependency on `limescape-docs` tarball.
- `gulpfile.js`, `icons/`: Icon build.

If any workflow steps or assumptions are unclear (e.g., how you load `dist/` into your local n8n instance), let me know and I’ll refine these instructions to match your setup.