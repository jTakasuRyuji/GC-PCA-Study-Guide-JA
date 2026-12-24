# Google Cloud Professional Cloud Architect (PCA) 学習ガイド

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[Google Cloud PCA 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/GoogleCloud-PCA-Study-Guide-JA/)**

このスタディガイドは、**Google Cloud Professional Cloud Architect（PCA）** 試験に合格するための日本語学習ガイドです。Google Cloud Well-Architected Framework（6 つの柱）、ケーススタディ対策、マルチリージョン設計、セキュリティ境界（VPC Service Controls）、ハイブリッド接続、SRE 運用を体系的に整理しています。同リポジトリ内の [practice-exam.html](practice-exam.html) で実試験 CBT 風の想定模擬試験を受験できます。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>
2. <a href="#section-1-design-and-plan-architecture">分野 1: アーキテクチャの設計と計画</a>
3. <a href="#section-2-manage-and-provision-infrastructure">分野 2: インフラの管理とプロビジョニング</a>
4. <a href="#section-3-design-for-security-and-compliance">分野 3: セキュリティとコンプライアンス設計</a>
5. <a href="#section-4-analyze-and-optimize-processes">分野 4: プロセスの分析と最適化</a>
6. <a href="#section-5-implementation-and-reliability">分野 5: 実装管理と運用の信頼性確保</a>
7. <a href="#service-name-changes-tracking">サービス名称変更トラッキング</a>

## Introduction
- **公式試験ガイド**: <a href="https://cloud.google.com/learn/certification/guides/cloud-architect">Professional Cloud Architect Exam Guide (Google Cloud)</a>
- **試験形式**: 120 分 / 50〜60 問（うち **ケーススタディ 2 題が 20〜30%**）/ 受験料 $200 / 有効期限 2 年
- **Google Cloud Well-Architected Framework**: 運用上の優秀性、セキュリティ、信頼性、パフォーマンス最適化、コスト最適化、持続可能性。

## Section 1: Design and Plan Architecture
- **要件分析**: ビジネス要件（コスト、市場投入速度、規制・コンプライアンス）と技術要件（RTO/RPO、スループット、レイテンシー、SLA）のトレードオフを設計へ落とし込みます。
- **データ・ストレージ設計**:
  - グローバル強整合性 RDB → **Cloud Spanner**
  - リージョナル RDB → **Cloud SQL** / **AlloyDB for PostgreSQL**（PostgreSQL 互換の高性能エンタープライズ DB）
  - ペタバイト級時系列・IoT・超低レイテンシー書き込み → **Cloud Bigtable**
  - 大規模分析・データウェアハウス → **BigQuery**（パーティショニング＆クラスタリングでコストと速度を最適化）
  - リアルタイムストリーム処理 → **Pub/Sub** ＋ **Dataflow**
- **コンピュート設計**: GKE（ステートフル/マイクロサービス/マルチクラウド）、Cloud Run（イベント駆動・ステートレス）、Compute Engine MIG（レガシー/IaaS）。

## Section 2: Manage and Provision Infrastructure
- **ハイブリッド＆マルチクラウド接続**:
  - **Dedicated Interconnect**（10Gbps/100Gbps の直接物理接続、99.99% SLA には 2 拠点×2 接続の計 4 接続が必要）
  - **Partner Interconnect**（50Mbps〜50Gbps、パートナー経由）
  - **HA VPN**（IPsec、99.99% SLA、Cloud Router による BGP 動的ルーティング）
  - **Network Connectivity Center (NCC)**: 大規模拠点・VPC のハブ＆スポーク接続管理。
- **共有 VPC（Shared VPC）**: ホストプロジェクトでネットワーク・ファイアウォール・Interconnect を一元管理し、サービスプロジェクトのアプリチームへサブネットを安全に共有。
- **IaC と自動化**: **Terraform** / **Infrastructure Manager**、**Cloud Build**、**Cloud Deploy**（GKE / Cloud Run への継続的デリバリー）。

## Section 3: Design for Security and Compliance
- **境界防御とデータ持ち出し防止**: **VPC Service Controls**（BigQuery や Cloud Storage 等のマネージドサービスを境界で囲み、認証情報が漏洩しても外部プロジェクトへのデータ持ち出しをブロック）。
- **ゼロトラスト＆証明書**: **Identity-Aware Proxy (IAP)**（BeyondCorp ゼロトラストアクセス）、**Binary Authorization**（署名済み・検証済みコンテナイメージのみ GKE/Cloud Run へデプロイ許可）、**Cloud KMS / CMEK / CSEK / Cloud HSM**、**組織のポリシー（Organization Policy）**（外部 IP 禁止、リージョン制限等）。
- **データ保護**: **Sensitive Data Protection（旧 Cloud DLP）**、**Confidential VMs / Confidential GKE Nodes**。

## Section 4: Analyze and Optimize Processes
- **デプロイ戦略**: Blue-Green デプロイメント、カナリアリリース（トラフィック分割）、ローリングアップデート。
- **コスト最適化**: BigQuery のスロット予約 / パーティションフィルタ強制、Cloud Storage Autoclass、GKE Autopilot / Cluster Autoscaler、Spot VM、CUD、FinOps 体制。
- **移行パターン**: ストラングラーフィグ（Strangler Fig）パターンによる段階的モダナイゼーション、**Migrate to Virtual Machines**、**Database Migration Service (DMS)**、**Storage Transfer Service**、**Transfer Appliance**（オフライン大容量転送）。

## Section 5: Implementation and Reliability
- **DR と高可用性**: Cold / Warm / Hot（Active-Active）DR パターン、マルチリージョン Cloud Load Balancing（単一 Anycast IP で自動フェイルオーバー）。
- **SRE プラクティス**: SLI / SLO / エラーバジェットに基づくリリース速度と信頼性のバランス、ポストモーテム（非難なき振り返り）、カオスエンジニアリング、**Cloud Monitoring / Cloud Logging / Cloud Trace / Cloud Profiler**。

## Service Name Changes Tracking
| 旧名称 | 現名称（Google Cloud 準拠） | 備考 |
| --- | --- | --- |
| Anthos | **GKE Enterprise** | ハイブリッド・マルチクラウド基盤 |
| Cloud DLP | **Sensitive Data Protection** | 機密データ保護・匿名化 |
| Chronicle | **Google Security Operations** | SIEM / SOAR |
| Google Container Registry (GCR) | **Artifact Registry** | コンテナ・パッケージ管理 |
| Deployment Manager | **Terraform / Infrastructure Manager** | 推奨 IaC ツール（Deployment Manager は非推奨・廃止予定） |
