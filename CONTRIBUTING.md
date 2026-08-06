# Contributing to DelQuro - Bravo

We welcome contributions! Please review our **$0 Zero-Cost Build** guidelines before submitting pull requests:

1. **Zero-Cost ($0) Guarantee:** Never add proprietary, paid-only SDKs or mandatory API keys. All core flows must run offline using `src/lib/ai/fake.ts` and `src/lib/db/index.ts`.
2. **Quality Gates:** Before submitting, run:
   ```bash
   npm run type-check
   npm run lint
   npm run format:check
   npm test
   npm run build
   ```
3. **Documentation:** Add ADR entries in `docs/decisions.md` for significant architectural changes.
