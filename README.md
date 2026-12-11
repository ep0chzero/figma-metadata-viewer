# Figma-to-React AI Code Generator & Metadata Viewer

TypeScript + React 19 web application that inspects Figma file hierarchies through the Figma REST API, extracts normalized layout/style/typography tokens, and prompts Google Gemini AI to synthesize modular, typed React components with live preview and ZIP export.

- **Live Demo:** [figma-metadata-viewer.pages.dev](https://figma-metadata-viewer.pages.dev/)
- **Branches:** `ai-code-gen` (AI React code generation + enhanced extractors) · `main` (metadata & asset explorer)

## Architecture

```mermaid
flowchart LR
    Input[Figma File URL + API Token] --> API[Figma REST API Client]
    API --> Walk[Node Walker & Design Extractor]
    Walk --> Trans[Layout / Style / Text / Effects Transformers]
    Trans --> UI[Interactive Metadata & Image Fills Explorer]
    Trans --> Gemini[Gemini AI Prompt Pipeline]
    Gemini --> Preview[Live React Code Preview + ZIP Export]
```

## Key Features

- **Design Tree & Metadata Extraction (`src/extractors/`):** Walks nested Figma frames and components via `nodeWalker.ts` and `designExtractor.ts`, pulling structured hierarchy, component properties, and image fill assets.
- **Normalized Design Transformers (`src/transformers/`):** Converts raw Figma node payloads into clean layout, typography, style, and effect descriptors before LLM prompting so prompt context stays compact and deterministic.
- **Gemini AI React Code Generation (`src/services/geminiApi.ts`):** Synthesizes modular React + TypeScript components from extracted node specs with interactive inspection (`CodeGenerator.tsx`, `EnhancedCodePreview.tsx`) and downloadable bundles via `jszip`.
- **Image Asset & Node Inspector (`src/components/`):** Browse image fills, inspect individual node properties, and copy JSON metadata with one click.

## Tech Stack

- **Frontend:** React 19, TypeScript 5.8, Vite 7
- **APIs & Tooling:** `@figma/rest-api-spec`, `@google/generative-ai` (Gemini), `jszip`, ESLint 9

## Getting Started

```bash
git clone -b ai-code-gen https://github.com/ep0chzero/figma-metadata-viewer.git
cd figma-metadata-viewer
npm install
npm run dev
```

Provide your Figma Personal Access Token (and Gemini API key for code generation) directly in the UI—keys stay client-side in your browser session and are never committed to the repository.

## Challenges & Trade-offs

- **Raw Figma JSON bloat vs. LLM context limits:** Full Figma file responses easily reach megabytes of repetitive vector and bounding-box fields. Adding dedicated `extractors/` and `transformers/` to distill layout, typography, and style tokens before calling Gemini significantly reduces token noise and improves generated JSX fidelity.
- **Client-side API key handling:** Running directly as a static Cloudflare Pages / Vite app keeps hosting cost at zero and removes backend credential storage, with the trade-off that users supply their own Figma and Gemini tokens in-browser.

## License

[MIT](LICENSE)
