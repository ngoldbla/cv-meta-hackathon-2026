# 064: Upgrade Next.js to 16.5.1

Asked for directly by Dylan (no task file), alongside the same upgrade in Highkey.

## What was done
- `lowkey/app`: `next` 16.4.4 → 16.5.1 (exact pin), lockfile updated with `npm install`.
- `lowkey/app/lib/licenses.json`: the `next` version line only. The file is otherwise behind the lockfile (it still lists the AI SDK packages removed in task 049 and lacks pdfjs-dist and zxing-wasm); regenerating it is left for its own change.

## Why
`npm audit` lists three moderate advisories for Next.js 16.4.4, fixed in 16.5.1:
- information disclosure across root params when a `use cache` function is called through `unstable_cache()`;
- a cache leak across root param values in nested `use cache` functions;
- an SVG rejection bypass in image optimization.
`next build` on 16.4.4 also stops with a security notice before finishing.

## Checked
- `npm ci`, then `npx tsc --noEmit`: clean.
- `npx vitest run`: 373 of 374 pass. The one failure, `lib/quote/barcode.test.ts`, fails the same way on 16.4.4: it downloads its wasm file from a CDN the build machine can't reach.
- `npm run build`: completes on 16.5.1.
- `scripts/name_guard.py` and `scripts/secret_guard.py --all`: pass.

## Not done
- Not merged or deployed. Merging deploys to production.
- `pytest -q` not run: no Python changed.
