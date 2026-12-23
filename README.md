# 土山 竜輝（Tatsuki Tsuchiyama）

**Full-Stack & AI Application Engineer**

TypeScript / Python を軸に、法人向け生成AI SaaS の開発から **RAG / Graph RAG / MCP 基盤・マルチテナント認証認可・クラウド運用自動化** までを一貫して手掛けています。  
AI駆動開発（Claude Code / Cursor）の実装スピードと、型安全・テスト・IaC・異常系設計による「本番で壊れない堅牢さ」の両立が強みです。  
**フルスタック / 生成AIアプリケーションエンジニア** として、課題起点で事業価値につながるプロダクト開発を目指しています。

---

## Links

[![Qiita](https://img.shields.io/badge/Qiita-60%20Articles-55C500?style=flat-square&logo=qiita&logoColor=white)](https://qiita.com/tatsuki-tsuchiyama)
[![X](https://img.shields.io/badge/X-@t______tatsuki-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/t___tatsuki)

- **Qiita（技術記事 60本 / 最多237いいね）**: https://qiita.com/tatsuki-tsuchiyama
- **X**: [@t___tatsuki](https://x.com/t___tatsuki)

---

## Tech Stack

| カテゴリ | 技術・ツール |
| --- | --- |
| **言語 / Frontend** | TypeScript (4〜5年), Python (3〜4年), React, Next.js (App Router), Astro, Tailwind CSS, Vue.js / Nuxt.js |
| **生成AI / Backend** | Node.js / Express, Hono, Zod, Azure OpenAI (Responses API), Amazon Bedrock (Claude / Nova), RAG / Graph RAG, MCP, OAuth 2.0 (PKCE) |
| **Cloud / IaC** | Azure (Functions / Durable Functions / Cosmos DB / Entra ID), AWS (Bedrock / Amplify / Cognito), Cloudflare (Workers / D1 / R2), GCP (Cloud Run Jobs / Firestore), Terraform |
| **DB / Test / CI** | PostgreSQL (pgvector), Supabase, SQLite (Cloudflare D1), MongoDB, Drizzle ORM, Playwright, Vitest, Pytest, GitHub Actions |
| **AI駆動開発** | Claude Code, Cursor |

### 保有資格（有効）
- AWS Certified Machine Learning – Specialty（〜2027-11）
- Microsoft Certified: Azure Solutions Architect Expert（〜2027-10）
- Microsoft Certified: Azure Administrator Associate（〜2027-09）
- 実用英語技能検定 2級

---

## Featured Projects

| リポジトリ | 一言説明 | 担当範囲・技術 |
| --- | --- | --- |
| **[graphrag-eval-hub](https://github.com/tatsuki-github/graphrag-eval-hub)** | Vector RAG と Graph RAG の精度・引用根拠・レイテンシ・コストを並列比較し、Human-in-the-Loop 承認とグラフ可視化を備えた定量評価コンソール | **個人開発（全工程）**: 設計・ADR作成・FE/BE型統一・DB・テスト / Next.js, Hono, Zod, pgvector, Drizzle, Cytoscape.js, Playwright, Vitest |
| **[code-snippets](https://github.com/tatsuki-github/code-snippets)** | React / TypeScript / Python / Databricks / クラウド公式 SDK 等の再利用可能スニペット・ワークフロー部品管理アプリ & MCP サーバー（Claude Code プラグイン対応） | **個人開発（全工程）**: 管理UI・サンドボックスプレビュー・MCP設計・自動検証CI / React, TypeScript, Express, MCP, Zod, Vitest, Pytest, Playwright |
| **[home-page](https://github.com/tatsuki-github/home-page)** | ランニング情報サイト「福岡ランナーズ基地」（[fukuoka-runbase.com](https://fukuoka-runbase.com)）を無停止移行し、OAuth 2.0 (PKCE) Remote MCP 連携と自律型 Issue 修正 CI/CD を本番運用 | **個人開発・運用（全工程）**: 移行設計・CMS構築・MCP認証・GCP/Terraform IaC・スモークテスト＆自動リバート / Astro, EmDash, Cloudflare Workers/D1/R2, GCP |
| **[tamariku-web](https://github.com/tatsuki-github/tamariku-web)** | 玉名市陸上競技協会公式サイトの移行・UI刷新プロジェクト。時間認識 UI・ビルド前 WebP/JPEG サムネイル生成・ドメイン層 TDD を実践 | **個人開発（全工程）**: ADR 5本・データ移行・UI刷新・画像最適化・TDD / Astro, EmDash, React, Cloudflare Workers/D1/R2, sharp, Vitest |
| **[ekiden-gap](https://github.com/tatsuki-github/ekiden-gap)** | 複数観測者の計測結果をリアルタイム共有する駅伝タイム差計測アプリ。オフライン耐性・べき等リトライ・E2E 検証を重視して設計 | **個人開発（全工程）**: 要件整理・リアルタイム同期設計・異常系防御・E2E / Next.js, Supabase Realtime, Cloudflare Workers, Playwright, Vitest |
| **[tatsuki-portfolio](https://github.com/tatsuki-github/tatsuki-portfolio)** | 技術スタック・開発実績・Qiita 技術記事をまとめたポートフォリオサイト | **個人開発（全工程）**: 情報設計・Qiita API 境界検証＆フォールバック・CI / Next.js 15, React 19, TypeScript, Tailwind CSS v4, Zod, Vitest |
| **[qiita-articles](https://github.com/tatsuki-github/qiita-articles)** | Qiita で公開している技術記事 60 本を `@qiita/qiita-cli` と GitHub Actions で自動管理・公開するリポジトリ | **運用自動化**: 記事バージョン管理・Push 時自動パブリッシュ / qiita-cli, GitHub Actions |
