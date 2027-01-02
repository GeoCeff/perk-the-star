# Perk the Star Design Implementation Prompts

Use these in order. Each prompt is scoped to one design surface and preserves the current Godot 4.6 + GDExtension architecture.

## 1. Main Menu — SOL Command Operations Deck

```text
Work in D:\Code\Projects\app-projects\perk-the-star.

Implement a focused visual-design pass on the main menu and defense-mode selector only.

Design direction: dark sci-fi orbital-defense operations console over a deep blue-violet nebula; near-black translucent panels, thin electric-cyan technical frames, warm solar-gold priority accents, pale blue-white text, sharp restrained geometry, compact readable hierarchy, precise and slightly tense. Avoid bulky cards, soft marketing gradients, cartoon styling, and decorative clutter.

Make START DEFENSE the unmistakable primary action. Group Tech Tree, Achievements, Codex, Settings, and Credits as secondary command utilities. Keep Exit visually quiet but clear. Redesign the mode selector as one command surface: six scannable mode choices on the left and a stable mission brief on the right using the existing mode icons, kicker, description, and tactical note. Campaign should be the default focus, and hover, keyboard focus, pressed, and disabled states must remain visually distinct.

Reuse menu_nebula.png, the existing mode and utility icons, SpaceThemeNative, MainMenuFxNative, and the current scene nodes. Preserve every route and all current copy unless a shorter label prevents clipping. Do not add assets, modes, shaders, dependencies, or new navigation layers.

Keep the diff centered on scenes/main_menu.tscn, gdextension/src/main_menu_native.cpp, and shared SpaceThemeNative values only when more than one control benefits. Verify keyboard navigation, Esc/back behavior, 1920x1080 and 1280x720 layout, text clipping, and visible background breathing room. Rebuild the extension if C++ changes, run tests/test_mode_info_popup.py and tests/test_font_readability.py, then perform one menu smoke test.
```

## 2. Gameplay — Orbital Command HUD and Battlefield Readability

```text
Work in D:\Code\Projects\app-projects\perk-the-star.

Implement a focused gameplay-screen design pass without changing balance, targeting, wave logic, tower behavior, or controls.

Design direction: dark sci-fi orbital-defense operations console over a deep blue-violet nebula; near-black translucent panels, thin electric-cyan technical frames, warm solar-gold priority accents, pale blue-white text, sharp restrained geometry, compact readable hierarchy, precise and slightly tense. Avoid bulky cards, soft marketing gradients, cartoon styling, and decorative clutter.

Treat the Sun and orbital rings as the visual center and keep the combat field open. Establish a clear HUD hierarchy: mission/wave and luminosity first, Sol/score/kills second, current action and flare state third. Make Wave Intel readable at a glance, keep the tower bay scannable, and make the selected tower, affordability, upgrade, sell, reroute, and center-view states obvious. Collapse or de-emphasize information that is not needed during the current phase instead of adding more panels.

Create one consistent battlefield language with existing drawing and sprites: cyan for orbital infrastructure and previews, gold for selection/ready/reward, red-orange for breach and Prime danger, green for success/open states, and violet for Mimic behavior. Pair every important color with shape, label, pulse, or outline. Tune ring contrast, empty/occupied/selected slots, range preview, incoming paths, enemy borders, health bars, and status tags so they remain readable over battle_nebula_hq.png without covering the art.

Reuse scenes/ui/game_hud.tscn, GameHudNative, SpaceThemeNative, scripts/game/game.gd drawing, current tower/enemy sprites, and current effects. Do not add assets, HUD features, particles, or a second theme system. Verify 1920x1080 and 1280x720, mouse and keyboard focus, low/high brightness, reduced screen shake, a crowded wave, and Prime. Run tests/test_hud_text_native.py, tests/test_active_modifier_summary_native.py, tests/test_threat_advisor.py, and one gameplay smoke test.
```

## 3. Tech Tree — Orbital Research Map

```text
Work in D:\Code\Projects\app-projects\perk-the-star.

Redesign the existing Tech Tree presentation as a readable orbital research map. Do not change upgrade costs, prerequisites, effects, the one-apex rule, save data, or unlock behavior.

Design direction: dark sci-fi orbital-defense operations console over a deep blue-violet nebula; near-black translucent panels, thin electric-cyan technical frames, warm solar-gold priority accents, pale blue-white text, sharp restrained geometry, compact readable hierarchy, precise and slightly tense. Avoid bulky cards, soft marketing gradients, cartoon styling, and decorative clutter.

Make the six tower lanes immediately distinguishable by their existing tower colors and tier icons. Make prerequisite flow readable before selection. Locked, affordable, unlocked, selected, and apex/master states must differ through border treatment, fill, label, and connector style rather than color alone. Keep the selected-upgrade panel anchored and information-first: title, state, effect, prerequisite, cost, then the single action. Make XP balance and the Effects toggle visible without competing with the tree.

Reuse gdextension/src/tech_tree_overlay_native.cpp, SpaceThemeNative, current tower sprites, and assets/ui/tech_tiers. Prefer adjusting the existing board layout and style functions over adding nodes or abstractions. Do not add assets, animation systems, filters, search, respec, or new upgrade content.

Verify focus navigation, mouse tooltips, one ready unlock, one unmet prerequisite, one unlocked node, one chosen apex, Effects on/off, 1920x1080 and 1280x720, and long descriptions without clipping. Rebuild the extension, run tests/test_tech_tooltip.py, tests/test_apex_rule.py, tests/test_font_readability.py, and one unlock smoke test.
```

## 4. Codex and Achievements — Intelligence Archive

```text
Work in D:\Code\Projects\app-projects\perk-the-star.

Give the Codex and Achievements board one coherent intelligence-archive design while preserving their different purposes: Codex is fast reference and story context; Achievements is ceremonial progress.

Design direction: dark sci-fi orbital-defense operations console over a deep blue-violet nebula; near-black translucent panels, thin electric-cyan technical frames, warm solar-gold priority accents, pale blue-white text, sharp restrained geometry, compact readable hierarchy, precise and slightly tense. Avoid bulky cards, soft marketing gradients, cartoon styling, and decorative clutter.

For Codex, make section navigation, topic hierarchy, reading width, tower/enemy imagery, and current-section state obvious. Let players find weaknesses, tower roles, modes, mechanics, and story archives in seconds. For Achievements, retain the existing medal-vault identity and emblems but reduce ornamental noise around locked entries; make earned tier, next commission, and progress the dominant information. Both overlays need a consistent header, back action, scroll treatment, focus style, and panel spacing drawn from SpaceThemeNative.

Reuse scenes/ui/codex.tscn, gdextension/src/codex_native.cpp, gdextension/src/main_menu_native.cpp, SpaceThemeNative, existing sprites, and achievement_emblems.svg. Do not rewrite story text, change achievement thresholds, generate icons, or build a new shared framework merely to make two screens match.

Verify keyboard-only navigation, Esc/back return, scroll behavior, locked and earned medals, all Codex sections, long archive entries, 1920x1080 and 1280x720, and no text or icon clipping. Rebuild the extension, run tests/test_codex_archives.py, tests/test_achievements_native.py, tests/test_font_readability.py, and one overlay smoke test.
```

## 5. Run Rhythm — Wave, Prime, Reward, and End-State Presentation

```text
Work in D:\Code\Projects\app-projects\perk-the-star.

Implement a final presentation pass on the run’s major state changes: wave incoming, wave clear, Perfect Orbit, Prime briefing and phase changes, Solar Flare ready/overcharged/fired, victory, defeat, Tech XP award, new records, and achievement commissions. Preserve all game rules and reward calculations.

Design direction: dark sci-fi orbital-defense operations console over a deep blue-violet nebula; near-black translucent panels, thin electric-cyan technical frames, warm solar-gold priority accents, pale blue-white text, sharp restrained geometry, compact readable hierarchy, precise and slightly tense. Avoid bulky cards, soft marketing gradients, cartoon styling, and decorative clutter.

Create a consistent intensity ladder using the current banners, native HUD end-state panel, procedural draw effects, music, and SFX: routine wave information is compact cyan; wave-clear and Perfect Orbit rewards are brief gold/green; Prime warnings use controlled red-orange; victory and defeat receive the strongest but cleanest composition. Every transition must answer what happened, why it matters, and what the player can do next. Keep combat-readable events short, never stack critical messages on top of each other, and respect existing shake/brightness settings.

Reuse GameRuntimeNative end-state data, GameWaveLibraryNative banners, GameHudNative, GameEffectStoreNative, GameSfxBusNative, MusicManagerNative, and scripts/game/game.gd drawing. Do not change scoring, Tech XP, records, achievements, wave timing, or add cutscenes, dialogue systems, new media, or more persistent HUD.

Verify Campaign victory, Endless defeat, No-Flare result, Boss Rush result, Prime briefing, Perfect Orbit, a new record, a new medal tier, Retry, Tech Tree, and Main Menu routes. Rebuild the extension, run tests/test_end_state_native.py, tests/test_wave_banner_native.py, tests/test_wave_clear_message_native.py, tests/test_run_record_text_native.py, tests/test_run_tech_xp_native.py, tests/test_achievements_native.py, and one full end-state smoke path.
```

