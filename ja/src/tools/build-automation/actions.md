# Actions

![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&labelColor=gray&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?logo=gitlab&labelColor=gray&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?logo=gitea&labelColor=gray&logoColor=white)

**GitHub Actions**、**Gitea Actions**、および **GitLab CI/CD**（しばしば
「GitLab Actions」とも呼ばれます）における CI/CD 自動化の軽量マニュアルと、
それぞれの主な違いをまとめたページです。

<!-- toc -->

- [📖 What is Actions?](#-what-is-actions)
  - [Workflow](#workflow)
  - [Event](#event)
  - [Job](#job)
  - [Step](#step)
  - [Action](#action)
  - [Runner](#runner)
- [⚖️ Differences Between GitHub, Gitea, and GitLab](#-differences-between-github-gitea-and-gitlab)
  - [Comparison table](#comparison-table)
  - [GitHub Actions vs. Gitea Actions](#github-actions-vs-gitea-actions)
  - [Why GitLab CI/CD is different](#why-gitlab-cicd-is-different)
- [🚀 How to Use Actions](#-how-to-use-actions)
  - [Register runner](#register-runner)
  - [Workflow files](#workflow-files)
  - [Register Actions Variables and Secrets](#register-actions-variables-and-secrets)

<!-- /toc -->

👉 [GitHub Actions Docs](https://docs.github.com/en/actions) /
[Gitea Actions Docs](https://docs.gitea.com/usage/actions/overview) /
[GitLab CI/CD Docs](https://docs.gitlab.com/ci/)

## 📖 What is Actions?

「Actions」（または CI/CD パイプライン）は、Git ホスティングサービスに
組み込まれたイベント駆動型の自動化プラットフォームです。リポジトリで
イベント（プッシュ、プル／マージリクエスト、タグ作成、スケジュールなど）が
発生するたびに、コードのビルド、テスト、Lint、パッケージング、デプロイを
自動的に実行できます。

> [!NOTE]
> GitHub と Gitea はどちらも **Actions** という名称を採用しており、概念や
> YAML 構文もほぼ共通です。一方、GitLab は **GitLab CI/CD** という名称で、
> **パイプライン (pipeline)** と **ステージ (stage)** を中心に自動化を
> 構成します。

### Workflow

**ワークフロー (workflow)** は、リポジトリ内の YAML ファイルで定義される
自動化プロセスです。いつ自動化を起動し、どのジョブを実行するかを宣言します。

- **GitHub / Gitea**: `.github/workflows/`（または `.gitea/workflows/`）配下に
  1 つ以上の YAML ファイルを配置します。
- **GitLab**: **パイプライン (pipeline)** と呼ばれ、リポジトリルートの単一の
  `.gitlab-ci.yml` に定義します（`include:` を使って別ファイルを取り込むことも
  できます）。

### Event

**イベント (event)** は、`push`、`pull_request`、`workflow_dispatch`（手動実行）、
`schedule`（cron）など、ワークフローを起動するトリガーです。

- **GitHub / Gitea**: トップレベルの `on:` で宣言します。
- **GitLab**: プッシュ、タグ、マージリクエスト時にパイプラインが自動実行され、
  細かな実行条件は `workflow:rules:` やジョブごとの `rules:` で制御します。

### Job

**ジョブ (job)** は、1 つのランナー環境（VM またはコンテナ）上で実行される
作業単位です。ジョブ同士は独立して動作するため、アーティファクトやキャッシュを
明示的に渡さない限りファイルシステムの状態は共有されません。

- **GitHub / Gitea**: ジョブはデフォルトで並列実行されます。実行順序を
  指定したい場合は `needs:` を使用します。
- **GitLab**: ジョブは順序付けられた **ステージ (stages)**（`build`、`test`、
  `deploy` など）にグループ化されます。同じステージ内のジョブは並列実行され、
  前のステージが成功すると次のステージが始まります（`needs:` を使って DAG 実行
  することもできます）。

### Step

**ステップ (step)** は、ジョブ内で順番に実行される個別のタスクであり、同じ
ランナーのワークスペースと環境を共有します。各ステップではシェルコマンド
（`run:`）を実行するか、再利用可能なアクション（`uses:`）を呼び出します。

- **GitHub / Gitea**: 各ジョブ内の `steps:` に列挙します。
- **GitLab**: `steps:` ブロックはなく、`before_script:`、`script:`、
  `after_script:` に記述したシェルコマンドを実行します。

### Action

**アクション (action)** は、リポジトリのチェックアウトや Node.js / Python の
セットアップといった再利用可能な処理単位をパッケージ化したもので、
`uses: owner/repo@ref` の形式で参照します。

- **GitHub / Gitea**: Git リポジトリや Marketplace から取得し、`steps:` 内で
  呼び出します。
- **GitLab**: ツールチェーンにはコンテナイメージ（`image:`）を直接指定し、
  リポジトリのチェックアウトは自動で行われます。YAML ロジックの再利用には
  `include:`、`extends:`、および **CI/CD Components** を使用します。

### Runner

**ランナー (runner)** は、Git サーバーをポーリングして待機中のジョブを受け取り、
実行してログやステータスを返すワーカーマシン（ホスト型またはセルフホスト型）
です。

- **GitHub**: GitHub ホストランナー（`ubuntu-latest`、`macos-latest`、
  `windows-latest`）またはセルフホスト型の `actions/runner` を使用します。
- **Gitea**: セルフホスト型の `act_runner`（`nektos/act` ベース）を使用します。
- **GitLab**: GitLab ホストランナー（GitLab.com 上）または `docker`、`shell`、
  `kubernetes` などの Executor を選べるセルフホスト型の `gitlab-runner` を
  使用します。

## ⚖️ Differences Between GitHub, Gitea, and GitLab

### Comparison table

| 項目                | GitHub Actions                      | Gitea Actions                                | GitLab CI/CD                                  |
| ------------------- | ----------------------------------- | -------------------------------------------- | --------------------------------------------- |
| **設定ファイルパス**| `.github/workflows/*.yml`           | `.gitea/workflows/*.yml`（`.github/...` も可）| `.gitlab-ci.yml`（リポジトリルート）           |
| **複数ファイル**    | 可（ワークフローごとに 1 ファイル） | 可（ワークフローごとに 1 ファイル）          | 単一エントリファイル + `include:`             |
| **トリガー構文**    | `on: [push, pull_request]`          | `on: [push, pull_request]`                   | `workflow:rules:` / ジョブの `rules:`         |
| **実行順序**        | 並列ジョブ、`needs:` で順序指定     | 並列ジョブ、`needs:` で順序指定              | 逐次 `stages:`、`needs:` で DAG 実行          |
| **ジョブコマンド**  | `steps:`（`run:` / `uses:`）        | `steps:`（`run:` / `uses:`）                 | `before_script:` / `script:` / `after_script:`|
| **チェックアウト**  | 明示的（`actions/checkout`）        | 明示的（`actions/checkout`）                 | デフォルトで自動                              |
| **実行モデル**      | VM ベース（`runs-on:`）、コンテナも可| `act_runner` ラベルによるコンテナ中心        | コンテナ中心（`image:` + `services:`）        |
| **再利用単位**      | Marketplace Actions、`workflow_call`| GitHub 互換 Actions、`workflow_call`         | `include:`、`extends:`、CI/CD Components      |
| **ホストランナー**  | GitHub.com に標準搭載               | デフォルトなし（`act_runner` を自前で用意）  | GitLab.com に標準搭載                         |
| **変数とシークレット**| 分離（`vars.*` / `secrets.*`）    | 分離（`vars.*` / `secrets.*`）               | 統合された CI/CD 変数（Masked / Protected）   |
| **参照構文**        | `${{ secrets.TOKEN }}`              | `${{ secrets.TOKEN }}`                       | シェル環境変数（`$TOKEN`、`$CI_COMMIT_SHA`）  |
| **デフォルトトークン**| `${{ secrets.GITHUB_TOKEN }}`     | `${{ secrets.GITEA_TOKEN }}` / `GITHUB_TOKEN`| `$CI_JOB_TOKEN`                               |

### GitHub Actions vs. Gitea Actions

Gitea Actions は、`act_runner`（`nektos/act` ベース）を用いて **GitHub Actions
との互換性** を重視して設計されているため、ほとんどのワークフローファイルは
ほとんど変更なしで移行できます。実運用上の主な違いは以下のとおりです。

- **デフォルトでセルフホスト**: Gitea には標準のクラウドランナーがないため、
  少なくとも 1 台の `act_runner` を構築して登録する必要があります。
- **コンテナベースの実行**: GitHub ホストランナーは多くのツールが事前導入された
  クリーンな VM を起動しますが、Gitea の `act_runner` は通常、ランナーラベルに
  紐づいた Docker コンテナ内でジョブを実行します。そのためイメージが軽量な場合が
  あり、必要なパッケージを追加インストールすることがあります。
- **ワークフローディレクトリとアクション取得元**: Gitea は `.gitea/workflows/`
  だけでなく `.github/workflows/` も読み込みます。`actions/checkout@v4` のような
  短縮名はサーバー設定の `DEFAULT_ACTIONS_URL`（多くは `gitea.com` または
  `github.com`）に対して解決されますが、完全な URL を指定することもできます。
- **機能パリティ**: 基本構文（`on`、`jobs`、`steps`、`matrix`、`needs`、
  `secrets`、`vars`、アーティファクト、キャッシュ）は同様に動作しますが、新しい
  機能や GitHub プラットフォーム固有の機能（一部のイベント種別、GitHub
  Environments / OIDC の細部、Marketplace 専用の連携など）は挙動が異なったり
  未対応だったりする場合があります。

### Why GitLab CI/CD is different

GitLab CI/CD は GitHub Actions 以前から存在しており、異なる設計思想に基づいて
います。

- **単一のパイプライン定義**: 独立したワークフローファイルを複数置くのではなく、
  1 つの `.gitlab-ci.yml` でパイプライン全体を定義します（規模が大きくなったら
  `include:` で分割します）。
- **デフォルトでステージベース**: ジョブは `stages:` に属し、`needs:` で DAG
  実行を指定しない限りステージ単位で順番に実行されます。
- **コンテナネイティブで Action Marketplace が不要**: `actions/checkout` や
  `actions/setup-node` のようなステップを呼ぶ代わりに、GitLab はリポジトリを
  自動でクローンし、各ジョブを Docker `image:`（例: `node:22`）の中で直接実行
  します。必要に応じてサイドカーの `services:`（`postgres:16` など）も併用
  できます。
- **式構文ではなく環境変数**: `${{ ... }}` のようなテンプレート式ではなく、
  多数の定義済み `$CI_*` 変数やカスタム CI/CD 変数がそのままシェルの環境変数と
  して注入されます。
- **統合された Variables（Secrets 専用 UI なし）**: シークレットも通常の CI/CD
  変数として登録し、**Masked**（ログ上で伏せ字にする）、**Hidden**（作成後に UI
  から値を確認できなくする）、**Protected**（保護ブランチ・タグでのみ公開する）
  といったフラグで管理します。

## 🚀 How to Use Actions

### Register runner

#### GitHub Actions

GitHub ホストランナー（`ubuntu-latest`、`macos-latest`、`windows-latest`）は
設定不要ですぐに使えます。**セルフホストランナー** を追加する手順は以下の
とおりです。

1. **Repository（または Org）→ Settings → Actions → Runners → New self-hosted
   runner** を開きます。
2. 画面に表示される手順に従ってランナーパッケージをダウンロード・展開します。
3. 設定して起動します。

```sh
./config.sh --url https://github.com/<owner>/<repo> --token <REGISTRATION_TOKEN>
./run.sh
```

Linux / macOS でバックグラウンドサービスとして実行する場合は以下を実行します。

```sh
sudo ./svc.sh install
sudo ./svc.sh start
```

#### Gitea Actions

1. Gitea の `app.ini` で Actions が有効になっていること（`[actions] ENABLED = true`）
   と、**Repository → Settings → Units → Enable Repository Actions** が有効に
   なっていることを確認します。
2. **Site Administration → Actions → Runners**（グローバル）、
   **Organization → Settings → Actions → Runners**、または
   **Repository → Settings → Actions → Runners** から登録トークンを取得します。
3. `act_runner`（バイナリまたは Docker）を登録して起動します。

```sh
act_runner register \
  --instance https://gitea.example.com \
  --token <REGISTRATION_TOKEN> \
  --name my-runner \
  --labels ubuntu-latest:docker://docker.gitea.com/runner-images:ubuntu-latest

act_runner daemon
```

> [!TIP]
> `:` より前のラベル名（例: `ubuntu-latest`）が、ワークフローファイル内の
> `runs-on:` で指定する値になります。

#### GitLab CI/CD

GitLab.com ではデフォルトでホストランナーが利用できます。**セルフホスト
ランナー** を登録する手順は以下のとおりです。

1. **Project（または Group / Admin）→ Settings → CI/CD → Runners → New project
   runner** を開き、タグを設定して認証トークン（`glrt-...`）をコピーします。
2. `gitlab-runner` をインストールして登録し、サービスを起動します。

```sh
gitlab-runner register \
  --url https://gitlab.com \
  --token <RUNNER_AUTH_TOKEN> \
  --executor docker \
  --docker-image alpine:latest

gitlab-runner run
```

### Workflow files

以下は、同じ最小限の CI ワークフロー（プッシュおよびプル／マージリクエスト時に
依存関係をインストールしてテストを実行）を各プラットフォーム向けに記述した例です。

#### GitHub Actions

_.github/workflows/ci.yml_:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

#### Gitea Actions

_.gitea/workflows/ci.yml_（`.github/workflows/ci.yml` も認識されます）:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest # act_runner に登録したラベルと一致させる必要があります
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

#### GitLab CI/CD

_.gitlab-ci.yml_:

```yaml
stages:
  - test

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

test:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm test
```

GitLab ではチェックアウト用のステップも Node のセットアップ用アクションも
不要です。リポジトリは自動でクローンされ、ジョブは `node:22` コンテナ内で
直接実行されます。

### Register Actions Variables and Secrets

機密性のない設定値（URL、機能フラグ、ビルド対象など）には **variables** を、
認証情報（API キー、デプロイトークン、SSH 鍵など）には **secrets** を使用
します。

#### GitHub Actions

- **設定場所**: **Settings → Secrets and variables → Actions**（Organization、
  Repository、Environment の各スコープで設定できます）。
- **Secrets** は暗号化され、UI 上から再閲覧できず、ログでも自動的にマスクされ
  ます。

```yaml
steps:
  - name: Deploy
    env:
      DEPLOY_ENV: ${{ vars.DEPLOY_ENV }}
      API_KEY: ${{ secrets.API_KEY }}
    run: ./deploy.sh
```

#### Gitea Actions

- **設定場所**: **Settings → Actions → Secrets** および **Settings → Actions →
  Variables**（Global/User、Organization、Repository の各スコープで設定でき
  ます）。
- GitHub Actions とまったく同じ `${{ vars.* }}` および `${{ secrets.* }}` 構文
  を使用します。

```yaml
steps:
  - name: Deploy
    env:
      DEPLOY_ENV: ${{ vars.DEPLOY_ENV }}
      API_KEY: ${{ secrets.API_KEY }}
    run: ./deploy.sh
```

#### GitLab CI/CD

- **設定場所**: **Settings → CI/CD → Variables**（Instance、Group、Project の
  各スコープで設定できます）。
- GitLab では変数とシークレットが 1 つの一覧に統合されています。機密情報を扱う
  場合は以下のオプションを有効にします。
  - **Masked**（または **Masked and hidden**）: ジョブログ上で値をマスクします。
  - **Protected**: 保護されたブランチとタグでのみ変数を公開します。
  - **Environment scope**（任意）: 特定の環境（例: `production`）にのみ変数を
    限定します。
- 設定した変数はすべてジョブのシェルに環境変数として自動注入されます。

```yaml
deploy:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Deploying to $DEPLOY_ENV"
    - ./deploy.sh # 環境変数 $API_KEY を直接参照します
```
