# クラウド動向インテリジェンスレポート

- 対象日付: 2026-07-04（基準時刻 JST 併記 / 情報収集対象: 2026-07-03 – 2026-07-04）
- 確定変数: TODAY = 2026-07-04（土曜・米国独立記念日）／ YESTERDAY = 2026-07-03（金曜）
- 対象クラウド: AWS / Microsoft Azure / Google Cloud / Oracle Cloud Infrastructure (OCI)
- 重要度凡例: 🔴 高 / 🟡 中 / 🟢 低
- 確証度凡例: 高=一次確認済 / 中=スニペット・二次媒体で裏取り / 低=二次媒体のみ・日付未確定
- 検証注記: AWS Health Dashboard（health.aws.amazon.com）、Azure Updates ポータル（azure.microsoft.com/en-us/updates）は JavaScript 描画のため通常取得では本文が空/プレースホルダとなり「200 空応答」の取得失敗として扱った。AWS は RSS＋JSON API の二重取得、Azure は公式 JSON API（releasecommunications）と azurecharts.com への代替取得で回避。GCP/OCI は一部ページで直接取得に成功したが、OCI 公式ブログは投稿日が本文に露出せず「ソフト失敗」として二次媒体（InfoQ／Linuxiac）で補完した。詳細は Appendix 参照。

---

## Section 1: 本日のハイライト（重要度「高」）

### 🔴 [Google Cloud] Cloud CDN と外部 ALB が Cloud Storage バケットへの「セルフサービス Private Bucket Access」に対応（GA）
**何が変わったか**: Cloud CDN および外部アプリケーション ロードバランサから、Cloud Storage バケットをオリジンにする際に、バケットを公開（パブリック）にせず IAM 権限（Google 管理のサービスアカウント経由）だけで安全に配信できるようになった。
**アーキテクトへの影響**: 静的コンテンツ配信・SPA ホスティング等で「バケットを一時的に public にする」運用がなくなり、既存の CDN+Storage 構成のセキュリティ設計を見直す好機。IAM ポリシーのみで完結するため権限最小化がしやすくなる。
**推奨アクション**: すぐやる（該当するオリジン設定のセキュリティレビューを実施し、公開バケット設定からの移行を検討）。
**確証度**: 高（docs.cloud.google.com/release-notes と Cloud CDN 専用リリースノートの二系統で日付一致を確認）。告知日=効力発生日: 2026-07-03。
**参照元**: 【Google Cloud 公式】Google Cloud release notes：https://docs.cloud.google.com/release-notes ／ Cloud CDN release notes：https://docs.cloud.google.com/cdn/docs/release-notes

### 🔴 [AWS] Amazon EC2 Dedicated Hosts が AMD SEV-SNP（機密コンピューティング）に対応（GA）
**何が変わったか**: EC2 Dedicated Hosts 上のインスタンスで AMD SEV-SNP によるメモリ暗号化・機密コンピューティングが利用可能になった。
**アーキテクトへの影響**: 規制業界・金融・医療など、専有ホスト上でのメモリ内データ保護要件がある構成にとって選択肢が広がる。既存 Dedicated Host 契約の見直し・SEV-SNP 対応インスタンスタイプへの切替検討が発生し得る。
**推奨アクション**: 検討（機密コンピューティング要件のあるワークロードでの採用検討。即時の設計変更は不要）。
**確証度**: 高（AWS What's New の RSS フィードと JSON API の双方で一致確認）。告知日時: 2026-07-02T17:00Z（UTC）＝ JST 換算で 2026-07-03 02:00 頃。YESTERDAY 扱い。
**参照元**: 【AWS 公式】Amazon EC2 Dedicated Hosts now support AMD SEV-SNP：https://aws.amazon.com/about-aws/whats-new/2026/07/ec2-amd-sev-snp-dedicated-hosts

### 🔴 [OCI] Oracle が Always Free の Ampere A1 Compute 割当を無告知で半減（4 OCPU/24GB → 2 OCPU/12GB）
**何が変わったか**: Oracle が公式アナウンスなしに Always Free 枠の Ampere A1（Arm）コンピュート上限を半減させたと IT メディアが報道。変更自体は 2026-06-15 頃から反映されていたとみられ、Linuxiac が 2026-06-14 に先行報道、その後 InfoQ が 2026-07-03 に詳報。
**アーキテクトへの影響**: Always Free 枠を前提にした PoC・学習環境・軽量本番ワークロード（K8s ノード、CI ランナー等）のキャパシティ計画が崩れる可能性。無料枠は契約上の SLA 対象外であるため、依存度の高い構成は有償枠への移行を検討すべき。
**推奨アクション**: すぐやる（Always Free 依存のワークロードの現状棚卸しと、必要に応じた有償プランへの移行計画策定）。
**確証度**: 中（Oracle 公式のアナウンスは確認できず「無告知の変更」との二次メディア報道のみ。InfoQ・Linuxiac の二媒体で内容は一致）。告知日（メディア報道日）: 2026-07-03。実際の効力発生日（推定）: 2026-06-15 頃（対象日より前だが、報道自体が対象日内かつアーキテクトへの実務影響が大きいため採用）。
**参照元**: 【InfoQ】Oracle Quietly Halves Free Tier Ampere A1 Compute Limits with No Public Announcement：https://www.infoq.com/news/2026/07/oracle-cloud-free-tier-limits/ ／【Linuxiac】（先行報道・確証度裏付け）Oracle quietly cuts free tier Ampere A1 resources in half：https://linuxiac.com/oracle-quietly-cuts-free-tier-ampere-a1-resources-in-half/

---

## Section 2: 新サービス・機能・アップデート一覧

| サービス・アップデート名 | 概要 | アーキテクトへの影響 | 確証度 | 参照元（メディア名/タイトル/URL） |
|---|---|---|---|---|
| [AWS] SageMaker Unified Studio が Terraform でのプロビジョニングに対応 | IaC（Terraform）経由での SageMaker Unified Studio 環境構築が可能に | プラットフォームチームの IaC 統一が進めやすくなる | 高 | 【AWS公式】Amazon SageMaker Unified Studio now supports Terraform for provisioning：https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-sagemaker-unified-studio-terraform/ |
| [AWS] EC2 X8i インスタンスが追加リージョン（ソウル/クアラルンプール/東京）で利用可能に | X8i インスタンスタイプのリージョン展開拡大 | APAC 圏でのメモリ最適化インスタンス選択肢が拡大 | 高 | 【AWS公式】Amazon EC2 X8i instances are now available in additional regions：https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-ec2-x8i-instances-ICN-KUL-NRT-region/（※URL パスに旧日付が残存するが postDateTime は2026-07-02 で一致確認済み） |
| [AWS] SageMaker HyperPod が AMI バージョニング・自動パッチ適用に対応 | HyperPod クラスタの AMI 管理が自動化 | 運用負荷軽減、パッチ適用ポリシーの見直しが可能に | 高 | 【AWS公式】Amazon SageMaker HyperPod now supports AMI versioning and auto-patching：https://aws.amazon.com/about-aws/whats-new/2026/07/amazon-sagemaker-hyperpod-ami-version-auto-patch |
| [AWS] AWS Config が新規リソースタイプ 8 種に対応 | Config のカバレッジ拡大 | ガバナンス・コンプライアンス監視対象の拡大余地 | 高 | 【AWS公式】AWS Config now supports 8 new resource types：https://aws.amazon.com/about-aws/whats-new/2026/06/aws-config-new-resource-types |
| [GCP] Apigee hybrid v1.15.5（セキュリティ/CVE 修正） | パッチリリース（脆弱性修正含む） | Apigee hybrid 運用チームは適用要否の確認が必要 | 低（要再検証：集約ページでは 2026-07-03 表示だが、Apigee hybrid 専用リリースノートページでは当該バージョンの記載が確認できず一次情報間で不一致） | 【Google Cloud公式・要再検証】Google Cloud release notes：https://docs.cloud.google.com/release-notes （専用ページ: https://docs.cloud.google.com/apigee/docs/hybrid/release-notes は最新が v1.16.6/2026-06-19、v1.14.6/2026-06-16 で不一致） |

## Section 3: 料金変更
- **[OCI] Always Free Ampere A1 コンピュート割当の無告知半減**（Section 1 参照）。内容: 4 OCPU/24GB → 2 OCPU/12GB。影響: Always Free 依存構成のキャパシティ不足。確証度: 中（二次メディア2媒体一致、Oracle公式アナウンスなし）。参照元: 上記 InfoQ／Linuxiac。
- それ以外の AWS/Azure/GCP の料金変更で対象日（2026-07-03/07-04）に効力発生するものは確認されなかった（該当アップデートなし）。
  - 参考（対象日外・要フォロー）: Azure Databricks Genie の従量課金（pay-as-you-go）移行が 2026-07-06 に効力発生予定との情報あり（確証度: 中、単独ブログ経由）。対象期間外のため本文採用は見送るが、来週の要フォロー事項として記録。

## Section 4: 障害・インシデント
- 4 クラウドとも、対象日（2026-07-03/07-04）における公式確認済みの重大障害・インシデントは見つからなかった（該当アップデートなし、確証度: 高＝各社ステータス関連の検索で有力な一致情報なし）。
- ただし StatusGator（非公式・クラウドソース型ステータス集約サイト）が AWS について 2026-07-03～07-04 に "Warn" レベルの部分的な問題（us-east-1 での Bedrock 503 エラー報告、UAE/バーレーンでの VPC IP Address Manager・Network Firewall・Certificate Manager コンポーネント不調）を表示していた。確証度: 低（単一の非公式ソースのみで、AWS Health Dashboard 自体は JavaScript 描画のため直接確認できず「200 空応答」扱い。UAE/バーレーンの問題は2026年3月頃からの紛争関連の既知障害の継続である可能性が高く、本日新規のインシデントとは断定できない）。要再検証：AWS Health Dashboard への直接アクセス権を持つチームでの一次確認を推奨。

## Section 5: 総括（アーキテクト視点）

1. 本日（2026-07-04）は土曜・米国独立記念日と重なり、AWS/Azure/GCP いずれも公式フィードの新規更新が乏しい「静かな日」だった。実質的な動きの中心は YESTERDAY（2026-07-03）分に集中している。
2. AWS・Google Cloud の両社が示したのは、派手な新サービス GA ではなく「デフォルトのセキュリティ姿勢を底上げする」機能追加（EC2 Dedicated Host の SEV-SNP、Cloud CDN の非公開バケット配信）。既存アーキテクチャの棚卸しとセキュリティ設計の微修正機会として捉えるべき。
3. OCI の Always Free 枠の無告知縮小は、「無料枠はいつでも変更され得る」という前提を改めて突きつける事例。PoC・学習用途・軽量本番に無料枠を組み込んでいる構成は定期的な棚卸しが必要。
4. Azure は対象期間中に確度の高い新規アップデートが確認できず（直近の目立った動きは 07-01～07-02 の Databricks 上 Claude Sonnet 5 GA 等）、07-06 に予定される Databricks Genie の課金体系変更が次の注視ポイント。
5. 市場動向として、Synergy Research の 2026年 Q1 データ（ITmedia @IT 経由、2026-07-03 掲載）は AWS 28%／Azure 21%／Google 14%、クラウドインフラ市場が年換算 1.29兆ドル・前年比 35% 成長という規模感を改めて示しており、ハイパースケーラー寡占の継続を裏付ける。マルチクラウド戦略・調達交渉の材料として参照価値がある。
6. フラッグシップイベントは 4 社とも対象日に開催中のものはなし。直近では AWS Summit Japan（2026-06-25～26、既に終了）の総括記事がなお 2026-07-03 に掲載されるなど余波が続いている。次の注視イベントは Google Cloud Next Tokyo '26（2026-07-30～31）。
7. 週末・祝日明けの反動で、週明け（2026-07-06 前後）にアップデートが集中する可能性があるため、月曜朝の再チェックを推奨する。

---

## Appendix: 情報収集サマリ

### 実行クエリ一覧（網羅性確認用）
- AWS: What's New RSS／JSON API 直接取得、AWS Health Dashboard 取得、"AWS new feature GA 2026-07-04"、"AWS preview launch July 2026"、"AWS deprecation OR pricing change effective 2026-07"、"AWS Summit 2026 announcements"、aws.amazon.com/blogs/aws 総括記事確認
- Azure: releasecommunications JSON API 直接取得、azure.status.microsoft 取得、"Azure new feature GA 2026-07-04"、"Azure preview launch July 2026"、"Azure deprecation OR pricing change effective 2026-07"、"Microsoft Build OR Ignite 2026 announcements"
- GCP: docs.cloud.google.com/release-notes 直接取得（CDN/Run/Compute/SQL/Apigee 各専用ページ含む）、status.cloud.google.com 取得、"Google Cloud new feature GA 2026-07-04"、"Google Cloud preview launch July 2026"、"Google Cloud deprecation OR pricing change effective 2026-07"、"Google Cloud Next 2026 announcements"
- OCI: docs.oracle.com/iaas/releasenotes 直接取得、servicechanges.htm 直接取得、blogs.oracle.com/cloud-infrastructure 取得、"OCI new feature GA 2026-07-04"、"OCI preview launch July 2026"、"Oracle Cloud deprecation OR pricing change effective 2026-07"、"Oracle CloudWorld 2026 announcements"
- 横断: Publickey／ITmedia／ZDNet Japan 検索、英語圏メディア（TechCrunch/The Register/ZDNet）検索、二次集約サイト（azurecharts.com, statusgator.com 等）での日付裏取り、4 社フラッグシップイベントの開催有無確認

| クラウド | 収集件数 | 採用件数 | 除外件数 | 主な除外理由 | 使用した取得手段（成功/失敗種別） |
|---|---|---|---|---|---|
| AWS | 約11件 | 5件 | 6件 | 対象日外（2026-07-01/07-02 の UTC 表記分・AWS Summit DC 関連・RDS EOL は07-31効力）、確証度不足（StatusGator単独ソース） | RSS（成功）＋ JSON API（成功、二重照合）／ health.aws.amazon.com は 200 空応答（JSプレースホルダ）→ WebSearch + StatusGator へフォールバック |
| Azure | 約10件 | 0件 | 10件 | すべて対象期間外（07-01/07-02 発表分、07-06 効力発生予定分） | releasecommunications JSON API（成功）／ azure.microsoft.com/en-us/updates は 200 空応答「0 Updates found」（JSプレースホルダ）→ JSON API・azurecharts.com へフォールバック成功／ status history は成功しインシデントなしを確認 |
| GCP | 約10件 | 1件（+1件は確証度低で除外扱い） | 8～9件 | 対象日外の日付、または検索スニペットが誤り（例: PostgreSQL 18 GA は実際は2025-11-20） | release-notes 集約ページ・CDN 専用ページ直接取得（成功、二重照合）／ Apigee hybrid 専用ページは取得成功したが集約ページと内容不一致（要再検証）／ apigee/docs/release/notes は404→URL修正の上再取得 |
| OCI | 約7件 | 1件（二次報道経由） | 6件 | releasenotes/servicechanges上のエントリはすべて対象日より前（06-27～06-30）、EPM項目はOCIコア対象外 | releasenotes・servicechanges 直接取得（成功、200・対象日エントリなし）／ blogs.oracle.com は取得成功も投稿日が本文非表示のためソフト失敗 → InfoQ／Linuxiac の二次メディアで補完 |

### 取得失敗（403/404/タイムアウト/200空応答）で一次確認できなかった項目と再検証推奨
- AWS Health Dashboard（health.aws.amazon.com/health/status）: 200 空応答（JS描画）。個別インシデントの深掘りリンクも同様に空応答。→ 公式ダッシュボードへの直接アクセスでの再確認を推奨。
- Azure Updates ポータル（azure.microsoft.com/en-us/updates）: 200 だが「0 Updates found」のプレースホルダ。JSON API で代替済みのためレポートへの影響は限定的。
- azurespeed.com/Information/AzureUpdates: 404。代替なし（azurecharts.com で代替済み）。
- GCP: docs.cloud.google.com/apigee/docs/release/notes: 404（正しいURLは .../apigee/docs/hybrid/release-notes）。取得後、集約ページとの内容不一致が判明（Section 2 に「要再検証」として記載）。
- OCI: blogs.oracle.com/cloud-infrastructure は取得できたが投稿日がページ上で確認できず、対象日の投稿有無を断定できなかった（ソフト失敗）。
- ZDNet Japan: 検索で対象日の該当記事なし（0件、失敗というより該当なし）。

### イベント開催の有無と、開催時に参照した公式まとめ記事（未参照なら理由）
- AWS: 対象日にフラッグシップイベントは開催されていない。直近は AWS Summit Washington D.C.（2026-06-29～07-01、対象日の2～3日前に終了）だが、aws.amazon.com/blogs/aws 上に同イベントの公式「Top announcements」総括記事は本レポート作成時点で未掲載を確認（ブログトップに掲載なし）。AWS Summit New York（2026-06-17）の総括記事は確認済みだが対象日より前のため不採用。AWS Summit Japan（2026-06-25～26）の総括・分析記事がITmedia Enterprise から2026-07-03に掲載されていたが、新規技術発表を含まないため参考情報としてSection 5にのみ反映。
- Azure: Microsoft Build（2026-06-02～03）・Ignite（2026-11予定）とも対象日に近接せず、非開催。Book of News 等の総括参照は不要と判断。
- GCP: Google Cloud Next '26（2026-04-22～24、グローバル）は対象日の約10週間前に終了済み、公式総括記事の存在は確認したが対象日と無関係のため不採用。Google Cloud Next Tokyo '26（2026-07-30～31）は今後開催予定で対象日より先。
- OCI: Oracle CloudWorld/Oracle AI World（2026-10-25～28予定）は対象日から約3.7ヶ月先で非開催。

### STEP 2.5 突合結果（反映漏れの有無）
- AWS: RSS・JSON API 双方から得られた対象日（JST換算2026-07-03）該当5件はすべてSection 2に反映済み。反映漏れなし。
- Azure: JSON API 上、対象日該当のエントリは0件であることを確認済み。反映漏れなし。
- GCP: release-notes 集約ページ上の対象日該当2件（Cloud CDN GA・Apigee hybrid v1.15.5）はいずれも反映済み（後者は確証度低として明記）。反映漏れなし。
- OCI: releasenotes/servicechanges上に対象日該当エントリは0件であることを確認済み。横断調査で補足したInfoQ記事のみ反映。反映漏れなし。
- 4社ともフラッグシップイベントが対象日に非開催であることを能動的に確認済み（開催中の見落としなし）。

---

【注意事項】
本レポートは Web 検索・取得結果に基づき作成した速報であり、記載の料金・SLA・EOL 等の条件は契約形態や地域により異なる場合があります。特に確証度「中」「低」および「要再検証」と付記した項目は、必ず各社公式情報での一次確認を行った上でご判断ください。
