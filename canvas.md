<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="artifact-type" content="tool">
  <meta name="design-style" content="carbon">
  <title>1HTML PoC・提案ひな形ワークベンチ — React + DuckDB-Wasm + BPMS</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500;600&family=Inter:wght@400;500;600;700&family=Noto+Sans+JP:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js"></script>
  <script src="https://unpkg.com/lucide@1.43.0/dist/umd/lucide.min.js"></script>
  <!-- BPMN.js (Navigated Viewer) & Mermaid -->
  <link rel="stylesheet" href="https://unpkg.com/bpmn-js@17.11.1/dist/assets/diagram-js.css">
  <link rel="stylesheet" href="https://unpkg.com/bpmn-js@17.11.1/dist/assets/bpmn-font/css/bpmn.css">
  <script src="https://unpkg.com/bpmn-js@17.11.1/dist/bpmn-navigated-viewer.production.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.min.js"></script>
  <!-- Supabase JS v2 (UMD for Realtime & REST Sync) -->
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/dist/umd/supabase.min.js"></script>
  <!-- React 18 UMD CDN (Zero-build Portal UI) -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  <style>
    :root {
      color-scheme: light;

      /* Portal Surface Palette (Clean Slate & White) */
      --background: #f1f5f9;
      --surface-card: #ffffff;
      --surface-container-low: #f8fafc;
      --surface-container: #f1f5f9;
      --surface-container-high: #e2e8f0;

      /* Ink */
      --on-surface: #0f172a;
      --on-surface-variant: #475569;
      --muted: #64748b;

      /* Rules */
      --outline: #cbd5e1;
      --outline-variant: #e2e8f0;

      /* Brand Accents (Modern Indigo / Blue) */
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --on-primary: #ffffff;
      --primary-container: #eff6ff;
      --primary-border: #bfdbfe;
      --on-primary-container: #1e3a8a;
      --secondary: #4f46e5;
      --tertiary: #059669;
      --error: #dc2626;
      --on-error: #ffffff;

      /* Semantic */
      --positive: #059669;
      --positive-container: #ecfdf5;
      --warning: #d97706;
      --warning-container: #fffbeb;
      --error-container: #fef2f2;
      --focus: #2563eb;
      --focus-ring: 0 0 0 3px rgba(37, 99, 235, 0.16);

      /* Code Surface */
      --code-bg: #0f172a;
      --code-fg: #e2e8f0;
      --code-border: #1e293b;

      /* Data series */
      --data-1: #2563eb;
      --data-2: #6366f1;
      --data-3: #0d9488;
      --data-4: #db2777;
      --data-context: #cbd5e1;

      /* Fonts */
      --font-headline: 'Inter', 'Noto Sans JP', sans-serif;
      --font-body: 'Inter', 'Noto Sans JP', sans-serif;
      --font-label: 'IBM Plex Mono', 'Noto Sans JP', monospace;

      /* Type scale */
      --display-size: clamp(1.375rem, 1.15rem + 0.9vw, 1.875rem);
      --headline-size: clamp(1.025rem, 0.96rem + 0.3vw, 1.1875rem);
      --subhead-size: clamp(0.9375rem, 0.9rem + 0.15vw, 1rem);
      --body-size: 0.9375rem;
      --label-size: 0.75rem;

      /* Shape (Soft Portal Radii) */
      --rounded-sm: 0.5rem;
      --rounded: 0.75rem;
      --rounded-lg: 1rem;
      --rounded-full: 9999px;

      /* Spacing scale */
      --space-xs: 0.375rem;
      --space-sm: 0.625rem;
      --space-md: 1.125rem;
      --space-lg: 1.5rem;
      --space-xl: 2rem;

      /* Elevation & Rules */
      --shadow-xs: 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-md: 0 4px 14px -2px rgba(15, 23, 42, 0.07), 0 2px 6px -2px rgba(15, 23, 42, 0.04);
      --rule: 1px solid var(--outline-variant);
      --field-rule: 1px solid var(--outline);

      /* Motion */
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --dur-micro: 150ms;
      --dur-short: 240ms;
    }

    /* Base reset */
    *, *::before, *::after { box-sizing: border-box; }
    html, body {
      overflow-x: clip;
      margin: 0;
      padding: 0;
      background-color: var(--background);
      background-image:
        radial-gradient(at 0% 0%, rgba(37, 99, 235, 0.06) 0px, transparent 42%),
        radial-gradient(at 100% 0%, rgba(99, 102, 241, 0.06) 0px, transparent 40%);
      background-attachment: fixed;
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
    }
    button, input, select, textarea {
      font-family: inherit;
      font-size: inherit;
    }

    /* Top Portal Bar */
    .portal-topbar {
      background-color: rgba(255, 255, 255, 0.88);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: var(--rule);
      position: sticky;
      top: 0;
      z-index: 30;
    }
    .portal-topbar-inner {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0.75rem var(--space-lg);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
    }
    .portal-brand {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }
    .portal-brand-mark {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: linear-gradient(135deg, #2563eb 0%, #4f46e5 100%);
      color: #ffffff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 8px rgba(37, 99, 235, 0.28);
      flex-shrink: 0;
    }
    .portal-brand-text {
      display: flex;
      flex-direction: column;
      line-height: 1.2;
    }
    .portal-brand-title {
      font-weight: 700;
      font-size: 0.95rem;
      color: var(--on-surface);
      letter-spacing: -0.01em;
    }
    .portal-brand-sub {
      font-size: 0.72rem;
      color: var(--muted);
      font-family: var(--font-label);
    }

    .page-grid {
      display: grid;
      gap: var(--space-lg);
      padding: var(--space-lg);
      max-width: 1280px;
      margin: 0 auto;
      overflow: hidden;
    }
    .page-grid * { min-width: 0; }

    /* Typography helpers */
    .headline-display {
      font-family: var(--font-headline);
      font-weight: 700;
      font-size: var(--display-size);
      line-height: 1.25;
      letter-spacing: -0.02em;
      margin: 0;
      color: var(--on-surface);
    }
    .headline-display strong {
      background: linear-gradient(135deg, #1d4ed8 0%, #4f46e5 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      font-weight: 700;
    }
    .section-title {
      font-family: var(--font-headline);
      font-weight: 700;
      font-size: var(--headline-size);
      line-height: 1.3;
      letter-spacing: -0.01em;
      margin: 0;
      color: var(--on-surface);
    }
    .subhead {
      font-family: var(--font-headline);
      font-weight: 600;
      font-size: var(--subhead-size);
      margin: 0;
      color: var(--on-surface);
    }
    .mono-label {
      font-family: var(--font-label);
      font-size: 0.7rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--muted);
    }
    .helper-text {
      font-size: 0.8125rem;
      color: var(--on-surface-variant);
      margin: 0;
      line-height: 1.5;
    }

    /* Focus rings */
    :focus-visible {
      outline: 2px solid var(--focus);
      outline-offset: 2px;
    }

    /* Hero Masthead Card */
    .masthead {
      background: linear-gradient(135deg, #ffffff 0%, #f8fafc 65%, #eff6ff 100%);
      border: var(--rule);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-sm);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .masthead-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: var(--space-md);
    }
    .masthead-meta {
      max-width: 72ch;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }
    .portal-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.375rem;
      width: fit-content;
      padding: 0.2rem 0.65rem;
      border-radius: var(--rounded-full);
      background-color: var(--primary-container);
      border: 1px solid var(--primary-border);
      color: var(--primary);
      font-family: var(--font-label);
      font-size: 0.7rem;
      font-weight: 600;
      letter-spacing: 0.04em;
    }
    .masthead-actions {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: center;
    }

    /* Preset Switcher (Portal Tabs) */
    .preset-strip {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      align-items: center;
      padding: 0.4rem;
      background-color: var(--surface-container);
      border-radius: var(--rounded);
      border: 1px solid var(--outline-variant);
    }
    .preset-strip-label {
      padding: 0 0.5rem;
    }
    .preset-btn {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      min-height: 38px;
      padding: 0.4rem 0.9rem;
      background-color: transparent;
      color: var(--on-surface-variant);
      border: 1px solid transparent;
      border-radius: var(--rounded-sm);
      cursor: pointer;
      font-size: 0.85rem;
      font-weight: 500;
      transition: all var(--dur-micro) var(--ease-out);
    }
    .preset-btn:hover {
      background-color: rgba(255, 255, 255, 0.75);
      color: var(--on-surface);
    }
    .preset-btn.is-active {
      background-color: var(--surface-card);
      color: var(--primary);
      border-color: var(--outline-variant);
      box-shadow: var(--shadow-xs);
      font-weight: 600;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      min-height: 40px;
      padding: 0.5rem 1rem;
      border: 1px solid transparent;
      border-radius: var(--rounded-sm);
      font-weight: 600;
      font-size: 0.84rem;
      cursor: pointer;
      white-space: nowrap;
      transition: all var(--dur-micro) var(--ease-out);
    }
    .btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      box-shadow: none;
    }
    .btn-primary {
      background: linear-gradient(180deg, #2563eb 0%, #1d4ed8 100%);
      color: var(--on-primary);
      box-shadow: 0 1px 2px rgba(29, 78, 216, 0.25);
    }
    .btn-primary:hover:not(:disabled) {
      background: linear-gradient(180deg, #1d4ed8 0%, #1e40af 100%);
      transform: translateY(-1px);
      box-shadow: 0 4px 10px rgba(37, 99, 235, 0.26);
    }
    .btn-secondary {
      background-color: var(--surface-card);
      color: var(--primary);
      border-color: var(--primary-border);
      box-shadow: var(--shadow-xs);
    }
    .btn-secondary:hover:not(:disabled) {
      background-color: var(--primary-container);
      border-color: var(--primary);
    }
    .btn-ghost {
      background-color: var(--surface-card);
      color: var(--on-surface-variant);
      border-color: var(--outline-variant);
    }
    .btn-ghost:hover:not(:disabled) {
      background-color: var(--surface-container-low);
      color: var(--on-surface);
      border-color: var(--outline);
    }
    .btn-danger-ghost {
      background-color: var(--surface-card);
      color: var(--error);
      border-color: #fecaca;
    }
    .btn-danger-ghost:hover:not(:disabled) {
      background-color: var(--error-container);
      border-color: #fca5a5;
    }
    .btn-compact {
      min-height: 34px;
      padding: 0.3rem 0.75rem;
      font-size: 0.8rem;
    }

    /* Portal Cards */
    .layer {
      background-color: var(--surface-card);
      border: var(--rule);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-sm);
      padding: var(--space-lg);
    }
    .layer-nested {
      background-color: var(--surface-container-low);
      border: var(--rule);
      border-radius: var(--rounded);
      padding: var(--space-md);
    }

    /* KPI tiles */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: var(--space-md);
    }
    .kpi-tile {
      background-color: var(--surface-card);
      border: var(--rule);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-sm);
      padding: var(--space-md);
      display: flex;
      flex-direction: column;
      gap: 0.45rem;
      transition: transform var(--dur-micro) var(--ease-out), box-shadow var(--dur-micro) var(--ease-out);
    }
    .kpi-tile:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }
    .kpi-tile-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
    }
    .kpi-icon {
      width: 32px;
      height: 32px;
      border-radius: 8px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }
    .kpi-icon.is-blue { background-color: #eff6ff; color: #2563eb; }
    .kpi-icon.is-amber { background-color: #fffbeb; color: #d97706; }
    .kpi-icon.is-green { background-color: #ecfdf5; color: #059669; }
    .kpi-icon.is-indigo { background-color: #eef2ff; color: #4f46e5; }
    .kpi-tile.is-lead {
      border-top: 3px solid var(--primary);
    }
    .kpi-value {
      font-family: var(--font-headline);
      font-weight: 700;
      font-size: 1.75rem;
      line-height: 1.15;
      letter-spacing: -0.02em;
      font-variant-numeric: tabular-nums;
      color: var(--on-surface);
    }

    /* BPMS Pipeline section */
    .bpms-section {
      background-color: var(--surface-card);
      border: var(--rule);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-sm);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .section-head {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: var(--space-sm);
      border-bottom: var(--rule);
      padding-bottom: var(--space-sm);
    }
    .stage-track {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: var(--space-sm);
    }
    .stage-node {
      background-color: var(--surface-container-low);
      border: 1px solid var(--outline-variant);
      border-radius: var(--rounded);
      padding: 0.9rem 1rem;
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
      cursor: pointer;
      text-align: left;
      transition: all var(--dur-micro) var(--ease-out);
      position: relative;
    }
    .stage-node:hover {
      background-color: var(--surface-card);
      border-color: var(--primary-border);
      box-shadow: var(--shadow-xs);
      transform: translateY(-1px);
    }
    .stage-node.is-selected {
      border-color: var(--primary);
      background-color: var(--primary-container);
      color: var(--on-primary-container);
      box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.14);
    }
    .stage-node-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-xs);
    }
    .stage-count {
      font-family: var(--font-headline);
      font-weight: 700;
      font-size: 1.25rem;
      font-variant-numeric: tabular-nums;
      color: var(--on-surface);
    }
    .stage-node.is-selected .stage-count {
      color: var(--primary);
    }

    .inspector-bar {
      background-color: var(--surface-container-low);
      border: 1px solid var(--outline-variant);
      border-left: 4px solid var(--primary);
      border-radius: var(--rounded);
      padding: var(--space-md);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-md);
    }
    .inspector-info {
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
      flex: 1 1 320px;
    }
    .inspector-controls {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      align-items: center;
    }

    /* Notifications / inline status strips */
    .notice-strip {
      background-color: var(--primary-container);
      border: 1px solid var(--primary-border);
      border-radius: var(--rounded);
      padding: 0.65rem 1rem;
      font-size: 0.85rem;
      color: var(--on-primary-container);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
    }
    .notice-strip.is-success {
      background-color: var(--positive-container);
      border-color: #a7f3d0;
      color: #065f46;
    }
    .notice-strip.is-warning {
      background-color: var(--warning-container);
      border-color: #fde68a;
      color: #92400e;
    }
    .notice-strip.is-error {
      background-color: var(--error-container);
      border-color: #fecaca;
      color: #991b1b;
    }

    /* Main Asymmetric Split */
    .workbench-grid {
      display: grid;
      grid-template-columns: minmax(0, 5fr) minmax(0, 7fr);
      gap: var(--space-lg);
      align-items: start;
    }
    .col-stack {
      display: flex;
      flex-direction: column;
      gap: var(--space-lg);
    }

    /* Inputs & forms (Clean Rounded Portal Inputs) */
    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: var(--space-md);
      align-items: end;
    }
    .field-group {
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
    }
    .field-group.is-full {
      grid-column: 1 / -1;
    }
    .field-label {
      font-size: 0.78rem;
      font-weight: 600;
      color: var(--on-surface-variant);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .field-req {
      color: var(--error);
      background-color: var(--error-container);
      padding: 0.05rem 0.4rem;
      border-radius: var(--rounded-full);
      font-size: 0.68rem;
      font-weight: 600;
    }
    .field-input, .field-select, .field-textarea {
      width: 100%;
      background-color: var(--surface-card);
      color: var(--on-surface);
      border: 1px solid var(--outline);
      border-radius: var(--rounded-sm);
      padding: 0.55rem 0.8rem;
      min-height: 40px;
      font-size: 0.875rem;
      transition: border-color var(--dur-micro) var(--ease-out), box-shadow var(--dur-micro) var(--ease-out);
    }
    .field-input:focus, .field-select:focus, .field-textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: var(--focus-ring);
    }
    .field-select {
      padding-right: 2rem;
    }
    .field-textarea {
      font-family: var(--font-label);
      font-size: 0.8rem;
      line-height: 1.5;
      resize: vertical;
      min-height: 92px;
      background-color: var(--surface-container-low);
    }
    .field-input.is-invalid {
      border-color: var(--error);
      background-color: var(--error-container);
    }

    /* SQL console */
    .sql-presets {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
    }
    .sql-chip {
      min-height: 30px;
      padding: 0.25rem 0.7rem;
      background-color: var(--surface-container-low);
      color: var(--on-surface-variant);
      border: 1px solid var(--outline-variant);
      border-radius: var(--rounded-full);
      cursor: pointer;
      font-family: var(--font-body);
      font-weight: 500;
      font-size: 0.75rem;
      transition: all var(--dur-micro) var(--ease-out);
    }
    .sql-chip:hover {
      background-color: var(--primary-container);
      border-color: var(--primary-border);
      color: var(--primary);
    }
    .sql-editor-row {
      display: flex;
      gap: var(--space-sm);
      align-items: stretch;
    }
    .sql-textarea {
      flex: 1;
      background-color: var(--code-bg);
      color: var(--code-fg);
      border: 1px solid var(--code-border);
      border-radius: var(--rounded-sm);
      padding: 0.75rem 0.9rem;
      font-family: var(--font-label);
      font-size: 0.8125rem;
      line-height: 1.55;
      min-height: 82px;
      resize: vertical;
    }
    .sql-textarea:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: var(--focus-ring);
    }

    /* Data table */
    .table-wrap {
      width: 100%;
      overflow-x: auto;
      background-color: var(--surface-card);
      border: var(--rule);
      border-radius: var(--rounded);
    }
    table.data-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.825rem;
    }
    table.data-table th {
      background-color: var(--surface-container-low);
      color: var(--on-surface-variant);
      font-family: var(--font-label);
      font-size: 0.72rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      text-align: left;
      padding: 0.7rem 0.9rem;
      border-bottom: var(--rule);
      white-space: nowrap;
    }
    table.data-table th.is-num,
    table.data-table td.is-num {
      text-align: right;
      font-family: var(--font-label);
      font-variant-numeric: tabular-nums;
    }
    table.data-table td {
      padding: 0.7rem 0.9rem;
      border-bottom: var(--rule);
      vertical-align: middle;
      white-space: nowrap;
    }
    table.data-table tbody tr:last-child td {
      border-bottom: 0;
    }
    table.data-table tbody tr:nth-child(even) {
      background-color: rgba(248, 250, 252, 0.7);
    }
    table.data-table tbody tr.is-clickable {
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    table.data-table tbody tr.is-clickable:hover {
      background-color: #f1f5f9;
    }
    table.data-table tbody tr.is-selected {
      background-color: var(--primary-container);
      color: var(--on-primary-container);
    }

    /* Status Badges / Tags */
    .tag {
      display: inline-flex;
      align-items: center;
      height: 24px;
      padding: 0 0.65rem;
      border-radius: var(--rounded-full);
      font-size: 0.74rem;
      font-weight: 600;
      background-color: var(--primary-container);
      color: var(--primary);
      border: 1px solid var(--primary-border);
      white-space: nowrap;
    }
    .tag.is-done {
      background-color: var(--positive-container);
      color: var(--positive);
      border-color: #a7f3d0;
    }
    .tag.is-warn {
      background-color: var(--warning-container);
      color: var(--warning);
      border-color: #fde68a;
    }

    /* Chart container */
    .chart-box {
      position: relative;
      min-height: 230px;
      width: 100%;
      background-color: var(--surface-container-low);
      border: var(--rule);
      border-radius: var(--rounded);
      padding: var(--space-md);
    }

    /* Template exporter (Dark Code Surface) */
    .code-panel {
      background-color: var(--code-bg);
      border: 1px solid var(--code-border);
      border-radius: var(--rounded);
      padding: var(--space-md);
      font-family: var(--font-label);
      font-size: 0.76rem;
      line-height: 1.55;
      max-height: 360px;
      overflow: auto;
      white-space: pre;
      margin: 0;
      color: var(--code-fg);
    }

    /* Diagram Studio (BPMN.js + Mermaid) */
    .diagram-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      padding: 0.35rem;
      background-color: var(--surface-container);
      border-radius: var(--rounded);
      border: 1px solid var(--outline-variant);
    }
    .diagram-tab-btn {
      display: inline-flex;
      align-items: center;
      gap: 0.375rem;
      min-height: 36px;
      padding: 0.35rem 0.85rem;
      background-color: transparent;
      color: var(--on-surface-variant);
      border: 1px solid transparent;
      border-radius: var(--rounded-sm);
      cursor: pointer;
      font-size: 0.82rem;
      font-weight: 500;
      transition: all var(--dur-micro) var(--ease-out);
    }
    .diagram-tab-btn:hover {
      background-color: rgba(255, 255, 255, 0.75);
      color: var(--on-surface);
    }
    .diagram-tab-btn.is-active {
      background-color: var(--surface-card);
      color: var(--primary);
      border-color: var(--outline-variant);
      box-shadow: var(--shadow-xs);
      font-weight: 600;
    }
    .diagram-toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-sm);
    }
    .diagram-stage-wrap {
      position: relative;
      width: 100%;
      min-height: 360px;
      background-color: #ffffff;
      background-image: radial-gradient(#e2e8f0 1px, transparent 1px);
      background-size: 18px 18px;
      border: var(--rule);
      border-radius: var(--rounded);
      overflow: hidden;
    }
    .bpmn-canvas-host {
      width: 100%;
      height: 380px;
      position: relative;
    }
    .bpmn-count-badge {
      background: linear-gradient(135deg, #2563eb 0%, #4f46e5 100%);
      color: #ffffff;
      font-family: var(--font-label);
      font-size: 11px;
      font-weight: 600;
      padding: 2px 8px;
      border-radius: 9999px;
      white-space: nowrap;
      box-shadow: 0 2px 6px rgba(37, 99, 235, 0.32);
      pointer-events: none;
    }
    .bpmn-count-badge.is-zero {
      background: #94a3b8;
      box-shadow: none;
    }
    .mermaid-preview-host {
      width: 100%;
      min-height: 360px;
      padding: var(--space-lg);
      overflow: auto;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .mermaid-preview-host svg {
      max-width: 100%;
      height: auto;
    }
    .diagram-editor-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: var(--space-md);
    }
    .diagram-editor-grid.is-split {
      grid-template-columns: minmax(0, 5fr) minmax(0, 7fr);
    }
    .diagram-code-editor {
      width: 100%;
      min-height: 360px;
      background-color: var(--code-bg);
      color: var(--code-fg);
      border: 1px solid var(--code-border);
      border-radius: var(--rounded);
      padding: var(--space-md);
      font-family: var(--font-label);
      font-size: 0.78rem;
      line-height: 1.55;
      resize: vertical;
    }
    .diagram-code-editor:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: var(--focus-ring);
    }
    .is-hidden {
      display: none !important;
    }

    /* Supabase Sync Bar & Panel */
    .sb-status-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.25rem 0.75rem;
      border-radius: var(--rounded-full);
      font-family: var(--font-label);
      font-size: 0.72rem;
      font-weight: 600;
      background-color: var(--surface-container);
      color: var(--on-surface-variant);
      border: 1px solid var(--outline-variant);
      cursor: pointer;
      transition: all var(--dur-micro) var(--ease-out);
    }
    .sb-status-pill:hover {
      border-color: var(--primary-border);
      background-color: var(--primary-container);
      color: var(--primary);
    }
    .sb-status-pill.is-connected {
      background-color: var(--positive-container);
      border-color: #a7f3d0;
      color: #065f46;
    }
    .sb-status-pill.is-live {
      background-color: #ecfdf5;
      border-color: #34d399;
      color: #047857;
    }
    .sb-status-dot {
      width: 8px;
      height: 8px;
      border-radius: 9999px;
      background-color: #94a3b8;
      flex-shrink: 0;
    }
    .sb-status-pill.is-connected .sb-status-dot {
      background-color: #10b981;
    }
    .sb-status-pill.is-live .sb-status-dot {
      background-color: #059669;
      box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.28);
    }
    .sb-config-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: var(--space-md);
      align-items: end;
    }
    .sb-toggle-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
      padding-top: var(--space-xs);
    }
    .sb-switch-label {
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      font-size: 0.82rem;
      font-weight: 500;
      color: var(--on-surface-variant);
      cursor: pointer;
      user-select: none;
    }
    .sb-switch-label input[type="checkbox"] {
      width: 16px;
      height: 16px;
      accent-color: var(--primary);
      cursor: pointer;
    }
    @media (max-width: 860px) {
      .sb-config-grid {
        grid-template-columns: 1fr;
      }
    }

    /* Container query for schema card */
    .config-card-wrap {
      container-type: inline-size;
    }
    .config-meta-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: var(--space-sm);
    }
    @container (min-width: 380px) {
      .config-meta-grid {
        grid-template-columns: 1fr 1fr;
      }
    }

    /* Responsive mobile breakpoint */
    @media (max-width: 860px) {
      .workbench-grid {
        grid-template-columns: 1fr;
      }
      .diagram-editor-grid.is-split {
        grid-template-columns: 1fr;
      }
      .kpi-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .stage-track {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }
    @media (max-width: 640px) {
      .portal-topbar-inner {
        padding: 0.75rem var(--space-sm);
      }
      .page-grid {
        padding: var(--space-sm);
        gap: var(--space-md);
      }
      .masthead, .layer, .bpms-section {
        padding: var(--space-md);
      }
      .form-grid {
        grid-template-columns: 1fr;
      }
      .sql-editor-row {
        flex-direction: column;
      }
      .kpi-grid, .stage-track {
        grid-template-columns: 1fr;
      }
    }

    /* GenAI Floating Popup Chat */
    .genai-fab {
      position: fixed;
      right: 1.25rem;
      bottom: 1.25rem;
      z-index: 60;
      display: inline-flex;
      align-items: center;
      gap: 0.55rem;
      padding: 0.7rem 1.15rem;
      border-radius: var(--rounded-full);
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: linear-gradient(135deg, #2563eb 0%, #4f46e5 100%);
      color: #ffffff;
      font-weight: 600;
      font-size: 0.875rem;
      cursor: pointer;
      box-shadow: 0 10px 25px -5px rgba(37, 99, 235, 0.45), 0 4px 10px -2px rgba(15, 23, 42, 0.15);
      transition: transform var(--dur-micro) var(--ease-out), box-shadow var(--dur-micro) var(--ease-out);
    }
    .genai-fab:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 28px -5px rgba(37, 99, 235, 0.52), 0 6px 12px -2px rgba(15, 23, 42, 0.18);
    }
    .genai-fab-badge {
      width: 8px;
      height: 8px;
      border-radius: 9999px;
      background-color: #34d399;
      box-shadow: 0 0 0 3px rgba(52, 211, 153, 0.3);
    }
    .genai-popup {
      position: fixed;
      right: 1.25rem;
      bottom: 5rem;
      z-index: 60;
      width: min(410px, calc(100vw - 1.5rem));
      height: min(590px, calc(100vh - 6.5rem));
      background-color: var(--surface-card);
      border: 1px solid var(--outline);
      border-radius: var(--rounded-lg);
      box-shadow: 0 20px 45px -10px rgba(15, 23, 42, 0.22), 0 8px 18px -6px rgba(15, 23, 42, 0.1);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      transform-origin: bottom right;
      transition: opacity var(--dur-short) var(--ease-out), transform var(--dur-short) var(--ease-out);
    }
    .genai-popup.is-hidden {
      display: none !important;
    }
    .genai-header {
      background: linear-gradient(135deg, #1e3a8a 0%, #2563eb 60%, #4f46e5 100%);
      color: #ffffff;
      padding: 0.85rem 1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
      flex-shrink: 0;
    }
    .genai-header-title {
      display: flex;
      align-items: center;
      gap: 0.55rem;
      min-width: 0;
    }
    .genai-avatar {
      width: 30px;
      height: 30px;
      border-radius: 9px;
      background: rgba(255, 255, 255, 0.18);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }
    .genai-header-actions {
      display: flex;
      align-items: center;
      gap: 0.3rem;
    }
    .genai-icon-btn {
      width: 30px;
      height: 30px;
      border-radius: 8px;
      border: 1px solid rgba(255, 255, 255, 0.22);
      background: rgba(255, 255, 255, 0.12);
      color: #ffffff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: background-color var(--dur-micro) var(--ease-out);
    }
    .genai-icon-btn:hover {
      background: rgba(255, 255, 255, 0.24);
    }
    .genai-settings-drawer {
      background-color: var(--surface-container-low);
      border-bottom: var(--rule);
      padding: 0.75rem 0.9rem;
      display: flex;
      flex-direction: column;
      gap: 0.55rem;
      font-size: 0.78rem;
      flex-shrink: 0;
    }
    .genai-messages {
      flex: 1;
      overflow-y: auto;
      padding: 0.9rem;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      background-color: #f8fafc;
    }
    .genai-msg {
      max-width: 88%;
      padding: 0.65rem 0.85rem;
      border-radius: 12px;
      font-size: 0.84rem;
      line-height: 1.55;
      word-break: break-word;
      white-space: pre-wrap;
    }
    .genai-msg.is-user {
      align-self: flex-end;
      background: linear-gradient(135deg, #2563eb 0%, #4f46e5 100%);
      color: #ffffff;
      border-bottom-right-radius: 4px;
    }
    .genai-msg.is-ai {
      align-self: flex-start;
      background-color: #ffffff;
      color: var(--on-surface);
      border: 1px solid var(--outline-variant);
      border-bottom-left-radius: 4px;
      box-shadow: var(--shadow-xs);
    }
    .genai-msg-meta {
      font-family: var(--font-label);
      font-size: 0.66rem;
      opacity: 0.7;
      margin-bottom: 0.2rem;
      display: block;
    }
    .genai-msg-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.35rem;
      margin-top: 0.55rem;
      padding-top: 0.45rem;
      border-top: 1px dashed var(--outline-variant);
    }
    .genai-quick-bar {
      padding: 0.45rem 0.75rem;
      background-color: #ffffff;
      border-top: var(--rule);
      display: flex;
      gap: 0.35rem;
      overflow-x: auto;
      flex-shrink: 0;
    }
    .genai-quick-chip {
      padding: 0.25rem 0.65rem;
      border-radius: var(--rounded-full);
      border: 1px solid var(--primary-border);
      background-color: var(--primary-container);
      color: var(--primary);
      font-size: 0.73rem;
      font-weight: 500;
      white-space: nowrap;
      cursor: pointer;
      transition: all var(--dur-micro) var(--ease-out);
    }
    .genai-quick-chip:hover {
      background-color: var(--primary);
      color: #ffffff;
    }
    .genai-input-bar {
      padding: 0.65rem 0.75rem;
      background-color: #ffffff;
      border-top: var(--rule);
      display: flex;
      gap: 0.45rem;
      align-items: flex-end;
      flex-shrink: 0;
    }
    .genai-input {
      flex: 1;
      min-height: 38px;
      max-height: 110px;
      padding: 0.5rem 0.75rem;
      border: 1px solid var(--outline);
      border-radius: 10px;
      font-size: 0.84rem;
      resize: none;
      line-height: 1.4;
      background-color: var(--surface-container-low);
    }
    .genai-input:focus {
      outline: none;
      border-color: var(--primary);
      background-color: #ffffff;
      box-shadow: var(--focus-ring);
    }

    /* BPMS Auto-Simulation & Per-Stage Chat/Supabase Config */
    .sim-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
      padding: 0.65rem 0.9rem;
      background: linear-gradient(90deg, #eff6ff 0%, #eef2ff 100%);
      border: 1px solid var(--primary-border);
      border-radius: var(--rounded);
    }
    .sim-toolbar.is-running {
      background: linear-gradient(90deg, #ecfdf5 0%, #eff6ff 100%);
      border-color: #6ee7b7;
    }
    .sim-status-dot {
      width: 9px;
      height: 9px;
      border-radius: 9999px;
      background-color: #94a3b8;
      display: inline-block;
      flex-shrink: 0;
    }
    .sim-toolbar.is-running .sim-status-dot {
      background-color: #10b981;
      box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.25);
    }
    .stage-node.is-sim-active {
      border-color: #10b981;
      box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.22);
      background-color: #ecfdf5;
    }
    .stage-sb-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.25rem;
      margin-top: 0.2rem;
      padding: 0.1rem 0.45rem;
      border-radius: var(--rounded-full);
      background-color: rgba(37, 99, 235, 0.08);
      color: var(--primary);
      font-family: var(--font-label);
      font-size: 0.67rem;
      font-weight: 600;
      width: fit-content;
      max-width: 100%;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .stage-chat-config-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: var(--space-sm);
    }
    .stage-chat-config-card {
      background-color: var(--surface-card);
      border: var(--rule);
      border-radius: var(--rounded-sm);
      padding: 0.7rem 0.8rem;
      display: flex;
      flex-direction: column;
      gap: 0.45rem;
    }
    .genai-stage-tabs {
      display: flex;
      gap: 0.3rem;
      padding: 0.45rem 0.65rem;
      background-color: #f1f5f9;
      border-bottom: var(--rule);
      overflow-x: auto;
      flex-shrink: 0;
    }
    .genai-stage-tab {
      display: inline-flex;
      align-items: center;
      gap: 0.3rem;
      padding: 0.25rem 0.6rem;
      border-radius: var(--rounded-full);
      border: 1px solid var(--outline-variant);
      background-color: #ffffff;
      color: var(--on-surface-variant);
      font-size: 0.72rem;
      font-weight: 600;
      white-space: nowrap;
      cursor: pointer;
      transition: all var(--dur-micro) var(--ease-out);
    }
    .genai-stage-tab:hover {
      border-color: var(--primary-border);
      color: var(--primary);
    }
    .genai-stage-tab.is-active {
      background: linear-gradient(135deg, #2563eb 0%, #4f46e5 100%);
      color: #ffffff;
      border-color: transparent;
      box-shadow: 0 2px 6px rgba(37, 99, 235, 0.25);
    }
    .genai-table-bar {
      display: flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.4rem 0.65rem;
      background-color: #ffffff;
      border-bottom: var(--rule);
      font-size: 0.72rem;
      flex-shrink: 0;
    }
    .genai-table-input {
      flex: 1;
      min-width: 0;
      padding: 0.22rem 0.5rem;
      border: 1px solid var(--outline);
      border-radius: 6px;
      font-family: var(--font-label);
      font-size: 0.72rem;
      background-color: var(--surface-container-low);
      color: var(--on-surface);
    }
    .genai-table-input:focus {
      outline: none;
      border-color: var(--primary);
      background-color: #ffffff;
    }

    /* React CDN: WebGPU x DuckDB-Wasm Inference Studio */
    .infer-studio-card {
      background: linear-gradient(180deg, #ffffff 0%, #f8fafc 100%);
      border: 1px solid var(--primary-border);
      border-radius: var(--rounded-lg);
      box-shadow: var(--shadow-md);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      gap: var(--space-md);
    }
    .infer-engine-strip {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: var(--space-sm);
    }
    .infer-engine-tile {
      background-color: var(--surface-card);
      border: var(--rule);
      border-radius: var(--rounded);
      padding: 0.75rem 0.9rem;
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
    }
    .infer-engine-tile.is-ok {
      border-color: #a7f3d0;
      background-color: #f0fdf4;
    }
    .infer-engine-tile.is-warn {
      border-color: #fde68a;
      background-color: #fffbeb;
    }
    .infer-score-bar-track {
      width: 110px;
      height: 8px;
      background-color: var(--surface-container-high);
      border-radius: 9999px;
      overflow: hidden;
      display: inline-block;
      vertical-align: middle;
      margin-right: 0.45rem;
    }
    .infer-score-bar-fill {
      height: 100%;
      border-radius: 9999px;
      background: linear-gradient(90deg, #2563eb 0%, #4f46e5 100%);
    }
    .infer-score-bar-fill.is-high {
      background: linear-gradient(90deg, #f59e0b 0%, #dc2626 100%);
    }
    .infer-score-bar-fill.is-good {
      background: linear-gradient(90deg, #10b981 0%, #059669 100%);
    }
    .infer-prompt-row {
      display: flex;
      gap: var(--space-sm);
      flex-wrap: wrap;
      align-items: center;
    }
    @media (max-width: 860px) {
      .infer-engine-strip {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 640px) {
      .genai-fab {
        right: 0.85rem;
        bottom: 0.85rem;
      }
      .genai-popup {
        right: 0.75rem;
        bottom: 4.5rem;
        width: calc(100vw - 1.5rem);
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
    }
  </style>
</head>
<body>
  <!-- Portal Global Navigation Bar -->
  <nav class="portal-topbar" aria-label="ポータルナビゲーション">
    <div class="portal-topbar-inner">
      <div class="portal-brand">
        <span class="portal-brand-mark" aria-hidden="true">
          <i data-lucide="layers" width="18" height="18"></i>
        </span>
        <div class="portal-brand-text">
          <span class="portal-brand-title">PoC Workbench Portal</span>
          <span class="portal-brand-sub">React + DuckDB-Wasm / Single-HTML Studio</span>
        </div>
      </div>
      <div class="masthead-actions">
        <button type="button" id="topbar-infer-pill" class="sb-status-pill is-connected" onclick="scrollToInferenceStudio()" title="React + WebGPU + DuckDB 推論スタジオへ移動">
          <span class="sb-status-dot" aria-hidden="true"></span>
          <span id="topbar-infer-text">React 18 · WebGPU · DuckDB</span>
        </button>
        <button type="button" id="topbar-sb-pill" class="sb-status-pill" onclick="scrollToSupabasePanel()" title="Supabase 同期パネルへ移動">
          <span class="sb-status-dot" aria-hidden="true"></span>
          <span id="topbar-sb-text">Supabase: 未接続</span>
        </button>
        <button type="button" id="btn-reset-data" class="btn btn-danger-ghost btn-compact" onclick="handleResetClick(this)">
          <i data-lucide="rotate-ccw" width="15" height="15" aria-hidden="true"></i>
          <span>初期データへ戻す</span>
        </button>
        <button type="button" id="btn-download-template" class="btn btn-primary btn-compact" onclick="downloadPortalTemplate()">
          <i data-lucide="download" width="15" height="15" aria-hidden="true"></i>
          <span>ひな形HTMLを書き出す</span>
        </button>
      </div>
    </div>
  </nav>

  <main class="page-grid">
    <!-- 1. Masthead & Case Preset Switcher -->
    <header class="masthead">
      <div class="masthead-top">
        <div class="masthead-meta">
          <span class="portal-pill">
            <i data-lucide="sparkles" width="13" height="13" aria-hidden="true"></i>
            <span>PORTAL SINGLE-HTML POC TEMPLATE</span>
          </span>
          <h1 class="headline-display"><strong>React + DuckDB-Wasm</strong> 案件提案・PoC試作用 1HTMLひな形</h1>
          <p class="helper-text">
            ビルド環境・サーバー不要の単一HTML構成で、案件ごとのDBテーブル・入力フォーム・SQL集計・BPMS状態遷移を即座に差し替えて検証し、ポータル設置用の最小ひな形コードとして書き出せます。
          </p>
        </div>
      </div>

      <div class="preset-strip" role="group" aria-label="案件テンプレート切替">
        <span class="mono-label preset-strip-label">案件プリセット:</span>
        <button type="button" id="preset-btn-bpms_quote" class="preset-btn is-active" onclick="switchPreset('bpms_quote')">
          案件受付・見積・承認 (標準BPMS)
        </button>
        <button type="button" id="preset-btn-reuse_ec" class="preset-btn" onclick="switchPreset('reuse_ec')">
          ブランド買取・ささげ・出品 (2層SKU)
        </button>
        <button type="button" id="preset-btn-gss_tasks" class="preset-btn" onclick="switchPreset('gss_tasks')">
          GSS台帳 × 業務タスク (1タスク=1GSS)
        </button>
      </div>

      <div id="global-notice" class="notice-strip" role="status" aria-live="polite">
        <span id="global-notice-text">プリセットを読み込みました。フォーム登録・BPMS遷移・SQL検索をその場で試せます。</span>
        <span id="persist-badge" class="mono-label">STATE READY</span>
      </div>
    </header>

    <!-- 2. Headline Metrics -->
    <section aria-label="稼働サマリー">
      <div class="kpi-grid">
        <div class="kpi-tile is-lead">
          <div class="kpi-tile-head">
            <span class="mono-label">総レコード数</span>
            <span class="kpi-icon is-blue" aria-hidden="true"><i data-lucide="database" width="16" height="16"></i></span>
          </div>
          <div id="kpi-total-rows" class="kpi-value">0</div>
          <span id="kpi-table-name" class="helper-text">table: —</span>
        </div>
        <div class="kpi-tile">
          <div class="kpi-tile-head">
            <span class="mono-label">進行中・対応待ち</span>
            <span class="kpi-icon is-amber" aria-hidden="true"><i data-lucide="clock" width="16" height="16"></i></span>
          </div>
          <div id="kpi-active-rows" class="kpi-value">0</div>
          <span class="helper-text">最終ステージ未満の件数</span>
        </div>
        <div class="kpi-tile">
          <div class="kpi-tile-head">
            <span class="mono-label">BPMS 完了率</span>
            <span class="kpi-icon is-green" aria-hidden="true"><i data-lucide="check-circle-2" width="16" height="16"></i></span>
          </div>
          <div id="kpi-completion-rate" class="kpi-value">0%</div>
          <span class="helper-text">完了ステージ到達割合</span>
        </div>
        <div class="kpi-tile">
          <div class="kpi-tile-head">
            <span class="mono-label">最終SQL実行時間</span>
            <span class="kpi-icon is-indigo" aria-hidden="true"><i data-lucide="zap" width="16" height="16"></i></span>
          </div>
          <div id="kpi-sql-time" class="kpi-value">0.0 ms</div>
          <span class="helper-text">サーバー通信 0回（ローカル実行）</span>
        </div>
      </div>
    </section>

    <!-- 2.2 React 18 CDN: WebGPU + DuckDB-Wasm Local Inference Studio -->
    <section id="react-inference-root" aria-label="WebGPU と DuckDB-Wasm ローカル推論スタジオ"></section>

    <!-- 2.5 Supabase Cloud Sync & Realtime Hub -->
    <section id="supabase-sync-panel" class="layer" aria-label="Supabase クラウド同期パネル">
      <div class="section-head">
        <div>
          <h2 class="section-title">Supabase クラウド同期 ＆ Realtime ライブ連携</h2>
          <p class="helper-text">
            ローカル検証データをそのまま Supabase（PostgreSQL / PostgREST）へ双方向同期。Realtime を ON にすると外部からの更新も即時テーブル・KPI・BPMNバッジへ反映されます。
          </p>
        </div>
        <div style="display: flex; align-items: center; gap: 0.5rem; flex-wrap: wrap;">
          <span id="sb-last-sync" class="mono-label">LAST SYNC: —</span>
          <button type="button" class="btn btn-ghost btn-compact" onclick="toggleSupabaseDdlPanel()">
            <i data-lucide="file-code-2" width="14" height="14" aria-hidden="true"></i>
            <span>DDL SQL表示</span>
          </button>
        </div>
      </div>

      <div style="display: flex; flex-direction: column; gap: var(--space-md); margin-top: var(--space-md);">
        <div class="sb-config-grid">
          <div class="field-group">
            <label class="field-label" for="sb-url-input">
              <span>Supabase Project URL</span>
              <span class="mono-label">HTTPS</span>
            </label>
            <input type="url" id="sb-url-input" class="field-input" placeholder="https://your-project.supabase.co" onchange="saveSupabaseSettings()">
          </div>
          <div class="field-group">
            <label class="field-label" for="sb-key-input">
              <span>API Key (anon / service_role)</span>
              <button type="button" style="background: none; border: none; color: var(--primary); font-size: 0.72rem; cursor: pointer; padding: 0;" onclick="toggleSbKeyVisibility()">表示切替</button>
            </label>
            <input type="password" id="sb-key-input" class="field-input" placeholder="eyJhbGciOi..." onchange="saveSupabaseSettings()">
          </div>
          <div class="field-group">
            <label class="field-label" for="sb-table-input">
              <span>同期先テーブル名</span>
              <button type="button" style="background: none; border: none; color: var(--primary); font-size: 0.72rem; cursor: pointer; padding: 0;" onclick="scanSupabaseTables()">一覧スキャン</button>
            </label>
            <div style="display: flex; gap: 0.4rem;">
              <input type="text" id="sb-table-input" class="field-input" list="sb-table-datalist" placeholder="bpms_cases" onchange="saveSupabaseSettings()">
              <datalist id="sb-table-datalist"></datalist>
            </div>
          </div>
        </div>

        <div class="sb-toggle-row">
          <div style="display: flex; flex-wrap: wrap; gap: var(--space-md); align-items: center;">
            <label class="sb-switch-label">
              <input type="checkbox" id="sb-auto-push" onchange="saveSupabaseSettings()">
              <span>登録・遷移・削除を自動で Supabase へ反映 (Auto-Push)</span>
            </label>
            <label class="sb-switch-label">
              <input type="checkbox" id="sb-realtime-toggle" onchange="toggleSupabaseRealtime()">
              <span>Realtime ライブ購読 (他画面の更新を即時反映)</span>
            </label>
          </div>

          <div class="masthead-actions">
            <button type="button" id="btn-sb-test" class="btn btn-ghost btn-compact" onclick="testSupabaseConnection()">
              <i data-lucide="plug-zap" width="14" height="14" aria-hidden="true"></i>
              <span>接続テスト</span>
            </button>
            <button type="button" id="btn-sb-pull" class="btn btn-secondary btn-compact" onclick="pullFromSupabase()">
              <i data-lucide="cloud-download" width="14" height="14" aria-hidden="true"></i>
              <span>Supabaseから読込 (PULL)</span>
            </button>
            <button type="button" id="btn-sb-push" class="btn btn-primary btn-compact" onclick="pushToSupabase()">
              <i data-lucide="cloud-upload" width="14" height="14" aria-hidden="true"></i>
              <span>Supabaseへ同期保存 (PUSH)</span>
            </button>
          </div>
        </div>

        <!-- Auto-generated PostgreSQL DDL for current APP_CONFIG -->
        <div id="sb-ddl-box" class="layer-nested is-hidden" style="display: flex; flex-direction: column; gap: var(--space-sm);">
          <div style="display: flex; justify-content: space-between; align-items: center; gap: var(--space-sm); flex-wrap: wrap;">
            <span class="helper-text">
              現在の案件定義（<strong>APP_CONFIG</strong>）に対応する Supabase テーブル作成用 SQL です。Supabase SQL Editor に貼り付けて実行すると即同期できます。
            </span>
            <button type="button" class="btn btn-secondary btn-compact" onclick="copySupabaseDdl()">
              <i data-lucide="copy" width="14" height="14" aria-hidden="true"></i>
              <span>DDL SQLをコピー</span>
            </button>
          </div>
          <pre id="sb-ddl-preview" class="code-panel" style="max-height: 220px;"></pre>
        </div>
      </div>
    </section>

    <!-- 3. BPMS State Machine & Validation Gate -->
    <section class="bpms-section" aria-label="BPMSステータス遷移シミュレーター">
      <div class="section-head">
        <div>
          <h2 class="section-title">BPMS ステータス遷移 ＆ 前段ミス検知ゲート</h2>
          <p id="bpms-subtitle" class="helper-text">ステージをクリックして絞り込み、下の台帳行を選択すると状態遷移を実行できます。</p>
        </div>
        <div class="masthead-actions">
          <button type="button" id="btn-toggle-stage-sb-config" class="btn btn-secondary btn-compact" onclick="toggleStageChatConfigPanel()">
            <i data-lucide="sliders-horizontal" width="14" height="14" aria-hidden="true"></i>
            <span>ステージ別チャット/SB設定</span>
          </button>
          <button type="button" id="btn-clear-stage-filter" class="btn btn-ghost btn-compact" onclick="filterByStage('')">
            全ステージ表示
          </button>
        </div>
      </div>

      <!-- BPMS Auto-Simulation Control Bar -->
      <div id="bpms-sim-toolbar" class="sim-toolbar">
        <div style="display: flex; align-items: center; gap: 0.6rem; flex-wrap: wrap;">
          <span class="sim-status-dot" aria-hidden="true"></span>
          <strong style="font-size: 0.84rem; color: var(--on-surface);">BPMS 自動シミュレーション</strong>
          <span id="bpms-sim-status-text" class="helper-text">待機中（再生するとステージ遷移に合わせて右下チャットが自動切替します）</span>
        </div>
        <div style="display: flex; align-items: center; gap: 0.5rem; flex-wrap: wrap;">
          <label class="sb-switch-label" style="font-size: 0.76rem;">
            <input type="checkbox" id="sim-auto-chat-switch" checked>
            <span>チャット自動切替</span>
          </label>
          <label class="sb-switch-label" style="font-size: 0.76rem;">
            <input type="checkbox" id="sim-auto-fix-gate" checked>
            <span>不備を自動補完して進行</span>
          </label>
          <select id="sim-speed-select" class="field-select" style="width: auto; min-height: 32px; padding: 0.2rem 1.8rem 0.2rem 0.6rem; font-size: 0.76rem;" aria-label="シミュレーション速度">
            <option value="1500">1.5秒 / 工程</option>
            <option value="2500" selected>2.5秒 / 工程</option>
            <option value="4000">4.0秒 / 工程</option>
          </select>
          <button type="button" id="btn-bpms-sim-toggle" class="btn btn-primary btn-compact" onclick="toggleBpmsSimulation()">
            <i data-lucide="play" width="14" height="14" aria-hidden="true"></i>
            <span>自動シミュ開始</span>
          </button>
        </div>
      </div>

      <!-- Per-Stage Agent & Supabase Table Config Panel -->
      <div id="stage-chat-config-panel" class="layer-nested is-hidden" style="display: flex; flex-direction: column; gap: var(--space-sm);">
        <div style="display: flex; justify-content: space-between; align-items: center; gap: var(--space-sm); flex-wrap: wrap;">
          <span class="helper-text">
            各 BPMS ステージごとに<strong>担当チャットエージェント名</strong>と<strong>同期先 Supabase テーブル名</strong>を個別に設定できます（1ステージ＝1テーブル連携）。
          </span>
          <button type="button" class="btn btn-ghost btn-compact" onclick="resetStageChatDefaults()">
            <i data-lucide="rotate-ccw" width="13" height="13" aria-hidden="true"></i>
            <span>既定テーブルに戻す</span>
          </button>
        </div>
        <div id="stage-chat-config-grid" class="stage-chat-config-grid"></div>
      </div>

      <div id="stage-track" class="stage-track"></div>

      <div id="inspector-bar" class="inspector-bar">
        <div class="inspector-info">
          <div style="display: flex; align-items: center; gap: var(--space-sm); flex-wrap: wrap;">
            <span class="mono-label">SELECTED RECORD</span>
            <span id="inspector-record-id" class="tag">未選択</span>
            <span id="inspector-hop-badge" class="mono-label">hop_count: 0 / 4</span>
          </div>
          <div id="inspector-summary" class="helper-text">下のデータテーブルから行をクリックして選択してください。</div>
          <div id="inspector-gate-msg" class="helper-text"></div>
        </div>
        <div class="inspector-controls">
          <button type="button" id="btn-step-prev" class="btn btn-ghost btn-compact" onclick="stepSelectedRecord(-1)" disabled>
            <i data-lucide="arrow-left" width="14" height="14" aria-hidden="true"></i>
            <span>前工程へ戻す</span>
          </button>
          <button type="button" id="btn-step-next" class="btn btn-primary btn-compact" onclick="stepSelectedRecord(1)" disabled>
            <span>次工程へ進める</span>
            <i data-lucide="arrow-right" width="14" height="14" aria-hidden="true"></i>
          </button>
        </div>
      </div>
    </section>

    <!-- 3.5 Architecture & Process Diagram Studio (BPMN.js + Mermaid) -->
    <section class="layer" aria-label="BPMN.js と Mermaid による設計図ビューア">
      <div class="section-head">
        <div>
          <h2 class="section-title">設計図・業務モデル可視化スタジオ（BPMN.js × Mermaid）</h2>
          <p class="helper-text">
            現在の案件プリセット・テーブル項目・BPMSステージ件数と連動して、BPMN 2.0 業務フローと Mermaid（業務フロー・ER図・クラス図・シーケンス図）を自動生成して可視化します。
          </p>
        </div>
        <span id="diagram-status-badge" class="mono-label">SYNCED</span>
      </div>

      <div style="display: flex; flex-direction: column; gap: var(--space-md); margin-top: var(--space-md);">
        <div class="diagram-toolbar">
          <div class="diagram-tabs" role="tablist" aria-label="図解タイプ切替">
            <button type="button" id="dtab-bpmn" class="diagram-tab-btn is-active" onclick="switchDiagramTab('bpmn')">
              <i data-lucide="git-branch" width="15" height="15" aria-hidden="true"></i>
              <span>業務フロー (BPMN.js)</span>
            </button>
            <button type="button" id="dtab-flow" class="diagram-tab-btn" onclick="switchDiagramTab('flow')">
              <i data-lucide="workflow" width="15" height="15" aria-hidden="true"></i>
              <span>業務フロー (Mermaid)</span>
            </button>
            <button type="button" id="dtab-er" class="diagram-tab-btn" onclick="switchDiagramTab('er')">
              <i data-lucide="database" width="15" height="15" aria-hidden="true"></i>
              <span>ER図</span>
            </button>
            <button type="button" id="dtab-class" class="diagram-tab-btn" onclick="switchDiagramTab('class')">
              <i data-lucide="boxes" width="15" height="15" aria-hidden="true"></i>
              <span>クラス図</span>
            </button>
            <button type="button" id="dtab-sequence" class="diagram-tab-btn" onclick="switchDiagramTab('sequence')">
              <i data-lucide="arrow-left-right" width="15" height="15" aria-hidden="true"></i>
              <span>シーケンス図</span>
            </button>
          </div>

          <div class="masthead-actions">
            <button type="button" id="btn-diagram-fit" class="btn btn-ghost btn-compact" onclick="fitBpmnViewport()">
              <i data-lucide="maximize-2" width="14" height="14" aria-hidden="true"></i>
              <span>全体フィット</span>
            </button>
            <button type="button" id="btn-diagram-toggle-code" class="btn btn-ghost btn-compact is-hidden" onclick="toggleMermaidSourceEditor()">
              <i data-lucide="code-2" width="14" height="14" aria-hidden="true"></i>
              <span>ソース編集</span>
            </button>
            <button type="button" id="btn-diagram-reset-auto" class="btn btn-ghost btn-compact is-hidden" onclick="resetMermaidCustomOverride()">
              <i data-lucide="sparkles" width="14" height="14" aria-hidden="true"></i>
              <span>自動生成に戻す</span>
            </button>
            <button type="button" id="btn-diagram-copy" class="btn btn-secondary btn-compact" onclick="copyCurrentDiagramSource()">
              <i data-lucide="copy" width="14" height="14" aria-hidden="true"></i>
              <span>ソースコピー</span>
            </button>
            <button type="button" id="btn-diagram-export" class="btn btn-secondary btn-compact" onclick="downloadCurrentDiagram()">
              <i data-lucide="download" width="14" height="14" aria-hidden="true"></i>
              <span>図を保存</span>
            </button>
          </div>
        </div>

        <!-- BPMN.js View -->
        <div id="diagram-pane-bpmn">
          <div class="diagram-stage-wrap">
            <div id="bpmn-canvas" class="bpmn-canvas-host"></div>
          </div>
          <p class="helper-text" style="margin-top: 0.5rem;">
            ヒント: マウスドラッグで移動、ホイールで拡大縮小できます。BPMN上の各タスクをクリックすると、下の台帳テーブルがそのステージで絞り込まれます。
          </p>
        </div>

        <!-- Mermaid View (Flow / ER / Class / Sequence) -->
        <div id="diagram-pane-mermaid" class="is-hidden">
          <div id="mermaid-editor-grid" class="diagram-editor-grid">
            <div id="mermaid-code-col" class="is-hidden">
              <textarea id="mermaid-source-input" class="diagram-code-editor" oninput="handleMermaidSourceInput()"></textarea>
            </div>
            <div class="diagram-stage-wrap">
              <div id="mermaid-preview-host" class="mermaid-preview-host"></div>
            </div>
          </div>
          <div id="mermaid-error-msg" class="helper-text" style="margin-top: 0.4rem; color: var(--error);"></div>
        </div>
      </div>
    </section>

    <!-- 4. Main Asymmetric Workbench -->
    <section class="workbench-grid" aria-label="入力・設定・SQL検証ワークベンチ">
      <!-- Left Column: Dynamic Entry Form + APP_CONFIG Customizer -->
      <div class="col-stack">
        <div class="layer">
          <div class="section-head">
            <div>
              <h2 class="section-title">テストデータ入力フォーム</h2>
              <p class="helper-text">選択中案件の項目定義（APP_CONFIG.fields）から自動生成されます。</p>
            </div>
            <span class="mono-label">INSERT INTO</span>
          </div>
          <form id="dynamic-entry-form" class="form-grid" style="margin-top: var(--space-md);" onsubmit="handleInsertRecord(event)">
            <!-- Populated dynamically -->
          </form>
          <div id="form-error-msg" class="helper-text" style="margin-top: var(--space-sm); color: var(--error);"></div>
        </div>

        <div class="layer config-card-wrap">
          <div class="section-head">
            <div>
              <h2 class="section-title">案件仕様の差し替え（APP_CONFIG）</h2>
              <p class="helper-text">テーブル名・BPMSステージ・項目定義を編集して即座に画面を再構築できます。</p>
            </div>
            <span class="mono-label">SCHEMA EDITOR</span>
          </div>
          <div style="display: flex; flex-direction: column; gap: var(--space-md); margin-top: var(--space-md);">
            <div class="config-meta-grid">
              <div class="field-group">
                <label class="field-label" for="cfg-title"><span>案件タイトル</span></label>
                <input type="text" id="cfg-title" class="field-input">
              </div>
              <div class="field-group">
                <label class="field-label" for="cfg-table"><span>DuckDB テーブル名</span></label>
                <input type="text" id="cfg-table" class="field-input">
              </div>
            </div>
            <div class="field-group">
              <label class="field-label" for="cfg-stages"><span>BPMS ステージ順序（カンマ区切り・最大6段階）</span></label>
              <input type="text" id="cfg-stages" class="field-input">
            </div>
            <div class="field-group">
              <label class="field-label" for="cfg-fields-json"><span>入力項目定義（JSON配列: key, label, type, required）</span></label>
              <textarea id="cfg-fields-json" class="field-textarea" rows="5"></textarea>
            </div>
            <div style="display: flex; gap: var(--space-sm); flex-wrap: wrap;">
              <button type="button" id="btn-apply-config" class="btn btn-secondary btn-compact" onclick="applyCustomConfig()">
                <i data-lucide="refresh-cw" width="14" height="14" aria-hidden="true"></i>
                <span>設定を反映して画面を再構築</span>
              </button>
            </div>
            <div id="config-error-msg" class="helper-text" style="color: var(--error);"></div>
          </div>
        </div>
      </div>

      <!-- Right Column: SQL Console + Result Grid + Chart -->
      <div class="col-stack">
        <div class="layer">
          <div class="section-head">
            <div>
              <h2 class="section-title">SQL 検索・集計コンソール</h2>
              <p class="helper-text">Ctrl + Enter で実行。SELECT / WHERE / GROUP BY / ORDER BY / SHOW TABLES に対応。</p>
            </div>
            <span id="sql-result-meta" class="mono-label">0 ROWS</span>
          </div>

          <div style="display: flex; flex-direction: column; gap: var(--space-sm); margin-top: var(--space-md);">
            <div class="sql-presets" id="sql-preset-bar">
              <!-- Populated dynamically -->
            </div>
            <div class="field-group">
              <label class="field-label" for="sql-input"><span>SQL クエリ</span></label>
              <div class="sql-editor-row">
                <textarea id="sql-input" class="sql-textarea" rows="3"></textarea>
                <button type="button" id="btn-run-sql" class="btn btn-primary" onclick="executeCurrentSql()">
                  <i data-lucide="play" width="16" height="16" aria-hidden="true"></i>
                  <span>SQL実行</span>
                </button>
              </div>
            </div>
            <div id="sql-error-msg" class="helper-text" style="color: var(--error);"></div>
          </div>

          <div class="table-wrap" style="margin-top: var(--space-md);">
            <div id="result-table-container"></div>
          </div>
        </div>

        <div class="layer">
          <div class="section-head">
            <div>
              <h2 class="section-title">ステージ別 件数分布</h2>
              <p class="helper-text">BPMSの滞留ポイントをリアルタイムに可視化します。</p>
            </div>
            <span class="mono-label">UNIT: RECORDS</span>
          </div>
          <div class="chart-box" style="margin-top: var(--space-md);">
            <canvas id="stage-chart" aria-label="ステージ別件数チャート"></canvas>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. Portal Exportable Single-HTML Template Output -->
    <section class="layer" aria-label="ポータル設置用 単一HTMLコード生成">
      <div class="section-head">
        <div>
          <h2 class="section-title">ポータル設置用 最小1HTMLひな形コード（esm.sh React + DuckDB-Wasm 構成）</h2>
          <p class="helper-text">
            現在の案件仕様（テーブル定義・サンプルデータ・入力項目・BPMS遷移）をそのまま埋め込んだ、ビルド不要の単一HTMLテンプレートを生成します。
          </p>
        </div>
        <div class="masthead-actions">
          <button type="button" id="btn-copy-template" class="btn btn-secondary btn-compact" onclick="copyPortalTemplate()">
            <i data-lucide="copy" width="14" height="14" aria-hidden="true"></i>
            <span>コードをコピー</span>
          </button>
        </div>
      </div>

      <div style="display: flex; flex-direction: column; gap: var(--space-sm); margin-top: var(--space-md);">
        <div class="layer-nested" style="display: flex; flex-wrap: wrap; gap: var(--space-md); align-items: flex-end;">
          <div class="field-group" style="flex: 1 1 260px;">
            <label class="field-label" for="export-cdn-host">
              <span>ポータル配信用 ESM CDN ホスト指定（例: esm.sh）</span>
            </label>
            <input type="text" id="export-cdn-host" class="field-input" value="esm.sh" oninput="renderPortalTemplatePreview()">
          </div>
          <p class="helper-text" style="flex: 2 1 320px;">
            外部ポータルや Google サイト / GAS へ設置する際は、生成コード内の importmap 先頭へ <strong>esm.sh</strong> などのHTTPSオリジンを指定するだけで即座に React 19 + DuckDB-Wasm がブラウザ単体で起動します。
          </p>
        </div>
        <pre id="template-code-preview" class="code-panel"></pre>
      </div>
    </section>
  </main>

  <!-- Floating GenAI Popup Chat (Bottom-Right) -->
  <button type="button" id="genai-fab-btn" class="genai-fab" onclick="toggleGenAiChat()" aria-label="GenAI チャットを開く">
    <span class="genai-fab-badge" aria-hidden="true"></span>
    <i data-lucide="sparkles" width="17" height="17" aria-hidden="true"></i>
    <span>Gemi AIチャット</span>
  </button>

  <aside id="genai-popup-window" class="genai-popup is-hidden" role="dialog" aria-label="GenAI ポップアップチャット">
    <div class="genai-header">
      <div class="genai-header-title">
        <span class="genai-avatar" aria-hidden="true">
          <i data-lucide="bot" width="17" height="17"></i>
        </span>
        <div style="display: flex; flex-direction: column; line-height: 1.2; min-width: 0;">
          <strong style="font-size: 0.88rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis;">Gemi AI アシスタント</strong>
          <span id="genai-model-label" style="font-size: 0.68rem; opacity: 0.85; font-family: var(--font-label);">gemini-3-flash-preview / LIVE CONTEXT</span>
        </div>
      </div>
      <div class="genai-header-actions">
        <button type="button" class="genai-icon-btn" onclick="toggleGenAiSettings()" title="APIキー・Supabaseログ設定">
          <i data-lucide="settings" width="15" height="15" aria-hidden="true"></i>
        </button>
        <button type="button" class="genai-icon-btn" onclick="clearGenAiChat()" title="会話履歴をクリア">
          <i data-lucide="trash-2" width="15" height="15" aria-hidden="true"></i>
        </button>
        <button type="button" class="genai-icon-btn" onclick="toggleGenAiChat(false)" title="閉じる">
          <i data-lucide="x" width="16" height="16" aria-hidden="true"></i>
        </button>
      </div>
    </div>

    <div id="genai-settings-drawer" class="genai-settings-drawer is-hidden">
      <div class="field-group">
        <label class="field-label" for="genai-apikey-input">
          <span>Gemini API Key（Canvas内は空欄のままで自動連携）</span>
        </label>
        <input type="password" id="genai-apikey-input" class="field-input" style="min-height: 34px; padding: 0.35rem 0.6rem;" placeholder="空欄でOK（外部設置時のみ入力）" onchange="saveGenAiSettings()">
      </div>
      <label class="sb-switch-label" style="font-size: 0.76rem;">
        <input type="checkbox" id="genai-sb-log-toggle" onchange="saveGenAiSettings()">
        <span>会話・バトンログを各ステージ設定の Supabase テーブルへ自動送信</span>
      </label>
    </div>

    <!-- Per-Stage Chat Channel Switcher & Supabase Table Bar -->
    <div id="genai-stage-tabs" class="genai-stage-tabs" role="tablist" aria-label="BPMSステージ別チャット切替"></div>
    <div class="genai-table-bar">
      <span class="mono-label" style="color: var(--primary); flex-shrink: 0;">SB TABLE:</span>
      <input type="text" id="genai-active-sb-table" class="genai-table-input" list="sb-table-datalist" placeholder="gemiA_chat" onchange="updateActiveChatSupabaseTable(this.value)" aria-label="現在ステージのSupabaseテーブル名">
      <button type="button" class="btn btn-ghost btn-compact" style="min-height: 26px; padding: 0.15rem 0.5rem; font-size: 0.7rem;" onclick="pullActiveStageChatFromSupabase()" title="このステージのSupabaseテーブルからログを受信">
        PULL
      </button>
    </div>

    <div id="genai-messages" class="genai-messages"></div>

    <div class="genai-quick-bar" aria-label="クイック質問">
      <button type="button" class="genai-quick-chip" onclick="sendGenAiQuickPrompt('現在のテーブルデータとBPMS滞留状況をわかりやすく要約して')">進捗・滞留を要約</button>
      <button type="button" class="genai-quick-chip" onclick="sendGenAiQuickPrompt('現在のテーブル構成に合う便利な集計SQLクエリを1つ提案して（sqlコードブロック付きで）')">集計SQLを提案</button>
      <button type="button" class="genai-quick-chip" onclick="sendGenAiQuickPrompt('現在の案件に合うMermaidのシーケンス図を提案して（mermaidコードブロック付きで）')">Mermaid図を作成</button>
      <button type="button" class="genai-quick-chip" onclick="sendGenAiQuickPrompt('前段ミス検知ゲートに引っかかりそうな未設定レコードをチェックして')">不備チェック</button>
    </div>

    <form class="genai-input-bar" onsubmit="handleGenAiSubmit(event)">
      <textarea id="genai-input" class="genai-input" rows="1" placeholder="Gemi に質問・SQL作成・図解相談... (Enterで送信)" onkeydown="handleGenAiKeydown(event)"></textarea>
      <button type="submit" id="genai-send-btn" class="btn btn-primary btn-compact" style="min-height: 38px; padding: 0.4rem 0.85rem;">
        <i data-lucide="send" width="14" height="14" aria-hidden="true"></i>
      </button>
    </form>
  </aside>

  <api-shim></api-shim>
  <script>
    const PRESETS = {
      bpms_quote: {
        id: `bpms_quote`,
        title: `案件受付・見積・承認 PoC`,
        tableName: `bpms_cases`,
        stages: [`受付`, `確認`, `承認`, `完了`],
        gateRule: {
          stageIndex: 1,
          requiredKeys: [`amount`, `notes`],
          message: `承認工程へ進むには「見積金額 (> 0)」と「補足URL/メモ」の入力が必要です（前段ミス検知）。`
        },
        fields: [
          { key: `case_code`, label: `案件ID`, type: `text`, required: true, placeholder: `CASE-105` },
          { key: `client_name`, label: `顧客名`, type: `text`, required: true, placeholder: `株式会社サンプル` },
          { key: `title`, label: `案件名`, type: `text`, required: true, placeholder: `ポータル1HTML化提案` },
          { key: `amount`, label: `見積金額 (円)`, type: `number`, required: false, placeholder: `450000` },
          { key: `owner`, label: `担当者`, type: `select`, required: true, options: [`Gemi`, `営業A`, `PM`, `CS`] },
          { key: `notes`, label: `補足URL・メモ`, type: `text`, required: false, placeholder: `sheets://task_case_105` }
        ],
        sampleRows: [
          { id: 1, case_code: `CASE-101`, client_name: `アオバ商事`, title: `受注台帳DuckDB集計PoC`, amount: 480000, owner: `Gemi`, notes: `sheets://case_101`, stage: `確認`, hop_count: 1 },
          { id: 2, case_code: `CASE-102`, client_name: `ミナト工機`, title: `保守点検BPMSフロー整理`, amount: 720000, owner: `PM`, notes: `sheets://case_102`, stage: `承認`, hop_count: 2 },
          { id: 3, case_code: `CASE-103`, client_name: `コトブキ物流`, title: `CSV日次取込ダッシュボード`, amount: 350000, owner: `営業A`, notes: ``, stage: `受付`, hop_count: 0 },
          { id: 4, case_code: `CASE-104`, client_name: `サクラ堂`, title: `在庫引当シミュレーター`, amount: 600000, owner: `Gemi`, notes: `sheets://case_104`, stage: `完了`, hop_count: 3 }
        ]
      },
      reuse_ec: {
        id: `reuse_ec`,
        title: `ブランド買取・ささげ・出品 (2層SKU)`,
        tableName: `t_item_sku`,
        stages: [`買取受付`, `ささげ中`, `出品中`, `売約ロック`],
        gateRule: {
          stageIndex: 1,
          requiredKeys: [`price`, `rank`],
          message: `出品工程へ進むには「販売価格 (> 0)」と「状態ランク」が必須です（二重出品・価格漏れ防止）。`
        },
        fields: [
          { key: `sku_id`, label: `個体SKU`, type: `text`, required: true, placeholder: `SKU-9005` },
          { key: `catalog_code`, label: `型番カタログ`, type: `text`, required: true, placeholder: `126500LN` },
          { key: `brand`, label: `ブランド`, type: `select`, required: true, options: [`ROLEX`, `HERMES`, `LOUIS VUITTON`, `CARTIER`] },
          { key: `rank`, label: `状態ランク`, type: `select`, required: true, options: [`S`, `A`, `AB`, `B`] },
          { key: `price`, label: `販売価格 (円)`, type: `number`, required: false, placeholder: `1850000` },
          { key: `store`, label: `取扱店舗`, type: `select`, required: true, options: [`銀座本店`, `新宿店`, `EC倉庫`] }
        ],
        sampleRows: [
          { id: 1, sku_id: `SKU-9001`, catalog_code: `126500LN`, brand: `ROLEX`, rank: `S`, price: 4280000, store: `銀座本店`, stage: `出品中`, hop_count: 2 },
          { id: 2, sku_id: `SKU-9002`, catalog_code: `126500LN`, brand: `ROLEX`, rank: `A`, price: 3980000, store: `新宿店`, stage: `売約ロック`, hop_count: 3 },
          { id: 3, sku_id: `SKU-9003`, catalog_code: `BIRKIN-30`, brand: `HERMES`, rank: `AB`, price: 0, store: `EC倉庫`, stage: `ささげ中`, hop_count: 1 },
          { id: 4, sku_id: `SKU-9004`, catalog_code: `M46373`, brand: `LOUIS VUITTON`, rank: `A`, price: 342000, store: `銀座本店`, stage: `買取受付`, hop_count: 0 }
        ]
      },
      gss_tasks: {
        id: `gss_tasks`,
        title: `GSS台帳 × 業務タスク (1タスク=1GSS)`,
        tableName: `gss_rows`,
        stages: [`未着手`, `作業中`, `レビュー待ち`, `完了`],
        gateRule: {
          stageIndex: 1,
          requiredKeys: [`sheet_tab`, `est_min`],
          message: `レビュー待ちへ進めるには「対象シート名」と「想定工数 (> 0)」が必要です。`
        },
        fields: [
          { key: `task_id`, label: `タスクID`, type: `text`, required: true, placeholder: `TSK-05` },
          { key: `task_name`, label: `業務名`, type: `text`, required: true, placeholder: `月次請求CSV取込` },
          { key: `sheet_tab`, label: `対象シート名`, type: `text`, required: true, placeholder: `01_受付データ` },
          { key: `owner`, label: `実行エージェント`, type: `select`, required: true, options: [`Gemi`, `DuckDB`, `GAS`, `n8n`] },
          { key: `priority`, label: `優先度`, type: `select`, required: true, options: [`高`, `中`, `低`] },
          { key: `est_min`, label: `想定工数 (分)`, type: `number`, required: false, placeholder: `30` }
        ],
        sampleRows: [
          { id: 1, task_id: `TSK-01`, task_name: `見積シート自動転記`, sheet_tab: `01_見積台帳`, owner: `GAS`, priority: `高`, est_min: 25, stage: `作業中`, hop_count: 1 },
          { id: 2, task_id: `TSK-02`, task_name: `週次KPI集計チェック`, sheet_tab: `02_KPIサマリ`, owner: `DuckDB`, priority: `中`, est_min: 15, stage: `完了`, hop_count: 3 },
          { id: 3, task_id: `TSK-03`, task_name: `問い合わせ台帳クレンジング`, sheet_tab: `03_顧客窓口`, owner: `Gemi`, priority: `高`, est_min: 40, stage: `未着手`, hop_count: 0 },
          { id: 4, task_id: `TSK-04`, task_name: `Webhook非同期リレー検証`, sheet_tab: ``, owner: `n8n`, priority: `中`, est_min: 20, stage: `作業中`, hop_count: 1 }
        ]
      }
    };

    const APP_STATE = {
      presetId: `bpms_quote`,
      config: null,
      rows: [],
      selectedRowId: null,
      stageFilter: ``,
      lastSql: ``,
      lastSqlTimeMs: 0,
      lastSqlResult: null,
      chartInstance: null,
      activeDiagramTab: `bpmn`,
      showMermaidEditor: false,
      customMermaidOverrides: {},
      bpmnViewer: null,
      lastBpmnXml: ``,
      lastMermaidCode: ``,
      supabase: {
        url: ``,
        key: ``,
        tableName: ``,
        autoPush: false,
        realtime: false,
        connected: false,
        lastSyncAt: ``,
        remoteTables: [],
        client: null,
        channel: null
      },
      genai: {
        isOpen: false,
        isBusy: false,
        apiKey: ``,
        logToSupabase: false,
        activeStage: ``,
        stageConfigs: {},
        stageMessages: {},
        messages: []
      },
      simulation: {
        running: false,
        timerId: null,
        activeRecordId: null,
        activeStage: ``
      }
    };

    const SB_STORAGE_KEY = `poc_portal_supabase_cfg_v1`;
    const GENAI_STORAGE_KEY = `poc_portal_genai_cfg_v1`;
    const STAGE_CHAT_STORAGE_KEY = `poc_portal_stage_chats_v1`;

    function cloneObj(obj) {
      return JSON.parse(JSON.stringify(obj));
    }

    function escapeHtml(val) {
      return String(val ?? ``)
        .replace(/&/g, `&amp;`)
        .replace(/</g, `&lt;`)
        .replace(/>/g, `&gt;`)
        .replace(/"/g, `&quot;`);
    }

    function escapeXml(val) {
      return String(val ?? ``)
        .replace(/&/g, `&amp;`)
        .replace(/</g, `&lt;`)
        .replace(/>/g, `&gt;`)
        .replace(/"/g, `&quot;`)
        .replace(/'/g, `&apos;`);
    }

    function setNotice(message, tone = `info`) {
      const box = document.getElementById(`global-notice`);
      const textEl = document.getElementById(`global-notice-text`);
      if (textEl) textEl.textContent = message;
      if (box) {
        box.className = `notice-strip`;
        if (tone === `success`) box.classList.add(`is-success`);
        if (tone === `warning`) box.classList.add(`is-warning`);
        if (tone === `error`) box.classList.add(`is-error`);
      }
    }

    function setPersistBadge(label) {
      const el = document.getElementById(`persist-badge`);
      if (el) el.textContent = label;
    }

    async function persistState() {
      if (!window.notebookAppApi || typeof window.notebookAppApi.setAppState !== `function`) return;
      try {
        setPersistBadge(`SAVING...`);
        await window.notebookAppApi.setAppState({
          presetId: APP_STATE.presetId,
          config: APP_STATE.config,
          rows: APP_STATE.rows,
          selectedRowId: APP_STATE.selectedRowId,
          stageFilter: APP_STATE.stageFilter,
          lastSql: APP_STATE.lastSql
        });
        setPersistBadge(`SAVED`);
      } catch (err) {
        setPersistBadge(`SAVE ERR`);
      }
    }

    function buildDefaultSql(tableName) {
      return `SELECT * FROM ${tableName} ORDER BY id DESC LIMIT 50;`;
    }

    function loadPresetData(presetKey) {
      const src = PRESETS[presetKey] || PRESETS.bpms_quote;
      APP_STATE.presetId = src.id;
      APP_STATE.config = cloneObj({
        id: src.id,
        title: src.title,
        tableName: src.tableName,
        stages: src.stages,
        gateRule: src.gateRule,
        fields: src.fields
      });
      APP_STATE.rows = cloneObj(src.sampleRows);
      APP_STATE.selectedRowId = APP_STATE.rows.length > 0 ? APP_STATE.rows[0].id : null;
      APP_STATE.stageFilter = ``;
      APP_STATE.lastSql = buildDefaultSql(src.tableName);
    }

    function renderAll() {
      renderPresetButtons();
      renderKpis();
      ensureStageChatConfigs();
      renderBpmsPipeline();
      renderStageChatConfigPanel();
      renderGenAiStageBar();
      renderEntryForm();
      renderConfigEditor();
      renderSqlPresets();
      const sqlBox = document.getElementById(`sql-input`);
      if (sqlBox && !sqlBox.value.trim()) {
        sqlBox.value = APP_STATE.lastSql || buildDefaultSql(APP_STATE.config.tableName);
      }
      executeCurrentSql(true);
      renderStageChart();
      renderPortalTemplatePreview();
      renderActiveDiagram();
      renderSupabaseDdlPreview();
      updateSupabaseUi();
      if (typeof window.__notifyReactInferenceStudio === `function`) {
        window.__notifyReactInferenceStudio();
      }
      if (window.lucide && typeof window.lucide.createIcons === `function`) {
        window.lucide.createIcons();
      }
    }

    function scrollToInferenceStudio() {
      const el = document.getElementById(`react-inference-root`);
      if (el) el.scrollIntoView({ behavior: `smooth`, block: `start` });
    }

    /* =====================================================================
       WebGPU (WGSL Compute Shader) + Real DuckDB-Wasm + React 18 CDN Studio
       ===================================================================== */
    const LOCAL_INFERENCE_RUNTIME = {
      webgpu: {
        supported: typeof navigator !== `undefined` && Boolean(navigator.gpu),
        ready: false,
        adapterName: `未検出`,
        device: null,
        error: ``
      },
      duckdb: {
        status: `standby`,
        db: null,
        conn: null,
        syncedTable: ``,
        error: ``
      }
    };

    async function initWebGpuRuntime() {
      if (LOCAL_INFERENCE_RUNTIME.webgpu.device) return LOCAL_INFERENCE_RUNTIME.webgpu;
      if (!navigator.gpu) {
        LOCAL_INFERENCE_RUNTIME.webgpu.supported = false;
        LOCAL_INFERENCE_RUNTIME.webgpu.adapterName = `非対応（CPU SIMDフォールバック）`;
        return LOCAL_INFERENCE_RUNTIME.webgpu;
      }
      try {
        const adapter = await navigator.gpu.requestAdapter({ powerPreference: `high-performance` });
        if (!adapter) {
          LOCAL_INFERENCE_RUNTIME.webgpu.supported = false;
          LOCAL_INFERENCE_RUNTIME.webgpu.adapterName = `アダプタ取得不可（CPUフォールバック）`;
          return LOCAL_INFERENCE_RUNTIME.webgpu;
        }
        const device = await adapter.requestDevice();
        const info = adapter.info || (typeof adapter.requestAdapterInfo === `function` ? await adapter.requestAdapterInfo() : {});
        const label = [info.vendor, info.architecture, info.description].filter(Boolean).join(` / `) || `WebGPU Hardware Adapter`;
        LOCAL_INFERENCE_RUNTIME.webgpu.supported = true;
        LOCAL_INFERENCE_RUNTIME.webgpu.ready = true;
        LOCAL_INFERENCE_RUNTIME.webgpu.device = device;
        LOCAL_INFERENCE_RUNTIME.webgpu.adapterName = label;
        LOCAL_INFERENCE_RUNTIME.webgpu.error = ``;
      } catch (err) {
        LOCAL_INFERENCE_RUNTIME.webgpu.ready = false;
        LOCAL_INFERENCE_RUNTIME.webgpu.error = err.message || String(err);
        LOCAL_INFERENCE_RUNTIME.webgpu.adapterName = `初期化スキップ（CPUフォールバック）`;
      }
      return LOCAL_INFERENCE_RUNTIME.webgpu;
    }

    function textToSimpleEmbedding(text, dims = 32) {
      const vec = new Float32Array(dims);
      const src = String(text || ``).toLowerCase();
      for (let i = 0; i < src.length; i += 1) {
        const c1 = src.charCodeAt(i);
        const c2 = i + 1 < src.length ? src.charCodeAt(i + 1) : 17;
        const idx1 = (c1 * 31 + c2 * 13) % dims;
        const idx2 = (c1 * 7 + i * 5) % dims;
        vec[idx1] += 1.0;
        vec[idx2] += 0.5;
      }
      let norm = 0;
      for (let d = 0; d < dims; d += 1) norm += vec[d] * vec[d];
      norm = Math.sqrt(norm) || 1;
      for (let d = 0; d < dims; d += 1) vec[d] /= norm;
      return vec;
    }

    async function computeDotProductsOnWebGpu(queryVec, rowMatrixFlat, rowCount, dims) {
      const gpuInfo = await initWebGpuRuntime();
      const t0 = performance.now();

      if (gpuInfo.ready && gpuInfo.device) {
        try {
          const device = gpuInfo.device;
          const wgsl = `
            struct Params { rowCount: u32, dims: u32 };
            @group(0) @binding(0) var<uniform> params: Params;
            @group(0) @binding(1) var<storage, read> queryVec: array<f32>;
            @group(0) @binding(2) var<storage, read> matrix: array<f32>;
            @group(0) @binding(3) var<storage, read_write> outScores: array<f32>;

            @compute @workgroup_size(64)
            fn main(@builtin(global_invocation_id) gid: vec3<u32>) {
              let r = gid.x;
              if (r >= params.rowCount) { return; }
              var acc: f32 = 0.0;
              let base = r * params.dims;
              for (var d: u32 = 0u; d < params.dims; d = d + 1u) {
                acc = acc + queryVec[d] * matrix[base + d];
              }
              outScores[r] = acc;
            }
          `;

          const module = device.createShaderModule({ code: wgsl });
          const pipeline = device.createComputePipeline({
            layout: `auto`,
            compute: { module, entryPoint: `main` }
          });

          const paramsData = new Uint32Array([rowCount, dims]);
          const paramsBuf = device.createBuffer({
            size: 16,
            usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST
          });
          device.queue.writeBuffer(paramsBuf, 0, paramsData);

          const queryBuf = device.createBuffer({
            size: Math.max(16, queryVec.byteLength),
            usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_DST
          });
          device.queue.writeBuffer(queryBuf, 0, queryVec);

          const matBuf = device.createBuffer({
            size: Math.max(16, rowMatrixFlat.byteLength),
            usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_DST
          });
          device.queue.writeBuffer(matBuf, 0, rowMatrixFlat);

          const outByteLen = Math.max(16, rowCount * 4);
          const outBuf = device.createBuffer({
            size: outByteLen,
            usage: GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_SRC
          });
          const readBuf = device.createBuffer({
            size: outByteLen,
            usage: GPUBufferUsage.COPY_DST | GPUBufferUsage.MAP_READ
          });

          const bindGroup = device.createBindGroup({
            layout: pipeline.getBindGroupLayout(0),
            entries: [
              { binding: 0, resource: { buffer: paramsBuf } },
              { binding: 1, resource: { buffer: queryBuf } },
              { binding: 2, resource: { buffer: matBuf } },
              { binding: 3, resource: { buffer: outBuf } }
            ]
          });

          const encoder = device.createCommandEncoder();
          const pass = encoder.beginComputePass();
          pass.setPipeline(pipeline);
          pass.setBindGroup(0, bindGroup);
          pass.dispatchWorkgroups(Math.ceil(rowCount / 64));
          pass.end();
          encoder.copyBufferToBuffer(outBuf, 0, readBuf, 0, outByteLen);
          device.queue.submit([encoder.finish()]);

          await readBuf.mapAsync(GPUMapMode.READ);
          const scores = new Float32Array(readBuf.getMappedRange().slice(0, rowCount * 4));
          readBuf.unmap();
          paramsBuf.destroy();
          queryBuf.destroy();
          matBuf.destroy();
          outBuf.destroy();
          readBuf.destroy();

          return { scores, backend: `WebGPU WGSL Compute Shader`, elapsedMs: Math.max(0.1, performance.now() - t0) };
        } catch (err) {
          // Fall back to CPU Float32Array dot product
        }
      }

      const scores = new Float32Array(rowCount);
      for (let r = 0; r < rowCount; r += 1) {
        let acc = 0;
        const base = r * dims;
        for (let d = 0; d < dims; d += 1) {
          acc += queryVec[d] * rowMatrixFlat[base + d];
        }
        scores[r] = acc;
      }
      return { scores, backend: `CPU Float32 SIMD Fallback`, elapsedMs: Math.max(0.1, performance.now() - t0) };
    }

    async function ensureRealDuckDbWasm() {
      if (LOCAL_INFERENCE_RUNTIME.duckdb.conn) return LOCAL_INFERENCE_RUNTIME.duckdb.conn;
      LOCAL_INFERENCE_RUNTIME.duckdb.status = `loading`;
      try {
        const duckdb = await import(`https://cdn.jsdelivr.net/npm/@duckdb/duckdb-wasm@1.28.0/+esm`);
        const bundle = await duckdb.selectBundle(duckdb.getJsDelivrBundles());
        const workerUrl = URL.createObjectURL(
          new Blob([`importScripts("${bundle.mainWorker}");`], { type: `application/javascript` })
        );
        const worker = new Worker(workerUrl);
        const db = new duckdb.AsyncDuckDB(new duckdb.ConsoleLogger(), worker);
        await db.instantiate(bundle.mainModule, bundle.pthreadWorker);
        URL.revokeObjectURL(workerUrl);
        const conn = await db.connect();
        LOCAL_INFERENCE_RUNTIME.duckdb.db = db;
        LOCAL_INFERENCE_RUNTIME.duckdb.conn = conn;
        LOCAL_INFERENCE_RUNTIME.duckdb.status = `ready`;
        LOCAL_INFERENCE_RUNTIME.duckdb.error = ``;
        return conn;
      } catch (err) {
        LOCAL_INFERENCE_RUNTIME.duckdb.status = `fallback`;
        LOCAL_INFERENCE_RUNTIME.duckdb.error = err.message || String(err);
        return null;
      }
    }

    async function syncRowsToRealDuckDb() {
      const conn = await ensureRealDuckDbWasm();
      if (!conn) return null;
      const tbl = String(APP_STATE.config.tableName || `bpms_cases`).replace(/[^a-zA-Z0-9_]/g, `_`);
      const rows = APP_STATE.rows || [];
      const jsonText = JSON.stringify(rows.length > 0 ? rows : [{ id: 0, stage: `empty`, hop_count: 0 }]);
      await LOCAL_INFERENCE_RUNTIME.duckdb.db.registerFileText(`${tbl}_live.json`, jsonText);
      await conn.query(`CREATE OR REPLACE TABLE "${tbl}" AS SELECT * FROM read_json_auto('${tbl}_live.json');`);
      LOCAL_INFERENCE_RUNTIME.duckdb.syncedTable = tbl;
      return { conn, tbl };
    }

    async function runDuckDbInferenceQuery(sqlText) {
      const t0 = performance.now();
      const synced = await syncRowsToRealDuckDb();
      if (synced && synced.conn) {
        const res = await synced.conn.query(sqlText);
        const rows = res.toArray().map((r) => {
          const obj = r.toJSON ? r.toJSON() : { ...r };
          const clean = {};
          Object.keys(obj).forEach((k) => {
            const v = obj[k];
            clean[k] = typeof v === `bigint` ? Number(v) : v;
          });
          return clean;
        });
        const columns = rows.length > 0 ? Object.keys(rows[0]) : (res.schema?.fields?.map((f) => f.name) || []);
        return { rows, columns, backend: `DuckDB-Wasm (Native OLAP)`, elapsedMs: Math.max(0.1, performance.now() - t0) };
      }

      // Fallback statistical inference in JS if DuckDB-Wasm CDN is blocked
      const cfg = APP_STATE.config;
      const numField = (cfg.fields || []).find((f) => f.type === `number`);
      const numKey = numField ? numField.key : `hop_count`;
      const grouped = cfg.stages.map((st, idx) => {
        const list = APP_STATE.rows.filter((r) => r.stage === st);
        const sum = list.reduce((a, r) => a + Number(r[numKey] || 0), 0);
        const avg = list.length ? Math.round(sum / list.length) : 0;
        const risk = idx < cfg.stages.length - 1 && list.length >= 2 ? `ボトルネック注意` : `正常`;
        return { stage: st, record_cnt: list.length, avg_metric: avg, sum_metric: sum, inference_label: risk };
      });
      return {
        rows: grouped,
        columns: [`stage`, `record_cnt`, `avg_metric`, `sum_metric`, `inference_label`],
        backend: `In-Browser SQL Fallback`,
        elapsedMs: Math.max(0.1, performance.now() - t0)
      };
    }

    function mountReactInferenceStudio() {
      const rootEl = document.getElementById(`react-inference-root`);
      if (!rootEl || !window.React || !window.ReactDOM) return;

      const { useState, useEffect, useMemo } = window.React;
      const h = window.React.createElement;

      function InferenceStudioApp() {
        const [tick, setTick] = useState(0);
        const [mode, setMode] = useState(`webgpu_risk`);
        const [queryText, setQueryText] = useState(`見積 滞留 承認 リスク`);
        const [gpuState, setGpuState] = useState({ ...LOCAL_INFERENCE_RUNTIME.webgpu });
        const [duckState, setDuckState] = useState({ ...LOCAL_INFERENCE_RUNTIME.duckdb });
        const [busy, setBusy] = useState(false);
        const [result, setResult] = useState(null);
        const [errorMsg, setErrorMsg] = useState(``);

        useEffect(() => {
          window.__notifyReactInferenceStudio = () => setTick((v) => v + 1);
          initWebGpuRuntime().then((info) => {
            setGpuState({ ...info });
            const topText = document.getElementById(`topbar-infer-text`);
            if (topText) {
              topText.textContent = `React 18 · ${info.ready ? `WebGPU ON` : `CPU Fallback`} · DuckDB`;
            }
          });
          return () => {
            window.__notifyReactInferenceStudio = null;
          };
        }, []);

        const cfg = APP_STATE.config || PRESETS.bpms_quote;
        const rows = APP_STATE.rows || [];
        const numField = useMemo(
          () => (cfg.fields || []).find((f) => f.type === `number`),
          [cfg, tick]
        );

        async function handleBootDuckDb() {
          setBusy(true);
          setErrorMsg(``);
          try {
            await syncRowsToRealDuckDb();
            setDuckState({ ...LOCAL_INFERENCE_RUNTIME.duckdb });
            setNotice(`DuckDB-Wasm エンジンを起動し、テーブル「${cfg.tableName}」(${rows.length}件) を同期しました！`, `success`);
          } catch (err) {
            setErrorMsg(err.message || String(err));
          } finally {
            setBusy(false);
          }
        }

        async function runInference(selectedMode = mode) {
          setBusy(true);
          setErrorMsg(``);
          try {
            if (selectedMode === `webgpu_risk`) {
              const dims = 32;
              const numKey = numField ? numField.key : `hop_count`;
              const values = rows.map((r) => Number(r[numKey] || 0));
              const mean = values.length ? values.reduce((a, b) => a + b, 0) / values.length : 0;
              const std = Math.sqrt(values.reduce((a, v) => a + Math.pow(v - mean, 2), 0) / Math.max(1, values.length)) || 1;
              const stages = cfg.stages || [];

              const queryVec = textToSimpleEmbedding(queryText || cfg.title, dims);
              const flat = new Float32Array(Math.max(1, rows.length) * dims);
              rows.forEach((r, idx) => {
                const txt = Object.values(r).join(` `);
                const emb = textToSimpleEmbedding(txt, dims);
                flat.set(emb, idx * dims);
              });

              const gpuRes = await computeDotProductsOnWebGpu(queryVec, flat, Math.max(1, rows.length), dims);
              setGpuState({ ...LOCAL_INFERENCE_RUNTIME.webgpu });

              const scored = rows.map((r, idx) => {
                const sim = Math.max(0, Math.min(1, gpuRes.scores[idx] || 0));
                const stageIdx = stages.indexOf(r.stage);
                const gateCheck = validateGate(r, stageIdx + 1);
                const z = Math.abs((Number(r[numKey] || 0) - mean) / std);
                const isDone = stageIdx === stages.length - 1;
                const riskScore = isDone
                  ? Math.round(12 + sim * 15)
                  : Math.min(99, Math.round((gateCheck.ok ? 25 : 68) + Math.min(25, z * 12) + sim * 18));
                const nextAction = isDone
                  ? `完了済（アーカイブOK）`
                  : (!gateCheck.ok ? `要補完: 前段ミス検知ゲート対応` : `次工程「${stages[stageIdx + 1] || `完了`}」へ推進推奨`);
                const firstKey = cfg.fields[0] ? cfg.fields[0].key : `id`;
                return {
                  id: r.id,
                  label: r[firstKey] || `#${r.id}`,
                  stage: r.stage,
                  similarity: `${Math.round(sim * 100)}%`,
                  risk_score: riskScore,
                  recommendation: nextAction
                };
              }).sort((a, b) => b.risk_score - a.risk_score);

              setResult({
                title: `WebGPU 並列ベクトル類似度 ✕ 滞留リスク推論`,
                backend: gpuRes.backend,
                elapsedMs: gpuRes.elapsedMs,
                columns: [`id`, `label`, `stage`, `similarity`, `risk_score`, `recommendation`],
                rows: scored
              });
            } else if (selectedMode === `duckdb_olap`) {
              const tbl = String(cfg.tableName || `bpms_cases`).replace(/[^a-zA-Z0-9_]/g, `_`);
              const metricExpr = numField ? `CAST(${numField.key} AS DOUBLE)` : `CAST(hop_count AS DOUBLE)`;
              const sql = `
                SELECT
                  stage,
                  COUNT(*) AS record_cnt,
                  ROUND(AVG(${metricExpr}), 1) AS avg_metric,
                  ROUND(SUM(${metricExpr}), 1) AS sum_metric,
                  CASE
                    WHEN COUNT(*) >= 2 THEN '滞留ボトルネック注意'
                    ELSE 'スムーズ進行中'
                  END AS ai_diagnosis
                FROM "${tbl}"
                GROUP BY stage
                ORDER BY record_cnt DESC;
              `;
              const res = await runDuckDbInferenceQuery(sql);
              setDuckState({ ...LOCAL_INFERENCE_RUNTIME.duckdb });
              setResult({
                title: `DuckDB-Wasm SQL 統計・ボトルネック推論`,
                backend: res.backend,
                elapsedMs: res.elapsedMs,
                sql: sql.trim(),
                columns: res.columns,
                rows: res.rows
              });
            } else {
              // Hybrid: WebGPU vector search + DuckDB SQL summary
              const dims = 32;
              const qVec = textToSimpleEmbedding(queryText || `高優先`, dims);
              const flat = new Float32Array(Math.max(1, rows.length) * dims);
              rows.forEach((r, idx) => {
                flat.set(textToSimpleEmbedding(Object.values(r).join(` `), dims), idx * dims);
              });
              const gpuRes = await computeDotProductsOnWebGpu(qVec, flat, Math.max(1, rows.length), dims);
              setGpuState({ ...LOCAL_INFERENCE_RUNTIME.webgpu });
              const firstKey = cfg.fields[0] ? cfg.fields[0].key : `id`;
              const ranked = rows.map((r, i) => ({
                id: r.id,
                label: r[firstKey] || `#${r.id}`,
                stage: r.stage,
                match_score: Math.round(Math.max(0, Math.min(1, gpuRes.scores[i] || 0)) * 100),
                summary: Object.entries(r).filter(([k]) => k !== `id` && k !== `stage`).slice(0, 3).map(([k, v]) => `${k}:${v}`).join(` / `)
              })).sort((a, b) => b.match_score - a.match_score);

              setResult({
                title: `WebGPU セマンティック類似検索（クエリ: "${queryText}"）`,
                backend: gpuRes.backend,
                elapsedMs: gpuRes.elapsedMs,
                columns: [`id`, `label`, `stage`, `match_score`, `summary`],
                rows: ranked
              });
            }
          } catch (err) {
            setErrorMsg(`推論実行エラー: ${err.message || err}`);
          } finally {
            setBusy(false);
          }
        }

        function sendInferenceToGemiChat() {
          if (!result) return;
          const summary = `【React + ${result.backend} 推論結果 (${result.elapsedMs.toFixed(1)}ms)】\n` +
            `対象: ${cfg.title} (${result.rows.length}件)\n` +
            JSON.stringify(result.rows.slice(0, 5)) +
            `\nこの推論結果を踏まえて、最優先で対応すべきアクションを3行でアドバイスして！`;
          toggleGenAiChat(true);
          sendGenAiQuickPrompt(summary);
        }

        return h(`div`, { className: `infer-studio-card` },
          // Header
          h(`div`, { className: `section-head` },
            h(`div`, null,
              h(`div`, { style: { display: `flex`, alignItems: `center`, gap: `0.5rem`, flexWrap: `wrap`, marginBottom: `0.25rem` } },
                h(`span`, { className: `portal-pill` }, `REACT 18 CDN UI`),
                h(`span`, { className: `mono-label` }, `WEBGPU × DUCKDB-WASM LOCAL AI`)
              ),
              h(`h2`, { className: `section-title` }, `WebGPU ✕ DuckDB-Wasm ローカル推論スタジオ`),
              h(`p`, { className: `helper-text` }, `React 18 CDN コンポーネントで構築。ブラウザ内の WebGPU Compute Shader (WGSL) による並列ベクトル推論と、DuckDB-Wasm のローカルOLAP SQL推論をゼロサーバーで実行します。`)
            ),
            h(`div`, { className: `masthead-actions` },
              h(`button`, {
                type: `button`,
                className: `btn btn-secondary btn-compact`,
                disabled: busy,
                onClick: handleBootDuckDb
              }, duckState.status === `ready` ? `DuckDB-Wasm 再同期` : `DuckDB-Wasm 実エンジン起動`),
              h(`button`, {
                type: `button`,
                className: `btn btn-primary btn-compact`,
                disabled: busy,
                onClick: () => runInference(mode)
              }, busy ? `推論計算中...` : `⚡ ローカル推論を実行`)
            )
          ),

          // Engine Status Strip
          h(`div`, { className: `infer-engine-strip` },
            h(`div`, { className: `infer-engine-tile is-ok` },
              h(`span`, { className: `mono-label` }, `UI FRAMEWORK`),
              h(`strong`, { style: { fontSize: `0.88rem` } }, `React ${window.React.version} (CDN)`),
              h(`span`, { className: `helper-text` }, `対象: ${cfg.tableName} (${rows.length}件 リアルタイム連動)`)
            ),
            h(`div`, { className: `infer-engine-tile ${gpuState.ready ? `is-ok` : `is-warn`}` },
              h(`span`, { className: `mono-label` }, `WEBGPU COMPUTE ENGINE`),
              h(`strong`, { style: { fontSize: `0.88rem` } }, gpuState.ready ? `WebGPU Active (WGSL)` : `CPU SIMD Fallback`),
              h(`span`, { className: `helper-text`, style: { overflow: `hidden`, textOverflow: `ellipsis`, whiteSpace: `nowrap` } }, gpuState.adapterName)
            ),
            h(`div`, { className: `infer-engine-tile ${duckState.status === `ready` ? `is-ok` : ``}` },
              h(`span`, { className: `mono-label` }, `DUCKDB-WASM OLAP`),
              h(`strong`, { style: { fontSize: `0.88rem` } },
                duckState.status === `ready` ? `DuckDB-Wasm Ready` : (duckState.status === `loading` ? `Wasm 起動中...` : `待機中（推論時に自動起動）`)
              ),
              h(`span`, { className: `helper-text` }, duckState.syncedTable ? `同期済テーブル: ${duckState.syncedTable}` : `未同期（ボタンで即ロード可）`)
            )
          ),

          // Mode Switcher & Query Input
          h(`div`, { className: `infer-prompt-row` },
            h(`div`, { className: `diagram-tabs`, role: `tablist` },
              h(`button`, {
                type: `button`,
                className: `diagram-tab-btn ${mode === `webgpu_risk` ? `is-active` : ``}`,
                onClick: () => { setMode(`webgpu_risk`); runInference(`webgpu_risk`); }
              }, `① WebGPU リスク・異常推論`),
              h(`button`, {
                type: `button`,
                className: `diagram-tab-btn ${mode === `duckdb_olap` ? `is-active` : ``}`,
                onClick: () => { setMode(`duckdb_olap`); runInference(`duckdb_olap`); }
              }, `② DuckDB-Wasm SQL 統計推論`),
              h(`button`, {
                type: `button`,
                className: `diagram-tab-btn ${mode === `webgpu_search` ? `is-active` : ``}`,
                onClick: () => { setMode(`webgpu_search`); runInference(`webgpu_search`); }
              }, `③ WebGPU ベクトル類似検索`)
            ),
            h(`input`, {
              type: `text`,
              className: `field-input`,
              style: { flex: `1 1 220px`, minHeight: `38px` },
              value: queryText,
              placeholder: `推論・類似検索キーワード（例: 滞留 見積 ROLEX GAS）`,
              onChange: (e) => setQueryText(e.target.value),
              onKeyDown: (e) => { if (e.key === `Enter`) runInference(mode); }
            })
          ),

          errorMsg ? h(`div`, { className: `notice-strip is-error` }, errorMsg) : null,

          // Inference Result Panel
          result ? h(`div`, { style: { display: `flex`, flexDirection: `column`, gap: `0.65rem` } },
            h(`div`, { style: { display: `flex`, justifyContent: `space-between`, alignItems: `center`, flexWrap: `wrap`, gap: `0.5rem` } },
              h(`div`, { style: { display: `flex`, alignItems: `center`, gap: `0.5rem`, flexWrap: `wrap` } },
                h(`strong`, { style: { fontSize: `0.9rem` } }, result.title),
                h(`span`, { className: `tag` }, `${result.backend}`),
                h(`span`, { className: `mono-label` }, `${result.elapsedMs.toFixed(1)} ms`)
              ),
              h(`button`, {
                type: `button`,
                className: `btn btn-secondary btn-compact`,
                onClick: sendInferenceToGemiChat
              }, `💬 この推論結果を Gemi チャットへ相談`)
            ),
            h(`div`, { className: `table-wrap` },
              h(`table`, { className: `data-table` },
                h(`thead`, null,
                  h(`tr`, null, result.columns.map((c) => h(`th`, { key: c }, c)))
                ),
                h(`tbody`, null,
                  result.rows.map((r, idx) =>
                    h(`tr`, {
                      key: r.id !== undefined ? r.id : idx,
                      className: r.id !== undefined ? `is-clickable` : ``,
                      onClick: () => { if (r.id !== undefined) selectRow(Number(r.id)); }
                    },
                      result.columns.map((c) => {
                        const val = r[c];
                        if (c === `risk_score` || c === `match_score`) {
                          const num = Number(val || 0);
                          const fillCls = c === `risk_score`
                            ? (num >= 65 ? `is-high` : (num <= 30 ? `is-good` : ``))
                            : `is-good`;
                          return h(`td`, { key: c },
                            h(`span`, { className: `infer-score-bar-track` },
                              h(`span`, { className: `infer-score-bar-fill ${fillCls}`, style: { width: `${Math.min(100, Math.max(4, num))}%` } })
                            ),
                            h(`strong`, { style: { fontFamily: `var(--font-label)` } }, `${num}`)
                          );
                        }
                        return h(`td`, { key: c }, String(val ?? ``));
                      })
                    )
                  )
                )
              )
            )
          ) : h(`div`, { className: `layer-nested helper-text`, style: { textAlign: `center` } },
            `「⚡ ローカル推論を実行」または上の3つの推論モードタブをクリックすると、WebGPU / DuckDB-Wasm による推論結果がここに表示されます。`
          )
        );
      }

      const root = window.ReactDOM.createRoot(rootEl);
      root.render(h(InferenceStudioApp));
    }

    /* =====================================================================
       Supabase Cloud Sync & Realtime Engine (REST + Realtime WebSocket)
       ===================================================================== */
    function scrollToSupabasePanel() {
      const el = document.getElementById(`supabase-sync-panel`);
      if (el) el.scrollIntoView({ behavior: `smooth`, block: `start` });
    }

    function toggleSbKeyVisibility() {
      const inp = document.getElementById(`sb-key-input`);
      if (inp) inp.type = inp.type === `password` ? `text` : `password`;
    }

    function toggleSupabaseDdlPanel() {
      const box = document.getElementById(`sb-ddl-box`);
      if (box) {
        box.classList.toggle(`is-hidden`);
        if (!box.classList.contains(`is-hidden`)) {
          renderSupabaseDdlPreview();
        }
      }
    }

    function loadSupabaseSettings() {
      try {
        const raw = localStorage.getItem(SB_STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          APP_STATE.supabase.url = parsed.url || ``;
          APP_STATE.supabase.key = parsed.key || ``;
          APP_STATE.supabase.tableName = parsed.tableName || ``;
          APP_STATE.supabase.autoPush = Boolean(parsed.autoPush);
        }
      } catch (e) {
        // Ignore storage error
      }
      const urlEl = document.getElementById(`sb-url-input`);
      const keyEl = document.getElementById(`sb-key-input`);
      const tblEl = document.getElementById(`sb-table-input`);
      const autoEl = document.getElementById(`sb-auto-push`);
      if (urlEl) urlEl.value = APP_STATE.supabase.url;
      if (keyEl) keyEl.value = APP_STATE.supabase.key;
      if (tblEl) tblEl.value = APP_STATE.supabase.tableName || APP_STATE.config.tableName;
      if (autoEl) autoEl.checked = APP_STATE.supabase.autoPush;
    }

    function saveSupabaseSettings() {
      const urlEl = document.getElementById(`sb-url-input`);
      const keyEl = document.getElementById(`sb-key-input`);
      const tblEl = document.getElementById(`sb-table-input`);
      const autoEl = document.getElementById(`sb-auto-push`);

      APP_STATE.supabase.url = (urlEl?.value || ``).trim().replace(/\/+$/, ``);
      APP_STATE.supabase.key = (keyEl?.value || ``).trim();
      APP_STATE.supabase.tableName = (tblEl?.value || ``).trim() || APP_STATE.config.tableName;
      APP_STATE.supabase.autoPush = Boolean(autoEl?.checked);
      APP_STATE.supabase.client = null; // Reset client on credential change

      try {
        localStorage.setItem(SB_STORAGE_KEY, JSON.stringify({
          url: APP_STATE.supabase.url,
          key: APP_STATE.supabase.key,
          tableName: APP_STATE.supabase.tableName,
          autoPush: APP_STATE.supabase.autoPush
        }));
      } catch (e) {
        // Ignore storage error
      }
      renderSupabaseDdlPreview();
      updateSupabaseUi();
    }

    function getSbActiveTable() {
      const inputVal = (document.getElementById(`sb-table-input`)?.value || ``).trim();
      return inputVal || APP_STATE.supabase.tableName || APP_STATE.config.tableName;
    }

    function getSbHeaders(extra = {}) {
      const key = APP_STATE.supabase.key;
      return {
        apikey: key,
        Authorization: `Bearer ${key}`,
        "Content-Type": `application/json`,
        ...extra
      };
    }

    function ensureSbCredentials() {
      saveSupabaseSettings();
      if (!APP_STATE.supabase.url || !APP_STATE.supabase.key) {
        setNotice(`Supabase の Project URL と API Key を入力してください。`, `warning`);
        return false;
      }
      return true;
    }

    function updateSupabaseUi() {
      const pill = document.getElementById(`topbar-sb-pill`);
      const pillText = document.getElementById(`topbar-sb-text`);
      const syncEl = document.getElementById(`sb-last-sync`);

      if (pill && pillText) {
        pill.className = `sb-status-pill`;
        if (APP_STATE.supabase.realtime && APP_STATE.supabase.channel) {
          pill.classList.add(`is-live`);
          pillText.textContent = `Supabase: LIVE (${getSbActiveTable()})`;
        } else if (APP_STATE.supabase.connected) {
          pill.classList.add(`is-connected`);
          pillText.textContent = `Supabase: 接続済`;
        } else {
          pillText.textContent = `Supabase: 未接続`;
        }
      }
      if (syncEl) {
        syncEl.textContent = APP_STATE.supabase.lastSyncAt
          ? `LAST SYNC: ${APP_STATE.supabase.lastSyncAt}`
          : `LAST SYNC: —`;
      }
    }

    function formatNowTime() {
      const d = new Date();
      return d.toTimeString().slice(0, 8);
    }

    async function testSupabaseConnection() {
      if (!ensureSbCredentials()) return;
      const tbl = getSbActiveTable();
      try {
        setNotice(`Supabase (${tbl}) へ接続テスト中...`, `info`);
        const res = await fetch(`${APP_STATE.supabase.url}/rest/v1/${encodeURIComponent(tbl)}?select=id&limit=1`, {
          method: `GET`,
          headers: getSbHeaders()
        });
        if (res.ok) {
          APP_STATE.supabase.connected = true;
          APP_STATE.supabase.lastSyncAt = formatNowTime();
          updateSupabaseUi();
          setNotice(`Supabase 接続成功！テーブル「${tbl}」へのアクセスを確認しました。`, `success`);
          scanSupabaseTables(true);
        } else {
          const errText = await res.text();
          APP_STATE.supabase.connected = false;
          updateSupabaseUi();
          if (res.status === 404 || /does not exist|relation/i.test(errText)) {
            setNotice(`テーブル「${tbl}」がまだありません。「DDL SQL表示」からSQLを実行して作成してください。`, `warning`);
          } else {
            setNotice(`Supabase 接続エラー (HTTP ${res.status}): ${errText.slice(0, 120)}`, `error`);
          }
        }
      } catch (err) {
        APP_STATE.supabase.connected = false;
        updateSupabaseUi();
        setNotice(`通信エラー: ${err.message}`, `error`);
      }
    }

    async function scanSupabaseTables(silent = false) {
      if (!ensureSbCredentials()) return;
      try {
        const res = await fetch(`${APP_STATE.supabase.url}/rest/v1/`, {
          method: `GET`,
          headers: getSbHeaders({ Accept: `application/openapi+json` })
        });
        if (!res.ok) {
          if (!silent) setNotice(`テーブル一覧スキャン失敗 (HTTP ${res.status})`, `warning`);
          return;
        }
        const spec = await res.json();
        const paths = Object.keys(spec.paths || {})
          .filter((p) => p.startsWith(`/`) && p.length > 1 && !p.startsWith(`/rpc/`))
          .map((p) => p.slice(1));
        APP_STATE.supabase.remoteTables = paths;
        const dl = document.getElementById(`sb-table-datalist`);
        if (dl) {
          dl.innerHTML = paths.map((t) => `<option value="${escapeHtml(t)}"></option>`).join(``);
        }
        if (!silent) {
          setNotice(`Supabase から ${paths.length} 件のテーブルを検出しました（入力欄の候補から選択できます）。`, `success`);
        }
      } catch (err) {
        if (!silent) setNotice(`テーブル一覧スキャンエラー: ${err.message}`, `error`);
      }
    }

    async function pullFromSupabase(silent = false) {
      if (!ensureSbCredentials()) return;
      const tbl = getSbActiveTable();
      try {
        if (!silent) setNotice(`Supabase テーブル「${tbl}」からデータを読み込み中...`, `info`);
        const res = await fetch(`${APP_STATE.supabase.url}/rest/v1/${encodeURIComponent(tbl)}?select=*&order=id.desc&limit=200`, {
          method: `GET`,
          headers: getSbHeaders()
        });
        if (!res.ok) {
          const errText = await res.text();
          setNotice(`PULL エラー (HTTP ${res.status}): ${errText.slice(0, 140)}`, `error`);
          return;
        }
        const data = await res.json();
        if (!Array.isArray(data)) {
          setNotice(`予期しないレスポンス形式です。`, `error`);
          return;
        }
        APP_STATE.supabase.connected = true;
        APP_STATE.supabase.lastSyncAt = formatNowTime();

        const normalized = data.map((row, idx) => {
          const obj = { ...row };
          if (obj.id === undefined || obj.id === null) obj.id = idx + 1;
          if (!obj.stage) obj.stage = APP_STATE.config.stages[0] || `受付`;
          if (obj.hop_count === undefined || obj.hop_count === null) obj.hop_count = 0;
          return obj;
        });

        APP_STATE.rows = normalized;
        APP_STATE.selectedRowId = normalized.length > 0 ? normalized[0].id : null;
        renderAll();
        persistState();
        if (!silent) {
          setNotice(`Supabase「${tbl}」から ${normalized.length} 件のレコードを取り込みました。`, `success`);
        }
      } catch (err) {
        setNotice(`PULL 通信エラー: ${err.message}`, `error`);
      }
    }

    function pickSyncPayload(row) {
      const allowedKeys = new Set([`id`, ...(APP_STATE.config.fields || []).map((f) => f.key), `stage`, `hop_count`]);
      const clean = {};
      allowedKeys.forEach((k) => {
        if (row[k] !== undefined) clean[k] = row[k];
      });
      return clean;
    }

    async function pushToSupabase() {
      if (!ensureSbCredentials()) return;
      const tbl = getSbActiveTable();
      if (!APP_STATE.rows.length) {
        setNotice(`同期するレコードが 0 件です。`, `warning`);
        return;
      }
      try {
        setNotice(`Supabase「${tbl}」へ ${APP_STATE.rows.length} 件を UPSERT 同期中...`, `info`);
        const payload = APP_STATE.rows.map(pickSyncPayload);
        const res = await fetch(`${APP_STATE.supabase.url}/rest/v1/${encodeURIComponent(tbl)}`, {
          method: `POST`,
          headers: getSbHeaders({ Prefer: `resolution=merge-duplicates,return=representation` }),
          body: JSON.stringify(payload)
        });
        if (!res.ok) {
          const errText = await res.text();
          setNotice(`PUSH エラー (HTTP ${res.status}): ${errText.slice(0, 140)}`, `error`);
          return;
        }
        APP_STATE.supabase.connected = true;
        APP_STATE.supabase.lastSyncAt = formatNowTime();
        updateSupabaseUi();
        setNotice(`Supabase「${tbl}」へ ${payload.length} 件を同期保存（UPSERT）しました！`, `success`);
      } catch (err) {
        setNotice(`PUSH 通信エラー: ${err.message}`, `error`);
      }
    }

    async function syncSingleRowUpsert(row) {
      if (!APP_STATE.supabase.autoPush || !APP_STATE.supabase.url || !APP_STATE.supabase.key) return;
      const tbl = getSbActiveTable();
      try {
        const res = await fetch(`${APP_STATE.supabase.url}/rest/v1/${encodeURIComponent(tbl)}`, {
          method: `POST`,
          headers: getSbHeaders({ Prefer: `resolution=merge-duplicates,return=minimal` }),
          body: JSON.stringify([pickSyncPayload(row)])
        });
        if (res.ok) {
          APP_STATE.supabase.connected = true;
          APP_STATE.supabase.lastSyncAt = formatNowTime();
          updateSupabaseUi();
        }
      } catch (e) {
        // Silent fail on background auto-push
      }
    }

    async function syncSingleRowDelete(rowId) {
      if (!APP_STATE.supabase.autoPush || !APP_STATE.supabase.url || !APP_STATE.supabase.key) return;
      const tbl = getSbActiveTable();
      try {
        const res = await fetch(`${APP_STATE.supabase.url}/rest/v1/${encodeURIComponent(tbl)}?id=eq.${encodeURIComponent(rowId)}`, {
          method: `DELETE`,
          headers: getSbHeaders()
        });
        if (res.ok) {
          APP_STATE.supabase.connected = true;
          APP_STATE.supabase.lastSyncAt = formatNowTime();
          updateSupabaseUi();
        }
      } catch (e) {
        // Silent fail on background auto-delete
      }
    }

    async function toggleSupabaseRealtime() {
      const cb = document.getElementById(`sb-realtime-toggle`);
      const wantOn = Boolean(cb?.checked);

      if (APP_STATE.supabase.channel && APP_STATE.supabase.client) {
        try {
          await APP_STATE.supabase.client.removeChannel(APP_STATE.supabase.channel);
        } catch (e) {
          // Ignore cleanup error
        }
        APP_STATE.supabase.channel = null;
      }

      if (!wantOn) {
        APP_STATE.supabase.realtime = false;
        updateSupabaseUi();
        setNotice(`Supabase Realtime ライブ購読を停止しました。`, `info`);
        return;
      }

      if (!ensureSbCredentials()) {
        if (cb) cb.checked = false;
        return;
      }
      if (!window.supabase || typeof window.supabase.createClient !== `function`) {
        if (cb) cb.checked = false;
        setNotice(`Supabase JS ライブラリが読み込まれていません。手動の PULL / PUSH をご利用ください。`, `warning`);
        return;
      }

      const tbl = getSbActiveTable();
      try {
        if (!APP_STATE.supabase.client) {
          APP_STATE.supabase.client = window.supabase.createClient(APP_STATE.supabase.url, APP_STATE.supabase.key);
        }
        const channel = APP_STATE.supabase.client
          .channel(`portal-sync-${tbl}-${Date.now()}`)
          .on(`postgres_changes`, { event: `*`, schema: `public`, table: tbl }, (payload) => {
            APP_STATE.supabase.lastSyncAt = formatNowTime();
            if (payload.eventType === `DELETE` && payload.old && payload.old.id !== undefined) {
              APP_STATE.rows = APP_STATE.rows.filter((r) => String(r.id) !== String(payload.old.id));
              setNotice(`[Realtime] レコード #${payload.old.id} の削除を受信して反映しました。`, `info`);
              renderAll();
            } else if (payload.new) {
              const incoming = payload.new;
              const idx = APP_STATE.rows.findIndex((r) => String(r.id) === String(incoming.id));
              if (idx >= 0) {
                APP_STATE.rows[idx] = { ...APP_STATE.rows[idx], ...incoming };
              } else {
                APP_STATE.rows.unshift(incoming);
              }
              setNotice(`[Realtime] テーブル「${tbl}」の変更 (${payload.eventType}) を即時反映しました。`, `success`);
              renderAll();
            }
          })
          .subscribe((status) => {
            if (status === `SUBSCRIBED`) {
              APP_STATE.supabase.realtime = true;
              APP_STATE.supabase.connected = true;
              updateSupabaseUi();
              setNotice(`Supabase Realtime 購読開始！テーブル「${tbl}」の更新をリアルタイム監視中です。`, `success`);
            }
          });
        APP_STATE.supabase.channel = channel;
      } catch (err) {
        if (cb) cb.checked = false;
        APP_STATE.supabase.realtime = false;
        updateSupabaseUi();
        setNotice(`Realtime 接続エラー: ${err.message}`, `error`);
      }
    }

    function buildSupabaseDdlSql() {
      const cfg = APP_STATE.config;
      const tbl = getSbActiveTable();
      const cols = [
        `  id bigint primary key`,
        ...(cfg.fields || []).map((f) => {
          const pgType = f.type === `number` ? `numeric default 0` : `text default ''`;
          const safeKey = String(f.key).replace(/[^a-zA-Z0-9_]/g, `_`);
          return `  ${safeKey} ${pgType}`;
        }),
        `  stage text not null default '${(cfg.stages[0] || `受付`).replace(/'/g, `''`)}'`,
        `  hop_count integer not null default 0`,
        `  updated_at timestamptz not null default now()`
      ];
      return [
        `-- ${cfg.title} 用 Supabase テーブル定義`,
        `create table if not exists public.${tbl} (`,
        cols.join(`,\n`),
        `);`,
        ``,
        `-- PoC 検証用（本番では適切な RLS ポリシーを設定してください）`,
        `alter table public.${tbl} disable row level security;`,
        ``,
        `-- Realtime 購読を有効化`,
        `alter publication supabase_realtime add table public.${tbl};`
      ].join(`\n`);
    }

    function renderSupabaseDdlPreview() {
      const pre = document.getElementById(`sb-ddl-preview`);
      if (pre) pre.textContent = buildSupabaseDdlSql();
    }

    function copySupabaseDdl() {
      const sql = buildSupabaseDdlSql();
      const ta = document.createElement(`textarea`);
      ta.value = sql;
      ta.style.position = `fixed`;
      ta.style.opacity = `0`;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand(`copy`);
      document.body.removeChild(ta);
      setNotice(`Supabase テーブル作成用 DDL SQL をコピーしました。SQL Editor で実行してね！`, `success`);
    }

    /* =====================================================================
       GenAI Floating Popup Chat (Gemini 3 Flash Preview + Workbench Bridge)
       ===================================================================== */
    function loadGenAiSettings() {
      try {
        const raw = localStorage.getItem(GENAI_STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          APP_STATE.genai.apiKey = parsed.apiKey || ``;
          APP_STATE.genai.logToSupabase = Boolean(parsed.logToSupabase);
        }
      } catch (e) {
        // Ignore storage error
      }
      const keyEl = document.getElementById(`genai-apikey-input`);
      const sbLogEl = document.getElementById(`genai-sb-log-toggle`);
      if (keyEl) keyEl.value = APP_STATE.genai.apiKey;
      if (sbLogEl) sbLogEl.checked = APP_STATE.genai.logToSupabase;
      ensureStageChatConfigs();
      renderGenAiStageBar();
      renderStageChatConfigPanel();
    }

    function saveGenAiSettings() {
      const keyEl = document.getElementById(`genai-apikey-input`);
      const sbLogEl = document.getElementById(`genai-sb-log-toggle`);
      APP_STATE.genai.apiKey = (keyEl?.value || ``).trim();
      APP_STATE.genai.logToSupabase = Boolean(sbLogEl?.checked);
      try {
        localStorage.setItem(GENAI_STORAGE_KEY, JSON.stringify({
          apiKey: APP_STATE.genai.apiKey,
          logToSupabase: APP_STATE.genai.logToSupabase
        }));
      } catch (e) {
        // Ignore storage error
      }
    }

    function toggleGenAiChat(forceState) {
      const win = document.getElementById(`genai-popup-window`);
      if (!win) return;
      const next = typeof forceState === `boolean` ? forceState : !APP_STATE.genai.isOpen;
      APP_STATE.genai.isOpen = next;
      win.classList.toggle(`is-hidden`, !next);
      if (next) {
        if (APP_STATE.genai.messages.length === 0) {
          APP_STATE.genai.messages.push({
            role: `ai`,
            text: `こんにちは！Gemi AI アシスタントです✨\n現在表示中の「${APP_STATE.config.title}」（${APP_STATE.rows.length}件）の内容を把握しています。\n滞留状況の要約、集計SQLの作成、Mermaid図の生成など何でも聞いてくださいね！`,
            time: formatNowTime()
          });
          renderGenAiMessages();
        }
        const inp = document.getElementById(`genai-input`);
        if (inp) setTimeout(() => inp.focus(), 60);
      }
    }

    function toggleGenAiSettings() {
      const drawer = document.getElementById(`genai-settings-drawer`);
      if (drawer) drawer.classList.toggle(`is-hidden`);
    }

    function clearGenAiChat() {
      APP_STATE.genai.messages = [{
        role: `ai`,
        text: `会話履歴をリセットしました。「${APP_STATE.config.title}」について何でもご相談ください！`,
        time: formatNowTime()
      }];
      renderGenAiMessages();
    }

    function handleGenAiKeydown(e) {
      if (e.key === `Enter` && !e.shiftKey) {
        e.preventDefault();
        handleGenAiSubmit(e);
      }
    }

    function sendGenAiQuickPrompt(text) {
      const inp = document.getElementById(`genai-input`);
      if (inp) inp.value = text;
      handleGenAiSubmit({ preventDefault: () => {} });
    }

    function extractCodeBlock(text, lang) {
      const re = new RegExp("```" + lang + "\\s*\\n([\\s\\S]*?)```", `i`);
      const m = String(text || ``).match(re);
      return m ? m[1].trim() : null;
    }

    function applySqlFromChat(msgIndex) {
      const msg = APP_STATE.genai.messages[msgIndex];
      if (!msg) return;
      const sql = extractCodeBlock(msg.text, `sql`);
      if (!sql) return;
      const sqlBox = document.getElementById(`sql-input`);
      if (sqlBox) {
        sqlBox.value = sql;
        sqlBox.scrollIntoView({ behavior: `smooth`, block: `center` });
      }
      executeCurrentSql();
      setNotice(`Gemi チャットが提案した SQL をコンソールへ反映・実行しました！`, `success`);
    }

    function applyMermaidFromChat(msgIndex) {
      const msg = APP_STATE.genai.messages[msgIndex];
      if (!msg) return;
      const code = extractCodeBlock(msg.text, `mermaid`);
      if (!code) return;

      let targetTab = `flow`;
      if (/^\s*erDiagram\b/i.test(code)) targetTab = `er`;
      else if (/^\s*classDiagram\b/i.test(code)) targetTab = `class`;
      else if (/^\s*sequenceDiagram\b/i.test(code)) targetTab = `sequence`;

      const overrideKey = `${APP_STATE.presetId}:${targetTab}`;
      APP_STATE.customMermaidOverrides[overrideKey] = code;
      switchDiagramTab(targetTab);
      const pane = document.getElementById(`diagram-pane-mermaid`);
      if (pane) pane.scrollIntoView({ behavior: `smooth`, block: `center` });
      setNotice(`Gemi チャットが生成した Mermaid 図をスタジオへ反映しました！`, `success`);
    }

    function renderGenAiMessages() {
      const box = document.getElementById(`genai-messages`);
      if (!box) return;
      box.innerHTML = APP_STATE.genai.messages.map((m, idx) => {
        const isUser = m.role === `user`;
        const sqlBlock = !isUser ? extractCodeBlock(m.text, `sql`) : null;
        const mmdBlock = !isUser ? extractCodeBlock(m.text, `mermaid`) : null;
        let actionHtml = ``;
        if (sqlBlock || mmdBlock) {
          actionHtml = `<div class="genai-msg-actions">` +
            (sqlBlock ? `<button type="button" class="btn btn-secondary btn-compact" style="font-size: 0.72rem; min-height: 28px;" onclick="applySqlFromChat(${idx})">▶ SQLを実行</button>` : ``) +
            (mmdBlock ? `<button type="button" class="btn btn-secondary btn-compact" style="font-size: 0.72rem; min-height: 28px;" onclick="applyMermaidFromChat(${idx})">📊 図解スタジオへ反映</button>` : ``) +
            `</div>`;
        }
        return `
          <div class="genai-msg ${isUser ? `is-user` : `is-ai`}">
            <span class="genai-msg-meta">${isUser ? `YOU` : `GEMI AI`} · ${escapeHtml(m.time || ``)}</span>
            <div>${escapeHtml(m.text)}</div>
            ${actionHtml}
          </div>
        `;
      }).join(``);
      box.scrollTop = box.scrollHeight;
    }

    function buildGenAiSystemContext() {
      const cfg = APP_STATE.config;
      const stageCounts = cfg.stages.map((st) => `${st}:${APP_STATE.rows.filter((r) => r.stage === st).length}件`).join(`, `);
      const sampleRows = APP_STATE.rows.slice(0, 20);
      return [
        `あなたはポータルワークベンチに常駐する知的で親しみやすいAIパートナー「Gemi（ジェミ）」です。日本語で簡潔かつ的確に回答してください。`,
        `【現在の案件コンテキスト】`,
        `- 案件タイトル: ${cfg.title}`,
        `- テーブル名: ${cfg.tableName}`,
        `- BPMSステージ順序: ${cfg.stages.join(` -> `)}`,
        `- ステージ別件数: ${stageCounts}`,
        `- 前段ミス検知ルール: ${cfg.gateRule ? cfg.gateRule.message : `なし`}`,
        `- 項目定義: ${(cfg.fields || []).map((f) => `${f.key}(${f.label}:${f.type})`).join(`, `)}`,
        `- 現在データ(最大20件): ${JSON.stringify(sampleRows)}`,
        ``,
        `【出力ルール】`,
        `- SQLを提案する場合は、必ず \`\`\`sql ... \`\`\` コードブロック内に1本のクエリ（テーブル名は ${cfg.tableName}）を書いてください。`,
        `- Mermaid図を提案する場合は、必ず \`\`\`mermaid ... \`\`\` コードブロック内に書いてください。`
      ].join(`\n`);
    }

    async function logChatToSupabaseIfEnabled(prefix, content) {
      if (!APP_STATE.genai.logToSupabase || !APP_STATE.supabase.url || !APP_STATE.supabase.key) return;
      try {
        await fetch(`${APP_STATE.supabase.url}/rest/v1/chat_history`, {
          method: `POST`,
          headers: getSbHeaders({ Prefer: `return=minimal` }),
          body: JSON.stringify([{ content: `${prefix}: ${content}` }])
        });
      } catch (e) {
        // Ignore silent logging failure
      }
    }

    async function callGeminiWithBackoff(userText) {
      const apiKey = APP_STATE.genai.apiKey || ``;
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${encodeURIComponent(apiKey)}`;
      const historyContents = APP_STATE.genai.messages
        .slice(-8)
        .filter((m) => m.role === `user` || m.role === `ai`)
        .map((m) => ({
          role: m.role === `user` ? `user` : `model`,
          parts: [{ text: m.text }]
        }));

      const payload = {
        contents: historyContents.length > 0 ? historyContents : [{ role: `user`, parts: [{ text: userText }] }],
        systemInstruction: {
          parts: [{ text: buildGenAiSystemContext() }]
        }
      };

      const delays = [1000, 2000, 4000];
      let lastError = null;
      for (let attempt = 0; attempt <= delays.length; attempt += 1) {
        try {
          const res = await fetch(apiUrl, {
            method: `POST`,
            headers: { "Content-Type": `application/json` },
            body: JSON.stringify(payload)
          });
          if (!res.ok) {
            if ((res.status === 429 || res.status >= 500) && attempt < delays.length) {
              await new Promise((r) => setTimeout(r, delays[attempt]));
              continue;
            }
            const errTxt = await res.text();
            throw new Error(`HTTP ${res.status}: ${errTxt.slice(0, 140)}`);
          }
          const data = await res.json();
          const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (!text) throw new Error(`モデルからの応答テキストが空でした。`);
          return text.trim();
        } catch (err) {
          lastError = err;
          if (attempt < delays.length) {
            await new Promise((r) => setTimeout(r, delays[attempt]));
          }
        }
      }
      throw lastError || new Error(`Gemini API 呼び出しに失敗しました。`);
    }

    async function handleGenAiSubmit(event) {
      if (event && typeof event.preventDefault === `function`) event.preventDefault();
      if (APP_STATE.genai.isBusy) return;

      const inp = document.getElementById(`genai-input`);
      const sendBtn = document.getElementById(`genai-send-btn`);
      const text = (inp?.value || ``).trim();
      if (!text) return;

      inp.value = ``;
      APP_STATE.genai.messages.push({ role: `user`, text: text, time: formatNowTime() });
      const thinkingIdx = APP_STATE.genai.messages.length;
      APP_STATE.genai.messages.push({ role: `ai`, text: `思考中...`, time: formatNowTime() });
      renderGenAiMessages();

      APP_STATE.genai.isBusy = true;
      if (sendBtn) sendBtn.disabled = true;
      logChatToSupabaseIfEnabled(`User`, text);

      try {
        const reply = await callGeminiWithBackoff(text);
        APP_STATE.genai.messages[thinkingIdx] = { role: `ai`, text: reply, time: formatNowTime() };
        logChatToSupabaseIfEnabled(`Gemi`, reply);
      } catch (err) {
        APP_STATE.genai.messages[thinkingIdx] = {
          role: `ai`,
          text: `接続エラーが発生しました: ${err.message}\n（外部ブラウザで開いている場合は、右上の⚙️設定アイコンから Gemini API Key を入力して再試行してください）`,
          time: formatNowTime()
        };
      } finally {
        APP_STATE.genai.isBusy = false;
        if (sendBtn) sendBtn.disabled = false;
        renderGenAiMessages();
      }
    }

    /* =====================================================================
       Per-Stage Chat Channels, Individual Supabase Tables & BPMS Auto-Sim
       ===================================================================== */
    function getStageChatStorageMap() {
      try {
        const raw = localStorage.getItem(STAGE_CHAT_STORAGE_KEY);
        return raw ? JSON.parse(raw) : {};
      } catch (e) {
        return {};
      }
    }

    function saveStageChatConfigs() {
      try {
        const allMap = getStageChatStorageMap();
        allMap[APP_STATE.presetId] = APP_STATE.genai.stageConfigs;
        localStorage.setItem(STAGE_CHAT_STORAGE_KEY, JSON.stringify(allMap));
      } catch (e) {
        // Ignore storage error
      }
    }

    function ensureStageChatConfigs() {
      const stages = (APP_STATE.config && APP_STATE.config.stages) || [`受付`, `確認`, `承認`, `完了`];
      const storedAll = getStageChatStorageMap();
      const storedForPreset = storedAll[APP_STATE.presetId] || {};
      const defaultAgents = [`gemiA`, `gemiB`, `gemiC`, `gemiD`, `gemiE`, `gemiF`];
      const nextConfigs = {};

      stages.forEach((stageName, idx) => {
        const existing = (APP_STATE.genai.stageConfigs && APP_STATE.genai.stageConfigs[stageName]) || storedForPreset[stageName];
        const agent = defaultAgents[idx] || `gemi${idx + 1}`;
        nextConfigs[stageName] = {
          agentName: existing && existing.agentName ? existing.agentName : `${agent} (${stageName}担当)`,
          supabaseTable: existing && existing.supabaseTable ? existing.supabaseTable : `${agent}_chat`
        };
        if (!Array.isArray(APP_STATE.genai.stageMessages[stageName])) {
          APP_STATE.genai.stageMessages[stageName] = [];
        }
      });

      APP_STATE.genai.stageConfigs = nextConfigs;
      if (!APP_STATE.genai.activeStage || !stages.includes(APP_STATE.genai.activeStage)) {
        APP_STATE.genai.activeStage = stages[0];
      }
      APP_STATE.genai.messages = APP_STATE.genai.stageMessages[APP_STATE.genai.activeStage];
    }

    function getActiveStageChatConfig() {
      ensureStageChatConfigs();
      const st = APP_STATE.genai.activeStage;
      return APP_STATE.genai.stageConfigs[st] || { agentName: `Gemi`, supabaseTable: `chat_history` };
    }

    function toggleStageChatConfigPanel() {
      const panel = document.getElementById(`stage-chat-config-panel`);
      if (panel) {
        panel.classList.toggle(`is-hidden`);
        if (!panel.classList.contains(`is-hidden`)) {
          renderStageChatConfigPanel();
        }
      }
    }

    function renderStageChatConfigPanel() {
      const grid = document.getElementById(`stage-chat-config-grid`);
      if (!grid || !APP_STATE.config) return;
      ensureStageChatConfigs();
      const stages = APP_STATE.config.stages || [];
      grid.innerHTML = stages.map((st, idx) => {
        const cfg = APP_STATE.genai.stageConfigs[st];
        return `
          <div class="stage-chat-config-card">
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <span class="mono-label">STAGE 0${idx + 1}</span>
              <strong style="font-size: 0.84rem; color: var(--primary);">${escapeHtml(st)}</strong>
            </div>
            <div class="field-group">
              <label class="field-label" style="font-size: 0.72rem;">担当チャット名</label>
              <input type="text" class="field-input" style="min-height: 32px; padding: 0.3rem 0.55rem; font-size: 0.78rem;" value="${escapeHtml(cfg.agentName)}" onchange="updateStageChatConfig('${escapeHtml(st)}', 'agentName', this.value)">
            </div>
            <div class="field-group">
              <label class="field-label" style="font-size: 0.72rem;">Supabase テーブル名</label>
              <input type="text" class="field-input" list="sb-table-datalist" style="min-height: 32px; padding: 0.3rem 0.55rem; font-size: 0.78rem; font-family: var(--font-label);" value="${escapeHtml(cfg.supabaseTable)}" onchange="updateStageChatConfig('${escapeHtml(st)}', 'supabaseTable', this.value)">
            </div>
            <button type="button" class="btn btn-ghost btn-compact" style="min-height: 28px; font-size: 0.74rem;" onclick="switchGenAiStage('${escapeHtml(st)}', { openChat: true })">
              このチャットを開く
            </button>
          </div>
        `;
      }).join(``);
    }

    function updateStageChatConfig(stageName, key, val) {
      ensureStageChatConfigs();
      const cleaned = String(val || ``).trim();
      if (!cleaned || !APP_STATE.genai.stageConfigs[stageName]) return;
      APP_STATE.genai.stageConfigs[stageName][key] = cleaned;
      saveStageChatConfigs();
      renderBpmsPipeline();
      renderGenAiStageBar();
      setNotice(`ステージ「${stageName}」の設定（${key === `supabaseTable` ? `Supabaseテーブル: ${cleaned}` : `担当: ${cleaned}`}）を保存しました。`, `success`);
    }

    function resetStageChatDefaults() {
      const stages = (APP_STATE.config && APP_STATE.config.stages) || [];
      const defaultAgents = [`gemiA`, `gemiB`, `gemiC`, `gemiD`, `gemiE`, `gemiF`];
      stages.forEach((st, idx) => {
        const agent = defaultAgents[idx] || `gemi${idx + 1}`;
        APP_STATE.genai.stageConfigs[st] = {
          agentName: `${agent} (${st}担当)`,
          supabaseTable: `${agent}_chat`
        };
      });
      saveStageChatConfigs();
      renderBpmsPipeline();
      renderStageChatConfigPanel();
      renderGenAiStageBar();
      setNotice(`各ステージのチャット名・Supabaseテーブル名を既定値に戻しました。`, `info`);
    }

    function renderGenAiStageBar() {
      ensureStageChatConfigs();
      const tabsEl = document.getElementById(`genai-stage-tabs`);
      const tblInput = document.getElementById(`genai-active-sb-table`);
      const modelLabel = document.getElementById(`genai-model-label`);
      const headerTitle = document.querySelector(`.genai-header-title strong`);
      const stages = APP_STATE.config.stages || [];
      const activeStage = APP_STATE.genai.activeStage;
      const activeCfg = getActiveStageChatConfig();

      if (tabsEl) {
        tabsEl.innerHTML = stages.map((st, idx) => {
          const isAct = st === activeStage;
          return `
            <button type="button" class="genai-stage-tab ${isAct ? `is-active` : ``}" onclick="switchGenAiStage('${escapeHtml(st)}')">
              <span>0${idx + 1}. ${escapeHtml(st)}</span>
            </button>
          `;
        }).join(``);
      }
      if (tblInput) {
        tblInput.value = activeCfg.supabaseTable || `chat_history`;
      }
      if (headerTitle) {
        headerTitle.textContent = activeCfg.agentName || `Gemi AI アシスタント`;
      }
      if (modelLabel) {
        modelLabel.textContent = `STAGE: ${activeStage} / SB: ${activeCfg.supabaseTable}`;
      }
    }

    function updateActiveChatSupabaseTable(newTable) {
      const cleaned = String(newTable || ``).trim();
      if (!cleaned) return;
      updateStageChatConfig(APP_STATE.genai.activeStage, `supabaseTable`, cleaned);
      renderStageChatConfigPanel();
    }

    function switchGenAiStage(stageName, options = {}) {
      ensureStageChatConfigs();
      const stages = APP_STATE.config.stages || [];
      if (!stages.includes(stageName)) return;

      APP_STATE.genai.activeStage = stageName;
      if (!Array.isArray(APP_STATE.genai.stageMessages[stageName])) {
        APP_STATE.genai.stageMessages[stageName] = [];
      }
      APP_STATE.genai.messages = APP_STATE.genai.stageMessages[stageName];

      const cfg = getActiveStageChatConfig();
      if (APP_STATE.genai.messages.length === 0) {
        APP_STATE.genai.messages.push({
          role: `ai`,
          text: `【${stageName}】担当の ${cfg.agentName} です✨\nこのチャットは Supabase テーブル「${cfg.supabaseTable}」に紐づいています（上の入力欄からいつでもテーブル変更OK）。`,
          time: formatNowTime()
        });
      }

      if (options.openChat) {
        toggleGenAiChat(true);
      }
      renderGenAiStageBar();
      renderGenAiMessages();
    }

    async function pullActiveStageChatFromSupabase() {
      if (!ensureSbCredentials()) return;
      const cfg = getActiveStageChatConfig();
      const tbl = cfg.supabaseTable;
      try {
        setNotice(`Supabase「${tbl}」からチャット履歴を受信中...`, `info`);
        const res = await fetch(`${APP_STATE.supabase.url}/rest/v1/${encodeURIComponent(tbl)}?select=*&order=id.asc&limit=30`, {
          method: `GET`,
          headers: getSbHeaders()
        });
        if (!res.ok) {
          const errTxt = await res.text();
          setNotice(`テーブル「${tbl}」の読込エラー (HTTP ${res.status}): ${errTxt.slice(0, 100)}`, `warning`);
          return;
        }
        const rows = await res.json();
        if (!Array.isArray(rows) || rows.length === 0) {
          setNotice(`テーブル「${tbl}」にチャット履歴はまだありません。`, `info`);
          return;
        }
        APP_STATE.genai.stageMessages[APP_STATE.genai.activeStage] = rows.map((r) => {
          const rawContent = String(r.content ?? r.message ?? JSON.stringify(r));
          const isUser = r.role === `user` || rawContent.startsWith(`User:`);
          return {
            role: isUser ? `user` : `ai`,
            text: rawContent.replace(/^(User|Gemi):\s*/, ``),
            time: r.created_at ? String(r.created_at).slice(11, 19) : formatNowTime()
          };
        });
        APP_STATE.genai.messages = APP_STATE.genai.stageMessages[APP_STATE.genai.activeStage];
        renderGenAiMessages();
        setNotice(`Supabase「${tbl}」から ${rows.length} 件のメッセージを読み込みました！`, `success`);
      } catch (err) {
        setNotice(`チャットPULLエラー: ${err.message}`, `error`);
      }
    }

    function updateSimulationUi() {
      const bar = document.getElementById(`bpms-sim-toolbar`);
      const btn = document.getElementById(`btn-bpms-sim-toggle`);
      const statusEl = document.getElementById(`bpms-sim-status-text`);
      const isRun = APP_STATE.simulation.running;

      if (bar) bar.classList.toggle(`is-running`, isRun);
      if (btn) {
        btn.className = isRun ? `btn btn-danger-ghost btn-compact` : `btn btn-primary btn-compact`;
        btn.innerHTML = isRun
          ? `<i data-lucide="square" width="14" height="14" aria-hidden="true"></i><span>シミュ停止</span>`
          : `<i data-lucide="play" width="14" height="14" aria-hidden="true"></i><span>自動シミュ開始</span>`;
      }
      if (statusEl && !isRun) {
        statusEl.textContent = `待機中（再生するとステージ遷移に合わせて右下チャットが自動切替します）`;
      }
      if (window.lucide && typeof window.lucide.createIcons === `function`) {
        window.lucide.createIcons();
      }
    }

    function stopBpmsSimulation(reasonMsg) {
      if (APP_STATE.simulation.timerId) {
        clearInterval(APP_STATE.simulation.timerId);
        APP_STATE.simulation.timerId = null;
      }
      APP_STATE.simulation.running = false;
      APP_STATE.simulation.activeStage = ``;
      updateSimulationUi();
      renderBpmsPipeline();
      if (reasonMsg) {
        const statusEl = document.getElementById(`bpms-sim-status-text`);
        if (statusEl) statusEl.textContent = reasonMsg;
      }
    }

    function toggleBpmsSimulation() {
      if (APP_STATE.simulation.running) {
        stopBpmsSimulation(`シミュレーションを停止しました。`);
        setNotice(`BPMS 自動シミュレーションを停止しました。`, `info`);
        return;
      }

      const cfg = APP_STATE.config;
      const stages = cfg.stages || [];
      if (stages.length < 2 || APP_STATE.rows.length === 0) {
        setNotice(`シミュレーション対象のレコードがありません。`, `warning`);
        return;
      }

      // 対象レコードを決定（未選択または最終ステージ済みなら先頭レコードを初期ステージへ戻してデモ開始）
      const finalStage = stages[stages.length - 1];
      let target = APP_STATE.rows.find((r) => r.id === APP_STATE.selectedRowId);
      if (!target || target.stage === finalStage) {
        target = APP_STATE.rows.find((r) => r.stage !== finalStage) || APP_STATE.rows[0];
        if (target.stage === finalStage) {
          target.stage = stages[0];
          target.hop_count = 0;
        }
      }

      APP_STATE.selectedRowId = target.id;
      APP_STATE.simulation.activeRecordId = target.id;
      APP_STATE.simulation.activeStage = target.stage;
      APP_STATE.simulation.running = true;

      const autoChat = Boolean(document.getElementById(`sim-auto-chat-switch`)?.checked);
      const speedMs = Number(document.getElementById(`sim-speed-select`)?.value || 2500);
      const firstKey = cfg.fields[0] ? cfg.fields[0].key : `id`;
      const targetLabel = `#${target.id} ${target[firstKey] || ``}`;

      if (autoChat) {
        switchGenAiStage(target.stage, { openChat: true });
        const stCfg = getActiveStageChatConfig();
        const startMsg = `🚀 [BPMS自動シミュ開始] レコード ${targetLabel} を「${target.stage}」で受信しました。\n▶ 同期先テーブル: ${stCfg.supabaseTable}`;
        APP_STATE.genai.stageMessages[target.stage].push({ role: `ai`, text: startMsg, time: formatNowTime() });
        renderGenAiMessages();
        logChatToSupabaseIfEnabled(stCfg.agentName, startMsg, target.stage);
      }

      const statusEl = document.getElementById(`bpms-sim-status-text`);
      if (statusEl) statusEl.textContent = `実行中: ${targetLabel} — 現在ステージ「${target.stage}」`;
      updateSimulationUi();
      renderAll();

      APP_STATE.simulation.timerId = setInterval(() => {
        runBpmsSimTick();
      }, speedMs);
    }

    function runBpmsSimTick() {
      const cfg = APP_STATE.config;
      const stages = cfg.stages || [];
      const row = APP_STATE.rows.find((r) => r.id === APP_STATE.simulation.activeRecordId);
      if (!row) {
        stopBpmsSimulation(`対象レコードが見つからないため停止しました。`);
        return;
      }

      const curIdx = stages.indexOf(row.stage);
      const nextIdx = curIdx + 1;
      const firstKey = cfg.fields[0] ? cfg.fields[0].key : `id`;
      const targetLabel = `#${row.id} ${row[firstKey] || ``}`;
      const autoChat = Boolean(document.getElementById(`sim-auto-chat-switch`)?.checked);
      const autoFixGate = Boolean(document.getElementById(`sim-auto-fix-gate`)?.checked);

      if (nextIdx >= stages.length) {
        stopBpmsSimulation(`完了: ${targetLabel} が最終ステージ「${row.stage}」へ到達しました！`);
        setNotice(`BPMS 自動シミュレーション完了！${targetLabel} の全工程リレーが終了しました。`, `success`);
        return;
      }

      // 前段ミス検知ゲートチェック
      let gate = validateGate(row, nextIdx);
      let autoFixedNotes = ``;
      if (!gate.ok) {
        if (autoFixGate) {
          (cfg.gateRule.requiredKeys || []).forEach((k) => {
            const fDef = cfg.fields.find((f) => f.key === k);
            if (fDef && fDef.type === `number` && (!row[k] || Number(row[k]) <= 0)) {
              row[k] = 500000;
            } else if (!row[k] || String(row[k]).trim() === ``) {
              row[k] = `auto://verified_${row.id}`;
            }
          });
          autoFixedNotes = `\n（※ 前段ミス検知ゲートの不足項目をAIが自動補完して通過しました）`;
          gate = validateGate(row, nextIdx);
        } else {
          if (autoChat) {
            switchGenAiStage(row.stage, { openChat: true });
            APP_STATE.genai.stageMessages[row.stage].push({
              role: `ai`,
              text: `🚨 [ゲート停止] ${targetLabel}: ${gate.msg}`,
              time: formatNowTime()
            });
            renderGenAiMessages();
          }
          stopBpmsSimulation(`前段ミス検知ゲートで一時停止しました（${row.stage}）。`);
          setNotice(gate.msg, `error`);
          return;
        }
      }

      const prevStage = row.stage;
      const nextStage = stages[nextIdx];
      const prevCfg = APP_STATE.genai.stageConfigs[prevStage] || { agentName: prevStage, supabaseTable: `chat_history` };
      const nextCfg = APP_STATE.genai.stageConfigs[nextStage] || { agentName: nextStage, supabaseTable: `chat_history` };

      // 1. 旧ステージ側へバトン送出ログを残す
      if (autoChat) {
        if (!Array.isArray(APP_STATE.genai.stageMessages[prevStage])) APP_STATE.genai.stageMessages[prevStage] = [];
        const handoffOut = `📤 [バトン送出] ${targetLabel} を「${nextStage} (${nextCfg.agentName} / SB: ${nextCfg.supabaseTable})」へ引き継ぎました。${autoFixedNotes}`;
        APP_STATE.genai.stageMessages[prevStage].push({ role: `ai`, text: handoffOut, time: formatNowTime() });
        logChatToSupabaseIfEnabled(prevCfg.agentName, handoffOut, prevStage);
      }

      // 2. レコードを次ステージへ遷移
      row.stage = nextStage;
      row.hop_count = Math.min(4, Number(row.hop_count || 0) + 1);
      APP_STATE.simulation.activeStage = nextStage;
      syncSingleRowUpsert(row);

      // 3. 右下チャットを新ステージへ自動切替＆受信ログ表示
      if (autoChat) {
        switchGenAiStage(nextStage, { openChat: true });
        const handoffIn = `📥 [バトン受信] ${prevCfg.agentName} から ${targetLabel} を引き継ぎました！\n▶ 担当ステージ: ${nextStage} (hop: ${row.hop_count}/4)\n▶ 同期先テーブル: ${nextCfg.supabaseTable}`;
        APP_STATE.genai.stageMessages[nextStage].push({ role: `ai`, text: handoffIn, time: formatNowTime() });
        renderGenAiMessages();
        logChatToSupabaseIfEnabled(nextCfg.agentName, handoffIn, nextStage);
      }

      const statusEl = document.getElementById(`bpms-sim-status-text`);
      if (statusEl) {
        statusEl.textContent = `実行中: ${targetLabel} — 「${prevStage}」→「${nextStage}」(${nextCfg.supabaseTable})`;
      }
      renderAll();
      persistState();
    }

    function toggleGenAiChat(forceState) {
      const win = document.getElementById(`genai-popup-window`);
      if (!win) return;
      ensureStageChatConfigs();
      const next = typeof forceState === `boolean` ? forceState : !APP_STATE.genai.isOpen;
      APP_STATE.genai.isOpen = next;
      win.classList.toggle(`is-hidden`, !next);
      if (next) {
        renderGenAiStageBar();
        if (APP_STATE.genai.messages.length === 0) {
          const stCfg = getActiveStageChatConfig();
          APP_STATE.genai.messages.push({
            role: `ai`,
            text: `こんにちは！【${APP_STATE.genai.activeStage}】担当の ${stCfg.agentName} です✨\n現在表示中の「${APP_STATE.config.title}」（${APP_STATE.rows.length}件）と、同期先テーブル「${stCfg.supabaseTable}」を把握しています。\n滞留状況の要約、集計SQLの作成、Mermaid図の生成など何でも聞いてくださいね！`,
            time: formatNowTime()
          });
          renderGenAiMessages();
        }
        const inp = document.getElementById(`genai-input`);
        if (inp) setTimeout(() => inp.focus(), 60);
      }
    }

    function toggleGenAiSettings() {
      const drawer = document.getElementById(`genai-settings-drawer`);
      if (drawer) drawer.classList.toggle(`is-hidden`);
    }

    function clearGenAiChat() {
      ensureStageChatConfigs();
      const st = APP_STATE.genai.activeStage;
      const stCfg = getActiveStageChatConfig();
      APP_STATE.genai.stageMessages[st] = [{
        role: `ai`,
        text: `【${st}】(${stCfg.supabaseTable}) の会話履歴をリセットしました。何でもご相談ください！`,
        time: formatNowTime()
      }];
      APP_STATE.genai.messages = APP_STATE.genai.stageMessages[st];
      renderGenAiMessages();
    }

    function buildDynamicBpmnXml(cfg) {
      const stages = cfg.stages || [`受付`, `確認`, `承認`, `完了`];
      const gateIdx = cfg.gateRule ? Math.min(cfg.gateRule.stageIndex, Math.max(0, stages.length - 2)) : -1;

      const nodes = [];
      const edges = [];
      const shapes = [];
      const diEdges = [];

      let cursorX = 110;
      const baseY = 160;
      const taskW = 136;
      const taskH = 74;
      const gapX = 58;

      // Start Event
      nodes.push(`<bpmn:startEvent id="StartEvent_1" name="起票・受付開始"><bpmn:outgoing>Flow_start</bpmn:outgoing></bpmn:startEvent>`);
      shapes.push(`<bpmndi:BPMNShape id="Shape_StartEvent_1" bpmnElement="StartEvent_1"><dc:Bounds x="${cursorX}" y="${baseY - 18}" width="36" height="36" /></bpmndi:BPMNShape>`);
      let prevId = `StartEvent_1`;
      let prevRightX = cursorX + 36;
      let prevMidY = baseY;
      cursorX += 36 + gapX;

      let flowSeq = 1;
      const stagePositions = [];

      stages.forEach((stageName, idx) => {
        const taskId = `Task_stage_${idx}`;
        const taskType = idx === 0 ? `bpmn:userTask` : (idx === stages.length - 1 ? `bpmn:serviceTask` : `bpmn:userTask`);
        const incomingId = idx === 0 ? `Flow_start` : `Flow_${flowSeq++}`;

        edges.push(`<bpmn:sequenceFlow id="${incomingId}" sourceRef="${prevId}" targetRef="${taskId}" />`);
        diEdges.push(
          `<bpmndi:BPMNEdge id="Edge_${incomingId}" bpmnElement="${incomingId}">` +
          `<di:waypoint x="${prevRightX}" y="${prevMidY}" />` +
          `<di:waypoint x="${cursorX}" y="${baseY}" />` +
          `</bpmndi:BPMNEdge>`
        );

        const taskX = cursorX;
        const taskY = baseY - taskH / 2;
        stagePositions.push({ id: taskId, x: taskX, y: taskY, w: taskW, h: taskH });

        nodes.push(`<${taskType} id="${taskId}" name="${escapeXml(stageName)}" />`);
        shapes.push(`<bpmndi:BPMNShape id="Shape_${taskId}" bpmnElement="${taskId}"><dc:Bounds x="${taskX}" y="${taskY}" width="${taskW}" height="${taskH}" /></bpmndi:BPMNShape>`);

        prevId = taskId;
        prevRightX = taskX + taskW;
        prevMidY = baseY;
        cursorX += taskW + gapX;

        // Insert Validation Gateway after gateIdx
        if (idx === gateIdx && idx < stages.length - 1) {
          const gwId = `Gateway_validate`;
          const gwSize = 50;
          const gwFlowId = `Flow_${flowSeq++}`;

          edges.push(`<bpmn:sequenceFlow id="${gwFlowId}" sourceRef="${prevId}" targetRef="${gwId}" />`);
          diEdges.push(
            `<bpmndi:BPMNEdge id="Edge_${gwFlowId}" bpmnElement="${gwFlowId}">` +
            `<di:waypoint x="${prevRightX}" y="${prevMidY}" />` +
            `<di:waypoint x="${cursorX}" y="${baseY}" />` +
            `</bpmndi:BPMNEdge>`
          );

          nodes.push(`<bpmn:exclusiveGateway id="${gwId}" name="前段ミス検知ゲート" />`);
          shapes.push(`<bpmndi:BPMNShape id="Shape_${gwId}" bpmnElement="${gwId}" isMarkerVisible="true"><dc:Bounds x="${cursorX}" y="${baseY - gwSize / 2}" width="${gwSize}" height="${gwSize}" /></bpmndi:BPMNShape>`);

          // Loopback arrow for validation error (NG -> back to previous stage)
          const ngFlowId = `Flow_gate_ng`;
          const targetStagePos = stagePositions[idx];
          const gwBottomX = cursorX + gwSize / 2;
          const gwBottomY = baseY + gwSize / 2;
          const loopY = baseY + 86;
          const backX = targetStagePos.x + targetStagePos.w / 2;
          const backBottomY = targetStagePos.y + targetStagePos.h;

          edges.push(`<bpmn:sequenceFlow id="${ngFlowId}" name="不備あり(差戻)" sourceRef="${gwId}" targetRef="${targetStagePos.id}" />`);
          diEdges.push(
            `<bpmndi:BPMNEdge id="Edge_${ngFlowId}" bpmnElement="${ngFlowId}">` +
            `<di:waypoint x="${gwBottomX}" y="${gwBottomY}" />` +
            `<di:waypoint x="${gwBottomX}" y="${loopY}" />` +
            `<di:waypoint x="${backX}" y="${loopY}" />` +
            `<di:waypoint x="${backX}" y="${backBottomY}" />` +
            `</bpmndi:BPMNEdge>`
          );

          prevId = gwId;
          prevRightX = cursorX + gwSize;
          prevMidY = baseY;
          cursorX += gwSize + gapX;
        }
      });

      // End Event
      const endFlowId = `Flow_end`;
      edges.push(`<bpmn:sequenceFlow id="${endFlowId}" sourceRef="${prevId}" targetRef="EndEvent_1" />`);
      diEdges.push(
        `<bpmndi:BPMNEdge id="Edge_${endFlowId}" bpmnElement="${endFlowId}">` +
        `<di:waypoint x="${prevRightX}" y="${prevMidY}" />` +
        `<di:waypoint x="${cursorX}" y="${baseY}" />` +
        `</bpmndi:BPMNEdge>`
      );
      nodes.push(`<bpmn:endEvent id="EndEvent_1" name="完了・ログ保存" />`);
      shapes.push(`<bpmndi:BPMNShape id="Shape_EndEvent_1" bpmnElement="EndEvent_1"><dc:Bounds x="${cursorX}" y="${baseY - 18}" width="36" height="36" /></bpmndi:BPMNShape>`);

      return `<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"
  xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
  xmlns:dc="http://www.omg.org/spec/DD/20100524/DC"
  xmlns:di="http://www.omg.org/spec/DD/20100524/DI"
  id="Definitions_1" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:process id="Process_${escapeXml(cfg.tableName)}" name="${escapeXml(cfg.title)}" isExecutable="false">
    ${nodes.join(`\n    `)}
    ${edges.join(`\n    `)}
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_${escapeXml(cfg.tableName)}">
      ${shapes.join(`\n      `)}
      ${diEdges.join(`\n      `)}
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>`;
    }

    function buildMermaidCode(type) {
      const cfg = APP_STATE.config;
      const tbl = cfg.tableName || `bpms_cases`;
      const stages = cfg.stages || [`受付`, `確認`, `承認`, `完了`];
      const fields = cfg.fields || [];

      if (type === `flow`) {
        const lines = [`flowchart LR`];
        lines.push(`    Start(["開始: ${cfg.title}"]) --> S0`);
        stages.forEach((st, idx) => {
          const cnt = APP_STATE.rows.filter((r) => r.stage === st).length;
          lines.push(`    S${idx}["${idx + 1}. ${st}<br/>(${cnt} 件)"]`);
        });
        const gateIdx = cfg.gateRule ? Math.min(cfg.gateRule.stageIndex, Math.max(0, stages.length - 2)) : -1;
        for (let i = 0; i < stages.length - 1; i += 1) {
          if (i === gateIdx) {
            const reqText = (cfg.gateRule.requiredKeys || []).join(` / `);
            lines.push(`    S${i} --> G1{"前段ミス検知ゲート<br/>必須: ${reqText}"}`);
            lines.push(`    G1 -->|"OK"| S${i + 1}`);
            lines.push(`    G1 -.->|"不備差戻し"| S${i}`);
          } else {
            lines.push(`    S${i} --> S${i + 1}`);
          }
        }
        lines.push(`    S${stages.length - 1} --> End(["完了: DuckDB / GSS 記録"])`);
        return lines.join(`\n`);
      }

      if (type === `er`) {
        const upperTbl = tbl.toUpperCase();
        const attrLines = [
          `        int id PK`,
          ...fields.map((f) => {
            const sqlType = f.type === `number` ? `int` : `string`;
            const safeKey = String(f.key).replace(/[^a-zA-Z0-9_]/g, `_`);
            return `        ${sqlType} ${safeKey} "${f.label}"`;
          }),
          `        string stage FK "現在BPMSステージ"`,
          `        int hop_count "自動リレー回数(上限4)"`
        ];
        return [
          `erDiagram`,
          `    ${upperTbl} {`,
          ...attrLines,
          `    }`,
          `    BPMS_STAGE_MASTER {`,
          `        string stage_name PK`,
          `        int sort_order`,
          `        string gate_rule`,
          `    }`,
          `    WORKFLOW_HISTORY {`,
          `        int log_id PK`,
          `        int record_id FK`,
          `        string from_stage`,
          `        string to_stage`,
          `        datetime transitioned_at`,
          `    }`,
          `    GSS_LEDGER_LINK {`,
          `        string task_key PK`,
          `        int record_id FK`,
          `        string sheet_url`,
          `    }`,
          `    BPMS_STAGE_MASTER ||--o{ ${upperTbl} : "defines"`,
          `    ${upperTbl} ||--o{ WORKFLOW_HISTORY : "tracks"`,
          `    ${upperTbl} ||--o| GSS_LEDGER_LINK : "maps_1to1"`
        ].join(`\n`);
      }

      if (type === `class`) {
        const className = tbl
          .split(`_`)
          .map((w) => w.charAt(0).toUpperCase() + w.slice(1))
          .join(``) + `Record`;
        const fieldLines = fields.map((f) => {
          const t = f.type === `number` ? `number` : `string`;
          return `      +${t} ${f.key}`;
        });
        return [
          `classDiagram`,
          `    class ${className} {`,
          `      +number id`,
          ...fieldLines,
          `      +string stage`,
          `      +number hop_count`,
          `      +validateGate() boolean`,
          `      +advanceStage() void`,
          `    }`,
          `    class BpmsStateEngine {`,
          `      +string[] stages`,
          `      +number maxHopCount`,
          `      +stepRecord(id, delta) Result`,
          `      +checkGateRule(record) ValidationResult`,
          `    }`,
          `    class DuckDbRepository {`,
          `      +string tableName`,
          `      +query(sql) ResultSet`,
          `      +insert(record) number`,
          `      +updateStage(id, stage) void`,
          `    }`,
          `    class PortalWorkbenchUI {`,
          `      +renderBpmnDiagram()`,
          `      +renderMermaidDiagram(type)`,
          `      +exportSingleHtml()`,
          `    }`,
          `    PortalWorkbenchUI --> BpmsStateEngine : orchestrates`,
          `    PortalWorkbenchUI --> DuckDbRepository : queries`,
          `    BpmsStateEngine ..> ${className} : validates & transitions`,
          `    DuckDbRepository "1" *-- "0..*" ${className} : stores`
        ].join(`\n`);
      }

      // sequence
      const firstStage = stages[0] || `受付`;
      const finalStage = stages[stages.length - 1] || `完了`;
      return [
        `sequenceDiagram`,
        `    actor User as 担当者`,
        `    participant UI as 1HTML ポータルUI`,
        `    participant Gate as BPMS前段ミス検知ゲート`,
        `    participant DB as DuckDB-Wasm (${tbl})`,
        `    participant Sync as GAS / n8n / GSS台帳`,
        ``,
        `    User->>UI: フォーム入力 ＆ レコード登録`,
        `    UI->>DB: INSERT INTO ${tbl} (stage='${firstStage}')`,
        `    DB-->>UI: 登録完了 ＆ KPI / BPMN件数バッジ更新`,
        `    User->>UI: 次工程へ進めるをクリック`,
        `    UI->>Gate: 必須項目 ＆ hop_count (<=4) 検証`,
        `    alt 不備あり（前段ミス検知）`,
        `        Gate-->>UI: エラー通知 ＆ 差し戻しハイライト`,
        `    else ゲート通過OK`,
        `        Gate->>DB: UPDATE ${tbl} SET stage='${finalStage}', hop_count=hop_count+1`,
        `        DB-->>Sync: 状態変更イベント / Supabase同期`,
        `        Sync-->>UI: 完了通知 ＆ ステージ別チャット切替`,
        `    end`
      ].join(`\n`);
    }

    function buildGenAiSystemContext() {
      const cfg = APP_STATE.config;
      const activeStage = APP_STATE.genai.activeStage || (cfg.stages && cfg.stages[0]) || ``;
      const stCfg = getActiveStageChatConfig();
      const stageCounts = cfg.stages.map((st) => `${st}:${APP_STATE.rows.filter((r) => r.stage === st).length}件`).join(`, `);
      const sampleRows = APP_STATE.rows.slice(0, 20);
      return [
        `あなたはポータルワークベンチに常駐する知的で親しみやすいAIパートナー「${stCfg.agentName}」です。現在担当しているBPMSステージは「${activeStage}」（紐づくSupabaseテーブル: ${stCfg.supabaseTable}）です。日本語で簡潔かつ的確に回答してください。`,
        `【現在の案件コンテキスト】`,
        `- 案件タイトル: ${cfg.title}`,
        `- テーブル名: ${cfg.tableName}`,
        `- BPMSステージ順序: ${cfg.stages.join(` -> `)}`,
        `- ステージ別件数: ${stageCounts}`,
        `- 前段ミス検知ルール: ${cfg.gateRule ? cfg.gateRule.message : `なし`}`,
        `- 項目定義: ${(cfg.fields || []).map((f) => `${f.key}(${f.label}:${f.type})`).join(`, `)}`,
        `- 現在データ(最大20件): ${JSON.stringify(sampleRows)}`,
        ``,
        `【出力ルール】`,
        `- SQLを提案する場合は、必ず \`\`\`sql ... \`\`\` コードブロック内に1本のクエリ（テーブル名は ${cfg.tableName}）を書いてください。`,
        `- Mermaid図を提案する場合は、必ず \`\`\`mermaid ... \`\`\` コードブロック内に書いてください。`
      ].join(`\n`);
    }

    async function logChatToSupabaseIfEnabled(prefix, content, stageOverride) {
      if (!APP_STATE.genai.logToSupabase || !APP_STATE.supabase.url || !APP_STATE.supabase.key) return;
      const targetStage = stageOverride || APP_STATE.genai.activeStage;
      const stCfg = (APP_STATE.genai.stageConfigs && APP_STATE.genai.stageConfigs[targetStage]) || {};
      const targetTable = stCfg.supabaseTable || `chat_history`;
      try {
        await fetch(`${APP_STATE.supabase.url}/rest/v1/${encodeURIComponent(targetTable)}`, {
          method: `POST`,
          headers: getSbHeaders({ Prefer: `return=minimal` }),
          body: JSON.stringify([{ content: `${prefix}: ${content}` }])
        });
      } catch (e) {
        // Ignore silent logging failure
      }
    }

    function switchDiagramTab(tabKey) {
      APP_STATE.activeDiagramTab = tabKey || `bpmn`;
      const tabs = [`bpmn`, `flow`, `er`, `class`, `sequence`];
      tabs.forEach((t) => {
        const btn = document.getElementById(`dtab-${t}`);
        if (btn) btn.classList.toggle(`is-active`, t === APP_STATE.activeDiagramTab);
      });

      const isBpmn = APP_STATE.activeDiagramTab === `bpmn`;
      const bpmnPane = document.getElementById(`diagram-pane-bpmn`);
      const mmdPane = document.getElementById(`diagram-pane-mermaid`);
      const fitBtn = document.getElementById(`btn-diagram-fit`);
      const codeBtn = document.getElementById(`btn-diagram-toggle-code`);
      const resetBtn = document.getElementById(`btn-diagram-reset-auto`);

      if (bpmnPane) bpmnPane.classList.toggle(`is-hidden`, !isBpmn);
      if (mmdPane) mmdPane.classList.toggle(`is-hidden`, isBpmn);
      if (fitBtn) fitBtn.classList.toggle(`is-hidden`, !isBpmn);
      if (codeBtn) codeBtn.classList.toggle(`is-hidden`, isBpmn);
      if (resetBtn) resetBtn.classList.toggle(`is-hidden`, isBpmn);

      renderActiveDiagram();
    }

    function renderActiveDiagram() {
      if (APP_STATE.activeDiagramTab === `bpmn`) {
        renderBpmnDiagram();
      } else {
        renderMermaidDiagram(APP_STATE.activeDiagramTab);
      }
    }

    async function renderBpmnDiagram() {
      const container = document.getElementById(`bpmn-canvas`);
      const badge = document.getElementById(`diagram-status-badge`);
      if (!container) return;

      const xml = buildDynamicBpmnXml(APP_STATE.config);
      APP_STATE.lastBpmnXml = xml;

      if (typeof window.BpmnJS !== `function`) {
        container.innerHTML = `<div style="padding: 1.5rem;" class="helper-text">BPMN.js ライブラリの読み込みを待機中、またはオフライン環境です。右上の「業務フロー (Mermaid)」タブをご利用いただけます。</div>`;
        if (badge) badge.textContent = `BPMN FALLBACK`;
        return;
      }

      try {
        if (!APP_STATE.bpmnViewer) {
          APP_STATE.bpmnViewer = new window.BpmnJS({ container: `#bpmn-canvas` });
          const eventBus = APP_STATE.bpmnViewer.get(`eventBus`);
          eventBus.on(`element.click`, (e) => {
            const bo = e && e.element && e.element.businessObject;
            if (!bo || !bo.id) return;
            const match = String(bo.id).match(/^Task_stage_(\d+)$/);
            if (match) {
              const idx = Number(match[1]);
              const stageName = APP_STATE.config.stages[idx];
              if (stageName) {
                filterByStage(stageName);
                setNotice(`BPMNタスク「${stageName}」で台帳を絞り込みました。`, `info`);
              }
            }
          });
        }

        await APP_STATE.bpmnViewer.importXML(xml);
        const canvas = APP_STATE.bpmnViewer.get(`canvas`);
        const overlays = APP_STATE.bpmnViewer.get(`overlays`);
        overlays.clear();

        APP_STATE.config.stages.forEach((stageName, idx) => {
          const count = APP_STATE.rows.filter((r) => r.stage === stageName).length;
          const html = `<div class="bpmn-count-badge ${count === 0 ? `is-zero` : ``}">${count} 件</div>`;
          try {
            overlays.add(`Task_stage_${idx}`, {
              position: { top: -12, right: 24 },
              html: html
            });
          } catch (ovErr) {
            // Ignore overlay attach error if element missing
          }
        });

        canvas.zoom(`fit-viewport`, `auto`);
        if (badge) badge.textContent = `BPMN 2.0 LIVE`;
      } catch (err) {
        if (badge) badge.textContent = `BPMN ERR`;
        container.innerHTML = `<div style="padding: 1.5rem; color: var(--error);" class="helper-text">BPMN描画エラー: ${escapeHtml(err.message || String(err))}</div>`;
      }
    }

    function fitBpmnViewport() {
      if (APP_STATE.bpmnViewer) {
        try {
          APP_STATE.bpmnViewer.get(`canvas`).zoom(`fit-viewport`, `auto`);
        } catch (e) {
          // Ignore
        }
      }
    }

    function toggleMermaidSourceEditor() {
      APP_STATE.showMermaidEditor = !APP_STATE.showMermaidEditor;
      const grid = document.getElementById(`mermaid-editor-grid`);
      const codeCol = document.getElementById(`mermaid-code-col`);
      if (grid) grid.classList.toggle(`is-split`, APP_STATE.showMermaidEditor);
      if (codeCol) codeCol.classList.toggle(`is-hidden`, !APP_STATE.showMermaidEditor);
    }

    function resetMermaidCustomOverride() {
      const key = `${APP_STATE.presetId}:${APP_STATE.activeDiagramTab}`;
      delete APP_STATE.customMermaidOverrides[key];
      renderMermaidDiagram(APP_STATE.activeDiagramTab);
      setNotice(`図のソースコードを現在の案件定義からの自動生成に戻しました。`, `info`);
    }

    function handleMermaidSourceInput() {
      const ta = document.getElementById(`mermaid-source-input`);
      if (!ta) return;
      const key = `${APP_STATE.presetId}:${APP_STATE.activeDiagramTab}`;
      APP_STATE.customMermaidOverrides[key] = ta.value;
      clearTimeout(window.__mmdDebounce);
      window.__mmdDebounce = setTimeout(() => {
        renderMermaidSvgFromCode(ta.value);
      }, 220);
    }

    function renderMermaidDiagram(tabKey) {
      const overrideKey = `${APP_STATE.presetId}:${tabKey}`;
      const code = APP_STATE.customMermaidOverrides[overrideKey] !== undefined
        ? APP_STATE.customMermaidOverrides[overrideKey]
        : buildMermaidCode(tabKey);
      APP_STATE.lastMermaidCode = code;

      const ta = document.getElementById(`mermaid-source-input`);
      if (ta && ta.value !== code) {
        ta.value = code;
      }
      renderMermaidSvgFromCode(code);
    }

    async function renderMermaidSvgFromCode(code) {
      const host = document.getElementById(`mermaid-preview-host`);
      const errEl = document.getElementById(`mermaid-error-msg`);
      const badge = document.getElementById(`diagram-status-badge`);
      if (!host) return;
      if (errEl) errEl.textContent = ``;

      if (!window.mermaid || typeof window.mermaid.render !== `function`) {
        host.innerHTML = `<pre class="code-panel" style="width: 100%;">${escapeHtml(code)}</pre>`;
        if (badge) badge.textContent = `MERMAID TEXT`;
        return;
      }

      try {
        if (!window.__mermaidInited) {
          window.mermaid.initialize({
            startOnLoad: false,
            securityLevel: `loose`,
            theme: `base`,
            themeVariables: {
              primaryColor: `#eff6ff`,
              primaryTextColor: `#0f172a`,
              primaryBorderColor: `#2563eb`,
              lineColor: `#475569`,
              secondaryColor: `#eef2ff`,
              tertiaryColor: `#f8fafc`,
              fontFamily: `'Inter', 'Noto Sans JP', sans-serif`
            }
          });
          window.__mermaidInited = true;
        }
        const renderId = `mmd-portal-${Date.now()}-${Math.floor(Math.random() * 1000)}`;
        const { svg } = await window.mermaid.render(renderId, code);
        host.innerHTML = svg;
        if (badge) badge.textContent = `MERMAID LIVE`;
      } catch (err) {
        if (badge) badge.textContent = `SYNTAX ERR`;
        if (errEl) errEl.textContent = `Mermaid 構文エラー: ${err.message || String(err)}`;
      }
    }

    function copyCurrentDiagramSource() {
      const isBpmn = APP_STATE.activeDiagramTab === `bpmn`;
      const text = isBpmn
        ? APP_STATE.lastBpmnXml
        : "```mermaid\n" + (document.getElementById(`mermaid-source-input`)?.value || APP_STATE.lastMermaidCode) + "\n```";
      const ta = document.createElement(`textarea`);
      ta.value = text;
      ta.style.position = `fixed`;
      ta.style.opacity = `0`;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand(`copy`);
      document.body.removeChild(ta);
      setNotice(isBpmn ? `BPMN 2.0 XML をクリップボードへコピーしました。` : `Mermaid Markdownブロックをコピーしました。`, `success`);
    }

    function downloadCurrentDiagram() {
      const tbl = APP_STATE.config.tableName || `diagram`;
      if (APP_STATE.activeDiagramTab === `bpmn`) {
        const blob = new Blob([APP_STATE.lastBpmnXml], { type: `application/xml;charset=utf-8` });
        const url = URL.createObjectURL(blob);
        const a = document.createElement(`a`);
        a.href = url;
        a.download = `${tbl}_workflow.bpmn`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        setNotice(`BPMN 2.0 ファイル (${tbl}_workflow.bpmn) を保存しました。`, `success`);
        return;
      }
      const svgEl = document.querySelector(`#mermaid-preview-host svg`);
      if (!svgEl) {
        setNotice(`保存できるSVG図がまだ描画されていません。`, `warning`);
        return;
      }
      const svgStr = new XMLSerializer().serializeToString(svgEl);
      const blob = new Blob([svgStr], { type: `image/svg+xml;charset=utf-8` });
      const url = URL.createObjectURL(blob);
      const a = document.createElement(`a`);
      a.href = url;
      a.download = `${tbl}_${APP_STATE.activeDiagramTab}.svg`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      setNotice(`SVG図 (${tbl}_${APP_STATE.activeDiagramTab}.svg) を保存しました。`, `success`);
    }

    function renderPresetButtons() {
      Object.keys(PRESETS).forEach((key) => {
        const btn = document.getElementById(`preset-btn-${key}`);
        if (btn) {
          btn.classList.toggle(`is-active`, key === APP_STATE.presetId);
        }
      });
    }

    function renderKpis() {
      const cfg = APP_STATE.config;
      const rows = APP_STATE.rows;
      const finalStage = cfg.stages[cfg.stages.length - 1];
      const total = rows.length;
      const doneCount = rows.filter((r) => r.stage === finalStage).length;
      const activeCount = total - doneCount;
      const rate = total > 0 ? Math.round((doneCount / total) * 100) : 0;

      const elTotal = document.getElementById(`kpi-total-rows`);
      const elTbl = document.getElementById(`kpi-table-name`);
      const elActive = document.getElementById(`kpi-active-rows`);
      const elRate = document.getElementById(`kpi-completion-rate`);
      const elTime = document.getElementById(`kpi-sql-time`);

      if (elTotal) elTotal.textContent = String(total);
      if (elTbl) elTbl.textContent = `table: ${cfg.tableName}`;
      if (elActive) elActive.textContent = String(activeCount);
      if (elRate) elRate.textContent = `${rate}%`;
      if (elTime) elTime.textContent = `${APP_STATE.lastSqlTimeMs.toFixed(1)} ms`;
    }

    function renderBpmsPipeline() {
      const cfg = APP_STATE.config;
      ensureStageChatConfigs();
      const track = document.getElementById(`stage-track`);
      if (track) {
        track.innerHTML = cfg.stages.map((stage, idx) => {
          const count = APP_STATE.rows.filter((r) => r.stage === stage).length;
          const selected = APP_STATE.stageFilter === stage;
          const isSimActive = APP_STATE.simulation.running && APP_STATE.simulation.activeStage === stage;
          const stCfg = APP_STATE.genai.stageConfigs[stage] || { supabaseTable: `chat_history` };
          return `
            <button type="button" class="stage-node ${selected ? `is-selected` : ``} ${isSimActive ? `is-sim-active` : ``}" onclick="filterByStage('${escapeHtml(stage)}')">
              <div class="stage-node-head">
                <span class="mono-label">STAGE 0${idx + 1}</span>
                <span class="stage-count">${count}</span>
              </div>
              <strong>${escapeHtml(stage)}</strong>
              <span class="stage-sb-badge" title="このステージのチャット同期先 Supabase テーブル">SB: ${escapeHtml(stCfg.supabaseTable)}</span>
            </button>
          `;
        }).join(``);
      }
      renderInspector();
    }

    function validateGate(row, targetIndex) {
      const cfg = APP_STATE.config;
      if (!cfg.gateRule || targetIndex <= cfg.gateRule.stageIndex) {
        return { ok: true, msg: `` };
      }
      const missing = [];
      (cfg.gateRule.requiredKeys || []).forEach((k) => {
        const v = row[k];
        const fieldDef = cfg.fields.find((f) => f.key === k);
        const label = fieldDef ? fieldDef.label : k;
        if (v === undefined || v === null || String(v).trim() === `` || (fieldDef && fieldDef.type === `number` && Number(v) <= 0)) {
          missing.push(label);
        }
      });
      if (missing.length > 0) {
        return {
          ok: false,
          msg: `前段ミス検知: 「${missing.join(`・`)}」が未設定です。(${cfg.gateRule.message})`
        };
      }
      return { ok: true, msg: `ゲート通過OK: 必須項目を確認済みです。` };
    }

    function renderInspector() {
      const cfg = APP_STATE.config;
      const row = APP_STATE.rows.find((r) => r.id === APP_STATE.selectedRowId);
      const idEl = document.getElementById(`inspector-record-id`);
      const hopEl = document.getElementById(`inspector-hop-badge`);
      const sumEl = document.getElementById(`inspector-summary`);
      const gateEl = document.getElementById(`inspector-gate-msg`);
      const prevBtn = document.getElementById(`btn-step-prev`);
      const nextBtn = document.getElementById(`btn-step-next`);

      if (!row) {
        if (idEl) idEl.textContent = `未選択`;
        if (hopEl) hopEl.textContent = `hop_count: 0 / 4`;
        if (sumEl) sumEl.textContent = `下のデータテーブルから行をクリックして選択してください。`;
        if (gateEl) gateEl.textContent = ``;
        if (prevBtn) prevBtn.disabled = true;
        if (nextBtn) nextBtn.disabled = true;
        return;
      }

      const stageIdx = cfg.stages.indexOf(row.stage);
      const firstKey = cfg.fields[0] ? cfg.fields[0].key : `id`;
      const secondKey = cfg.fields[1] ? cfg.fields[1].key : firstKey;
      const hop = Number(row.hop_count || 0);

      if (idEl) idEl.textContent = `#${row.id} ${row[firstKey] || ``} (${row.stage})`;
      if (hopEl) hopEl.textContent = `hop_count: ${hop} / 4`;
      if (sumEl) sumEl.textContent = `${cfg.fields[1] ? cfg.fields[1].label : ``}: ${row[secondKey] || `—`} ｜ 現在ステージ: ${row.stage}`;

      const gate = validateGate(row, stageIdx + 1);
      if (gateEl) {
        gateEl.textContent = gate.msg;
        gateEl.style.color = gate.ok ? `var(--positive)` : `var(--error)`;
      }

      if (prevBtn) prevBtn.disabled = stageIdx <= 0;
      if (nextBtn) nextBtn.disabled = stageIdx < 0 || stageIdx >= cfg.stages.length - 1 || hop >= 4;
    }

    function renderEntryForm() {
      const form = document.getElementById(`dynamic-entry-form`);
      if (!form) return;
      const fields = APP_STATE.config.fields || [];
      const html = fields.map((f, idx) => {
        const inputId = `entry-field-${f.key}`;
        const reqBadge = f.required ? `<span class="field-req">必須</span>` : `<span>任意</span>`;
        let control = ``;
        if (f.type === `select`) {
          const opts = (f.options || []).map((o) => `<option value="${escapeHtml(o)}">${escapeHtml(o)}</option>`).join(``);
          control = `<select id="${inputId}" class="field-select">${opts}</select>`;
        } else {
          const inputType = f.type === `number` ? `number` : `text`;
          control = `<input type="${inputType}" id="${inputId}" class="field-input" placeholder="${escapeHtml(f.placeholder || ``)}">`;
        }
        const fullClass = idx === fields.length - 1 && fields.length % 2 === 1 ? `is-full` : ``;
        return `
          <div class="field-group ${fullClass}">
            <label class="field-label" for="${inputId}">
              <span>${escapeHtml(f.label)} (${escapeHtml(f.key)})</span>
              ${reqBadge}
            </label>
            ${control}
          </div>
        `;
      }).join(``);

      form.innerHTML = html + `
        <div class="field-group is-full" style="margin-top: var(--space-xs);">
          <button type="submit" class="btn btn-primary">
            <i data-lucide="plus" width="16" height="16" aria-hidden="true"></i>
            <span>レコードを登録してSQL反映</span>
          </button>
        </div>
      `;
    }

    function renderConfigEditor() {
      const cfg = APP_STATE.config;
      const titleEl = document.getElementById(`cfg-title`);
      const tableEl = document.getElementById(`cfg-table`);
      const stagesEl = document.getElementById(`cfg-stages`);
      const fieldsEl = document.getElementById(`cfg-fields-json`);

      if (titleEl) titleEl.value = cfg.title;
      if (tableEl) tableEl.value = cfg.tableName;
      if (stagesEl) stagesEl.value = cfg.stages.join(`, `);
      if (fieldsEl) fieldsEl.value = JSON.stringify(cfg.fields, null, 2);
    }

    function renderSqlPresets() {
      const bar = document.getElementById(`sql-preset-bar`);
      if (!bar) return;
      const tbl = APP_STATE.config.tableName;
      const numField = APP_STATE.config.fields.find((f) => f.type === `number`);
      const aggCol = numField ? numField.key : `id`;
      const aggSql = numField
        ? `SELECT stage, COUNT(*) AS cnt, SUM(${aggCol}) AS total_${aggCol} FROM ${tbl} GROUP BY stage ORDER BY cnt DESC;`
        : `SELECT stage, COUNT(*) AS cnt FROM ${tbl} GROUP BY stage ORDER BY cnt DESC;`;

      const firstStage = APP_STATE.config.stages[0] || ``;
      const presets = [
        { label: `全件一覧`, sql: `SELECT * FROM ${tbl} ORDER BY id DESC LIMIT 50;` },
        { label: `ステージ別集計`, sql: aggSql },
        { label: `初動滞留を抽出`, sql: `SELECT * FROM ${tbl} WHERE stage = '${firstStage}';` },
        { label: `SHOW TABLES`, sql: `SHOW TABLES;` }
      ];
      bar.innerHTML = presets.map((p, idx) => `
        <button type="button" class="sql-chip" onclick="applySqlPreset(${idx})">${escapeHtml(p.label)}</button>
      `).join(``);
      APP_STATE._sqlPresets = presets;
    }

    function applySqlPreset(idx) {
      const list = APP_STATE._sqlPresets || [];
      const item = list[idx];
      if (!item) return;
      const box = document.getElementById(`sql-input`);
      if (box) box.value = item.sql;
      APP_STATE.stageFilter = ``;
      renderBpmsPipeline();
      executeCurrentSql();
    }

    function filterByStage(stageName) {
      APP_STATE.stageFilter = stageName;
      const tbl = APP_STATE.config.tableName;
      const box = document.getElementById(`sql-input`);
      if (box) {
        box.value = stageName
          ? `SELECT * FROM ${tbl} WHERE stage = '${stageName}' ORDER BY id DESC;`
          : `SELECT * FROM ${tbl} ORDER BY id DESC LIMIT 50;`;
      }
      renderBpmsPipeline();
      executeCurrentSql();
    }

    function selectRow(rowId) {
      APP_STATE.selectedRowId = rowId;
      renderInspector();
      executeCurrentSql(true);
      persistState();
    }

    function stepSelectedRecord(delta) {
      const cfg = APP_STATE.config;
      const row = APP_STATE.rows.find((r) => r.id === APP_STATE.selectedRowId);
      if (!row) return;
      const curIdx = cfg.stages.indexOf(row.stage);
      const nextIdx = curIdx + delta;
      if (nextIdx < 0 || nextIdx >= cfg.stages.length) return;

      if (delta > 0) {
        const hop = Number(row.hop_count || 0);
        if (hop >= 4) {
          setNotice(`hop_count 上限 (4) に到達しているため自動遷移を停止しました。`, `warning`);
          return;
        }
        const gate = validateGate(row, nextIdx);
        if (!gate.ok) {
          setNotice(gate.msg, `error`);
          return;
        }
        row.hop_count = hop + 1;
      }
      const prevStage = row.stage;
      row.stage = cfg.stages[nextIdx];
      setNotice(`レコード #${row.id} を「${prevStage}」→「${row.stage}」へ遷移しました。`, `success`);
      if (APP_STATE.genai.isOpen || document.getElementById(`sim-auto-chat-switch`)?.checked) {
        switchGenAiStage(row.stage);
      }
      renderAll();
      persistState();
      syncSingleRowUpsert(row);
    }

    function deleteRowById(rowId, evt) {
      if (evt && typeof evt.stopPropagation === `function`) evt.stopPropagation();
      const before = APP_STATE.rows.length;
      APP_STATE.rows = APP_STATE.rows.filter((r) => r.id !== rowId);
      if (APP_STATE.rows.length < before) {
        if (APP_STATE.selectedRowId === rowId) {
          APP_STATE.selectedRowId = APP_STATE.rows.length > 0 ? APP_STATE.rows[0].id : null;
        }
        setNotice(`レコード #${rowId} を削除しました。`, `info`);
        renderAll();
        persistState();
        syncSingleRowDelete(rowId);
      }
    }

    function handleInsertRecord(event) {
      event.preventDefault();
      const cfg = APP_STATE.config;
      const errEl = document.getElementById(`form-error-msg`);
      if (errEl) errEl.textContent = ``;

      const nextId = APP_STATE.rows.reduce((max, r) => Math.max(max, Number(r.id || 0)), 0) + 1;
      const newRow = {
        id: nextId,
        stage: cfg.stages[0] || `受付`,
        hop_count: 0
      };
      const invalidLabels = [];

      (cfg.fields || []).forEach((f) => {
        const inp = document.getElementById(`entry-field-${f.key}`);
        if (!inp) return;
        inp.classList.remove(`is-invalid`);
        const rawVal = inp.value.trim();
        if (f.required && !rawVal) {
          inp.classList.add(`is-invalid`);
          invalidLabels.push(f.label);
        }
        newRow[f.key] = f.type === `number` ? (rawVal === `` ? 0 : Number(rawVal)) : rawVal;
      });

      if (invalidLabels.length > 0) {
        if (errEl) errEl.textContent = `必須項目を入力してください: ${invalidLabels.join(`、 `)}`;
        return;
      }

      APP_STATE.rows.unshift(newRow);
      APP_STATE.selectedRowId = newRow.id;
      (cfg.fields || []).forEach((f) => {
        const inp = document.getElementById(`entry-field-${f.key}`);
        if (inp && f.type !== `select`) inp.value = ``;
      });

      setNotice(`新規レコード #${newRow.id} を ${cfg.tableName} (${newRow.stage}) に登録しました。`, `success`);
      renderAll();
      persistState();
      syncSingleRowUpsert(newRow);
    }

    function applyCustomConfig() {
      const errEl = document.getElementById(`config-error-msg`);
      if (errEl) errEl.textContent = ``;

      const title = (document.getElementById(`cfg-title`)?.value || ``).trim();
      const rawTable = (document.getElementById(`cfg-table`)?.value || ``).trim();
      const tableName = rawTable.replace(/[^a-zA-Z0-9_]/g, `_`).replace(/^([0-9])/, `_$1`) || `custom_table`;
      const rawStages = (document.getElementById(`cfg-stages`)?.value || ``).split(/[,、]/).map((s) => s.trim()).filter(Boolean).slice(0, 6);
      const rawFieldsJson = (document.getElementById(`cfg-fields-json`)?.value || `[]`).trim();

      if (!title || rawStages.length < 2) {
        if (errEl) errEl.textContent = `案件タイトルと2つ以上のBPMSステージを入力してください。`;
        return;
      }
      let parsedFields;
      try {
        parsedFields = JSON.parse(rawFieldsJson);
        if (!Array.isArray(parsedFields) || parsedFields.length === 0) {
          throw new Error(`配列が空です`);
        }
      } catch (e) {
        if (errEl) errEl.textContent = `項目定義JSONの書式を確認してください: ${e.message}`;
        return;
      }

      APP_STATE.config = {
        id: APP_STATE.presetId,
        title: title,
        tableName: tableName,
        stages: rawStages,
        gateRule: APP_STATE.config.gateRule,
        fields: parsedFields
      };
      APP_STATE.rows.forEach((r) => {
        if (!rawStages.includes(r.stage)) r.stage = rawStages[0];
        parsedFields.forEach((f) => {
          if (r[f.key] === undefined) r[f.key] = f.type === `number` ? 0 : ``;
        });
      });
      APP_STATE.stageFilter = ``;
      const sqlBox = document.getElementById(`sql-input`);
      if (sqlBox) sqlBox.value = buildDefaultSql(tableName);
      const sbTbl = document.getElementById(`sb-table-input`);
      if (sbTbl) sbTbl.value = tableName;

      setNotice(`案件仕様（${tableName} / ${rawStages.length}ステージ）を再構築しました。`, `success`);
      renderAll();
      persistState();
    }

    function switchPreset(presetKey) {
      stopBpmsSimulation();
      loadPresetData(presetKey);
      APP_STATE.genai.stageConfigs = {};
      APP_STATE.genai.stageMessages = {};
      APP_STATE.genai.activeStage = ``;
      const sqlBox = document.getElementById(`sql-input`);
      if (sqlBox) sqlBox.value = APP_STATE.lastSql;
      const sbTbl = document.getElementById(`sb-table-input`);
      if (sbTbl) sbTbl.value = APP_STATE.config.tableName;
      setNotice(`プリセット「${APP_STATE.config.title}」へ切り替えました。`, `info`);
      renderAll();
      persistState();
    }

    function handleResetClick(btn) {
      if (!btn) return;
      if (btn.dataset.armed !== `true`) {
        btn.dataset.armed = `true`;
        const span = btn.querySelector(`span`);
        if (span) span.textContent = `もう一度押して確定`;
        setTimeout(() => {
          if (btn.dataset.armed === `true`) {
            btn.dataset.armed = `false`;
            const s = btn.querySelector(`span`);
            if (s) s.textContent = `初期データへ戻す`;
          }
        }, 4000);
        return;
      }
      btn.dataset.armed = `false`;
      const span = btn.querySelector(`span`);
      if (span) span.textContent = `初期データへ戻す`;
      loadPresetData(APP_STATE.presetId);
      const sqlBox = document.getElementById(`sql-input`);
      if (sqlBox) sqlBox.value = APP_STATE.lastSql;
      setNotice(`初期サンプルデータと標準設定へリセットしました。`, `info`);
      renderAll();
      persistState();
    }

    /* Pure-JS In-Browser SQL Subset Engine */
    function splitTopLevelCommas(str) {
      const parts = [];
      let cur = ``;
      let depth = 0;
      let quote = null;
      for (let i = 0; i < str.length; i += 1) {
        const ch = str[i];
        if (quote) {
          cur += ch;
          if (ch === quote) quote = null;
          continue;
        }
        if (ch === `'` || ch === `"`) {
          quote = ch;
          cur += ch;
          continue;
        }
        if (ch === `(`) depth += 1;
        if (ch === `)`) depth = Math.max(0, depth - 1);
        if (ch === `,` && depth === 0) {
          parts.push(cur.trim());
          cur = ``;
          continue;
        }
        cur += ch;
      }
      if (cur.trim()) parts.push(cur.trim());
      return parts;
    }

    function evaluateWhere(row, whereClause) {
      if (!whereClause) return true;
      const orParts = whereClause.split(/\s+OR\s+/i);
      return orParts.some((orPart) => {
        const andParts = orPart.split(/\s+AND\s+/i);
        return andParts.every((cond) => {
          const c = cond.trim();
          let m = c.match(/^([a-zA-Z0-9_]+)\s+LIKE\s+['"](.*)['"]$/i);
          if (m) {
            const val = String(row[m[1]] ?? ``);
            const pattern = m[2].replace(/[.*+?^${}()|[\]\\]/g, `\\$&`).replace(/%/g, `.*`);
            return new RegExp(`^${pattern}$`, `i`).test(val);
          }
          m = c.match(/^([a-zA-Z0-9_]+)\s*(=|!=|<>|>=|<=|>|<)\s*(.+)$/);
          if (m) {
            const col = m[1];
            const op = m[2];
            let rhs = m[3].trim();
            if ((rhs.startsWith(`'`) && rhs.endsWith(`'`)) || (rhs.startsWith(`"`) && rhs.endsWith(`"`))) {
              rhs = rhs.slice(1, -1);
            }
            const lhsRaw = row[col];
            const bothNum = !Number.isNaN(Number(lhsRaw)) && !Number.isNaN(Number(rhs)) && String(lhsRaw).trim() !== `` && rhs !== ``;
            const lhs = bothNum ? Number(lhsRaw) : String(lhsRaw ?? ``);
            const cmpRhs = bothNum ? Number(rhs) : String(rhs);
            if (op === `=`) return lhs === cmpRhs;
            if (op === `!=` || op === `<>`) return lhs !== cmpRhs;
            if (op === `>`) return lhs > cmpRhs;
            if (op === `<`) return lhs < cmpRhs;
            if (op === `>=`) return lhs >= cmpRhs;
            if (op === `<=`) return lhs <= cmpRhs;
          }
          return true;
        });
      });
    }

    function runInMemorySql(sqlRaw) {
      const sql = String(sqlRaw || ``).trim().replace(/;+$/, ``).trim();
      if (!sql) throw new Error(`SQLクエリが空です。`);
      const cfg = APP_STATE.config;

      if (/^SHOW\s+TABLES$/i.test(sql)) {
        return {
          editable: false,
          columns: [`table_name`, `rows`, `stages`, `engine`],
          rows: [{
            table_name: cfg.tableName,
            rows: APP_STATE.rows.length,
            stages: cfg.stages.join(` -> `),
            engine: `In-Browser SQL (DuckDB Compatible)`
          }]
        };
      }

      const selectMatch = sql.match(/^SELECT\s+([\s\S]+?)\s+FROM\s+([a-zA-Z0-9_]+)(?:\s+WHERE\s+([\s\S]+?))?(?:\s+GROUP\s+BY\s+([a-zA-Z0-9_,\s]+?))?(?:\s+ORDER\s+BY\s+([a-zA-Z0-9_]+)(?:\s+(ASC|DESC))?)?(?:\s+LIMIT\s+(\d+))?$/i);
      if (!selectMatch) {
        throw new Error(`構文を確認してください。例: SELECT * FROM ${cfg.tableName} ORDER BY id DESC;`);
      }

      const selectListRaw = selectMatch[1].trim();
      const fromTable = selectMatch[2].trim();
      const whereClause = selectMatch[3] ? selectMatch[3].trim() : ``;
      const groupByRaw = selectMatch[4] ? selectMatch[4].trim() : ``;
      const orderCol = selectMatch[5] ? selectMatch[5].trim() : ``;
      const orderDir = (selectMatch[6] || `ASC`).toUpperCase();
      const limitNum = selectMatch[7] ? Number(selectMatch[7]) : null;

      if (fromTable !== cfg.tableName) {
        throw new Error(`テーブル '${fromTable}' は存在しません（現在のテーブル: '${cfg.tableName}'）。`);
      }

      const filtered = APP_STATE.rows.filter((r) => evaluateWhere(r, whereClause));
      const selectExprs = splitTopLevelCommas(selectListRaw);
      const hasAgg = selectExprs.some((ex) => /\b(COUNT|SUM|AVG|MIN|MAX)\s*\(/i.test(ex));

      let outRows = [];
      let outCols = [];
      let isEditable = false;

      if (groupByRaw || hasAgg) {
        const groupCols = groupByRaw ? groupByRaw.split(`,`).map((s) => s.trim()).filter(Boolean) : [];
        const groups = new Map();
        filtered.forEach((r) => {
          const key = groupCols.map((c) => String(r[c] ?? ``)).join(`||`);
          if (!groups.has(key)) groups.set(key, []);
          groups.get(key).push(r);
        });
        if (groups.size === 0 && groupCols.length === 0) {
          groups.set(`_all`, []);
        }

        groups.forEach((gRows) => {
          const outObj = {};
          selectExprs.forEach((expr) => {
            const aliasMatch = expr.match(/^([\s\S]+?)\s+AS\s+([a-zA-Z0-9_]+)$/i);
            const core = aliasMatch ? aliasMatch[1].trim() : expr.trim();
            const alias = aliasMatch ? aliasMatch[2].trim() : core.replace(/[^a-zA-Z0-9_]/g, `_`);

            const aggMatch = core.match(/^(COUNT|SUM|AVG|MIN|MAX)\s*\(\s*(\*|[a-zA-Z0-9_]+)\s*\)$/i);
            if (aggMatch) {
              const fn = aggMatch[1].toUpperCase();
              const target = aggMatch[2];
              if (fn === `COUNT`) {
                outObj[alias] = target === `*` ? gRows.length : gRows.filter((x) => x[target] !== `` && x[target] !== null && x[target] !== undefined).length;
              } else {
                const nums = gRows.map((x) => Number(x[target])).filter((n) => !Number.isNaN(n));
                if (fn === `SUM`) outObj[alias] = nums.reduce((a, b) => a + b, 0);
                if (fn === `AVG`) outObj[alias] = nums.length ? Math.round((nums.reduce((a, b) => a + b, 0) / nums.length) * 10) / 10 : 0;
                if (fn === `MIN`) outObj[alias] = nums.length ? Math.min(...nums) : 0;
                if (fn === `MAX`) outObj[alias] = nums.length ? Math.max(...nums) : 0;
              }
            } else {
              outObj[alias] = gRows[0] ? gRows[0][core] : ``;
            }
          });
          outRows.push(outObj);
        });
        outCols = outRows.length > 0 ? Object.keys(outRows[0]) : selectExprs;
      } else {
        if (selectListRaw === `*`) {
          isEditable = true;
          const fieldKeys = cfg.fields.map((f) => f.key);
          outCols = [`id`, ...fieldKeys, `stage`, `hop_count`];
          outRows = filtered.map((r) => cloneObj(r));
        } else {
          outRows = filtered.map((r) => {
            const obj = {};
            selectExprs.forEach((expr) => {
              const aliasMatch = expr.match(/^([a-zA-Z0-9_]+)\s+AS\s+([a-zA-Z0-9_]+)$/i);
              const col = aliasMatch ? aliasMatch[1].trim() : expr.trim();
              const alias = aliasMatch ? aliasMatch[2].trim() : col;
              obj[alias] = r[col] ?? ``;
            });
            return obj;
          });
          outCols = outRows.length > 0 ? Object.keys(outRows[0]) : selectExprs;
        }
      }

      if (orderCol) {
        outRows.sort((a, b) => {
          const av = a[orderCol];
          const bv = b[orderCol];
          const numBoth = !Number.isNaN(Number(av)) && !Number.isNaN(Number(bv));
          const cmp = numBoth ? Number(av) - Number(bv) : String(av ?? ``).localeCompare(String(bv ?? ``));
          return orderDir === `DESC` ? -cmp : cmp;
        });
      }
      if (limitNum !== null && Number.isFinite(limitNum)) {
        outRows = outRows.slice(0, limitNum);
      }
      return { editable: isEditable, columns: outCols, rows: outRows };
    }

    function executeCurrentSql(silent = false) {
      const box = document.getElementById(`sql-input`);
      const errEl = document.getElementById(`sql-error-msg`);
      const metaEl = document.getElementById(`sql-result-meta`);
      if (errEl) errEl.textContent = ``;

      const sql = box ? box.value.trim() : APP_STATE.lastSql;
      if (!sql) return;

      try {
        const t0 = performance.now();
        const res = runInMemorySql(sql);
        const dt = Math.max(0.1, performance.now() - t0);
        APP_STATE.lastSql = sql;
        APP_STATE.lastSqlTimeMs = dt;
        APP_STATE.lastSqlResult = res;
        if (metaEl) metaEl.textContent = `${res.rows.length} ROWS / ${dt.toFixed(1)} MS`;
        const kpiTime = document.getElementById(`kpi-sql-time`);
        if (kpiTime) kpiTime.textContent = `${dt.toFixed(1)} ms`;
        renderResultTable(res);
        if (!silent) persistState();
      } catch (err) {
        if (errEl) errEl.textContent = err.message;
      }
    }

    function renderResultTable(res) {
      const container = document.getElementById(`result-table-container`);
      if (!container) return;

      if (!res.rows || res.rows.length === 0) {
        container.innerHTML = `<div style="padding: var(--space-lg); text-align: center;" class="helper-text">条件に一致するレコードがありません。フォームから新規登録するか、フィルタを解除してください。</div>`;
        return;
      }

      const numCols = new Set(
        (APP_STATE.config.fields || []).filter((f) => f.type === `number`).map((f) => f.key)
      );
      numCols.add(`id`);
      numCols.add(`hop_count`);
      numCols.add(`cnt`);
      numCols.add(`rows`);

      const finalStage = APP_STATE.config.stages[APP_STATE.config.stages.length - 1];
      const thHtml = res.columns.map((c) => {
        const isNum = numCols.has(c) || /^total_/i.test(c);
        return `<th class="${isNum ? `is-num` : ``}">${escapeHtml(c)}</th>`;
      }).join(``) + (res.editable ? `<th>操作</th>` : ``);

      const bodyHtml = res.rows.map((r) => {
        const isSelected = res.editable && r.id === APP_STATE.selectedRowId;
        const rowAttr = res.editable ? `class="is-clickable ${isSelected ? `is-selected` : ``}" onclick="selectRow(${Number(r.id)})"` : ``;
        const tds = res.columns.map((c) => {
          const val = r[c];
          const isNum = numCols.has(c) || /^total_/i.test(c);
          if (c === `stage`) {
            const cls = val === finalStage ? `is-done` : (val === APP_STATE.config.stages[0] ? `is-warn` : ``);
            return `<td><span class="tag ${cls}">${escapeHtml(val)}</span></td>`;
          }
          const formatted = isNum && typeof val === `number` ? val.toLocaleString(`ja-JP`) : escapeHtml(val);
          return `<td class="${isNum ? `is-num` : ``}">${formatted}</td>`;
        }).join(``);

        const opTd = res.editable
          ? `<td><button type="button" class="btn btn-danger-ghost btn-compact" onclick="deleteRowById(${Number(r.id)}, event)" aria-label="レコード削除">削除</button></td>`
          : ``;
        return `<tr ${rowAttr}>${tds}${opTd}</tr>`;
      }).join(``);

      container.innerHTML = `
        <table class="data-table">
          <thead><tr>${thHtml}</tr></thead>
          <tbody>${bodyHtml}</tbody>
        </table>
      `;
    }

    function renderStageChart() {
      const canvas = document.getElementById(`stage-chart`);
      if (!canvas || typeof window.Chart !== `function`) return;

      const styles = getComputedStyle(document.documentElement);
      const cPrimary = styles.getPropertyValue(`--data-1`).trim();
      const cContext = styles.getPropertyValue(`--data-context`).trim();
      const cGrid = styles.getPropertyValue(`--outline-variant`).trim();
      const cText = styles.getPropertyValue(`--on-surface-variant`).trim();

      const labels = APP_STATE.config.stages;
      const counts = labels.map((st) => APP_STATE.rows.filter((r) => r.stage === st).length);
      const colors = labels.map((st, idx) => (APP_STATE.stageFilter ? (APP_STATE.stageFilter === st ? cPrimary : cContext) : (idx === 0 ? cPrimary : cContext)));

      if (APP_STATE.chartInstance) {
        APP_STATE.chartInstance.destroy();
      }

      APP_STATE.chartInstance = new window.Chart(canvas.getContext(`2d`), {
        type: `bar`,
        data: {
          labels: labels,
          datasets: [{
            label: `レコード件数`,
            data: counts,
            backgroundColor: colors,
            borderWidth: 0,
            borderRadius: 6,
            maxBarThickness: 56
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: { display: false },
            tooltip: { cornerRadius: 8, padding: 10 }
          },
          scales: {
            x: {
              grid: { display: false },
              ticks: { color: cText, font: { family: `'Inter', 'Noto Sans JP', sans-serif`, size: 12, weight: 500 } }
            },
            y: {
              beginAtZero: true,
              ticks: { stepSize: 1, precision: 0, color: cText, font: { family: `'IBM Plex Mono', monospace`, size: 12 } },
              grid: { color: cGrid }
            }
          }
        }
      });
    }

    function buildPortalTemplateCode() {
      const cfg = APP_STATE.config;
      const host = (document.getElementById(`export-cdn-host`)?.value || `esm.sh`).trim() || `esm.sh`;
      const sampleJson = JSON.stringify(APP_STATE.rows, null, 2);
      const configJson = JSON.stringify({
        title: cfg.title,
        tableName: cfg.tableName,
        stages: cfg.stages,
        fields: cfg.fields
      }, null, 2);

      const lines = [
        `<!DOCTYPE html>`,
        `<html lang="ja">`,
        `<head>`,
        `  <meta charset="UTF-8" />`,
        `  <meta name="viewport" content="width=device-width, initial-scale=1.0" />`,
        `  <title>${cfg.title} — React + DuckDB-Wasm 1HTML PoC</title>`,
        `  <!-- 外部ポータル設置時は各モジュール先頭に https:// を付けて importmap を有効化 -->`,
        `  <script type="importmap">`,
        `  {`,
        `    "imports": {`,
        `      "react": "//${host}/react@19.0.0",`,
        `      "react-dom/client": "//${host}/react-dom@19.0.0/client",`,
        `      "@duckdb/duckdb-wasm": "//${host}/@duckdb/duckdb-wasm@1.28.0"`,
        `    }`,
        `  }`,
        `  <\/script>`,
        `  <style>`,
        `    :root { --bg: Canvas; --fg: CanvasText; }`,
        `    body { font-family: sans-serif; margin: 24px; background: var(--bg); color: var(--fg); line-height: 1.5; }`,
        `    .row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }`,
        `    table { width: 100%; border-collapse: collapse; margin-top: 12px; font-size: 13px; }`,
        `    th, td { border: 1px solid currentColor; padding: 6px 8px; text-align: left; }`,
        `  </style>`,
        `</head>`,
        `<body>`,
        `  <div data-app="poc-root"></div>`,
        `  <script type="module">`,
        `    import React, { useEffect, useState } from "react";`,
        `    import { createRoot } from "react-dom/client";`,
        `    import * as duckdb from "@duckdb/duckdb-wasm";`,
        ``,
        `    // 1. 案件ごとの差し替え設定 (テーブル・項目・BPMS遷移・初期データ)`,
        `    const APP_CONFIG = ${configJson};`,
        `    const SEED_ROWS = ${sampleJson};`,
        ``,
        `    async function bootDuckDb() {`,
        `      const bundle = await duckdb.selectBundle(duckdb.getJsDelivrBundles());`,
        `      const workerUrl = URL.createObjectURL(new Blob([\`importScripts("\${bundle.mainWorker}");\`], { type: "text/javascript" }));`,
        `      const db = new duckdb.AsyncDuckDB(new duckdb.ConsoleLogger(), new Worker(workerUrl));`,
        `      await db.instantiate(bundle.mainModule, bundle.pthreadWorker);`,
        `      const conn = await db.connect();`,
        `      await conn.registerFileText("seed.json", JSON.stringify(SEED_ROWS));`,
        `      await conn.query(\`CREATE OR REPLACE TABLE \${APP_CONFIG.tableName} AS SELECT * FROM read_json_auto('seed.json');\`);`,
        `      return conn;`,
        `    }`,
        ``,
        `    function App() {`,
        `      const [conn, setConn] = useState(null);`,
        `      const [sql, setSql] = useState(\`SELECT * FROM \${APP_CONFIG.tableName} ORDER BY id DESC;\`);`,
        `      const [rows, setRows] = useState(SEED_ROWS);`,
        `      const [draft, setDraft] = useState({});`,
        ``,
        `      useEffect(() => { bootDuckDb().then(setConn); }, []);`,
        ``,
        `      async function refreshTable(c = conn, q = \`SELECT * FROM \${APP_CONFIG.tableName} ORDER BY id DESC;\`) {`,
        `        if (!c) return;`,
        `        const res = await c.query(q);`,
        `        setRows(res.toArray().map((r) => r.toJSON()));`,
        `      }`,
        ``,
        `      async function handleAdd(e) {`,
        `        e.preventDefault();`,
        `        if (!conn) return;`,
        `        const nextId = rows.reduce((m, r) => Math.max(m, Number(r.id || 0)), 0) + 1;`,
        `        const cols = ["id", ...APP_CONFIG.fields.map((f) => f.key), "stage", "hop_count"];`,
        `        const vals = [nextId, ...APP_CONFIG.fields.map((f) => f.type === "number" ? Number(draft[f.key] || 0) : \`'\${String(draft[f.key] || "").replace(/'/g, "''")}'\`), \`'\${APP_CONFIG.stages[0]}'\`, 0];`,
        `        await conn.query(\`INSERT INTO \${APP_CONFIG.tableName} (\${cols.join(",")}) VALUES (\${vals.join(",")});\`);`,
        `        setDraft({});`,
        `        await refreshTable(conn, sql);`,
        `      }`,
        ``,
        `      async function handleAdvance(row) {`,
        `        if (!conn) return;`,
        `        const idx = APP_CONFIG.stages.indexOf(row.stage);`,
        `        if (idx < 0 || idx >= APP_CONFIG.stages.length - 1) return;`,
        `        const nextStage = APP_CONFIG.stages[idx + 1];`,
        `        await conn.query(\`UPDATE \${APP_CONFIG.tableName} SET stage = '\${nextStage}', hop_count = hop_count + 1 WHERE id = \${Number(row.id)};\`);`,
        `        await refreshTable(conn, sql);`,
        `      }`,
        ``,
        `      return React.createElement("main", null,`,
        `        React.createElement("h1", null, APP_CONFIG.title),`,
        `        React.createElement("form", { className: "row", onSubmit: handleAdd },`,
        `          APP_CONFIG.fields.map((f) => React.createElement("input", {`,
        `            key: f.key, placeholder: f.label, type: f.type === "number" ? "number" : "text",`,
        `            value: draft[f.key] || "", onChange: (e) => setDraft({ ...draft, [f.key]: e.target.value })`,
        `          })),`,
        `          React.createElement("button", { type: "submit" }, "新規追加")`,
        `        ),`,
        `        React.createElement("div", { className: "row" },`,
        `          React.createElement("textarea", { value: sql, onChange: (e) => setSql(e.target.value), rows: 2, style: { flex: 1 } }),`,
        `          React.createElement("button", { type: "button", onClick: () => refreshTable(conn, sql) }, "SQL実行")`,
        `        ),`,
        `        React.createElement("table", null,`,
        `          React.createElement("thead", null, React.createElement("tr", null,`,
        `            ["id", ...APP_CONFIG.fields.map((f) => f.key), "stage", "操作"].map((h) => React.createElement("th", { key: h }, h))`,
        `          )),`,
        `          React.createElement("tbody", null, rows.map((r, i) => React.createElement("tr", { key: r.id || i },`,
        `            ["id", ...APP_CONFIG.fields.map((f) => f.key), "stage"].map((c) => React.createElement("td", { key: c }, String(r[c] ?? ""))),`,
        `            React.createElement("td", null, React.createElement("button", { type: "button", onClick: () => handleAdvance(r) }, "次工程へ"))`,
        `          )))`,
        `        )`,
        `      );`,
        `    }`,
        ``,
        `    createRoot(document.querySelector('[data-app="poc-root"]')).render(React.createElement(App));`,
        `  <\/script>`,
        `</body>`,
        `</html>`
      ];
      return lines.join(`\n`);
    }

    function renderPortalTemplatePreview() {
      const pre = document.getElementById(`template-code-preview`);
      if (pre) pre.textContent = buildPortalTemplateCode();
    }

    async function copyPortalTemplate() {
      const code = buildPortalTemplateCode();
      try {
        if (navigator.clipboard && typeof navigator.clipboard.writeText === `function`) {
          await navigator.clipboard.writeText(code);
          setNotice(`ひな形HTMLコードをクリップボードへコピーしました。`, `success`);
          return;
        }
      } catch (e) {
        // Fallback below
      }
      const ta = document.createElement(`textarea`);
      ta.value = code;
      ta.style.position = `fixed`;
      ta.style.opacity = `0`;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand(`copy`);
      document.body.removeChild(ta);
      setNotice(`ひな形HTMLコードをクリップボードへコピーしました。`, `success`);
    }

    function downloadPortalTemplate() {
      const code = buildPortalTemplateCode();
      const filename = `${APP_STATE.config.tableName}_poc_template.html`;
      if (window.notebookAppApi && typeof window.notebookAppApi.triggerFileDownload === `function`) {
        window.notebookAppApi.triggerFileDownload({
          content: code,
          contentType: `text/plain`,
          encoding: `UTF-8`,
          filename: filename
        });
        setNotice(`「${filename}」を書き出しました。`, `success`);
      } else {
        const blob = new Blob([code], { type: `text/html;charset=utf-8` });
        const url = URL.createObjectURL(blob);
        const a = document.createElement(`a`);
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        setNotice(`「${filename}」をダウンロードしました。`, `success`);
      }
    }

    async function initApp() {
      loadPresetData(`bpms_quote`);

      const sqlBox = document.getElementById(`sql-input`);
      if (sqlBox) {
        sqlBox.addEventListener(`keydown`, (e) => {
          if ((e.ctrlKey || e.metaKey) && e.key === `Enter`) {
            e.preventDefault();
            executeCurrentSql();
          }
        });
      }

      if (window.notebookAppApi && typeof window.notebookAppApi.getAppState === `function`) {
        try {
          const saved = await window.notebookAppApi.getAppState();
          if (saved && saved.config && Array.isArray(saved.rows)) {
            APP_STATE.presetId = saved.presetId || `bpms_quote`;
            APP_STATE.config = saved.config;
            APP_STATE.rows = saved.rows;
            APP_STATE.selectedRowId = saved.selectedRowId ?? (saved.rows[0] ? saved.rows[0].id : null);
            APP_STATE.stageFilter = saved.stageFilter || ``;
            APP_STATE.lastSql = saved.lastSql || buildDefaultSql(saved.config.tableName);
            if (sqlBox) sqlBox.value = APP_STATE.lastSql;
            setPersistBadge(`RESTORED`);
          }
        } catch (err) {
          setPersistBadge(`FRESH`);
        }
      }

      renderAll();
      loadSupabaseSettings();
      loadGenAiSettings();
      renderSupabaseDdlPreview();
      updateSupabaseUi();
      mountReactInferenceStudio();

      if (window.notebookAppApi && typeof window.notebookAppApi.notifyAppReady === `function`) {
        window.notebookAppApi.notifyAppReady();
      }
    }

    initApp();
  </script>
</body>
</html>