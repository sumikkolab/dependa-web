<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/home-screen-ja.png?v=2.2" alt="Dependa のホーム画面" width="720" />
</p>

<h1 align="center">Dependa</h1>

<p align="center">
  OSS を使っていいか判断し、記録して、説明できるツール
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9P84RLQQ401D">
    <img alt="Microsoft Store" src="https://img.shields.io/badge/Microsoft_Store-入手する-0078d4?style=for-the-badge&logo=microsoft" />
  </a>
</p>

<p align="center">
  <a href="../README.md">English version</a>
</p>

---

## 何が問題か

ベンダーから SBOM を受け取りました。140 パッケージ。どのライセンスを確認すべきですか？ 脆弱性はありますか？ 誰が何を承認しましたか？

今、Excel でリストを管理して Word でレビュー記録を書いていませんか？ 監査で「OSS をどう管理しているか」を聞かれたとき、説明できますか？

**Dependa は SBOM を読み込み、リスクを分類し、レビュー・承認・レポートを支援します。最終判断は人間が行います。ローカル完結。オフライン。クラウド不要。アカウント不要。**

## なぜこのツールが必要か

ソフトウェアはオープンソースコンポーネントで構成される時代になりました。SBOM の管理、ライセンスの追跡、脆弱性への対応は、ベストプラクティスではなくコンプライアンス義務になりつつあります。

既存のツールの多くは **検出とスキャン** に焦点を当てています。しかし実際の組織で難しいのは検出ではなく、**レビュー・承認・記録・説明** です。

多くのチームが今も Excel、メール、Word で OSS 利用レビューを管理しています。この業務を支援する標準ツールはありません。Dependa はこのギャップを埋めるために作られました。

> **製品カテゴリ**: OSS ガバナンス / SBOM レビュー管理ツール

## v2.2.0.0（2026-11-28）

- メニューを「ホーム」「スキャン」「レビュー」「ポリシー」「設定」の 5 項目に整理し、画面を見直しました。「ポリシー」には「判定の基準」「ライセンスの許可と禁止」「例外」の 3 つのタブがあります。
- 依存の読み取りの漏れの一部を修正しました。npm の lockfileVersion 1 の入れ子の依存を読み取ります。lockfileVersion 2・3 で別名を指定したパッケージは、本来の名前で調べます。NuGet の版の変数で版を確定できない場合は「調べていません」と示します。
- 調べていないものが「問題なし」や「0 件」に見える表示の一部を修正しました。
- 例外の適用を変更しました。版を指定した例外は、その版にだけ適用します。エコシステムが異なる同名のパッケージには適用しません。アドバイザリ ID が空の脆弱性の例外は適用しません。期限切れや期限延長で、プロジェクトを限定した例外の適用先が広がらないようにしました。
- 同じ入力でも、判定とコマンドラインの終了コードが前の版と変わる場合があります。読み取る依存が増えたことや、例外が適用されなくなったことで、`--fail-on` の条件（既定の `policy-fail` を含みます）に該当すると、終了コードは 2 になります。`not-assessed` を指定している場合は、`yarn.lock`、`pnpm-lock.yaml`、`.fsproj` などが「読み取れなかった入力(調べていません)」に記録され、終了コード 2 になることがあります。保存したポリシーが 2 件以上あり、既定が未設定の場合は、警告になります。
- SBOM の判定を変更しました。ライセンスに `UNLICENSED`、`Proprietary`、`BUSL-1.1`、`NOASSERTION`、`NONE` を含むコンポーネントは、高リスクになります。`sbom` コマンドの `--fail-on` に `review-high` を指定している場合は、終了コードが前の版と変わることがあります。
- 脆弱性情報（`vulnerabilities`）がない CycloneDX の SBOM は、脆弱性の有無を調べていないと示します。`sbom` コマンドの結果は `pass` にならず、ほかに不合格の条件がなければ `warning` になります。この変更だけでは終了コードは変わりません。

## v2.1.2.0（2026-11-19）

Pro へのアップグレードで表示される「プランを選択」画面の表示を改善しました。同梱の定義データは v2.1.1.0 と同じ（バージョン 2026.11.08）です。

## v2.1.1.0（2026-11-09）

v2.1.1.0 では、同梱の定義データを 2026-11-08 版に更新しました（検出漏れの修正を含む）。同梱の定義データは版 2026.11.08 で、脆弱性情報の件数は Python 8233 / NuGet 5354 / Node.js 8363 です。

## v2.1.0.0

v2.1.0.0 では、既知の悪用の確認（CISA KEV）と悪用予測スコア（EPSS）の追加（Pro。既定で無効）、定義データの署名つき取り込みの追加、ボタンの見た目の統一を行いました。判定の改善も行いました。重大度を読み取れない脆弱性は不合格に、コピーレフトを含むライセンス式は要確認になるため、これまでより不合格になる場面が増えます。

## v2.0.6.0

v2.0.6.0 では、画面デザインの刷新（配色・キーボード操作時のフォーカス表示）、ナビゲーションへの「ポリシー設定」「例外管理」の追加、ダッシュボードでのデータ鮮度の警告表示、入力ファイルの大きさの上限と調べられなかった項目の理由表示の改善、Markdown レポートの安全化、第三者ライセンス表示の更新を行いました。保存データの形式に変更はありません。

## v2.0.5.0

v2.0.5.0 は、メンテナンス更新です。.NET 10 への移行と、同梱脆弱性データ（Python 261 / NuGet 81 / Node.js 135、2026-09-01 生成）の更新を反映しています。

主要なレビュー操作と Free / Pro の境界は変わりません。

## Dependa とは — そして何ではないか

Dependa は **OSS レビュー業務ツール** です。利用判断に必要な情報を整理し、判断を記録し、監査で説明できるレポートを出力します。

Dependa はスキャナではありません。OSS 利用の判断を記録し、説明するためのツールです。スキャン結果や SBOM は既にある前提で、その先のレビュー・承認・記録・報告を支援します。

| Dependa であるもの | Dependa ではないもの |
|---|---|
| レビュー・承認・記録のワークフローツール | 脆弱性スキャナ（Trivy / Snyk を使ってください） |
| リスクを分類して判断材料を整理するツール | SBOM 生成ツール（Syft / CycloneDX CLI を使ってください） |
| 判断を記録し監査用レポートを出力するツール | 自動判定ツール — 最終判断は人間が行います |
| ローカル完結のデスクトップ業務ツール | SaaS プラットフォームや CI/CD ツール |

---

## インポートとリスク分析

**CycloneDX**（1.2〜1.7）と **SPDX**（2.2〜2.3）の JSON を自動判定してインポート。またはフォルダースキャン（Python / NuGet / Node.js）。

すべてのコンポーネントに **リスクレベル**（高リスク / 中リスク / 既知・通常）、リスク理由、推奨対応、根拠、確信度を付与。

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/scan-results-ja.png?v=2.2" alt="リスク分析" width="720" />
  <br><sub>不明なライセンスが高リスクとして分類されている例 — 「次の操作」で次の手順を案内</sub>
</p>

---

## レビューと承認ワークフロー

コンポーネントごとに **承認** / **要対応** / **確認中** をレビュー。進捗バーと統計で完了率を把握。ガイドパネルで非技術者でも操作可能。

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/review-detail-enriched-ja.png?v=2.0" alt="レビュー詳細" width="720" />
  <br><sub>オンライン補完で、不明だったライセンスを MIT に解決。詳細パネルにライセンス情報・PURL・レビューコントロール</sub>
</p>

ワークフロー: **未開始 → レビュー中 → 完了 → 承認待ち → 差し戻し**

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/review-detail-risk-ja.png?v=2.0" alt="レビュー詳細 — リスク情報" width="720" />
  <br><sub>脆弱性情報・リスク理由・推奨対応がコンポーネントの詳細に表示</sub>
</p>

---

## レポート

エグゼクティブサマリー（リスク内訳・レビュー統計）、要対応項目のハイライト。自己完結型 HTML。監査・上位層への説明資料として使えます。

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/html-report-ja.png?v=2.0" alt="SBOM レビューレポート" width="720" />
  <br><sub>SBOM レビューレポート — コンポーネント数、リスク内訳、レビュー状態、ライセンス種別</sub>
</p>

---

## ポリシー

組織のライセンスルールを定義: **許可 / 要承認 / 禁止**。テンプレートから読み込み、カスタマイズ可能。

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/policy-builder-ja.png?v=2.0" alt="ポリシーの「ライセンスの許可と禁止」" width="720" />
  <br><sub>24 ルール — GPL 禁止、LGPL 要承認、MIT/Apache 許可</sub>
</p>

---

## ホームのプロジェクト一覧

複数の SBOM レビューをプロジェクト単位で管理。担当者、最終レビュー日、コンポーネント数、リスクサマリーを記録。

<!-- 要撮影: projects-ja.png は 2.1 までのプロジェクト管理画面。2.2.0.0 のホームのプロジェクト一覧を撮影してから戻す
<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/projects-ja.png?v=2.0" alt="ホームのプロジェクト一覧" width="720" />
  <br><sub>6 プロジェクトを管理 — レビュー履歴とリスク数を一覧</sub>
</p>
-->

---

## ホーム

ホームには、主な集計（要対応・高リスク・承認待ち・プロジェクト）とプロジェクト一覧を表示します。ほかの集計は「すべての集計」で確認します。

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/home-screen-ja.png?v=2.2" alt="ホーム" width="720" />
  <br><sub>ホーム — スキャンの開始、主な集計、プロジェクト一覧</sub>
</p>

---

## AI Governance（フォルダースキャンのみ）

- **AI BOM** — AI SDK・モデル設定・API キー・エンドポイントの棚卸し
- **Excessive Agency 検出** — 過大権限・自動承認パターンの検出
- **Data Sovereignty** — AI サービスのリージョン・データ送信先確認
- **IaC 対応** — Terraform / Bicep / ARM JSON から AI リソースを検出

## オフラインが既定

オプトインしない限りネットワーク通信ゼロ。リスク分析、ライセンス分類、ポリシーチェック、AI Governance、レポート — すべてローカル。

## Free と Pro

| | Free | Pro |
|---|---|---|
| SBOM インポート（CycloneDX / SPDX） | 制限なし | 制限なし |
| リスク分析（全詳細） | 全項目 | 全項目 |
| レビュー | 無制限 | 無制限 |
| 承認ワークフロー | 表示のみ | 全遷移 |
| レポート | 透かし付き | 完全版 |
| SBOM 差分比較 | — | あり |
| オンライン補完（PyPI / npm / NuGet） | — | あり |
| AI Governance レポート | 表示のみ | レポート含む |
| プロジェクト管理 | 1 件 | 無制限 |

**Free** は「この SBOM にどんなリスクがあるか？」に答えます。
**Pro** は「レビューして、承認して、報告する」を実現します。

Free で価値を確認し、Pro で業務を回す設計です。

## インストール

**[Microsoft Store](https://apps.microsoft.com/detail/9P84RLQQ401D)** — 自動更新、ランタイム不要。

## 言語

日本語と英語に対応。UI・レポート・リスク分析のすべてが 1 つの設定で切り替わります。

## リンク

- [製品サイト](https://dependa.sumikkolab.com)
- [ユーザーマニュアル](https://dependa.sumikkolab.com/manual/)
- [Pro 機能ガイド](https://dependa.sumikkolab.com/manual/pro-features.html)
- [サポート](https://dependa.sumikkolab.com/support.html)

## 免責事項

Dependa はレビュー業務に必要な情報を整理するツールです。法的助言、ライセンスコンプライアンスの保証、専門的なセキュリティ評価の代替を提供するものではありません。最終的な利用判断はユーザーおよび所属組織の責任で行ってください。

## プライバシー

テレメトリなし。分析なし。アカウント不要。[プライバシーポリシー](https://dependa.sumikkolab.com/privacy-policy.html)。

## ライセンス

Proprietary。Free 版は無償。[Sumikko Lab](https://dependa.sumikkolab.com)。
