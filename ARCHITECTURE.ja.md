# アーキテクチャ

[English](ARCHITECTURE.md) | 日本語

## 基本アーキテクチャ

Dokpurinは **Control Plane、Controller Layer、Platform Adapter Layer** の3層を分離する。これらは論理層であり、必ず3つの独立サービスとして配備する必要はない。

```mermaid
flowchart TD
  CP[Control Plane] --> CT[Controller Layer 将来対応]
  CP -. 初期の直接経路 .-> AM[Platform Adapter Interface]
  CT --> AM
  AM --> D[Docker Standalone Adapter]
  AM --> S[Swarm Adapter 計画]
  AM --> K[Kubernetes Adapter 将来対応]
  D --> A[Go Agent / Docker Engine]
  S --> B[Go Agent / Swarm Cluster]
  K --> C[Kubernetes API]
```

初期はController Layerを省略し、Adapter Interfaceを直接利用する。将来はControllerがデプロイ・ヘルス・状態調整・スケーリングを制御する。Adapterは基盤固有操作を担い、ポリシー判断を担わない。

## 管理モデル

OrganizationはProjectとPlatform Environmentを独立して所有する。ProjectはApplicationおよび論理的なApplication Environmentをまとめる。Applicationは論理Componentで構成される。Deployment TargetがApplicationまたは独立したShared Serviceと、実行先Platform Environmentおよび必要なPlatform Scopeを関連付ける。

```mermaid
flowchart LR
  O[Organization] --> P[Project]
  O --> E[Platform Environment]
  P --> A[Application]
  P --> L[Application Environment]
  P --> SS[Shared Service]
  A --> DT[Deployment Target]
  SS --> DT
  L -. 環境コンテキスト .-> DT
  DT --> E
```

1つのPlatform Environmentは単一Docker Engineまたは1つの独立クラスタを表す。Deployment Targetは配置定義の自動変換やストレージ移行を保証しない。複数アプリでDBサーバーを共有する場合は、Database、User、Credentialを分離する。

## 実行基盤の境界

- Platform TypeとConnection Typeを分離する。
- Capabilityで機能可否を判定し、不明・非対応・制約・ネイティブ機能や外部依存を表現する。
- 固有リソースにはNative Interfaceを利用する。
- OCI Artifactは共通化し、Compose・Swarm Stack・Kubernetesの配置定義を分離する。
- Desired StateとObserved Stateを鮮度・Driftとともに分離する。長時間操作は非同期Jobとし、結果・再試行・監査履歴を記録する。

## 技術構成の基本案

| 構成要素 | 方針 |
| --- | --- |
| 管理画面 | Astro SSR |
| Control Plane・Docker Agent | Go |
| 状態・設定 | PostgreSQL |
| Job・キャッシュ・通知 | Redis |
| イメージビルド | Build Worker / BuildKit |
| イメージ配布 | OCI Registry |
| HTTP/HTTPSルーティング | Traefik |
| API | REST / OpenAPI |

Dokpurinの初期技術構成の基本案。具体的なバージョン、配備構成、Registryの管理方式、更新方式は実装時の判断事項とする。

## セキュリティ・運用

Docker操作はSocketの外部公開ではなく認証済みAgent接続を利用する。AgentからのOutbound接続と相互認証（mTLS等）を優先する。Credentialをスコープ化し、接続先の真正性を確認し、保存時とログのSecretを保護し、重要APIで認可し、監査履歴を記録する。Docker Socketはホスト上の強い権限を与えるため、Agentの配置・ホストの信頼境界を明示する。

実行基盤間の障害を分離する。バックアップは復元可能であることを重視し、ストレージ・DB整合性はサービス固有に設計する。Swarmへの移行は設定の切り替えではなく明示的な移行処理とする。

## 詳細文書

- [3層アーキテクチャ](specifications/three-layer-architecture.ja.md)：各層の責務と段階的導入。
- [管理モデル](specifications/platform-management-model.ja.md)：論理所有・リソース間の関係。
- [Platform Adapter](specifications/platform-adapter-architecture.ja.md)：概念インターフェースとCapabilityの基準。
- [Docker Standalone・Swarm](specifications/docker-standalone-swarm-platform-spec.ja.md)：実行基盤仕様。
- [Kubernetes将来対応](specifications/kubernetes-future-support.ja.md)：将来統合の方針。

プロジェクト横断の開発順序は[ロードマップ](ROADMAP.ja.md)を基準とする。詳細仕様書の実装順序は各領域の依存関係であり、別個のリリース計画ではない。実際の実装はコードとテストで確認する。
