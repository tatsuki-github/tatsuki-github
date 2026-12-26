# Hi, I'm Tatsuki Tsuchiyama 👋

熊本を拠点に活動するソフトウェアエンジニアです。  
**「現場の人が本来向き合うべきこと（学び・子ども・本来の仕事）に集中できるよう、技術と仕組みで余白をつくる」**をテーマに、Webアプリと生成AIの社会実装に取り組んでいます。

---

## 🌟 Featured Project

### [Whyly（ワイリー）](https://github.com/tatsuki-github/whyly) `🚧 MVP開発中`
> **答えより先に、「なぜ」がわかる。**  
> 答えを直接教えるのではなく、「なぜそうなるのか」の原理と思考のズレを段階的に解き明かす、中学生向けAI学習アプリ。

- **解決する課題**: 汎用チャットAIだと答えを丸写ししてしまい、理解が定着しない問題
- **コア体験**:
  - 問題＋「どこで止まったか」の3択から始まる低負荷な入力
  - 答えを隠した **段階的「なぜ」カードUI**（着眼点 → 原理・たとえ話切替 → 次の一手ヒント）
  - 学習指導要領ベースの単元依存関係による **さかのぼり原因の提示**
  - 自分の言葉で1行説明する **ミニ先生チェック**
- **技術・品質のこだわり**:
  - `Next.js (App Router)` / `TypeScript` / `Tailwind CSS` / `KaTeX`
  - `Zod` による型安全なLLM構造化出力（Structured Outputs）
  - 「答えをバラしていないか」「中学生にわかる語彙か」を検証する **LLM-as-a-Judge 自動評価（Eval）**

---

## 🛠️ Other Personal Projects

| Project | Overview | Tech |
| :--- | :--- | :--- |
| **[福岡ランナーズ基地](https://fukuoka-runbase.com)** | ランニング情報サイトの本番運用（無停止移行・Remote MCP連携・自律型Issue修正CI/CD） / [repo](https://github.com/tatsuki-github/home-page) | Astro / EmDash / Cloudflare Workers / GCP |
| **Running & Athletics MCP** | Garmin Connectや陸上競技リザルトをAIから活用するカスタムMCPサーバー群 | TypeScript / Python / MCP |
| **地域陸上競技協会サイト刷新** | 地域の競技運営・情報発信を省力化するためのWebサイト移行・運用 | EmDash / Cloudflare Workers |

---

## 💻 Tech Stack & Focus

- **Frontend / Full-stack**: TypeScript, React, Next.js, Tailwind CSS
- **Backend / AI**: Python, LLM / RAG / GraphRAG, MCP (Model Context Protocol), Structured Outputs, LLM Evaluation
- **Cloud / Infra**: AWS, Microsoft Azure, Cloudflare Workers, GitHub Actions (CI/CD)
- **Certifications**: AWS Certified Machine Learning - Specialty / Azure Solutions Architect Expert

---

## ✍️ Writing & Links

- **Qiita**: 50本以上の技術記事を執筆（LLM比較・AI開発・クラウド設計など） / [qiita-articles](https://github.com/tatsuki-github/qiita-articles)
- **Outside of Coding**: 市民ランナー / 地域部活動の陸上競技指導
