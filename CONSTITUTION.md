# THE PROJECT CONSTITUTION (Immutable Laws & AI Knowledge Base)

**PREAMBLE:**
This document is the supreme law for this codebase.
**AI INSTRUCTION:** Read and obey this Constitution before writing, modifying, or testing any code. If you resolve a novel bug during `/cTest`, append a new Amendment at the bottom.

## Article I: Figma Design Fidelity (SUPREME LAW)
- **Section 1 (Visual Truth):** The Figma file is the single source of truth for ALL visual decisions. When a Figma screen exists, the AI MUST use Figma MCP tools to screenshot and extract specs BEFORE writing UI code. Never build UI from imagination or generic defaults.
- **Section 2 (Mandatory Extraction):** Before implementing any screen, read the spec from `figma_specs/screens/` or take a fresh screenshot using `figma_take_screenshot`. For components, use `figma_get_component_for_development`.
- **Section 3 (Exact Values):** Use EXACT hex colors, font sizes, weights, padding, margins, gaps, and corner radii from Figma. Do NOT approximate (e.g., do not use `Colors.blue` when Figma says `#2563EB`).
- **Section 4 (Fallback):** Building UI without Figma reference is ONLY permitted when a screen does not exist in Figma. Even then, use tokens from `figma_specs/DESIGN_SYSTEM.md`.

## Article II: Mobile Architecture (Flutter)
- **Section 1 (Standards):** Read `/mobile/FLUTTER_STANDARDS.md` before writing any mobile code.
- **Section 2 (Boundaries):** Never mix `presentation/` and `data/` layers. Follow Clean Architecture.
- **Section 3 (Code Gen):** Run `flutter pub run build_runner build --delete-conflicting-outputs` after modifying Freezed models, JSON Serializable classes, Retrofit clients, or Injectable services.

## Article III: Backend Architecture
- **Section 1 (Structure):** Clean Architecture. Repositories abstract database/ORM calls.
- **Section 2 (API Standards):** All endpoints return: `{ "status": "success/error", "data": {...}, "message": "..." }`.

## Article IV: Frontend Web Architecture (Dashboard)
- **Section 1 (Mock-First):** Begin with Mock Data. No remote network calls until `/cConnect`.

## Article V: Amendments (AI Continuous Learning Log)
*The AI appends new rules and bug fixes from `/cTest` below this line.*
