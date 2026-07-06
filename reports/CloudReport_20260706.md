# クラウド動向インテリジェンスレポート

- 対象日付: 2026-07-06（基準時刻: 2026-07-06 09:00 JST／情報収集対象: 2026-07-05 – 2026-07-06）
- 確定変数: TODAY = 2026-07-06 / YESTERDAY = 2026-07-05
- 対象クラウド: AWS / Microsoft Azure / Google Cloud / Oracle Cloud Infrastructure (OCI)
- 重要度凡例: 🔴 高 / 🟡 中 / 🟢 低
- 確証度凡例: 高=一次確認済 / 中=スニペット・二次媒体で裏取り / 低=二次媒体のみ・日付未確定
- 検証注記: AWS の公式ステータスページ（health.aws.amazon.com）および OCI のステータスページ（ocistatus.oraclecloud.com）はJavaScriptによる動的レンダリングのため、WebFetch では本文が空応答となり直接確認できなかった（200空応答）。Azure の techcommunity.microsoft.com はSSOログインへのリダイレクトにより本文取得に失敗した。AWS の `whats-new/2026/` 系URLは推測せず、RSS/JSON APIを正規ルートとして使用した。詳細はAppendix参照。

---

## Section 1: 本日のハイライト（重要度「高」）

対象期間（2026-07-05〜07-06）は週末＋米独立記念日振替明けの谷間期間にあたり、AWS・OCIからは「高」に該当する一次情報が確認できなかった。Azure・Google Cloudから合計2件を確認した。

### 🔴 [Azure] Azure Databricks Genie が従量課金（PAYGO）へ移行

**何が変わったか**: Azure Databricks の Genie Spaces／Genie Code／Genie One について、月間無料枠（150 DBU、約10.50 USD相当）を超える利用分が2026年7月6日より従量課金化される。予算上限・アラートは Unity AI Gateway 経由で設定可能。

**アーキテクトへの影響**: Genie を全社的に展開している組織では、7/6以降にコストが急増するリスクがある。FinOps観点での監視・予算アラート設定が必要。

**推奨アクション**: すぐやる — 既存Genie利用状況の棚卸しと、Unity AI Gatewayでの予算上限・アラート設定。

**確証度**: 高（Microsoft Learn公式ドキュメントで直接確認）。告知時期: 2026年6月頃（事前告知） / 効力発生日: 2026年7月6日。

**参照元**: 【Microsoft Learn（公式）】Manage budgets and cost controls for Genie - Azure Databricks：https://learn.microsoft.com/en-us/azure/databricks/genie/budgets

### 🔴 [Google Cloud] Chronicle SIEM（Google SecOps）で `siemAlertId` フィールドが内部予約化される破壊的変更

**何が変わったか**: Google Security Operations（Chronicle SIEM）において、`siemAlertId` フィールドが内部予約フィールドとして厳格化され、2026年7月5日以降はIngestion API・Webhook・各種コネクタ経由で送信されたカスタムデータ中の同名フィールドが自動的に上書きされる。

**アーキテクトへの影響**: 当該フィールドをカスタムデータ用途に流用しているSIEM連携基盤・ログパイプラインでは、7/5以降にデータが意図せず上書き・欠損する可能性がある。セキュリティ監視基盤の完全性に直結する破壊的変更。

**推奨アクション**: すぐやる — 自組織のSIEM連携でこのフィールド名を使用していないか確認し、使用している場合は別フィールド名へ移行。

**確証度**: 高（Google Cloud公式リリースノートで直接確認）。告知日: 2026年6月21日 / 効力発生日: 2026年7月5日。

**参照元**: 【Google Cloud公式ドキュメント】Google Security Operations release notes：https://docs.cloud.google.com/chronicle/docs/secops/release-notes

---

## Section 2: 新サービス・機能・アップデート一覧

| サービス・アップデート名 | 概要 | アーキテクトへの影響 | 確証度 | 参照元（メディア名/タイトル/URL） |
|---|---|---|---|---|
| [Azure] Databricks Genie PAYGO移行 | 無料枠超過分が2026-07-06より従量課金化 | コスト急増リスク、予算管理必須 | 高 | 【Microsoft Learn】Manage budgets and cost controls for Genie：https://learn.microsoft.com/en-us/azure/databricks/genie/budgets |
| [Google Cloud] Chronicle SIEM `siemAlertId` 予約化 | 2026-07-05よりカスタムデータが自動上書きされる破壊的変更 | SIEM連携基盤のデータ整合性に影響、移行必須 | 高 | 【Google Cloud公式】Google Security Operations release notes：https://docs.cloud.google.com/chronicle/docs/secops/release-notes |
| [Azure] Service Health アラートの自動ルーティング活用パターン公開 | 既存GA機能のAgentic Logic Apps（Agent Loop）でService Healthアラートを担当チームへ自動振り分けする手法を紹介する技術ブログ | インシデント対応自動化・オンコール負荷軽減の参考事例（新機能のGAではない） | 中 | 【Microsoft Community Hub】Automatically Route Azure Service Health Alerts to the Right Service Owners Using Agentic Logic Apps：https://techcommunity.microsoft.com/blog/integrationsonazureblog/automatically-route-azure-service-health-alerts-to-the-right-service-owners-usin/4531853 |
| [Azure] Entra ID SSPR 登録キャンペーン | 未登録認証方法を持つユーザーへの登録キャンペーン開始（本執行は2026-09-07）。開始日について情報源間に7/6と8/6の不一致あり | 認証方法未登録ユーザーの棚卸しが必要。9月の本執行に向けた早期対応推奨 | 中（日付に情報源間の矛盾あり・要再検証） | 【Microsoft Q&A（Microsoft社員回答）】SSPR upcoming Enforcement from July 6 2026：https://learn.microsoft.com/en-us/answers/questions/5921614/sspr-upcoming-enforcement-from-july-6-2026 ／【Message Center Archive】MC1325414：https://mc.merill.net/message/MC1325414 |
| [Google Cloud] Google SecOps SOAR Release 6.3.92 ロールアウト開始 | SOAR製品のバグ修正リリースが第一フェーズ地域から段階展開開始（2026-07-05） | 軽微。SOAR運用チームはロールアウト時期と修正内容を確認 | 高 | 【Google Cloud公式】Google Cloud release notes：https://docs.cloud.google.com/release-notes |
| [Google Cloud] API Horizon Munich（地域パートナーイベント）開催 | ミュンヘンでGoogle Cloud＋Cloudfresh共催のAPI/Agent/MCP関連イベントが2026-07-06に開催されたとみられる | 具体的な新製品発表内容は未確証。続報要確認 | 低（公式まとめ記事未確認） | 【参考】API Horizon 2025 Munich（前年版）：https://discuss.google.dev/t/api-horizon-2025-munich/190731 |

---

## Section 3: 料金変更

- **[Azure] Azure Databricks Genie PAYGO移行**（Section 1参照）: 月間無料枠（150 DBU）超過分が2026年7月6日より従量課金化。確証度: 高。参照元: 【Microsoft Learn】Manage budgets and cost controls for Genie：https://learn.microsoft.com/en-us/azure/databricks/genie/budgets
- AWS: EC2 Capacity Blocks for ML の価格改定（約20%値上げ、発表2026-06-26）が候補に挙がったが、適用開始日が資料により7/1または7/7と相違し対象日と厳密に一致しないため除外。要再検証。
- Google Cloud / OCI: 対象日に該当する料金変更は確認されず。該当なし。

## Section 4: 障害・インシデント

- AWS: 対象期間の公式インシデント記録なし。ただし health.aws.amazon.com はJS動的レンダリングのためWebFetchでは本文空応答となり直接確認できず（確証度: 中、代替情報源のStatusGator/IsDown.appも確度不足のため不採用）。
- Azure: azure.status.microsoft の履歴を確認したが、対象期間のPost Incident Reviewの掲載なし。該当なし（確証度: 高）。
- Google Cloud: status.cloud.google.com / summary を確認したが対象期間の障害記載なし。該当なし（確証度: 高）。
- OCI: ocistatus.oraclecloud.com はJS動的レンダリングのため本文空応答で直接確認できず。外部監視サービス（StatusGator）では稼働中と表示。該当なし（確証度: 中）。

## Section 5: 総括（アーキテクト視点）

対象期間（2026-07-05〜07-06、土日を含み米独立記念日振替の直後にあたる谷間期間）は、4クラウド全体でアップデートの絶対量が少なく、AWS・OCIについては公式一次ソース（RSS/JSON API、公式ブログ、リリースノート）を網羅的に確認したが、対象日に該当する新規発表は確認できなかった。大型カンファレンス（AWS Summit、Microsoft Build/Ignite、Google Cloud Next、Oracle CloudWorld/AI World）もこの期間には開催されておらず、イベント起因の見落としリスクは低いと判断できる。

一方で、Azure と Google Cloud からは実務上見過ごせない項目が見つかった。特にGoogle Cloud の Chronicle SIEM における `siemAlertId` フィールドの内部予約化は、セキュリティ監視基盤のデータ整合性に直接影響する破壊的変更であり、該当フィールドを利用している組織は速やかな移行対応が必要。またAzure Databricks Genie の従量課金移行は、生成AI関連機能の「無料枠→従量課金」への移行が今後も他サービスで続く可能性を示唆しており、FinOps観点での事前の予算ガードレール整備が重要になる。

Azure の Entra ID SSPR 登録キャンペーンについては開始日に情報源間で矛盾（7/6 vs 8/6）が残っているため、本レポートでは確定情報として扱わず「要再検証」とした。本執行日（9/7）自体は複数ソースで一致しており、認証方法の登録状況の棚卸しは開始日を待たずに着手することを推奨する。

推奨アクション（横断）:
1. すぐやる: Google Chronicle SIEM連携の `siemAlertId` 依存有無を確認し、必要なら移行。
2. すぐやる: Azure Databricks Genie 利用組織は予算アラートを設定。
3. 検討: Entra ID SSPR登録状況の棚卸し着手（本執行9/7に向けて）。
4. 様子見: AWS EC2 Capacity Blocks価格改定の適用日確定を待って影響評価。
5. 様子見: Google Cloud「API Horizon Munich」の続報（公式まとめ記事の有無）を確認。

---

## Appendix: 情報収集サマリ

### 実行クエリ一覧（網羅性確認用）

- **AWS**（計32件）: RSS feed（2回）、What's New JSON API（複数パラメータで3回）、health.aws.amazon.com系（4URL）、aws.amazon.com/blogs/aws、whats-new/2026/（404）、whats-new/（空応答）、publickey1.jp、statusgator.com、aboutamazon.com、WebSearch多数（イベント確認・料金・廃止予告・日本語メディア等）
- **Azure**（計36件）: releasecommunications JSON API（2回）、azure.status.microsoft履歴、azure.microsoft.com/blog、azure.microsoft.com/updates（空応答）、techcommunity.microsoft.com（SSOリダイレクト失敗）、azurecharts.com（2回）、learn.microsoft.com各種、mc.merill.net、WebSearch多数
- **Google Cloud**（計31件）: docs.cloud.google.com/release-notes（2回）、status.cloud.google.com（2種）、cloud.google.com/blog（空応答→フォールバック成功）、サービス別リリースノート6種（Chronicle/BigQuery/Compute/VertexAI/GKE/Run）、publickey1.jp、WebSearch多数（イベント確認・料金・日本語メディア等）
- **OCI**（計27件）: docs.oracle.com/releasenotes（2回）、servicechanges.htm、blogs.oracle.com/cloud-infrastructure（複数記事）、ocistatus.oraclecloud.com系（3URL、いずれも空応答/404）、publickey1.jp、WebSearch多数

| クラウド | 収集件数 | 採用件数 | 除外件数 | 主な除外理由 | 使用した取得手段（成功/失敗種別） |
|---|---|---|---|---|---|
| AWS | 候補調査 約12件 | 0件 | 約12件 | 全候補が2026-06-26〜07-02公開で対象日（07-05/06）と不一致。谷間期間 | RSS: 成功（該当なし）／JSON API: 成功（該当なし、代替パラメータは空応答）／health.aws.amazon.com: 失敗（200空応答・JS SPA）／whats-new/2026/: 失敗（404、URL推測せずRSS/JSONへフォールバック済）／公式ブログ: 成功（該当なし） |
| Azure | 候補調査 約13件 | 3件 | 約10件 | 大半が07-01〜07-02公開、または6月Build発表で対象日外 | JSON API: 成功（該当なし、azurecharts.comへフォールバックし該当1件検出）／status history: 成功（該当なし）／公式ブログ: 成功（該当なし）／updates: 失敗（200空応答「0 Updates found」）／techcommunity: 失敗（SSOリダイレクト） |
| Google Cloud | 候補調査 約15件 | 3件（うち2件確証度高） | 約12件 | 大半が06-26〜07-02公開、またはイベント日程が対象日と不一致 | release-notes: 成功（限定的）／status: 成功（該当なし）／公式ブログトップ: 失敗（空応答）→topics/whats-newページで成功／サービス別release-notes: 成功（Chronicle等で該当1件検出） |
| OCI | 候補調査 約10件 | 0件 | 約10件 | 全候補が06-17〜07-03公開、直近リリースノート自体が06-30で停止 | release-notes: 成功（該当なし、最新06-30）／servicechanges: 成功（該当なし）／公式ブログ: 成功（該当なし）／ocistatus.oraclecloud.com: 失敗（200空応答・JS動的レンダリング）／incidents.json: 失敗（404、推測エンドポイント） |

### 取得失敗（403/404/タイムアウト/200空応答）で一次確認できなかった項目と再検証推奨

- **AWS** health.aws.amazon.com（および関連URL4件）: 200空応答（JS SPA、要ログイン）。障害情報の直接確認不可。再検証推奨: 認証済みセッションまたはAWS Personal Health Dashboard APIでの確認。
- **AWS** `whats-new/2026/`: 404（正規のRSS/JSON APIへフォールバック済、実害なし）。
- **AWS** JSON API 代替パラメータ版: 200空応答（items:[]、パラメータ起因の可能性、主系統は正常取得済のため実害なし）。
- **Azure** techcommunity.microsoft.com: SSOログインへのリダイレクトにより本文取得失敗。Service Health自動ルーティング記事はazurecharts.com経由のメタデータのみで確認（確証度: 中）。再検証推奨。
- **Azure** azure.microsoft.com/en-us/updates: 200空応答（フィルタ起因で「0 Updates found」）。他ソースで代替確認済み。
- **Azure** Entra ID SSPR登録キャンペーン開始日（7/6 vs 8/6の矛盾）: 要再検証。
- **Google Cloud** cloud.google.com/blog トップページ: 実質空応答（日付情報欠落）。topics/whats-newページで代替確認済み。
- **Google Cloud** 「API Horizon Munich」の公式まとめ記事: 未発見（低確証度のまま）。再検証推奨。
- **OCI** ocistatus.oraclecloud.com（本体・履歴）: 200空応答（JS動的レンダリング）。障害有無は外部監視サービス（StatusGator）のみでの間接確認（確証度: 中）。再検証推奨: 認証不要の公式APIエンドポイントの有無を再調査。
- **OCI** incidents.json（推測エンドポイント）: 404。

### イベント開催の有無と参照したまとめ記事

対象日（2026-07-05/07-06）に4クラウドいずれも大型フラッグシップイベント（AWS Summit / re:Invent、Microsoft Build / Ignite、Google Cloud Next、Oracle CloudWorld / AI World）の開催中・直後という事実は確認されなかった。各社の直近イベントは以下の通りで、いずれも対象日より前または後：
- AWS Summit Washington D.C.: 2026-06-30〜07-01開催（対象日の4〜6日前）。念のため発表内容を確認したが、対象日に該当する新規発表はなし。
- Microsoft Build 2026: 2026-06-02〜05開催。Microsoft Ignite 2026は2026-11-17〜20予定。
- Google Cloud Next '26: 2026-04-22〜24開催。日本版Next Tokyo 2026は2026-07-30〜31開催予定（対象日より後）。
- Oracle CloudWorld改めOracle AI World: 2026-10-25〜28予定。

唯一、Google Cloudの地域パートナーイベント「API Horizon Munich」が2026-07-06開催と確認されたが、公式まとめ記事は未発見のため低確証度でSection 2に記載するに留めた。以上より「反映漏れなし」と判定する（フラッグシップイベントの見落としは確認されなかった）。

### STEP 2.5 突合結果

- AWS: RSS/JSON APIから取得した対象日該当エントリは0件。Section 1-4への反映漏れなし（該当なし自体が結論）。
- Azure: JSON APIには対象日該当エントリなしだったが、azurecharts.comのフォールバックで3件検出し、全てSection 2に反映済み。反映漏れなし。
- Google Cloud: release-notesおよびサービス別release-notesから対象日該当エントリ3件を検出し、全てSection 1/2に反映済み。反映漏れなし。
- OCI: release-notes/servicechanges/公式ブログいずれも対象日該当エントリ0件。反映漏れなし（該当なし自体が結論）。

---

【注意事項】
本レポートはWeb検索・取得結果に基づくものであり、記載の料金・SLA・EOL（サポート終了）等の条件は契約内容やアカウント種別により異なる場合があります。特にAzure Entra ID SSPR開始日およびAWS EC2 Capacity Blocks価格改定の適用日は情報源間に相違があるため、実施判断前に必ず公式ドキュメントで最新情報をご確認ください。
