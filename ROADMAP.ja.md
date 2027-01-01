# ロードマップ

[English](ROADMAP.md) | 日本語

初期の開発計画案であり、日程やリリース状況の報告ではない。期日・バージョン番号は確約しない。進行は検証済みの完了条件による。

| 段階 | 計画範囲 | 完了条件 |
| --- | --- | --- |
| 0 — 基本設計 | 論理モデル・層の境界・ライセンス・リポジトリ構成・セキュリティモデルの合意、初期実装範囲の定義 | 意思決定と初期実装要件を記録 |
| 1 — Docker基盤 | Control Plane、認証済みGo Agent、Standalone Adapter、基盤登録、Capability、Job、基本リソース、Secret、ログ、監査 | 単一Dockerホストを安全に登録・操作でき、契約・統合テストを通過 |
| 2 — アプリ配備 | Project/Application/Environment/Deployment Target、Compose配備、イメージビルド・取得、ドメイン・HTTPS、更新・状態確認 | 代表的なWebアプリの一連の配備、エラー・再試行・復旧を検証 |
| 3 — Swarm・複数環境 | 独立Swarmクラスタ、Service/Task/Node/Stack操作、ネイティブのローリング更新、複数環境、明示的な移行 | StandaloneとSwarmが独立動作し、移行と障害境界を検証 |
| 4 — 運用品質 | Shared Service、バックアップ・復元、監視、更新・ロールバック手順、スコープ付きロール、通知 | 復元と更新をリハーサルし、セキュリティ・運用テストと文書を整備 |
| 5 — 自動運用 | Deployment/Health/Reconciliation Controllerおよびメトリクスに基づくScaling Controllerを段階導入 | 安全な状態調整、冪等性、競合処理、制限と制御主体を検証 |
| 6 — Kubernetes統合 | 既存クラスタ登録、リソース閲覧、Manifest配備、続いてHelm/Kustomize、Routing/Storage、ネイティブスケール連携 | 対応Kubernetes版でCapabilityとRBACを検証 |

各段階はプロジェクト横断の優先順位であり、固定的な実装依存順ではない。安全で利用可能なリリースに必要なら、一部の操作、共有サービス、バックアップ、Controller機能は先行導入してよい。段階1〜2ではController Layerを必須としない。将来のController基盤を過剰実装せず、JobとAdapterの契約を早期に整備する。

## リリース条件

本番利用可能と表明する前に、サポート対象の基盤・バージョンを定義する。インストール、安全なアップグレードとロールバック、認証認可、Secret、バックアップ・復元、障害処理、デプロイ操作を検証し、日英文書と脆弱性報告経路を整備する。Swarm・Kubernetesについてテスト・文書の準備前に正式対応を表明しない。

## 未確定事項

ライセンス・運営方針、バージョン方針、最低対応基盤バージョン、Agent更新、Credential Rotationの実装、Registry管理、バックアップ方式と整合性保証、Proxy管理範囲、Controllerの制御主体、Kubernetesクラスタ構築。候補を暗黙に確定せず、意思決定記録に残す。

## 技術的な実装順

詳細仕様書は各領域の依存関係を示し、本書は共通ロードマップを示す。実装状況はリポジトリのIssueなどで管理し、コードによって確認する。
