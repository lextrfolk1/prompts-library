# prompts-library

Central repository for Lextr Intelligence manifests, wave-based implementation prompts, delivery plans, feature-testing kits, and prompt-handling utilities.

## Repository Layout

```text
prompts-library/
├── packages/
│   ├── intelligence/                  # Lextr Intelligence v1.38.0 FINAL package
│   │   ├── Lextr_Intelligence_Manifest_v1.38.0_FINAL.jsx
│   │   ├── PENDING_FEATURES.md
│   │   ├── Surface_Map_Drawer_API_Inventory.md
│   │   ├── ui-backend-api-mapping.md
│   │   ├── artifacts/                 # Catalog, workbench, UI, map, and stack decision files
│   │   ├── feature-testing/           # Feature catalog, smoke checks, runner, OCR test docs
│   │   ├── plans/                     # UC10, UC11, Impact, Variance, To-do Inbox plans
│   │   └── prompts/                   # Generated wave prompts (wave_01..wave_13)
│   └── semantic-layer-delta/          # Semantic Layer v2.3.0 -> v2.11.0 delta package
│       ├── Lextr_SemanticLayer_*      # Delta manifest console, README, and bundle zip
│       └── prompts/                   # Generated wave prompts
├── tools/
│   └── prompt-handler/                # CLI utility for parsing manifests and tracking tasks
│       ├── prompt-handler.js
│       └── PROMPT_HANDLER_README.md
└── templates/
    └── progress-tracker/
        └── PROGRESS_TRACKER_TEMPLATE.md
```

## Common Commands

```bash
# Validate the Intelligence v1.38.0 manifest
node tools/prompt-handler/prompt-handler.js \
  --file packages/intelligence/Lextr_Intelligence_Manifest_v1.38.0_FINAL.jsx \
  --validate

# Preview the wave-ordered execution flow
node tools/prompt-handler/prompt-handler.js \
  --file packages/intelligence/Lextr_Intelligence_Manifest_v1.38.0_FINAL.jsx \
  --flow

# Run feature tests (see packages/intelligence/feature-testing/README.md)
cd packages/intelligence/feature-testing
python3 run_feature_tests.py --help
```

## Key Documents

- **Prompt handler CLI:** [`tools/prompt-handler/PROMPT_HANDLER_README.md`](tools/prompt-handler/PROMPT_HANDLER_README.md)
- **Pending features:** [`packages/intelligence/PENDING_FEATURES.md`](packages/intelligence/PENDING_FEATURES.md)
- **API & drawer inventory:** [`packages/intelligence/Surface_Map_Drawer_API_Inventory.md`](packages/intelligence/Surface_Map_Drawer_API_Inventory.md)
- **UI ↔ backend mapping:** [`packages/intelligence/ui-backend-api-mapping.md`](packages/intelligence/ui-backend-api-mapping.md)
- **Feature testing guide:** [`packages/intelligence/feature-testing/README.md`](packages/intelligence/feature-testing/README.md)
- **Semantic Layer delta:** [`packages/semantic-layer-delta/Lextr_SemanticLayer_DELTA_README_v2.3.0_to_v2.11.0.md`](packages/semantic-layer-delta/Lextr_SemanticLayer_DELTA_README_v2.3.0_to_v2.11.0.md)
- **Progress tracker template:** [`templates/progress-tracker/PROGRESS_TRACKER_TEMPLATE.md`](templates/progress-tracker/PROGRESS_TRACKER_TEMPLATE.md)
