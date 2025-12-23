# AWS Secrets Manager セットアップガイド

このドキュメントでは、VECR GarageプロジェクトでコンテナからAWS Secrets Managerに接続するための設定方法を説明します。

## 概要

VECR Garageの各サービス（backend-db-registration、backend-llm-response、member-manager）は、AWS Secrets Managerから機密情報を取得します。ローカル開発環境でこの機能を使用するには、以下の設定が必要です。

## 1. `.aws`ディレクトリの設定

プロジェクトルートの`.aws/`ディレクトリに、AWS認証情報を配置します。このディレクトリは`.gitignore`に登録されているため、認証情報がリポジトリにコミットされることはありません。

### 1.1 configファイルの作成

`.aws/config`を作成し、リージョンを設定します：

```ini
[default]
region = ap-northeast-1
output = json
```

### 1.2 credentialsファイルの作成

`.aws/credentials`を作成し、AWSアクセスキーを設定します：

```ini
[default]
aws_access_key_id = YOUR_ACCESS_KEY_ID
aws_secret_access_key = YOUR_SECRET_ACCESS_KEY
```

> **注意**: 実際のアクセスキーは、AWSコンソールのIAMから取得してください。Secrets Managerへの読み取り権限が必要です。

### 1.3 ディレクトリ構成

設定完了後のディレクトリ構成：

```
vecr-garage/
├── .aws/
│   ├── config
│   └── credentials
├── docker-compose.yml
└── ...
```

## 2. Secrets Managerへのシークレット登録

### 2.1 使用するシークレット

| シークレットID | 用途 |
|---------------|------|
| `vecr-garage-dev-app-secrets` | アプリケーション設定（DB接続情報等） |
| `vecr-garage-dev-lambda-secrets` | Discord Bot/Lambda用トークン |

### 2.2 必要なキー一覧

#### vecr-garage-dev-app-secrets

| キー | 説明 | 備考 |
|-----|------|------|
| `flask_secret_key` | Flaskセッション用シークレットキー | |
| `SECRET_KEY` | Flaskセッション用シークレットキー | member-manager用 |
| `ADMIN_USERNAME` | 管理者ユーザー名 | member-manager用 |
| `ADMIN_PASSWORD` | 管理者パスワード | member-manager用 |
| `MEMBER_DB_HOST` | PostgreSQLホスト名 | ローカル: `db-member`、RDS移行後は不要 |
| `MEMBER_DB_PORT` | PostgreSQLポート | ローカル: `5432`、RDS移行後は不要 |
| `MEMBER_DB_USER` | PostgreSQLユーザー名 | RDS移行後は不要 |
| `MEMBER_DB_PASSWORD` | PostgreSQLパスワード | RDS移行後は不要 |
| `MEMBER_DB_NAME` | データベース名 | RDS移行後は不要 |

> **注意**: `MEMBER_DB_*`キーはRDS移行完了後に不要になる予定です。移行期間中はローカル開発用に必要です。

#### vecr-garage-dev-lambda-secrets

| キー | 説明 |
|-----|------|
| `anthropic_api_key` | Claude API キー |
| `kasen_bot_token` | Discord Bot トークン（華扇） |
| `kasen_times_webhook` | Discord Times Webhook URL（華扇） |
| その他Bot用トークン | 各Botごとのトークン |

### 2.3 シークレットの登録方法

#### 新規作成

```bash
aws secretsmanager create-secret \
  --name vecr-garage-dev-app-secrets \
  --secret-string '{
    "flask_secret_key": "your-secret-key",
    "SECRET_KEY": "your-secret-key",
    "ADMIN_USERNAME": "Admin",
    "ADMIN_PASSWORD": "your-admin-password",
    "MEMBER_DB_HOST": "db-member",
    "MEMBER_DB_PORT": "5432",
    "MEMBER_DB_USER": "testuser",
    "MEMBER_DB_PASSWORD": "password",
    "MEMBER_DB_NAME": "member_db"
  }'
```

#### 既存シークレットの更新

```bash
aws secretsmanager put-secret-value \
  --secret-id vecr-garage-dev-app-secrets \
  --secret-string '{
    "flask_secret_key": "your-secret-key",
    "SECRET_KEY": "your-secret-key",
    "ADMIN_USERNAME": "Admin",
    "ADMIN_PASSWORD": "your-admin-password",
    "MEMBER_DB_HOST": "db-member",
    "MEMBER_DB_PORT": "5432",
    "MEMBER_DB_USER": "testuser",
    "MEMBER_DB_PASSWORD": "password",
    "MEMBER_DB_NAME": "member_db"
  }'
```

### 2.4 Makeターゲットによる操作

```bash
# シークレット一覧を表示
make aws-secret-list

# 特定のキーを取得
make aws-secret-get KEY=anthropic_api_key
```

## 3. 動作確認

### 3.1 ホスト側からの確認

```bash
# Secrets Managerへの接続確認
aws secretsmanager get-secret-value \
  --secret-id vecr-garage-dev-app-secrets \
  --query SecretString --output text
```

### 3.2 コンテナからの確認

```bash
# コンテナを起動
make docker-build-up

# ログでDB接続成功を確認
docker logs vecr-garage-backend-db-registration 2>&1 | grep "データベースへの接続"
```

成功時の出力例：
```
データベースへの接続に成功しました
```

### 3.3 統合テスト

```bash
make test-integration
```

## 4. トラブルシューティング

### NoRegionError

```
NoRegionError: You must specify a region.
```

**原因**: `.aws/config`でリージョンが設定されていない

**解決策**: `.aws/config`に`region = ap-northeast-1`を追加

### 設定値が取得できない

```
ValueError: 設定値'MEMBER_DB_HOST'がSecrets Manager 'vecr-garage-dev-app-secrets'から取得できませんでした
```

**原因**: Secrets Managerに必要なキーが登録されていない

**解決策**: 「2.3 シークレットの登録方法」を参照してキーを登録

### AccessDeniedException

```
AccessDeniedException: User is not authorized to perform: secretsmanager:GetSecretValue
```

**原因**: IAMユーザーにSecrets Managerへのアクセス権限がない

**解決策**: IAMポリシーで`secretsmanager:GetSecretValue`権限を付与

## 5. 関連ドキュメント

- [サービス構成](docs/architecture/services.md)
- [認証システム](docs/integrations/authentication.md)
