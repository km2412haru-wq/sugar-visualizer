# 砂糖ビジュアライザー

料理の写真から、含まれる砂糖の量を**スティックシュガーの本数**で見せるアプリです。
食べる前に、見えない砂糖に立ち止まるきっかけを作ります。叱るのではなく、驚きを伝えることを大切にしています。

**公開URL：** https://sugar.mori-apuri.com/

## 主な機能

- **写真から推定**：料理の写真を撮るか選ぶと、含まれる砂糖の量を推定します（パソコンではドラッグ&ドロップも可）
- **3D表示**：3gのスティックシュガーから砂糖がカップに注がれて積もる様子を3Dで表示します（ドラッグで回転）
- **1日の目安との比較**：WHOのガイドライン（成人の目安 25g）に対して、どれくらいの量かをゲージで表示します
- **写真なしで試せる**：ダミーの料理と数値で動きを確認できます

> 推定値は丸めた目安です。糖質や血糖の管理、医療・栄養指導の代わりには使えません。

## 使い方

ビルドは不要です。`index.html` をブラウザで開くだけで動きます。

写真から推定するには、推定用のサーバーのURLを `config.js` に設定します。

```js
window.SUGAR_CONFIG = { apiUrl: 'https://...' };
```

`apiUrl` が空のままの場合は、ダミーの数値だけで動きます。推定用のサーバー（Lambda）のコードは、このリポジトリには含まれていません。

## 構成（AWS）

```
ブラウザ ──▶ Route 53（sugar.mori-apuri.com）──▶ CloudFront ──(OAC)──▶ S3（画面のファイル・非公開）
   │
   └──▶ Lambda 関数URL ──▶ Anthropic API（Claude Haiku 5.5）
             │  ├─▶ SSM Parameter Store（APIキー）
             │  └─▶ DynamoDB（利用回数・閲覧数）
             └─▶ CloudWatch Logs
```

| サービス | 役割 |
|---|---|
| **S3** | 画面のファイルを置く。直接は公開しない |
| **Route 53** | 独自ドメイン mori-apuri.com の登録とDNS |
| **ACM** | HTTPS用の証明書（自動更新） |
| **CloudFront** | 配信とHTTPS。S3へはOAC（オリジンアクセスコントロール）でアクセスする |
| **Lambda**（Node.js 22 / arm64） | API本体。`POST /estimate` で写真から砂糖の量を推定し、`POST /hit` で閲覧数を数える |
| **DynamoDB** | 利用回数と閲覧数のカウンター（TTLつき）。IPアドレスはソルト付きハッシュにして保存する |
| **SSM Parameter Store** | Anthropic APIキーを暗号化して保管する。コードや画面にはキーを置かない |
| **IAM** | Lambdaには、必要な操作（DynamoDBの更新とSSMの読み取り）だけを許可する |
| **AWS Budgets** | 月$5を超えそうなときに通知する |

### 費用を抑える工夫

- 月の上限は約1,000円が目標
- 利用回数の上限：1人1日20回、全体で1日300回
- 写真は1.5MB以下、画像ファイルのみ受け付ける
- Anthropic側にも月の利用上限を設定
- Cookieは使わず、利用回数だけを数える

## ファイル構成

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体（HTML・CSS・JavaScript） |
| `config.js` | 推定用サーバーのURL設定 |
| `privacy.html` | プライバシーポリシー |
| `three.min.js` | 3D表示ライブラリ [three.js](https://threejs.org/)（MIT License, © Three.js Authors） |

## ライセンス

[MIT License](LICENSE)
