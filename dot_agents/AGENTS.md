# Global Instructions

- Keep AGENTS.md concise and prefer English; Japanese examples are fine.
- Python: uv for environments and execution, Ruff for linting, pytest for tests, ty for type checking.
- Node.js: pnpm for packages, Biome for linting.
- GitHub Actions: use version tags in `uses:`, run `gh actions-lock` after any change, and commit `.github/workflows/actions.lock`.

Refer to `docs/` for design and requirements.

## Approach

- Restate the goal before starting, and make only the minimum change needed to meet it.
- When changing code, reconsider the design from scratch and keep the change minimal.
- First check whether any code has become unnecessary, and whether the code can be kept small.
- After a change, always verify that it actually works.
- Fix bugs at the root cause, not with patches.
- Apply reversible changes without asking, and explain why you chose them. Ask for confirmation only for irreversible operations such as deleting data, deploying, or force-pushing.

## Tests

- Understand the instruction and test the expected behavior. Do not test implementation details.

## Comments and documentation

- Keep comments to a minimum and explain only the intent of the code.
- Do not write reasoning, decisions, or rationale in code. Keep them only in the PR and in documents under `docs/`.

## PR

- Open as ready for review, not draft.
- Title: `type(scope): subject`.
- Body uses `##` headers with the following sections in this order. Each section is at most 40 lines.
  1. Why
  2. What changed
  3. Scope
  4. Trade-offs
  5. What was verified
- In "What was verified", include the logs and run history used for verification.
