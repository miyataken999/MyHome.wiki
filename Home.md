<a id="top"></a>
<div align="center">
  <h1>🏠 MyHome ポータル</h1>
  <p><sub>miyataken999/MyHome — 1HTML PoC・業務設計図・ドキュメント総合ハブ</sub></p>
  <p>
    <a href="https://github.com/miyataken999/MyHome">
      <img src="https://img.shields.io/badge/Repository-MyHome-24292f?style=for-the-badge&logo=github" alt="Repository MyHome">
    </a>
    <a href="https://github.com/miyataken999/MyHome/issues">
      <img src="https://img.shields.io/badge/Issues-99_Open-d97706?style=for-the-badge" alt="Issues 99 Open">
    </a>
    <a href="https://miyataken999.github.io/MyHome/canvas.html">
      <img src="https://img.shields.io/badge/Live_Demo-canvas.html-2563eb?style=for-the-badge" alt="Live Demo canvas.html">
    </a>
    <img src="https://img.shields.io/badge/Stack-React_%2B_DuckDB--Wasm-4f46e5?style=for-the-badge" alt="React + DuckDB-Wasm">
    <img src="https://img.shields.io/badge/Sync-Supabase_Realtime-059669?style=for-the-badge" alt="Supabase Realtime">
  </p>
  <p>
    <a href="#launch"><b>🚀 クイック起動</b></a> ・
    <a href="#architecture"><b>🏗️ 全体構成</b></a> ・
    <a href="#poc"><b>🧩 PoC一覧</b></a> ・
    <a href="#repo"><b>🧭 リポジトリ＆TODO</b></a> ・
    <a href="#guides"><b>📚 運用ガイド</b></a>
  </p>
</div>

<hr>

<blockquote>
  <b>💡 このポータルの使い方</b><br>
  GitHub Wiki は閲覧・設計図（Mermaid / 表 / 手順）の拠点、インタラクティブに動くアプリ本体（WebGPU 推論・SQL 実行・AI チャット・Supabase 同期）は <b>GitHub Pages（<code>docs/canvas.html</code>）</b> で動かす二段構成です。
</blockquote>

<a id="launch"></a>
<h2>🚀 クイック起動・主要ページ</h2>
<table>
  <thead>
    <tr>
      <th width="25%" align="center">⚡ 実行アプリ (Pages)</th>
      <th width="25%" align="center">📐 PoC設計図 (Wiki)</th>
      <th width="25%" align="center">🗂️ テンプレート (Wiki)</th>
      <th width="25%" align="center">📌 タスク・課題</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <p><b>1HTML ワークベンチ</b></p>
        <p><a href="https://miyataken999.github.io/MyHome/canvas.html"><b>canvas.html を開く</b></a></p>
        <sub>※ Pages 有効化後に起動</sub>
      </td>
      <td align="center" valign="top">
        <p><b>canvas 解説ページ</b></p>
        <p><a href="https://github.com/miyataken999/MyHome/wiki/canvas"><b>Wiki/canvas を見る</b></a></p>
        <sub>ER図・シーケンス図・DDL</sub>
      </td>
      <td align="center" valign="top">
        <p><b>MyHome サブページ</b></p>
        <p><a href="https://github.com/miyataken999/MyHome/wiki/MyHome"><b>Wiki/MyHome を見る</b></a></p>
        <sub>レイアウト検証・試作用</sub>
      </td>
      <td align="center" valign="top">
        <p><b>Open Issues</b></p>
        <p><a href="https://github.com/miyataken999/MyHome/issues"><b>99 件を確認する</b></a></p>
        <sub>確認日: <time datetime="2026-12-18">2026-12-18</time></sub>
      </td>
    </tr>
  </tbody>
</table>

<a id="architecture"></a>
<h2>🏗️ 全体構成（Wiki × GitHub Pages × 外部連携）</h2>

```mermaid
flowchart LR
    subgraph Wiki["GitHub Wiki (閲覧・設計図)"]
        Home["Home<br/>総合ポータル"]
        CanvasWiki["canvas<br/>構成・ER図・SQL"]
        SubWiki["MyHome<br/>テンプレート置き場"]
    end
    subgraph Pages["GitHub Pages (実行アプリ)"]
        App["canvas.html<br/>1HTML PoCワークベンチ"]
    end
    subgraph Local["ブラウザ内エンジン"]
        Engine["React 18 / DuckDB-Wasm<br/>WebGPU / BPMN.js"]
    end
    subgraph Cloud["外部連携・AI"]
        SB["Supabase<br/>DB / Realtime"]
        Auto["GAS / n8n / GSS台帳"]
        AI["Gemini / Gemiチャット"]
    end
    Home --> CanvasWiki
    Home --> SubWiki
    Home --> App
    App --> Engine
    App --> SB
    App --> Auto
    App --> AI
```

<a id="poc"></a>
<h2>🧩 PoC ワークベンチ 案件プリセット一覧</h2>
<table>
  <caption><i>※ <code>canvas.html</code> に搭載している3つの標準プリセット構成</i></caption>
  <thead>
    <tr>
      <th width="26%" align="left">案件プリセット</th>
      <th width="16%" align="left">テーブル名</th>
      <th width="28%" align="left">BPMS ステージ順序</th>
      <th width="20%" align="left">前段ミス検知ゲート</th>
      <th width="10%" align="center">初期件数</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>案件受付・見積・承認</b><br><sub>標準 BPMS</sub></td>
      <td><code>bpms_cases</code></td>
      <td>受付 → 確認 → 承認 → 完了</td>
      <td>見積金額 ＞ 0<br>補足URL・メモ</td>
      <td align="center">4 件</td>
    </tr>
    <tr>
      <td><b>ブランド買取・ささげ・出品</b><br><sub>2層 SKU 管理</sub></td>
      <td><code>t_item_sku</code></td>
      <td>買取受付 → ささげ中 → 出品中 → 売約ロック</td>
      <td>販売価格 ＞ 0<br>状態ランク</td>
      <td align="center">4 件</td>
    </tr>
    <tr>
      <td><b>GSS台帳 × 業務タスク</b><br><sub>1タスク = 1GSS</sub></td>
      <td><code>gss_rows</code></td>
      <td>未着手 → 作業中 → レビュー待ち → 完了</td>
      <td>対象シート名<br>想定工数 ＞ 0</td>
      <td align="center">4 件</td>
    </tr>
    <tr>
      <td colspan="5" align="left"><b>ステージ別チャット同期先（既定値）:</b> <code>gemiA_chat</code>（01）→ <code>gemiB_chat</code>（02）→ <code>gemiC_chat</code>（03）→ <code>gemiD_chat</code>（04）</td>
    </tr>
  </tbody>
</table>

<a id="repo"></a>
<h2>🧭 リポジトリ導線 ＆ セットアップチェック</h2>
<table>
  <thead>
    <tr>
      <th width="50%" align="left">🔗 リポジトリ主要リンク</th>
      <th width="50%" align="left">✅ 直近のセットアップ項目</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <ul>
          <li><a href="https://github.com/miyataken999/MyHome"><b>Code</b></a> — ソースコード・<code>docs/</code> 配置先</li>
          <li><a href="https://github.com/miyataken999/MyHome/issues"><b>Issues（99）</b></a> — 課題・タスク一覧</li>
          <li><a href="https://github.com/miyataken999/MyHome/pulls"><b>Pull requests</b></a> — PR・差分レビュー</li>
          <li><a href="https://github.com/miyataken999/MyHome/discussions"><b>Discussions</b></a> — アイデア・設計メモ</li>
          <li><a href="https://github.com/miyataken999/MyHome/actions"><b>Actions</b></a> — 自動デプロイ・CI</li>
          <li><a href="https://github.com/miyataken999/MyHome/projects"><b>Projects</b></a> — カンバン・進行管理</li>
          <li><a href="