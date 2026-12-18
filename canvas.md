<div align="center">
  <h1>🧩 1HTML PoC・提案ひな形ワークベンチ</h1>
  <p><sub>React 18 · DuckDB-Wasm · WebGPU · BPMN.js · Mermaid · Supabase</sub></p>
  <p>
    <a href="https://miyataken999.github.io/MyHome/canvas.html">
      <img src="https://img.shields.io/badge/Live_Demo-アプリを開く-2563eb?style=for-the-badge" alt="Live Demo">
    </a>
    <img src="https://img.shields.io/badge/Stack-React%2018%20%2B%20DuckDB--Wasm-4f46e5?style=for-the-badge" alt="Stack">
    <img src="https://img.shields.io/badge/Sync-Supabase%20Realtime-059669?style=for-the-badge" alt="Supabase">
  </p>
</div>

<blockquote>
  <b>💡 実行について</b><br>
  GitHub Wiki は JavaScript / CSS を制限しているため、インタラクティブな操作（WebGPU 推論・SQL 実行・Supabase 同期・AI チャット）は上の <b>Live Demo（GitHub Pages）</b> から利用できます。このページでは構成・初期データ・設計図をプレビューできます。
</blockquote>

## 📊 稼働サマリー（初期プリセット: `bpms_cases`）

<table>
  <thead>
    <tr>
      <th width="25%" align="center">総レコード数</th>
      <th width="25%" align="center">進行中・対応待ち</th>
      <th width="25%" align="center">BPMS 完了率</th>
      <th width="25%" align="center">ローカル推論</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><b>4 件</b><br><sub>table: <code>bpms_cases</code></sub></td>
      <td align="center"><b>3 件</b><br><sub>最終ステージ未満</sub></td>
      <td align="center"><b>25%</b><br><sub>完了 1 / 4 件</sub></td>
      <td align="center"><b>WebGPU / DuckDB</b><br><sub>サーバー通信 0回</sub></td>
    </tr>
  </tbody>
</table>

## 🔄 業務フロー（BPMS ＆ 前段ミス検知ゲート）

```mermaid
flowchart LR
    Start(["開始: 案件受付・見積・承認 PoC"]) --> S0["1. 受付 (1件)<br/>SB: gemiA_chat"]
    S0 --> S1["2. 確認 (1件)<br/>SB: gemiB_chat"]
    S1 --> G1{"前段ミス検知ゲート<br/>必須: amount / notes"}
    G1 -->|"OK"| S2["3. 承認 (1件)<br/>SB: gemiC_chat"]
    G1 -.->|"不備差戻し"| S1
    S2 --> S3["4. 完了 (1件)<br/>SB: gemiD_chat"]
    S3 --> End(["完了: DuckDB / GSS 記録"])
```

## 🗂️ 案件プリセット一覧

<table>
  <thead>
    <tr>
      <th width="28%">プリセット名</th>
      <th width="18%">テーブル名</th>
      <th width="30%">BPMS ステージ</th>
      <th width="24%">ゲート必須条件</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>案件受付・見積・承認</b></td>
      <td><code>bpms_cases</code></td>
      <td>受付 → 確認 → 承認 → 完了</td>
      <td>見積金額 ＞ 0・補足URL/メモ</td>
    </tr>
    <tr>
      <td><b>ブランド買取・ささげ・出品</b></td>
      <td><code>t_item_sku</code></td>
      <td>買取受付 → ささげ中 → 出品中 → 売約ロック</td>
      <td>販売価格 ＞ 0・状態ランク</td>
    </tr>
    <tr>
      <td><b>GSS台帳 × 業務タスク</b></td>
      <td><code>gss_rows</code></td>
      <td>未着手 → 作業中 → レビュー待ち → 完了</td>
      <td>対象シート名・想定工数 ＞ 0</td>
    </tr>
  </tbody>
</table>

## 📋 初期サンプルデータ（`bpms_cases`）

| ID | 案件ID | 顧客名 | 案件名 | 見積金額 | 担当 | ステージ | hop |
|---:|:---|:---|:---|---:|:---|:---:|---:|
| 1 | `CASE-101` | アオバ商事 | 受注台帳DuckDB集計PoC | 480,000 | Gemi | 確認 | 1 |
| 2 | `CASE-102` | ミナト工機 | 保守点検BPMSフロー整理 | 720,000 | PM | 承認 | 2 |
| 3 | `CASE-103` | コトブキ物流 | CSV日次取込ダッシュボード | 350,000 | 営業A | 受付 | 0 |
| 4 | `CASE-104` | サクラ堂 | 在庫引当シミュレーター | 600,000 | Gemi | 完了 | 3 |

## 📐 設計図（Mermaid プレビュー）

<details open>
<summary><b>ER図（bpms_cases）</b></summary>

```mermaid
erDiagram
    BPMS_CASES {
        int id PK
        string case_code "案件ID"
        string client_name "顧客名"
        string title "案件名"
        int amount "見積金額(円)"
        string owner "担当者"
        string notes "補足URL・メモ"
        string stage FK "現在BPMSステージ"
        int hop_count "自動リレー回数(上限4)"
    }
    BPMS_STAGE_MASTER {
        string stage_name PK
        int sort_order
        string gate_rule
    }
    WORKFLOW_HISTORY {
        int log_id PK
        int record_id FK
        string from_stage
        string to_stage
        datetime transitioned_at
    }
    GSS_LEDGER_LINK {
        string task_key PK
        int record_id FK
        string sheet_url
    }
    BPMS_STAGE_MASTER ||--o{ BPMS_CASES : "defines"
    BPMS_CASES ||--o{ WORKFLOW_HISTORY : "tracks"
    BPMS_CASES ||--o| GSS_LEDGER_LINK : "maps_1to1"
```

</details>

<details>
<summary><b>シーケンス図（登録〜ゲート検証〜同期）</b></summary>

```mermaid
sequenceDiagram
    actor User as 担当者
    participant UI as 1HTML ポータルUI
    participant Gate as BPMS前段ミス検知ゲート
    participant DB as DuckDB-Wasm (bpms_cases)
    participant Sync as GAS / n8n / GSS台帳

    User->>UI: フォーム入力 ＆ レコード登録
    UI->>DB: INSERT INTO bpms_cases (stage='受付')
    DB-->>UI: 登録完了 ＆ KPI / BPMN件数バッジ更新
    User->>UI: 次工程へ進めるをクリック
    UI->>Gate: 必須項目 ＆ hop_count (4以下) 検証
    alt 不備あり（前段ミス検知）
        Gate-->>UI: エラー通知 ＆ 差し戻しハイライト
    else ゲート通過OK
        Gate->>DB: UPDATE bpms_cases SET stage='完了', hop_count=hop_count+1
        DB-->>Sync: 状態変更イベント / Supabase同期
        Sync-->>UI: 完了通知 ＆ ステージ別チャット切替
    end
```

</details>

<details>
<summary><b>Supabase テーブル作成 DDL（SQL）</b></summary>

```sql
create table if not exists public.bpms_cases (
  id bigint primary key,
  case_code text default '',
  client_name text default '',
  title text default '',
  amount numeric default 0,
  owner text default '',
  notes text default '',
  stage text not null default '受付',
  hop_count integer not null default 0,
  updated_at timestamptz not null default now()
);

alter table public.bpms_cases disable row level security;
alter publication supabase_realtime add table public.bpms_cases;
```

</details>