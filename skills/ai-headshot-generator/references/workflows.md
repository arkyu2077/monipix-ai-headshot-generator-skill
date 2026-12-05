# Monipix AI Headshot Generator — Specialized Workflows

## 1. LinkedIn & Executive Leadership Batches

1. Call `upload_portrait_reference` with a clear front-facing portrait.
2. Use `model: "gpt-image-2"` with `count: 2` to `4` for multi-pose studio variations in one session, pairing `role_preset: "linkedin"` or `"corporate"` with `attire: "business_formal"` or `"blazer"` and `backdrop: "studio_gray"` or `"warm_office"`.
3. Keep `aspect_ratio: "3:4"` or `"4:5"` for crisp portrait crops and `preserve_identity: true`.

## 2. Editorial Founder & Actor Casting Portraits

1. For maximum facial micro-detail on a single hero shot, use `model: "nano-banana-2-1"` or `"nano-banana-pro"` with `count: 1`, `framing: "close_up"`, and `lighting: "rembrandt"` or `"natural_window"`.
2. Use `attire: "keep_original"` whenever the subject already wears their preferred wardrobe.
