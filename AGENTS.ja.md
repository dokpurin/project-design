# 人とAIエージェント向けリポジトリガイド

[English](AGENTS.md) | 日本語

本リポジトリはDokpurin横断の設計を定義し、アプリケーション実装を含まない。

## 読む順序

1. [README](README.ja.md)、[VISION](VISION.ja.md)、[ARCHITECTURE](ARCHITECTURE.ja.md)、[ROADMAP](ROADMAP.ja.md)
2. [文書管理方針](DOCUMENTATION_POLICY.ja.md)
3. 関連する採用済み意思決定と[仕様書](specifications/README.ja.md)
4. 関連提案・ドラフトは参考に限定し、承認済みの指示とみなさない。

## 作業ルール

- Control Plane、任意のController Layer、Platform Adapter Layerの分離を維持し、将来層の先行実装を強制しない。
- ProjectとPlatform Environmentを独立させ、Deployment Targetで関連付ける。
- 実行基盤固有の差異とCapabilityによる機能判定を維持する。
- 現在の対応状況、バージョン、ライセンス、承認を捏造しない。実装済みと記載する前に実装を確認する。
- 英語版と日本語版を同時更新する。レビュー済み英語版を基準とし、未解決の矛盾を明示する。
- 採用済み設計はspecifications、提案はproposals、検討メモはdrafts、意思決定はdecisionsに置く。
- 重要な設計変更はまず提案を作り、採用とする前に管理者のレビューを得る。上位参照と実装計画を更新する。
- Secret、非公開情報を含めず、依頼されていない外部リポジトリ変更を行わない。
- 編集後は相対リンク、言語ペア、状態表記、コード例、用語を点検し、変更点と未確定事項をまとめる。

アプリの実装作業は対応する実装リポジトリで、そのAGENTS.mdとplanning/docsルールに従う。
