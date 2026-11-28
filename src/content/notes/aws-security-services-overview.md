---
title: "AWS のセキュリティ系サービスは、防ぐ・見つける・記録する・集める・調べるに分かれ、EventBridge での自動修復や集約アカウントへのログ集約と組み合わせて使う"
date: 2026-11-28
tags: [aws, security]
---

AWS のセキュリティ系サービスは、役割で「防ぐ」「見つける」「記録する」「集める」「調べる」に分けると整理しやすい。単体で使うより、検出結果を自動修復につなげたり、ログを集約アカウントに集めたりする組み合わせで使うことが多い。

| 役割 | サービス | すること |
| --- | --- | --- |
| 防ぐ | WAF | HTTP リクエストを見て、SQL インジェクションなどを防ぐ。CloudFront・ALB・API Gateway などに付ける |
| 防ぐ | Shield | DDoS 攻撃を防ぐ。Standard は無料で自動的に有効、Advanced は有料で、より手厚い保護と支援が付く |
| 防ぐ | Network Firewall | VPC の通信を、ステートフルなルールや IPS のルールで検査する |
| 防ぐ | Firewall Manager | WAF・Shield Advanced・SG・Network Firewall のルールを、組織のアカウントにまとめて配る |
| 見つける | GuardDuty | いま起きている攻撃や不審な動きを検知する |
| 見つける | Inspector | EC2 やコンテナイメージ、Lambda の脆弱性を検出する |
| 見つける | Macie | S3 の中の PII（個人情報）などの機密データを検出する |
| 見つける | IAM Access Analyzer | 外部への意図しない公開や、使われていないロール・権限を検出する |
| 見つける | Config | リソースの構成を記録し、組織のルールに反する構成を検出する |
| 見つける | Trusted Advisor | セキュリティ・コスト・耐障害性などで、ベストプラクティスから外れた設定を指摘する。使えるチェックの数はサポートプランで変わる |
| 記録する | CloudTrail | API 呼び出しを記録する |
| 記録する | VPC Flow Logs / TGW Flow Logs | VPC や Transit Gateway を通る通信を記録する |
| 記録する | Route 53 Resolver クエリログ | VPC からの DNS 問い合わせを記録する |
| 集める | Security Hub | 各サービスの検出結果を集約する |
| 集める | Security Lake | ログを OCSF 形式で集め、外部の SIEM とも連携できる |
| 集める | Audit Manager | 監査の証拠を自動で集め、PCI DSS などの規格に沿った評価やレポートにまとめる |
| 調べる | Detective | ログをつないで、じっくり原因を分析する |

細かいところでは次の点を押さえておく。

- GuardDuty は、CloudTrail の管理イベント・VPC Flow Logs・DNS のログを、自分で有効にしていなくても独自に取得して分析する。そのため、これらのログを有効にしていなくても検知できる
- CloudTrail はデフォルトでは管理イベントだけを記録する。S3 のオブジェクト操作や Lambda の実行などのデータイベントは、別に有効にする必要がある

組み合わせでは、次のようなものが定番になる。

- EventBridge で検出結果を拾い、SNS で通知し、Lambda で自動修復する（例: 公開された S3 バケットを非公開に戻す）
- Security Hub の検出結果を、集約用のリージョンとアカウントに集める
- CloudTrail のイベント履歴は 90 日分しか見られないので、証跡を作ってログを集約アカウントの S3 に送る。CloudWatch Logs のログも、サブスクリプションフィルターと Firehose で S3 に流せる。S3 では Object Lock を有効にして、改ざんや削除から守る

実際にインシデントが起きたときの動き方は「[AWS でインシデントを見つけたら、EC2 は止めずに終了保護と隔離用 SG で閉じ込め、KMS キーや IAM も削除ではなく無効化して調査の材料を残す](/notes/aws-incident-response-preserve-evidence/)」にまとめている。
