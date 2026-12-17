# Azure & GitHub ハンズオン資料集

Azure および GitHub の AI エージェント・ワークフロー活用を、手を動かしながら体系的に学べるハンズオン資料リポジトリです。  
各資料は単体の HTML ファイルで構成されており、**GitHub Pages** 上でそのままブラウザから閲覧できます。

🌐 **ポータルページ（GitHub Pages）**: <https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/>

---

## 📚 ハンズオン一覧（クイック比較）

| # | ハンズオン名 | アプローチ / 主な技術 | 対象者 | 所要時間 | リンク |
| :-: | :--- | :--- | :--- | :---: | :---: |
| **1** | **GitHub Copilot app ハンズオン｜基本操作編** | **AI 開発エージェント**<br>GitHub Copilot app / Git / PR / MCP | Git・GitHub の基本操作がわかる開発者・テックリード | 約 120 分<br>（+任意 20 分） | [Web で開く](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html)<br>[ソース](./docs/GitHub-Copilot-App-Handson.html) |
| **2** | **Logic Apps 自律エージェント ワークフロー × Microsoft Foundry** | **ローコード業務連携**<br>Azure Logic Apps (Standard) / Microsoft Foundry (`gpt-6-luna`) | Azure での業務自動化・AI エージェント連携を学びたいエンジニア | 約 100 分<br>（+準備 10 分） | [Web で開く](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html)<br>[ソース](./docs/LogicApps_AgentWorkflow_Handson.html) |
| **3** | **Microsoft Agent Framework ハンズオン — Foundry Hosted Agent の作成とオーケストレーション** | **コードファースト (Python)**<br>Microsoft Agent Framework / Foundry Hosted Agent / `azd` | Python 開発者・ソリューション アーキテクト | 約 3 時間 | [Web で開く](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html)<br>[ソース](./docs/MAF_Hosted_Agent_Handson.html) |
| **4** | **Foundry IQ ハンズオンラボ｜日本語ハイブリッド × 英語キーワードの Agentic 検索** | **多言語のナレッジ検索**<br>Foundry IQ / Azure AI Search / `gpt-6-luna` | Azure で多言語のナレッジ検索を構築したいエンジニア | 約 90〜120 分 | [Web で開く](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html)<br>[ソース](./docs/FoundryIQ_AgenticRetrieval_Handson.html) |

---

## 📖 各ハンズオンの詳細・目次

### 1. GitHub Copilot app ハンズオン｜基本操作編

- **公開 URL**: <https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html>
- **ソースファイル**: [docs/GitHub-Copilot-App-Handson.html](./docs/GitHub-Copilot-App-Handson.html)
- **所要時間**: 約 120 分（オプション演習 +20 分）
- **情報の基準日**: 2026 年 12 月 7 日

**概要**  
デスクトップアプリ「GitHub Copilot app」で、エージェントに作業を任せ、変更をレビューし、プルリクエストを作成・マージするまでの一連の開発フローを体験します。並列セッションや Issue 起点の着手、Instructions・スキル・MCP によるカスタマイズまでカバーします。

**必要なもの**
- GitHub アカウント、Copilot プラン（または自前のモデルプロバイダー）、Git

**主な構成**
1. [ハンズオンの概要・画面構成](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html#overview)
2. [Lab 0〜2：練習用リポジトリの準備／インストールとサインイン／リポジトリ接続と画面ツアー](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html#lab0)
3. [Lab 3〜5：Chats で要件整理／最初のエージェントセッション／レビューして PR を出す](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html#lab3)
4. [Lab 6〜8：Plan モード・ツール権限・モデル／並列セッション／Issue 着手と Agent Merge](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html#lab6)
5. [Lab 9〜11：自分流にカスタマイズ／Automations（任意）／Projects（任意）](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html#lab9)
6. [スラッシュコマンド早見表・上手に使うコツ・トラブルシューティング・後片付け](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/GitHub-Copilot-App-Handson.html#commands)

---

### 2. Logic Apps 自律エージェント ワークフロー × Microsoft Foundry エージェントでメールを振り分ける

- **公開 URL**: <https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html>
- **ソースファイル**: [docs/LogicApps_AgentWorkflow_Handson.html](./docs/LogicApps_AgentWorkflow_Handson.html)
- **所要時間**: 約 100 分（事前準備 約 10 分）
- **情報の基準日**: 2026 年 12 月 16 日

**概要**  
問い合わせメールの受信をトリガーに、Azure Logic Apps（Standard）の**自律エージェント ワークフロー**と**エージェント アクション**から Microsoft Foundry の宣言型エージェント（`gpt-6-luna`）を呼び出して自動分類します。さらに Switch で分岐した先のサブエージェントが、ワークフローから渡された**ツール**を使って担当者へ返信案メールを送る仕組みを HTTP アクションなしで構築します。

**必要なもの**
- Azure サブスクリプション（リソース作成＋RBAC ロール割り当て権限）
- Microsoft Foundry プロジェクト（ハブベースでない新しいプロジェクト、`gpt-6-luna` クォータ、`Foundry User` ロール）
- Microsoft 365 メールボックス（Office 365 Outlook コネクタ接続用）
- Azure Cloud Shell（Bash）

**主な構成**
1. [このハンズオンで作るもの・事前準備](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html#overview)
2. [Step 1：Foundry に `gpt-6-luna` と宣言型エージェントを用意する](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html#step1)
3. [Step 2〜3：Logic App（Standard）と自律エージェント ワークフローの作成／トリガーとメール本文の整形](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html#step2)
4. [Step 4〜5：Routing エージェントでの分類判定／Switch 分岐とサブエージェントによるツール送信](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html#step4)
5. [Step 6〜7：テストとエージェント ログの確認／発展：本番運用に向けて](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html#step6)
6. [トラブルシューティング・後片付け・付録（コードビュー抜粋と式の早見表）](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/LogicApps_AgentWorkflow_Handson.html#trouble)

---

### 3. Microsoft Agent Framework ハンズオン — Foundry Hosted Agent の作成とオーケストレーション (Python)

- **公開 URL**: <https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html>
- **ソースファイル**: [docs/MAF_Hosted_Agent_Handson.html](./docs/MAF_Hosted_Agent_Handson.html)
- **所要時間**: 約 3 時間
- **情報の基準日**: 2026 年 12 月 16 日

**概要**  
架空のアウトドア企業「Contoso アウトドア」の春キャンペーン企画を題材に、Python 版 **Microsoft Agent Framework** でエージェントを作成し、Microsoft Foundry の **Hosted Agent**（Responses プロトコル）としてデプロイします。さらに複数の Hosted Agent を連携させるオーケストレーション（Sequential / Concurrent）と、オーケストレーター自体の Hosted Agent 化までを一貫して学びます。

**必要なもの**
- Azure サブスクリプション（リソースグループ所有者など、`gpt-6-luna` GlobalStandard クォータ）
- Python 3.13 以上
- Azure Developer CLI（`azd` 1.37.0 以上 + Foundry 拡張機能 `microsoft.foundry`）
- Azure CLI 2.80 以上、VS Code（任意：Foundry Toolkit 拡張機能）

**主な構成**
1. [はじめに・基本概念（Agent Framework / Hosted Agent / オーケストレーションの型）](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html#intro)
2. [Lab 0〜1：事前準備／プロジェクトの初期化と Azure リソースの準備](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html#lab0)
3. [Lab 2〜4：ローカルでのエージェント作成（`product-expert`）／Hosted Agent 化とローカルテスト／Foundry へのデプロイと呼び出し](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html#lab2)
4. [Lab 5：2 つ目の Hosted Agent（`copywriter`）追加とクライアント側オーケストレーション（Sequential / Concurrent）](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html#lab5)
5. [Lab 6：オーケストレーター自体（`campaign-orchestrator`）を Hosted Agent にする](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html#lab6)
6. [運用のポイント・後片付け・トラブルシューティング・付録（`azure.yaml` / コマンド早見表）](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/MAF_Hosted_Agent_Handson.html#ops)

---

### 4. Foundry IQ ハンズオンラボ｜日本語ハイブリッド × 英語キーワードの Agentic 検索

- **公開 URL**: <https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html>
- **ソースファイル**: [docs/FoundryIQ_AgenticRetrieval_Handson.html](./docs/FoundryIQ_AgenticRetrieval_Handson.html)
- **所要時間**: 約 90〜120 分
- **情報の基準日**: 2026 年 12 月 17 日

**概要**

Azure Blob Storage に置いた日本語の業務文書はハイブリッド検索、英語の業務文書はキーワード検索のみでインデックス化し、2 つのナレッジソースを **Foundry IQ** の 1 つのナレッジベースにまとめます。`gpt-6-luna` によるクエリ計画と回答生成を使った **Agentic 検索**を体験します。

**必要なもの**
- Azure サブスクリプション（リソース作成と RBAC ロール割り当て権限）
- Japan East の `gpt-6-luna`（Global Standard）と `text-embedding-3-large` のクォータ
- Azure Cloud Shell（Bash）

**主な構成**
1. [このラボで作るもの](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html#overview)
2. [Lab 0〜1：Cloud Shell の準備と Azure リソースの作成](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html#lab0)
3. [Lab 2〜4：業務文書の配置と日英のナレッジソースの作成](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html#lab2)
4. [Lab 5〜6：ナレッジベースの作成と Agentic 検索](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html#lab5)
5. [Lab 7：Foundry エージェントから利用（任意）](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html#lab7)
6. [後片付け](https://yuichi-ikeda.github.io/Azure-GitHub-Various-HOL/FoundryIQ_AgenticRetrieval_Handson.html#cleanup)

---

## 📁 リポジトリ構成

```text
.
├── README.md                                   # リポジトリ概要・ハンズオン目次（本ファイル）
└── docs/                                       # GitHub Pages 公開ディレクトリ
    ├── index.html                              # GitHub Pages トップページ（ハンズオン一覧ポータル）
    ├── GitHub-Copilot-App-Handson.html         # 1. GitHub Copilot app ハンズオン｜基本操作編
    ├── LogicApps_AgentWorkflow_Handson.html    # 2. Logic Apps 自律エージェント ワークフロー × Microsoft Foundry
    ├── MAF_Hosted_Agent_Handson.html           # 3. Microsoft Agent Framework × Foundry Hosted Agent (Python)
    └── FoundryIQ_AgenticRetrieval_Handson.html # 4. Foundry IQ ハンズオンラボ
```

---

## ⚠️ 受講にあたっての共通事項

- **検証用環境・架空データの利用**: いずれのハンズオンも練習用リポジトリや検証用サブスクリプションで実施し、実在の顧客情報・個人情報・機密情報・シークレットは入力しないでください。
- **プレビュー機能と画面更新について**: パブリックプレビューやプレリリース段階の機能を含むため、最新の画面表記・CLI オプション・提供リージョンは各資料末尾の公式ドキュメントもあわせてご確認ください。
- **リソースの後片付け**: Azure リソース（Logic Apps Standard、Foundry Hosted Agent、モデルデプロイなど）を作成するハンズオンでは、実施後に必ず各資料の「後片付け」セクションの手順でリソースを削除し、不要な課金を防止してください。
