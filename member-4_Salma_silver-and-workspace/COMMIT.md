# member-4_Salma_silver-and-workspace (64 files)

1. Copy everything in this folder (except this COMMIT.md) into the root of your clone of the new repo. Keep the folders as they are.
2. Run these commands from the repo root, in order:

```powershell
git pull
```

```powershell
git add -f -- "airflow/dags/silver_dag.py" "data/silver/.gitkeep" "docs/cleaning_rules.md" "docs/dq_report.md" "docs/team/member_4_silver.md" "src/sql_agent/pipeline/silver/__init__.py" "src/sql_agent/pipeline/silver/clean_job.py" "src/sql_agent/pipeline/silver/dedupe.py" "src/sql_agent/pipeline/silver/fingerprint.py" "src/sql_agent/pipeline/silver/late_events.py" "src/sql_agent/pipeline/silver/privacy.py" "src/sql_agent/pipeline/silver/quality.py" "tests/integration/check_silver_idempotency.py" "tests/integration/test_silver_idempotency.py" "tests/test_fingerprint.py" "tests/unit/test_silver_transform.py" "web/.gitignore" "web/components.json" "web/eslint.config.mjs" "web/next.config.ts" "web/openapi.json" "web/package-lock.json" "web/package.json" "web/postcss.config.mjs" "web/scripts/copy-monaco.mjs" "web/src/app/(app)/layout.tsx" "web/src/app/(app)/page.tsx" "web/src/app/favicon.ico" "web/src/app/globals.css" "web/src/app/layout.tsx" "web/src/components/app-nav.tsx" "web/src/components/logo.tsx" "web/src/components/markdown-lite.tsx" "web/src/components/monaco/index.tsx" "web/src/components/monaco/setup.ts" "web/src/components/monaco/sql-diff-impl.tsx" "web/src/components/monaco/sql-editor-impl.tsx" "web/src/components/page-header.tsx" "web/src/components/providers.tsx" "web/src/components/status-badge.tsx" "web/src/components/theme-toggle.tsx" "web/src/components/ui/badge.tsx" "web/src/components/ui/button.tsx" "web/src/components/ui/card.tsx" "web/src/components/ui/dialog.tsx" "web/src/components/ui/dropdown-menu.tsx" "web/src/components/ui/input.tsx" "web/src/components/ui/label.tsx" "web/src/components/ui/select.tsx" "web/src/components/ui/separator.tsx" "web/src/components/ui/skeleton.tsx" "web/src/components/ui/sonner.tsx" "web/src/components/ui/table.tsx" "web/src/components/ui/tabs.tsx" "web/src/components/ui/textarea.tsx" "web/src/components/workspace/report-view.tsx" "web/src/components/workspace/workspace.tsx" "web/src/lib/api-types.ts" "web/src/lib/api.ts" "web/src/lib/demo-schema.ts" "web/src/lib/markers.ts" "web/src/lib/types.ts" "web/src/lib/utils.ts" "web/tsconfig.json" 
```

```powershell
git commit -m "Add Silver cleaning, dedupe, privacy masking, fingerprinting and the web workspace"
```

```powershell
git push
```

3. If the push is rejected (someone pushed first): run `git pull --rebase`, then `git push` again.

Do not use `git add .`. `git status` before the commit should show exactly 64 new files.

## Files

- airflow/dags/silver_dag.py
- data/silver/.gitkeep
- docs/cleaning_rules.md
- docs/dq_report.md
- docs/team/member_4_silver.md
- src/sql_agent/pipeline/silver/__init__.py
- src/sql_agent/pipeline/silver/clean_job.py
- src/sql_agent/pipeline/silver/dedupe.py
- src/sql_agent/pipeline/silver/fingerprint.py
- src/sql_agent/pipeline/silver/late_events.py
- src/sql_agent/pipeline/silver/privacy.py
- src/sql_agent/pipeline/silver/quality.py
- tests/integration/check_silver_idempotency.py
- tests/integration/test_silver_idempotency.py
- tests/test_fingerprint.py
- tests/unit/test_silver_transform.py
- web/.gitignore
- web/components.json
- web/eslint.config.mjs
- web/next.config.ts
- web/openapi.json
- web/package-lock.json
- web/package.json
- web/postcss.config.mjs
- web/scripts/copy-monaco.mjs
- web/src/app/(app)/layout.tsx
- web/src/app/(app)/page.tsx
- web/src/app/favicon.ico
- web/src/app/globals.css
- web/src/app/layout.tsx
- web/src/components/app-nav.tsx
- web/src/components/logo.tsx
- web/src/components/markdown-lite.tsx
- web/src/components/monaco/index.tsx
- web/src/components/monaco/setup.ts
- web/src/components/monaco/sql-diff-impl.tsx
- web/src/components/monaco/sql-editor-impl.tsx
- web/src/components/page-header.tsx
- web/src/components/providers.tsx
- web/src/components/status-badge.tsx
- web/src/components/theme-toggle.tsx
- web/src/components/ui/badge.tsx
- web/src/components/ui/button.tsx
- web/src/components/ui/card.tsx
- web/src/components/ui/dialog.tsx
- web/src/components/ui/dropdown-menu.tsx
- web/src/components/ui/input.tsx
- web/src/components/ui/label.tsx
- web/src/components/ui/select.tsx
- web/src/components/ui/separator.tsx
- web/src/components/ui/skeleton.tsx
- web/src/components/ui/sonner.tsx
- web/src/components/ui/table.tsx
- web/src/components/ui/tabs.tsx
- web/src/components/ui/textarea.tsx
- web/src/components/workspace/report-view.tsx
- web/src/components/workspace/workspace.tsx
- web/src/lib/api-types.ts
- web/src/lib/api.ts
- web/src/lib/demo-schema.ts
- web/src/lib/markers.ts
- web/src/lib/types.ts
- web/src/lib/utils.ts
- web/tsconfig.json
