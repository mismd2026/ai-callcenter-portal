# AI Call Center Portal

[ai-callcenter-ollama](https://github.com/mismd2026/ai-callcenter-ollama)（自社完結型の AI コールセンター）を契約した企業向けの**顧客ポータル**と、事業者側の**運用コンソール**です。

AI コールセンターの本体はインターネットに公開せず、**このポータルだけを、ログイン必須で公開する**構成にしています。

**デモ（ログイン不要・架空データ）**：https://mismd2026.github.io/ai-callcenter-portal/

**紹介サイト（処理能力・学習の試算と価格の相場）**：https://mismd2026.github.io/ai-callcenter-site/ ／ リポジトリ：[ai-callcenter-site](https://github.com/mismd2026/ai-callcenter-site)

> English: Customer portal and operator console for a self-hosted AI call center. React + TypeScript frontend, FastAPI backend, Firebase Authentication with custom claims for tenant isolation, Cloud Run + private-IP Cloud SQL provisioned with Terraform. The AI core stays off the internet.

## 画面

| 画面 | 利用者 | 内容 |
| --- | --- | --- |
| ダッシュボード | 契約管理者・閲覧者 | 導入プロセス、月別コール数、問い合わせ種別、対応履歴、オペレーター対応・障害のお知らせ、費用・請求（クレジット相殺）、解約の申し込み |
| 通話入力 | 契約管理者・オペレーター | 人が受けた電話の内容を記録。入力中の質問から FAQ の候補を表示。解決しなかった通話は対応履歴へ、FAQ になかった質問は未回答レビューへ |
| CMS：FAQ管理 | 契約管理者 | FAQ の追加・編集・公開／非公開、質問の言い換え、CSV の取り込み（検証してから下書きとして登録） |
| CMS：未回答レビュー | 契約管理者 | AI が答えられなかった質問や、オペレーターが「FAQ にない」とした質問を FAQ に登録 |
| CMS：応答設定 | 契約管理者 | 最初の挨拶、営業時間と時間外の案内、オペレーターに切り替えるキーワード、AI の最大やり取り回数 |
| 運用コンソール | 事業者の運用管理者 | テナントごとの契約一覧、同時コール数の逼迫状況、本日のエスカレーション・未回答質問、クレジット残高と付与、利用者とロール |

### AI に任せきりにしない運用と、導入前の手動テスト

既存の窓口から移行する企業や、いきなり AI に任せることに不安がある企業のために、**人が電話を受けて入力する画面**を用意しています。

```mermaid
flowchart LR
  call["電話"] --> op["オペレーターが応対<br>（通話入力）"]
  op -->|"FAQ の候補を検索"| faq[("公開中の FAQ")]
  op -->|"FAQ になかった"| queue["未回答レビュー"]
  op -->|"解決しなかった"| cases["対応履歴（課題）"]
  queue -->|"契約管理者が回答を登録"| faq
  faq -->|"公開"| ai["AI の回答に反映"]
```

- 入力した通話は AI の通話と区別せずに利用状況に数えます
- 課金方式は契約ごとに設定できます（**月額定額**か、通話ごとに単価を加算する**従量課金**か）。従量課金の契約では、入力した通話1件ごとに通話処理料が加算されます
- 基本料金以外の利用料は、運用管理者が付与した**クレジット**と相殺します。クレジットは古い月から、期限の近いものから使います
- デモのプラン名・金額・同時通話数はすべて架空の値で、実際の料金体系を表すものではありません
- 本稼働前の手動テストで FAQ の抜けを洗い出し、そのまま FAQ に育てていく流れを想定しています

## 構成

```mermaid
flowchart LR
  user["契約企業の利用者"] -->|HTTPS| run
  ops["運用管理者"] -->|HTTPS| run
  user -. ログイン .-> fb["Firebase Authentication<br>（会社コード・ロールをカスタムクレームに保持）"]
  ops -. ログイン .-> fb

  subgraph gcp["Google Cloud"]
    run["Cloud Run<br>画面（React）＋ API（FastAPI）"]
    subgraph vpc["VPC（外部から直接は入れない）"]
      sql[("Cloud SQL for PostgreSQL<br>内部 IP のみ")]
      core["AI コールセンター本体（VM）<br>外部 IP なし・IAP 経由のみ"]
    end
    secret["Secret Manager<br>DB パスワード"]
  end

  run -->|"Direct VPC egress"| sql
  run -.-> secret
  core -. "通話記録（今後）" .-> sql
```

## セキュリティ設計

元のプロトタイプ（ローカル検証用）から、公開に向けて次の点を作り直しました。

| 元の作り | 問題 | この版での対策 |
| --- | --- | --- |
| URL に会社コードを含める（`/api/companies/ACME-TOKYO`） | URL を書き換えると他社のデータが見える | 会社コードとロールは **Firebase の ID トークンのカスタムクレーム**から取得し、URL やリクエストからは受け取らない |
| ログインなし | 誰でも閲覧できる | Firebase Authentication。トークンの失効も確認（`check_revoked`） |
| CORS を全許可 | 他サイトから API を呼べる | 画面と API を同じオリジンから配信し、CORS は許可しない |
| 顧客にサーバー・ネットワークログを表示 | 内部情報の露出 | 顧客にはオペレーター対応と障害のお知らせだけを表示 |
| Flask のデバッグモード・SQLite | 本番に不向き | FastAPI＋PostgreSQL（内部 IP のみ）。入力は型と正規表現で検証 |

そのほか、セキュリティヘッダー（CSP・HSTS・X-Frame-Options）、API 応答のキャッシュ禁止、解約申し込みは契約管理者のみ、などを実装しています。認可はすべてテストで確認しています（`api/tests/test_authz.py`、`test_cms.py`、`test_calls_and_credits.py`）。

### ロール

| ロール | 付け方（`scripts/set_claims.py`） | ダッシュボード | 通話入力・FAQ検索 | CMS（編集） | 解約申し込み | 運用コンソール |
| --- | --- | :-: | :-: | :-: | :-: | :-: |
| `company_admin`（契約管理者） | `... tanaka@acme.example company_admin ACME-TOKYO` | ✓ | ✓ | ✓ | ✓ | |
| `operator`（オペレーター） | `... yamada@acme.example operator ACME-TOKYO` | | ✓ | | | |
| `viewer`（閲覧者） | `... suzuki@acme.example viewer ACME-TOKYO` | ✓ | | | | |
| `ops_admin`（運用管理者） | `... ops@example.com ops_admin` | | | | | ✓（クレジット付与を含む） |

ダッシュボードの閲覧は誰でもできる一方、CMS の編集には管理者権限（契約管理者）が必要です。他社の FAQ・質問を ID で指定しても、存在しないものとして 404 を返します。

## データベース

本番は Cloud SQL for PostgreSQL（Terraform で作成、内部 IP のみ）、ローカルとテストは SQLite です。テーブルは SQLAlchemy で定義しているので（`api/app/db.py`）、どちらでも同じコードで動きます。日時は ISO 8601 の文字列で持ちます。

`companies`（契約企業）を中心に、ほぼすべてのテーブルが `company_code` でつながります。API は Firebase のカスタムクレームから取り出した会社コードで必ず絞り込むので、他社の行には届きません。

### 契約・利用者

```mermaid
erDiagram
    tenants ||--o{ companies : "所属"
    tenants ||--o{ users : "所属"
    companies ||--o{ users : "所属"
    users ||--o{ user_roles : ""
    roles ||--o{ user_roles : ""
    companies ||--o{ user_roles : "会社ごとのロール"
    companies ||--o| licenses : "契約（1社1件）"
    plan_catalog ||--o{ licenses : "プラン"
    companies ||--o{ invoices : "請求"
    companies ||--o{ credits : "クレジット付与"
    companies ||--o{ cost_usage_daily : "日次の利用量"
    companies ||--o{ onboarding_steps : "導入ステップ"
    companies ||--o{ cancellation_requests : "解約申し込み"

    tenants {
        text tenant_code PK
    }
    companies {
        text company_code PK
        text tenant_code FK
        text country_code
    }
    users {
        text user_code PK
        text company_code FK
        text email UK
    }
    roles {
        text role_code PK
    }
    user_roles {
        text user_code PK,FK
        text role_code PK,FK
        text company_code PK,FK
    }
    plan_catalog {
        text plan_tier PK
        int default_concurrent_limit
    }
    licenses {
        int license_id PK
        text company_code FK,UK
        text plan_tier FK
        text billing_model "subscription / metered"
        float per_call_fee
        int concurrent_call_limit
    }
    invoices {
        text invoice_id PK
        text company_code FK
        float total_amount
    }
    credits {
        int credit_id PK
        text company_code FK
        float amount
    }
    cost_usage_daily {
        int usage_id PK
        text company_code FK
        text cost_type
    }
    onboarding_steps {
        int step_id PK
        text company_code FK
    }
    cancellation_requests {
        int request_id PK
        text company_code FK
        text requested_by "Firebase uid"
    }
```

### 通話・FAQ（CMS）・サポート

```mermaid
erDiagram
    companies ||--o{ calls : "通話"
    inquiry_categories ||--o{ calls : "主な問い合わせ分類"
    calls ||--o{ escalations : "人への引き継ぎ"
    calls ||--o| manual_call_records : "人が受けた通話の入力"
    calls ||--o{ unanswered_questions : "答えられなかった質問"
    companies ||--o{ faq_entries : "FAQ"
    inquiry_categories ||--o{ faq_entries : "分類"
    faq_entries ||--o{ faq_questions : "質問の言い換え"
    faq_entries |o--o{ manual_call_records : "使ったFAQ"
    companies ||--o| response_settings : "応答設定"
    companies ||--o{ support_cases : "サポート案件"
    inquiry_categories ||--o{ support_cases : "分類"
    support_cases ||--o{ case_handovers : "担当の引き継ぎ"
    companies |o--o{ system_logs : "ログ"

    calls {
        text call_id PK
        text company_code FK
        text primary_category_code FK
        text channel "ai / manual"
    }
    escalations {
        int escalation_id PK
        text call_id FK
    }
    manual_call_records {
        text call_id PK,FK
        int faq_id FK
        text outcome
    }
    unanswered_questions {
        int id PK
        text call_id FK
        text status "open / promoted / dismissed"
        int promoted_faq_id "FAQ化したときのID"
    }
    faq_entries {
        int faq_id PK
        text company_code FK
        text category_code FK
        text status "draft / published"
    }
    faq_questions {
        int question_id PK
        int faq_id FK
    }
    response_settings {
        text company_code PK,FK
        int max_ai_turns
    }
    support_cases {
        text case_id PK
        text company_code FK
    }
    case_handovers {
        int handover_id PK
        text case_id FK
    }
    system_logs {
        int log_id PK
        text company_code FK "NULL可"
    }
```

`unanswered_questions.promoted_faq_id` は外部キー制約を付けず、FAQ 化したときの `faq_entries.faq_id` を記録するだけにしています。

## 技術スタック

| 項目 | 内容 |
| --- | --- |
| 画面 | React 18 / TypeScript / Vite / Tailwind CSS / Recharts |
| API | Python / FastAPI / SQLAlchemy |
| 認証 | Firebase Authentication（メール＋パスワード、カスタムクレーム） |
| DB | PostgreSQL 16（Cloud SQL、内部 IP のみ）／ローカルは SQLite |
| インフラ | Cloud Run / Cloud SQL / Secret Manager / Artifact Registry（Terraform） |
| CI | GitHub Actions：API のテストを SQLite と PostgreSQL の両方で実行、型チェック、コンテナの起動確認、Terraform の検証、デモ版の自動公開 |

## ローカルでの実行

```bash
# API（開発用の認証モード。Cloud Run では起動を拒否する）
cd api
pip install -e ".[dev]"
AUTH_MODE=insecure-dev SEED_DEMO_DATA=true uvicorn app.main:create_app --factory --port 8080

# 画面（別のターミナル）
cd web
npm install
npm run dev        # API に接続する版
npm run dev:demo   # API なしで動くデモ版
```

テスト：

```bash
cd api && pytest -q
cd web && npm test
```

## Google Cloud へのデプロイ

前提：[ai-callcenter-ollama の Terraform](https://github.com/mismd2026/ai-callcenter-ollama/tree/main/deploy/terraform/gcp) で VPC（`callcenter-vpc`）を作成済みであること。

1. **Firebase の準備**（[Firebase コンソール](https://console.firebase.google.com/)）
   - 「プロジェクトを追加」から、既存の GCP プロジェクトを選んで Firebase を有効にする
   - Authentication で「メール / パスワード」を有効にし、利用者を追加する
   - 「プロジェクトの設定」の Web API キーを控える
2. **イメージの置き場を作る**
   ```bash
   cd deploy/terraform
   cp terraform.tfvars.example terraform.tfvars   # 値を編集
   terraform init
   terraform apply -target=google_artifact_registry_repository.portal
   ```
3. **コンテナをビルドする**（リポジトリ直下で）
   ```bash
   gcloud builds submit --tag asia-northeast1-docker.pkg.dev/<PROJECT_ID>/portal/portal:v1 .
   ```
4. **残りを作成する**
   ```bash
   terraform apply
   terraform output url
   ```
5. **利用者にロールを付ける**
   ```bash
   pip install firebase-admin
   python scripts/set_claims.py tanaka@acme.example company_admin ACME-TOKYO --project <PROJECT_ID>
   ```

試し終わったら `terraform destroy` で削除してください。Cloud SQL は時間課金です。

## データについて

画面に表示されるデータはすべて架空のものです（`scripts/generate_fixture.py` で生成）。
API の初期データとデモ版は、同じ `fixtures/demo.json` を使っています。

## 経緯

ローカル検証用に作った phase2-core（AI コールセンターのプロトタイプ）のダッシュボードを、インターネットに公開できる形に作り直したものです。DB スキーマは phase2-core の設計（テナント > 契約 > 利用者、ライセンス、導入プロセス、請求、対応履歴）を移植しています。

## License

MIT
