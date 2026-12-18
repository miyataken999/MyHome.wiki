<a id="top"></a>
<div align="center">
  <h1>🏠 MyHome Wiki ポータル</h1>
  <p><sub>GitHub Wiki 許容HTMLタグのみ（No CSS / No JS）で構成された大型レイアウトサンプル</sub></p>
  <p>
    <img src="https://img.shields.io/badge/Wiki-MyHome-2ea44f?style=for-the-badge" alt="Wiki MyHome">
    <img src="https://img.shields.io/badge/HTML-Sanitized%20Safe-0969da?style=for-the-badge" alt="HTML Safe">
    <img src="https://img.shields.io/badge/Status-Active-8250df?style=for-the-badge" alt="Status Active">
    <img src="https://img.shields.io/badge/Updated-2026--12-orange?style=for-the-badge" alt="Updated 2026-12">
  </p>
  <p>
    <a href="#dashboard"><b>📊 ダッシュボード</b></a> ・
    <a href="#split"><b>🗂️ 2カラム情報</b></a> ・
    <a href="#matrix"><b>📋 管理マトリクス</b></a> ・
    <a href="#accordions"><b>📂 折りたたみ集</b></a> ・
    <a href="#changelog"><b>🕒 更新履歴</b></a>
  </p>
</div>

<hr>

<blockquote>
  <b>📢 お知らせ（blockquote テスト）</b><br>
  ここはトップのお知らせ欄です。<mark>重要な連絡</mark> やメンテナンス情報などを目立たせたいときに使えます。リンクは <a href="#accordions">こちら</a> から折りたたみセクションへジャンプできます。
</blockquote>

<a id="dashboard"></a>
<h2>📊 3カラム風ダッシュボード</h2>
<table>
  <thead>
    <tr>
      <th width="33%" align="center">🧭 ナビゲーション</th>
      <th width="34%" align="center">⚡ クイックメモ</th>
      <th width="33%" align="center">📈 現在のステータス</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <p><b>主要ページへの入口</b></p>
        <p>
          ・<a href="#split">タスクリストを見る</a><br>
          ・<a href="#matrix">進捗マトリクスを見る</a><br>
          ・<a href="#accordions">ショートカット一覧</a>
        </p>
        <sub>※ ページ内リンクで移動します</sub>
      </td>
      <td align="center" valign="top">
        <p><b>今週のフォーカス</b></p>
        <p><mark>Wiki構成の整理</mark> と<br>カスタムサイドバーの作成</p>
        <p>優先度：<b>高</b><sup>※1</sup></p>
        <sub>※1 まずトップページを固める</sub>
      </td>
      <td align="center" valign="top">
        <p><b>構築進捗</b></p>
        <p><code>█████░░░░░</code> <b>52%</b></p>
        <p>完了: 1 ／ 進行系: 3 ／ 未着手: 1</p>
        <sub>最終確認: <time datetime="2026-12-18">2026-12-18</time></sub>
      </td>
    </tr>
  </tbody>
</table>

<a id="split"></a>
<h2>🗂️ 2カラム構成（タスク ＆ リンク集）</h2>
<table>
  <thead>
    <tr>
      <th width="50%" align="left">✅ セットアップ・チェック項目</th>
      <th width="50%" align="left">🔖 カテゴリ別クイックリンク</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <ul>
          <li><del>Wikiの初期ページを作成する</del> → <ins>完了</ins></li>
          <li><b>MyHome</b> に大型HTMLレイアウトを反映する</li>
          <li><code>_Sidebar.md</code>（カスタムサイドバー）を作る</li>
          <li><code>_Footer.md</code>（カスタムフッター）を作る</li>
          <li>カテゴリごとに子ページを分割する</li>
          <li>定期バックアップ用のローカル <code>git clone</code> 手順を確認する</li>
        </ul>
      </td>
      <td valign="top">
        <p><b>開発・ドキュメント</b></p>
        <ul>
          <li><a href="https://docs.github.com/ja/communities/documenting-your-project-with-wikis">GitHub Wiki 公式ドキュメント</a></li>
          <li><a href="https://docs.github.com/ja/get-started/writing-on-github">GitHub の Markdown 記法ガイド</a></li>
        </ul>
        <p><b>ページ内セクション</b></p>
        <ul>
          <li><a href="#matrix">管理マトリクス（セル結合）</a></li>
          <li><a href="#accordions">入れ子アコーディオン・用語集</a></li>
          <li><a href="#changelog">更新履歴テーブル</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

<a id="matrix"></a>
<h2>📋 総合管理マトリクス（colspan / rowspan テスト）</h2>
<table>
  <caption><i>※ <code>colspan</code>（横結合）と <code>rowspan</code>（縦結合）を使った複雑な表の例</i></caption>
  <thead>
    <tr>
      <th colspan="5" align="center">🏠 MyHome プロジェクト管理ボード</th>
    </tr>
    <tr>
      <th width="18%" align="center">カテゴリ</th>
      <th width="20%" align="left">項目</th>
      <th width="12%" align="center">優先度</th>
      <th width="15%" align="center">ステータス</th>
      <th width="35%" align="left">進捗・メモ</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="3" align="center" valign="middle"><b>⚙️ システム</b></td>
      <td>ポータル構築</td>
      <td align="center"><mark>高</mark></td>
      <td align="center">完了</td>
      <td><code>██████████</code> 100%</td>
    </tr>
    <tr>
      <td>データ整理</td>
      <td align="center">中</td>
      <td align="center">進行中</td>
      <td><code>██████░░░░</code> 60%</td>
    </tr>
    <tr>
      <td>バックアップ</td>
      <td align="center">低</td>
      <td align="center">未着手</td>
      <td><code>░░░░░░░░░░</code> 0%（<del>手動</del> → <ins>自動化予定</ins>）</td>
    </tr>
    <tr>
      <td rowspan="2" align="center" valign="middle"><b>📚 文書</b></td>
      <td>運用ルール</td>
      <td align="center"><mark>高</mark></td>
      <td align="center">レビュー中</td>
      <td><code>████████░░</code> 80%（<abbr title="GitHub Flavored Markdown + HTML">GFM+HTML</abbr> 準拠）</td>
    </tr>
    <tr>
      <td>リンク集</td>
      <td align="center">中</td>
      <td align="center">更新中</td>
      <td><code>██░░░░░░░░</code> 20%（サイドバー連携予定）</td>
    </tr>
    <tr>
      <td colspan="2" align="right"><b>全体サマリー</b></td>
      <td colspan="3" align="left">合計 <b>5項目</b> ／ 完了 <b>1</b>・進行系 <b>3</b>・未着手 <b>1</b>（平均進捗 <b>52%</b><sup>※概算</sup>）</td>
    </tr>
  </tbody>
</table>

<a id="accordions"></a>
<h2>📂 折りたたみセクション集（details / summary）</h2>

<details open>