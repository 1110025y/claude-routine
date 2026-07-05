# クラウド動向インテリジェンスレポート

- 対象日付: 2026-07-05（基準時刻 JST 09:03 / 情報収集対象: 2026-07-04 – 2026-07-05）
- 確定変数: TODAY = 2026-07-05 / YESTERDAY = 2026-07-04（Asia/Tokyo, UTC+9 で確定。米国系ソースは US/UTC 表記のため、日付跨ぎは各項目に注記）
- 対象クラウド: AWS / Microsoft Azure / Google Cloud / Oracle Cloud Infrastructure (OCI)
- 重要度凡例: 🔴 高 / 🟡 中 / 🟢 低
- 確証度凡例: 高=一次確認済 / 中=スニペット・二次媒体で裏取り / 低=二次媒体のみ・日付未確定
- 検証注記: 以下のエンドポイントで JS レンダリング型 SPA による「200 応答だが本文空（プレースホルダのみ）」を検出し、RSS/JSON・WebSearch・二次メディアへフォールバックした。
  - AWS Health Dashboard（`health.aws.amazon.com/health/status`）: 200 空応答（"Loading" のみ）→ StatusGator 等の二次集約へフォールバック（確証度: 低）
  - OCI Status（`ocistatus.oraclecloud.com/` および `/history`）: 200 空応答（JS シェル）→ StatusGator へフォールバック（確証度: 低）
  - Azure Updates 個別パーマリンク（`azure.microsoft.com/en-us/updates/?id=...`）: 200 だが「0 Updates found」の JS シェル → JSON API（`microsoft.com/releasecommunications/api/v2/azure`）の値をそのまま採用（こちらは構造化データで直接取得成功）
  - GCP Blog RSS（`cloud.google.com/blog/rss/`）: フィード自体が存在せず SPA シェルを返却 → 個別記事ページを直接 WebFetch して発行日を確認
  - 403 は今回発生せず、404・200 空応答が主な失敗種別だった。

---

## Section 1: 本日のハイライト（重要度「高」）

### 🔴 [Google Cloud] Vertex AI Model Garden の Anthropic Claude 3.5 Haiku が本日シャットダウン

**何が変わったか**: Vertex AI Model Garden 上の Claude 3.5 Haiku モデルが、2026-07-05（本日）付けでシャットダウン（提供終了）となった。2026-01-05 に非推奨（deprecation）が告知されており、6 か月の移行期間を経て本日が実際の提供終了日にあたる。

**アーキテクトへの影響**: このモデル ID を Vertex AI 経由で直接呼び出しているワークロード（推論エンドポイント、エージェント、バッチジョブ等）は本日以降 API 呼び出しが失敗し得る。コスト面・性能面で後継モデル（Claude Haiku 4.5 等）への切替が必須。

**推奨アクション**: **すぐやる** — 本日中に呼び出しコード・IaC（Terraform 等）内のモデル ID 参照を grep し、Claude 3.5 Haiku 指定箇所を後継モデルへ切替。フォールバック/リトライ設定がある場合はアラートの誤検知にも注意。

**確証度**: 中（一次ソース `docs.cloud.google.com/vertex-ai/docs/release-notes` を直接 WebFetch し記載内容を確認。ただし本日時点で改めて障害が起きているかまでは未確認）。告知日: 2026-01-05／効力発生日（シャットダウン日）: **2026-07-05**（本日）。

**参照元**: 【Google Cloud 公式】Vertex AI Release Notes（Claude 3.5 Haiku deprecation/shutdown 記載）：https://docs.cloud.google.com/vertex-ai/docs/release-notes

---

### 🔴 [Google Cloud] Chronicle（Google SecOps）で `siemAlertId` フィールドの予約強制が本日から発効

**何が変わったか**: 2026-06-21 に告知されていた破壊的変更が本日 2026-07-05 付けで発効。Chronicle の Ingestion API／Webhook／コネクタ経由で送信されるイベントのうち、`siemAlertId` フィールドは内製 SIEM アラート ID 専用の予約フィールドとなり、顧客独自の値を入れていた場合は本日以降サイレントに上書きされる。

**アーキテクトへの影響**: SIEM 連携パイプライン（SOAR、カスタムアラート相関、外部チケット連携など）で当該フィールドを転用していた場合、本日からデータが意図せず上書きされ、検知・監査ログの整合性に影響し得る。セキュリティ運用に関わるため優先度は高い。

**推奨アクション**: **すぐやる** — Ingestion パイプラインの送信ペイロードで `siemAlertId` を独自用途に使っていないか即時確認し、使用している場合は本日中に別フィールド名へ移行。

**確証度**: 中（一次ソース `docs.cloud.google.com/chronicle/docs/secops/release-notes` を直接 WebFetch し内容確認。告知日: 2026-06-21／効力発生日: **2026-07-05**（本日）。日本語メディアでの後追い報道は未確認）。

**参照元**: 【Google Cloud 公式】Chronicle (Google Security Operations) Release Notes：https://docs.cloud.google.com/chronicle/docs/secops/release-notes

---

**AWS / Microsoft Azure / OCI**: 2026-07-04・2026-07-05 付けで重要度「高」に該当するアーキテクト影響アップデートは、一次ソース（What's New RSS/JSON、Azure Updates API、OCI Release Notes 等）を直接確認した範囲では **該当アップデートなし**。詳細は Section 2〜4 および Appendix を参照。

---

## Section 2: 新サービス・機能・アップデート一覧

| サービス・アップデート名 | 概要 | アーキテクトへの影響 | 確証度 | 参照元（メディア名/タイトル/URL） |
|---|---|---|---|---|
| [GCP] Vertex AI Claude 3.5 Haiku シャットダウン | Model Garden 提供の Claude 3.5 Haiku が本日提供終了（告知2026-01-05／発効2026-07-05） | 呼び出しコードの移行必須。放置するとAPI呼び出し失敗 | 中 | 【Google Cloud 公式】Vertex AI Release Notes：https://docs.cloud.google.com/vertex-ai/docs/release-notes |
| [GCP] Chronicle `siemAlertId` 予約強制 | SIEM Ingestion 経路で当該フィールドが内部専用化（告知2026-06-21／発効2026-07-05） | カスタムフィールド利用中のパイプラインはデータ上書きリスク | 中 | 【Google Cloud 公式】Chronicle Release Notes：https://docs.cloud.google.com/chronicle/docs/secops/release-notes |
| [AWS] 該当アップデートなし | What's New RSS/JSON の最新エントリは 2026-07-02 21:49 GMT が上限で、07-04/07-05 付けの新規項目なし | ― | 高（一次ソース2系統で相互確認、いずれも07-02止まり） | ― |
| [Azure] 該当アップデートなし | Azure Updates JSON API（modified desc）の最新エントリは 2026-07-01/07-02 が上限で、07-04/07-05 付けの新規項目なし | ― | 高（一次ソース直接取得、構造化データで確認） | ― |
| [OCI] 該当アップデートなし | Release Notes / Service Changes の最新エントリは 2026-06-30 が上限。07-04（土・米独立記念日）/07-05（日）は非営業日で発表自体が少ない時期 | ― | 高（一次ソース直接取得で確認） | ― |

---

## Section 3: 料金変更

- **該当なし。** AWS・Azure・GCP・OCI いずれも 2026-07-04/07-05 付けで新規告知された料金変更は確認されなかった。
  - 参考（対象日外のため不採用）: Azure Storage 128 KiB 最小課金オブジェクトサイズ（新規アカウント適用開始 2026-07-01、既存アカウントは 2027-07-01）、GCP CDN/Interconnect/Peering 料金改定（発効 2026-05-01）は、いずれも告知・発効日とも対象日より前のため除外。
- 確証度: 高（AWS/Azure/GCP/OCI とも一次ソースの WebSearch・release notes で対象日内の新規料金項目なしを確認）

---

## Section 4: 障害・インシデント

- **公式一次ソースで確認された障害: 該当なし。** ただし AWS Health Dashboard・OCI Status ページはいずれも JavaScript レンダリングの SPA で WebFetch が本文を取得できず（200 空応答）、「障害なし」を一次ソースで確定できていない点に注意（**要再検証**）。
- 【AWS・確証度: 低・要再検証】二次集約サービス StatusGator によると、2026-07-01・07-03・07-05 に短時間（数分〜約20時間）の "Increased Error Rates" / "Warning" 表示があり、us-east-1 の Bedrock 503 エラーおよび IAM コンソール読み込み遅延の可能性が言及されている。AWS 公式ステータスページで裏取りできておらず未確認。参照元: 【StatusGator】Amazon Web Services status：https://statusgator.com/services/amazon-web-services
- 【OCI・確証度: 低・要再検証】StatusGator 上でユーザー投稿ベースの単発報告として、Ashburn リージョンの OKE（Kubernetes API）に関する問題が示唆されているが、単一の未検証ソースであり公式ステータスページでは確認できず。参照元: 【StatusGator】Oracle Cloud Infrastructure status：https://statusgator.com（個別サービスページ、Ashburn OKE言及の投稿）
- Azure: 障害インシデント一覧（history）を直接取得し、対象日に該当する新規インシデントは確認されなかった（確証度: 高）。

---

## Section 5: 総括（アーキテクト視点）

- 2026-07-04（米国独立記念日・土曜）〜07-05（日曜）という米国発クラウドベンダーにとっての非営業日が重なったことで、AWS・Azure・OCI の公式 What's New / リリースノートは軒並み更新が止まっており（AWS: 07-02 止まり、Azure: 07-01/02 止まり、OCI: 06-30 止まり）、これは取得失敗ではなく実際に発表が少ない時期であることを複数の一次ソース（RSS・JSON API・Release Notes）で相互確認できた。
- 一方 Google Cloud は「効力発生日ベース」で 2 件の重要な変更が本日ちょうど発効しており、いずれも事前告知（Chronicle: 2026-06-21、Vertex AI Claude 3.5 Haiku: 2026-01-05）から数週間〜半年の移行期間を経た「本番影響が今日から出る」タイプの変更である。アーキテクトは「発表日」だけでなく「効力発生日」ベースでの棚卸し（非推奨モデル一覧、破壊的変更の適用スケジュール）を定期的に回す運用が有効。
- 障害面では、AWS/OCI の公式ステータスページが JS 描画のため機械的な監視・取得が困難であることが判明した。継続運用では、公式ステータスの RSS/Atom フィードやステータス API（存在する場合）、あるいは自組織のヘルスチェック・CloudWatch/Monitoring アラームを一次情報源として併用し、二次集約サービス（StatusGator 等）はあくまで補助的なシグナルとして扱うべき。
- フラッグシップイベント（AWS Summit DC: 6/30-7/1、Microsoft Build: 6/2-3、Google Cloud Next: 4/22-24、Oracle CloudWorld/AI World: 10/25-29）はいずれも対象日と重ならず、イベント発表の反映漏れリスクは低いと判断した。
- 推奨アクション: (1) Vertex AI で Claude 3.5 Haiku を利用しているワークロードの即時棚卸しと切替、(2) Chronicle 連携パイプラインでの `siemAlertId` 使用状況の確認、(3) AWS Bedrock（us-east-1）利用者は StatusGator の未確認レポートを踏まえ、直近数日のエラー率メトリクスを自組織側で再確認しておくことを推奨。

---

## Appendix: 情報収集サマリ

### 実行クエリ一覧（網羅性確認用）

- AWS: What's New RSS feed 取得 / What's New JSON API 取得 / AWS Blog 取得 / AWS Health Status 取得（失敗） / WebSearch「AWS new feature GA July 2026」「AWS deprecation end of support 2026」「AWS pricing change 2026」「AWS outage incident July 2026」「Publickey AWS」「ITmedia AWS」「AWS Summit 2026 July」
- Azure: Azure Updates JSON API 取得 / Azure Status History 取得 / Azure Blog 取得 / 個別 Updates パーマリンク検証（JSシェル） / WebSearch「Azure new feature GA July 2026」「Azure retirement deprecation 2026」「Azure pricing change 2026」「Azure outage incident July 2026」「Publickey Azure」「ITmedia Azure」「Microsoft Build 2026 dates」「Microsoft Ignite 2026 dates」
- GCP: Release Notes 取得 / status.cloud.google.com + incidents.json 取得 / Blog 一覧・個別記事6本取得 / Chronicle Release Notes 取得 / Vertex AI Release Notes 取得 / Cloud Run・Compute Engine・BigQuery 個別 Release Notes 取得 / WebSearch「site:cloud.google.com release-notes July 2026」「Google Cloud Next 2026 dates」「Google Cloud new feature GA July 2026」「Google Cloud deprecation end of support 2026」「Google Cloud pricing change 2026」「Google Cloud outage incident July 2026」「Publickey Google Cloud」「ITmedia Google Cloud」
- OCI: Release Notes 取得 / Service Changes 取得 / Blog 取得 / OCI Status 取得（失敗） / 個別変更ページ検証（複数、日付の裏取りで誤検知を排除） / WebSearch「Oracle CloudWorld 2026 dates」「OCI outage incident July 2026」「OCI new feature GA July 2026」「OCI deprecation end of support 2026」「Oracle Cloud pricing change 2026」「Publickey Oracle Cloud」「ITmedia Oracle Cloud」

### 収集・採用状況

| クラウド | 収集件数 | 採用件数 | 除外件数 | 主な除外理由 | 使用した取得手段（成功/失敗種別） |
|---|---|---|---|---|---|
| AWS | 約10件（RSS30件中の直近候補＋Blog＋Summit＋StatusGator3件＋WebSearch各種） | 3件（Section4に低確証度で記載） | 約7件 | 発表日が2026-07-02以前で対象日外 | RSS(成功200)・JSON API(成功200)・Blog(成功200)・Health Status(失敗:200空応答/JSシェル)→StatusGator(二次) |
| Azure | 約9件（Updates API近傍6件＋料金2件＋ステータス1件） | 0件 | 9件 | 発表・更新日が2026-07-01/07-02以前で対象日外、または既存の効力発生日が対象日より前 | Updates JSON API(成功200)・Status History(成功200)・Blog(成功200)・個別パーマリンク(失敗:200空応答/JSシェル) |
| GCP | 約10件（Release Notes近傍・Blog記事6本・Chronicle・Vertex AI等） | 2件（Section1/2に高確証で記載） | 8件 | 発表日が対象日外（06-22〜07-03、または4月のNextイベント関連） | Release Notes(成功・非空)・incidents.json(成功200・直接JSON)・Blog個別記事(成功200)・Blog RSS(失敗:フィード不在/SPAシェル)→個別記事取得で代替 |
| OCI | 約7件（WebSearchで候補化されたGA/非推奨/料金項目＋StatusGator1件） | 0件 | 7件 | WebSearch候補を個別ページで裏取りした結果、実際の日付は2024年〜2026年1月/6月であり対象日外と判明（誤検知を一次ソースで排除） | Release Notes(成功200)・Service Changes(成功200)・Blog(成功200)・OCI Status(失敗:200空応答/JSシェル)→StatusGator(二次) |

### 取得失敗（403/404/タイムアウト/200空応答）で一次確認できなかった項目と再検証推奨

- AWS Health Dashboard: 200 空応答（JS SPA）。障害有無の一次確認不可 → **要再検証**（人間によるブラウザ確認、またはAWS Personal Health Dashboard API利用を推奨）。
- OCI Status ページ（`/` および `/history`）: 200 空応答（JS SPA）。障害有無の一次確認不可 → **要再検証**。
- Azure 個別 Updates パーマリンク: 200 だが「0 Updates found」の JS シェル。ただし JSON API 側で同一データを構造化取得済みのため実害は小さい（**確証度: 中**扱いで対応済み）。
- GCP Blog RSS: フィード自体が存在せず、個別記事の直接 WebFetch で代替済み（実害なし）。
- 403 によるブロックは今回の調査では一件も発生しなかった。

### イベント開催の有無と参照した公式まとめ記事

- AWS Summit Washington D.C. 2026: 2026-06-30〜07-01 開催、対象日（07-04/07-05）とは重ならず。AWS Blog（`aws.amazon.com/blogs/aws/`）を確認したが対象日範囲に「Top announcements」等のまとめ記事は無し（該当なしのため未参照ではなく「確認済み・該当記事なし」）。
- Microsoft Build 2026: 2026-06-02〜03 開催、対象日と重ならず。Ignite 2026 は 2026-11-17〜20 で大きく先。いずれもRecap記事の参照は不要と判断。
- Google Cloud Next 2026: 2026-04-22〜24 開催、対象日と重ならず。参考として Next 2026 recap 記事の存在は確認したが、日付が対象日外のため Section 1-2 には不採用。
- Oracle CloudWorld（Oracle AI World）2026: 2026-10-25〜29 開催予定、対象日から大きく先。

### STEP 2.5 突合結果（反映漏れの有無）

- AWS: RSS フィード（30件）と JSON API の両方を対象日で突合した結果、一致して 07-04/07-05 付けエントリは0件。反映漏れなし。
- Azure: Updates JSON API（24件超）を modified 降順で全件確認し、対象日エントリなしを確認。反映漏れなし。
- GCP: Release Notes 一覧に加え、Chronicle・Vertex AI・Cloud Run・Compute Engine・BigQuery の製品別 Release Notes を個別に突合。対象日ちょうど発効の2件（Chronicle, Vertex AI）を Section 1-2 に反映済み。反映漏れなし。
- OCI: Release Notes・Service Changes の両方を全件確認し対象日エントリなしを確認。WebSearch で浮上した候補も個別ページで裏取りし誤検知と判明。反映漏れなし。

---

## 【注意事項】

本レポートは Web 検索・取得結果に基づく速報であり、内容の完全性・正確性を保証するものではありません。特に料金・SLA・EOL（提供終了）条件は契約内容やリージョンにより異なる場合があるため、実際の意思決定前に必ず各社公式ドキュメントおよび契約条件をご確認ください。
