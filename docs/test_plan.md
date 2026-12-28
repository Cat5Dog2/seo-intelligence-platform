# テスト計画書

**ラッコキーワードAPIを中核にしたSEOインテリジェンス基盤**

_SEO Intelligence Platform / SEOインテリジェンス基盤_

| 項目 | 内容 |
| --- | --- |
| 文書ID | TEST-RKSEO-001 |
| 作成日 | 2026-05-30 |
| 対象 | API / Blazor UI / Worker / DB / 外部API連携 / 運用機能 |
| 関連文書 | requirements.md / basic_design.md / api_design.md / db_design.md / screen_design.md / job_design.md / docker_deployment.md |

## 改訂履歴

| 版 | 日付 | 内容 | 作成/更新 |
| --- | --- | --- | --- |
| 1.0 | 2026-05-30 | 初版作成。テストレベル、MVP受入、障害系、契約テスト、実行方針を定義。 | ChatGPT |
| 1.1 | 2026-05-31 | CI雛形、ローカル依存サービス、migration dry-run、smoke testの実行方針を追記。 | Codex |
| 1.2 | 2026-06-02 | MVP運用メトリクスと包括Runbookスモークの実行手順を追記。 | Codex |
| 1.3 | 2026-07-11 | Compose構文、application image build、Migration、Volume永続化の確認方針を追記。 | Codex |
| 1.4 | 2026-07-12 | レビュー反映。Compose overlay構成と`scripts/container-smoke.sh`による共通コンテナスモークへ更新。 | Claude |
| 1.5 | 2026-09-08 | 実Redisに対する文字列操作と分散ロックの統合テストを追加。 | Codex |

## 1. 目的

本書は、要件定義書の受入基準を満たすためのテスト方針、対象、優先度、テストデータ、外部APIモック、実行タイミングを定義する。

## 2. テスト方針

| 方針 | 内容 |
| --- | --- |
| MVP優先 | Phase 1の機能、API、DB、ジョブ、監査、運用を最初の自動テスト対象にする。 |
| 外部APIはモック中心 | 通常CIではラッコAPIを直接呼ばず、OpenAPI仕様に基づくモック/契約テストを使う。 |
| 障害系を早期実装 | 429/402/403/500/503、APIキー無効、ジョブ再実行をMVPで確認する。 |
| スコープ混在防止 | `projectId`の不一致、別プロジェクトデータ混在を統合テストで確認する。 |
| 監査必須 | APIキー、外部API、CSV/レポート、AI、共有URL、ジョブ操作は監査ログを検証する。 |

## 3. テストレベル

| レベル | 対象 | 主な確認 |
| --- | --- | --- |
| Unit | Domain/Application | スコアリング、入力検証、DTOマッピング、状態遷移。 |
| Integration | API/DB/Worker/Redis | CRUD、ジョブ登録、DB保存、スコープ検証、監査ログ。 |
| Contract | ラッコAPIクライアント | OpenAPI由来DTO、必須項目、エラー形式、レスポンス変換。 |
| UI Component | Blazorコンポーネント | 入力、バリデーション、空状態、ジョブ進捗表示。 |
| E2E | 主要業務フロー | キーワード探索、一括調査、CSV出力、管理操作。 |
| Load | 大量データ/ジョブ | 50,000語、順位URL50件、キュー滞留、P95。 |
| Security | 秘密情報/スコープ | APIキー非表示、CSRF、プロジェクト分離。 |
| Container | Web/API/Worker/Migration | multi-stage build、非root実行、内部DNS、Migration、Volume共有/永続化。 |
| Operational | 障害/復旧 | 再試行、通知、バックアップ復元、API仕様変更検知。 |

## 4. 受入基準トレース

| AC | 対象 | テスト種別 | 確認内容 |
| --- | --- | --- | --- |
| AC-001 | 主要API連携 | Contract/Integration | Phase 1で使用するラッコAPIの正常系と主要エラー系。 |
| AC-002 | キーワード探索 | E2E/Integration | 1シードから候補語統合、保存、フィルタ。 |
| AC-003 | 一括調査 | E2E/Integration | 1,000語以上のジョブ登録、完了監視、結果保存。 |
| AC-004 | 競合分析 | E2E/Integration | 競合抽出、獲得語/ページ、ギャップ表示。 |
| AC-005 | コンテンツ分析 | E2E/Integration | 集客コンテンツ、見出し、共起語、ブリーフ生成。 |
| AC-006 | 順位監視 | E2E/Integration | 順位チェック、順位分布、`alert_events`発火履歴、通知連携を確認。 |
| AC-007 | レポート | E2E/Integration | PDF/Excel生成、ダウンロード、共有URL、期限切れ/失効制御。 |
| AC-008 | スコープ | Integration/Security | 別projectIdのデータを混在表示しない。 |
| AC-009 | 運用 | Operational | 429/402/403/500/503の分岐、通知、監査。 |
| AC-010 | 管理系CRUD | Integration/UI | ワークスペース、プロジェクト、サイト、API認証情報、通知設定。 |
| AC-011 | ソフト削除 | Integration | DELETEが物理削除せずstatus更新する。 |
| AC-012 | Discord Webhook | Integration/Operational | Phase 1通知と送信元ジョブ/リソース、送信履歴、再送状態。 |
| AC-013 | CSVエクスポート | Integration/E2E | CSV出力、状態取得、ダウンロード、audit_logs記録。 |
| AC-014 | 監査ログ | Integration/UI | APIキー操作、外部API、CSV、ジョブ操作の検索/参照。 |
| AC-015 | AI支援 | E2E/Integration | prompt/response/reference/token_usage保存とレビュー状態。 |
| AC-016 | CSV/Excelインポート | E2E/Integration | 検証付き取込、エラー一覧、取込履歴。 |
| AC-017 | レポート監査 | Integration/Security | レポート形式、file_uri、共有URL発行/失効/ダウンロード監査。 |
| AC-018 | カニバリ検出 | E2E/Integration | 複数URL候補、根拠データ、推奨対応。 |
| AC-019 | 設計整合性 | Review | Phase 1 API/DB/ジョブ/監査の対応関係確認。 |
| AC-020 | 外部連携スタブ | Integration/Security | コネクタ設定、Secret非返却、接続テスト履歴。 |

## 5. MVP主要テストケース

| ID | シナリオ | 期待結果 |
| --- | --- | --- |
| T-MVP-001 | プロジェクト作成後に一覧取得 | activeプロジェクトが表示される。 |
| T-MVP-002 | プロジェクトDELETE | `status=archived`になり既定一覧から消える。 |
| T-MVP-003 | サイト作成/アーカイブ/復元 | `sites.status`が仕様通り変わる。 |
| T-MVP-004 | APIキー登録 | DBに`key_ref`のみ保存され、キー値はレスポンスに出ない。 |
| T-MVP-005 | クレジット消費監査 | `external_api_calls.consumed_credit`が全体/プロジェクト/APIキー/ジョブ別に集計できる。 |
| T-MVP-006 | Discord通知設定テスト | `notification_deliveries`に履歴が残る。 |
| T-MVP-007 | キーワード探索同期条件 | 軽量条件では200、重い条件では202とjobId/statusUrlを返す。 |
| T-MVP-008 | キーワード探索保存 | `keywords`に正規化、各結果テーブルに保存される。 |
| T-MVP-008a | 同じシードキーワードの探索の並行実行 | 待機中の探索が同じシードキーワードで複数あっても、各ジョブが自分の質問を取得し、`questions.seed_id`に自分のシードを保存する。 |
| T-MVP-009 | 一括検索ボリューム登録 | `jobs`と`search_volume_jobs`が作成される。 |
| T-MVP-010 | 外部requestId保存 | `job_external_requests.external_request_id`が保存される。 |
| T-MVP-011 | 結果取得 | `search_volume_results`、`keyword_metrics`、`keyword_monthly_volumes`、`project_keyword_scores`が更新される。 |
| T-MVP-012 | CSV出力 | `data_exports`とStorageファイル、`audit_logs`が作成される。 |
| T-MVP-012a | 候補語CSVの探索指定 | `filter.jobId`（非同期）または`filter.seedId`（同期）指定時は、画面に表示中の候補（探索時の絞り込み・並び順・件数上限を適用し、エンジン別の行をまとめた保存済み結果）と同じ行を出力する。保存済み結果の無い探索（旧データ・実行中）は、そのシードに保存したサジェスト・関連語・質問を出力し、同じシードキーワードの探索が重なっても質問を取り違えない。`seed_id`の無い既存の質問はジョブの実行期間で帰属させる。別プロジェクト・別種別・存在しない探索は404、形式不正と両方指定は400で、いずれもエクスポートを登録しない。未指定・`null`は従来どおり全探索を出力する。 |
| T-MVP-013 | CSV入力 | ブラウザ内でCSVをパースし、APIへは`keywords` JSON配列だけが送信される。 |
| T-MVP-014 | Idempotency-Key重複登録 | 同一スコープ・同一request hashでは既存ジョブが返り、二重登録されない。 |
| T-MVP-015 | waiting_externalジョブのキャンセル | ポーリング/結果取込が停止し、後続結果が業務テーブルへ保存されない。 |
| T-MVP-016 | 429モック | failed_retryableで再キューされる。 |
| T-MVP-017 | 402モック | failed_fatal、Discord通知、監査ログ記録の扱いになる。 |
| T-MVP-018 | 403モック | failed_fatal、APIキー/権限/契約スコープ確認誘導、Discord通知、監査ログ記録の扱いになる。 |
| T-MVP-019 | 500/503モック | 最大リトライまではfailed_retryableで再キューされ、上限超過時は失敗ジョブとして保持され通知される。 |
| T-MVP-020 | 別プロジェクト参照 | 404または403で拒否される。 |
| T-MVP-021 | 運用メトリクス | `job_success_rate`、`job_queue_depth`、`job_duration_p95`、外部API402/429/クレジット、通知失敗、再試行回数のinstrument名が公開される。 |
| T-MVP-022 | Runbookスモーク | `/healthz`、`/readyz`、プロジェクト一覧、監査ログ検索、マスタ同期ジョブ登録、CSV出力ジョブ登録が成功する。Discordテスト通知はチャンネルID指定時に実行する。 |

## 6. 外部APIモック

| 対象 | モック内容 |
| --- | --- |
| suggest/related/other/question/ranking | 正常レスポンス、空データ、エラー配列あり、429、500、503。 |
| search-volume register | requestId返却、402、403、400。 |
| search-volume status | 未完了、完了、外部失敗。 |
| search-volume results | 1,000件以上、monthlySearchVolumeあり、limit境界。 |
| locations/languages | 正常、空、仕様変更で項目追加。 |
| Discord Webhook | 204成功、429、5xx、タイムアウト。 |

## 7. テストデータ

| データ | 内容 |
| --- | --- |
| workspace | 既定ワークスペース1件。 |
| projects | active 2件、archived 1件。 |
| sites | 自社サイト、競合候補、無効URL候補。 |
| keywords | 日本語、英語、前後空白、表記ゆれ、重複。 |
| search volume | 1件、1,000件、50,000件、重複混在。 |
| external responses | consumedCreditあり、errorsあり、requestIdあり。 |
| audit | APIキー操作、CSV出力、ジョブ再実行。 |

## 8. 性能・負荷テスト

| 対象 | 目標 |
| --- | --- |
| 通常API | P95 2.5秒以内。 |
| 一覧API | 10万行相当データでページングが安定する。 |
| 一括調査 | 50,000語を分割登録できる。 |
| 順位チェック | URL 50件指定時に分割登録できる。 |
| Worker | キュー滞留、リトライ、ポーリングが過負荷にならない。 |
| DB | 主要インデックスが利用され、全表スキャンを避ける。 |

## 9. セキュリティテスト

| 観点 | 確認内容 |
| --- | --- |
| 秘密情報 | APIキー/Webhook/AIキー/APIサービスキー/パスワードがログ、レスポンス、画面に出ない。 |
| API認証 | サービスキーなし、および不一致のAPI呼び出しを共通エラー形式の401で拒否する。エンドポイントメタデータを走査し、`AllowAnonymous`が付くのが`/healthz`、`/readyz`、`GET /api/report-shares/{token}`、`GET /api/report-shares/{token}/content`の4件だけであることを検証する。共有2経路はレート制限の境界（30件目まで通し31件目で429）、同時実行8件の上限（9件目が429）、429の共通エンベロープ、認証済みエンドポイントへ波及しないことを検証する。`Retry-After`は固定窓429でのみ付与され同時実行429では付与されないことを、双方で検証する。共有トークンが監査ログとアプリケーションログのいずれにも出ないことを検証する。 |
| Web認証 | 未サインインのページ要求を`/login`へリダイレクトする。ルート可能コンポーネントのうち匿名で到達できるのは`/login`だけであることを反射で検証する。5回失敗で15分ロックアウトし、ロックアウト中は正しいパスワードでもサインインできない。 |
| Web認可 | 業務画面は`RequireAdmin`ポリシーを要求する。パスワード変更と`/forbidden`は本人操作のため認証済みのみを要求する。 |
| 初期管理者シード | Adminが0人でシード資格情報が未設定の場合は起動に失敗する。シードユーザーが存在しロールだけ欠けている場合は、再作成せずロール付与を再試行して復旧する。 |
| ログイン画面 | 存在しないアカウントと誤ったパスワードを同一のエラー表示にし、アカウントの存在を推測させない。 |
| オープンリダイレクト | `returnUrl`に外部URL、スキーム付きURL、`//`始まりを指定してもサインイン後の遷移先はアプリ内に留まる。 |
| CSRF | ログイン、ログアウト、パスワード変更のPOSTはトークン欠落/不正時に400で拒否する。 |
| プロジェクト分離 | URL上のprojectIdと対象リソースのproject_id不一致を拒否する。 |
| CSV/レポート出力 | 出力条件、発行、ダウンロードが監査される。 |
| 共有URL | 有効トークンのみ取得でき、未知/改ざんトークンは404、期限切れ/失効済みトークンは410で拒否する。 |
| AI | プロンプトからAPIキー、Webhook、認証情報、個人情報を除去し、出力はレビュー前提で保存する。 |
| コンテナ公開境界 | `.env`がbuild contextへ入らず、VPS ComposeでDB/Redisのhost portがなく、Caddyが`/api/report-shares/*`以外の`/api/*`を公開しない。 |

## 10. 実行コマンド方針

ローカルとCIの最小確認は以下を使う。

Blazor起動スクリプトの配信は`WebStaticAssetTests`で、ログインHTML内の参照先をGETし、200・JavaScriptのContent-Type・スクリプト本文を確認する。コンテナのpublishでのみ起きる欠落はソース実行のテストでは検出できないため、`scripts/container-smoke.sh`でも実imageのログインHTMLが参照するスクリプトを取得する。HTMLやヘルスチェックの成功だけでは、保存・管理タブ等の対話機能の起動を検証したことにはしない。

```text
dotnet test tests/IntegrationTests/IntegrationTests.csproj --filter FullyQualifiedName~WebStaticAssetTests
bash scripts/container-smoke.sh
```

ブラウザではプロジェクト保存後の一覧反映、管理のAPIキータブへの切替、左ナビゲーションの通常・選択状態を確認する。`NavLink`が生成するリンクには親レイアウトのCSS isolation属性が付かないため、子要素に届くスコープ指定も実表示で確認する。

```text
dotnet build
dotnet test
dotnet test --filter Category=Unit
dotnet test --filter Category=Integration
dotnet test --filter Category=Contract
docker compose --profile rustfs up -d postgres redis rustfs rustfs-init
bash scripts/redis-integration-test.sh
docker compose config --quiet
docker compose build api web worker migrate
docker compose --profile tools run --rm migrate
```

VPS用定義は検証用`POSTGRES_PASSWORD`を環境変数へ設定し、`docker compose --env-file .env.production.example -f compose.yaml -f compose.production.yaml config --quiet`で構文とoverlay mergeを確認する。実Redisクライアントの検証は`bash scripts/redis-integration-test.sh`を使い、分離したCompose project上のRedis 7に対して文字列のset/get/deleteと分散ロックの取得、競合、解放後の再取得を確認する。コンテナ実起動試験はCIと同一の`bash scripts/container-smoke.sh`を使う。同スクリプトは分離したCompose project/Volume上でMigration、API `/healthz`・`/readyz`（未適用Migration検知を含む）、DB利用API、Web表示、Worker起動、Storage共有、Data Protection keys永続化、非root UIDを確認し、終了時にテスト用コンテナとVolumeを削除する。

デプロイ手順そのものの検証は、実行トレースを取る5本のスクリプトで行う。CIでも同じものを実行する。

```text
bash scripts/verify-production-compose.sh
bash scripts/verify-deployment-guards.sh
bash scripts/verify-backup-production.sh
bash scripts/verify-production-lock.sh
bash scripts/verify-source-revision.sh
```

いずれも「守るべき挙動を壊すと落ちること」を退行注入で確認したうえで採用している。`verify-production-compose.sh`はレンダリング結果を照合し、`verify-deployment-guards.sh`はCompose/スキャン/バックアップをstub化してdeployスクリプトの実行順を検証する。加えて、`verify-runtime-os-refresh.sh`をコピー上で実行し、CI更新引数のrun ID/attempt欠落とstrict apt設定の欠落を検出する。Dockerfileのコメント・LABEL・echo文字列だけに期待値があるケースは拒否し、継続行に分けた有効なRUN命令は受け入れる。`verify-backup-production.sh`はdockerをstub化してバックアップの拒否条件を検証し（出力先の排他は、作成競合に負けても成功を返す`mkdir`でも守られることを含む）、`verify-production-lock.sh`は実`flock`と`/proc`でロックの偽装耐性を検証する（Linux以外ではskipする）。`verify-source-revision.sh`は、imageへ刻むrevisionがgit優先で決まること、継承された`SOURCE_REVISION`で上書きできないこと、未コミット変更（untrackedを含む）が`-dirty`として現れること、**gitの状態を確認できないときに解決自体が失敗すること**（index破損で`git status`が失敗する場合、`.git`はあるがHEADを解決できない場合）、そして**別のリポジトリを指させられないこと**（`GIT_DIR`/`GIT_WORK_TREE`の誤設定、別リポジトリ配下へ展開した非Gitツリー、exit 0でstderrにwarningを出すgit）を、使い捨てのgitリポジトリで検証する。

復元そのものの検証だけはstubでは代替できないため、実スタックを使う別スクリプトにしてある。

```text
bash scripts/verify-production-restore.sh
```

隔離Compose projectを2つ作り、片方に実データと実成果物を作ってから`scripts/backup-production.sh`でバックアップし、もう片方の空Volumeへ復元して、Migration履歴が不変であること、同じ成果物がAPI経由でバイト一致で読めること、復元先のWorkerが新しいエクスポートを完走できること、本番imageタグが変化していないことまで確認する（一覧は`docker_deployment.md` 5.2）。実イメージのbuildと2スタックの起動を伴うため毎PRのCIには入れず、`operations_runbook.md`の四半期ごとの復元検証と、バックアップ手順を変更したときに実行する。

実`flock`が要るのでLinuxで実行する。実行できない環境では**exit 2で失敗する**。skipをexit 0にしないのは、四半期検証を自動化したときに「検証できなかった」が成功として記録されるのを避けるためである。対話的に見送る場合だけ`RESTORE_REHEARSAL_ALLOW_SKIP=true`を指定する。

イメージをbuild済みの場合は`RESTORE_REHEARSAL_SKIP_BUILD=true`を付ける。再利用するimageの`org.opencontainers.image.revision`が検証対象のcommitと一致しなければ失敗する（意図する場合のみ`RESTORE_REHEARSAL_ALLOW_STALE_IMAGES=true`）。`.git`の無い展開済みツリーで実行するときは`SOURCE_REVISION`を渡す。cleanupは成功・失敗いずれの経路でも残骸検査と本番タグ不変検査を行い、結果を終了コードへ反映する。

GitHub Actionsと同じスクリプトで確認する場合は以下を使う。

```text
bash scripts/build.sh
bash scripts/test.sh
bash scripts/migration-dry-run.sh
bash scripts/container-smoke.sh
pwsh -NoProfile -File scripts/smoke-local.ps1 -Configuration Release -SkipBuild -StopDependencies
```

PowerShell環境では以下を使う。

```text
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/build.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test.ps1 -Filter Category=Unit
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/migration-dry-run.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/smoke-test.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/smoke-local.ps1
```

包括Runbookスモークは、依存サービス起動、ready待機、DB migration適用、API/Worker/Web起動、マスタ同期ジョブ完了、CSV出力ジョブ完了をまとめて確認する。ラッコキーワードAPI v1.12.0のデータ移行は`scripts/verify-rakko-v1120-migration.ps1`をスモーク内で実行し、一時PostgreSQL DBの合成データに対して旧コードの非終端ジョブだけがキャンセルされること、正準値・terminal・別種別が維持されること、子request・業務status・監査ログの整合、および既適用初版からの補正後に同じ正準入力を再登録できることを検証する。

```text
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/smoke-local.ps1
```

Playwrightによる実ブラウザ操作は `BrowserE2E` カテゴリとして分離する。通常の `dotnet test` では環境変数未指定のため実ブラウザを起動しない。実行する場合は以下を使う。

```text
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/smoke-local.ps1 -RunBrowserTests -InstallPlaywrightBrowsers
```

BrowserE2Eは代表的なユーザーフローの疎通確認に限定し、全ACの境界値、異常系、監査、DB状態、Secret非表示の詳細検証はUnit/Integration/Contractで担保する。

| フェーズ | BrowserE2Eで確認する代表フロー | 詳細検証を担うテスト |
| --- | --- | --- |
| MVP | プロジェクト選択、キーワード探索、候補CSV出力、検索ボリューム登録、結果CSV出力 | Unit、Integration、Contract |
| 管理 | API認証情報をsecretValueで登録し、画面に秘密値が残らないこと | 管理API Integration、Contract、Blazor client tests |
| Phase 2 | 順位監視画面から順位チェックジョブを登録できること | 競合、コンテンツ、記事ブリーフ、順位監視、ダッシュボードのIntegration/Contract |
| Phase 3 | レポート生成ジョブ登録、report_id取得、詳細表示、ダウンロードURL発行、共有URL発行 | AI、リライト、カニバリ、レポート、CSV/Excelインポート、外部連携スタブのIntegration/Contract |

BrowserE2Eの操作は画面の実際の待ち方に合わせる。画面を開いた後は、ページ全体を包む`InteractionGate`（`data-testid="interaction-gate"`）が`data-interactive="true"`になるまで待ってから操作する（`BlazorInteractivity.GotoAsync`）。プリレンダー中の操作はサーバーに届かず、回線開始時の再描画で失われるため、画面はそれまでフォーム部品を無効にしている（`screen_design.md`の「インタラクティブ化までの操作抑止」）。有効かどうかは`disabled`プロパティではなく`:disabled`で判定する。無効な`fieldset`の中の部品は、`disabled`プロパティが`false`のままになるためである。ログイン画面ではゲストデモのフォームが管理者フォームより前にあるため、管理者サインインは「ログイン」ボタンを名前で指定して押す。画面を開き直すと新しいBlazor回線が最新の有効プロジェクトを選び直し、他のBrowserE2Eは並列でプロジェクトを作るため、プロジェクト配下の画面では毎回テスト自身のプロジェクトを選択する。選択欄の値はブラウザ側で即座に変わるため、選択の反映はサーバー側の選択を表示するページ見出し（`.page-header p`）で確認する。キーワード探索は既定で取得ソースが複数のためジョブとして登録され、画面は自動更新しない。ジョブ完了まで「状態更新」を押し、候補語を読み込んでからCSV出力する。検索ボリュームの結果は登録から`SearchVolumeService.PollInterval`（60秒）後のポーリングで揃う。画面は2秒ごとに自動更新するので、CSV出力ボタンは最大120秒待つ。BrowserE2E全体の所要時間には、この待ちが含まれる。

回線の開始が遅い環境を再現するには、`E2E_BROWSER_CIRCUIT_START_DELAY_MS`にミリ秒を指定する。BrowserE2Eの各ブラウザコンテキストが、ページの`WebSocket`送信を指定時間保留してから順番どおりに送る（Playwright .NET 1.62では、`RouteWebSocketAsync`と`ConnectToServer`の組み合わせが`KeyNotFoundException`で失敗したため）。

```powershell
$env:E2E_BROWSER_CIRCUIT_START_DELAY_MS = '3000'
& ./scripts/smoke-local.ps1 -RunBrowserTests -InstallPlaywrightBrowsers
```

`WebInteractionGateTests`（IntegrationTests）は、実Webホストがプリレンダーしたログイン画面とキーワード探索画面（ゲスト）で、ゲートが1つだけあり、無効・`data-interactive="false"`・`aria-busy="true"`であること、ヘッダーと画面本体の操作欄がその内側にあることを検証する。ゲートがインタラクティブ化で開くことは、実際の回線を使うBrowserE2Eだけが確認する。

既存プロジェクトやDiscordテスト通知を使う場合は、必要に応じて `SMOKE_PROJECT_ID` と `SMOKE_DISCORD_CHANNEL_ID` を指定する。Discord Webhook URLの実値はテストコマンドやログへ出さない。

Integration/Contract/E2Eの正式な実行条件、テストDB初期化、外部API Mockの固定データは各実装Issueで追記する。

## 11. 完了条件

### UI/UX改善の回帰確認

```text
dotnet test tests/E2ETests/E2ETests.csproj --no-restore --filter FullyQualifiedName~Blazor
dotnet test tests/IntegrationTests/IntegrationTests.csproj --no-restore --filter "FullyQualifiedName~WebStaticAssetTests|FullyQualifiedName~WebAuthenticationTests|FullyQualifiedName~WebAccountAuthorizationTests"
```

`BlazorUsabilityTests`は実コンポーネントを描画し、プロジェクト有無に応じた調査リンク、成功通知とエラー通知の区別、保存中に前回結果を表示しないこと、日本語の状態ラベルと元のAPI値の維持、API使用量の取得失敗を検証する。

ブラウザでは、空のプロジェクト状態からの作成、必須入力、重複名、不正なKPI JSON、成功後の一覧反映、サイト追加、管理設定の保存、通信待ちの二重送信防止を確認する。APIの失敗や遅延はローカルのテスト用HTTPハンドラーで再現し、本番データや外部APIクレジットを使わない。デスクトップと375×667 CSS pxに加え、Android向けの360×640・393×851・412×915 CSS pxで、メニューの開閉、遷移後の閉鎖、詳細設定、フォームと表の横はみ出しを確認する。

`BrowserMobileLayoutTests`は上記4サイズそれぞれのタッチ有効Chromiumで、長い英数字名のプロジェクトを作成し、業務14画面、管理8タブ、ログイン/アカウント/権限不足/404/エラー画面を確認する。Androidの3ケースはPlaywrightのPixel 7プロファイル（AndroidのUser-Agent・画面倍率等）を使い、ビューポートを各サイズに上書きする。これらはレイアウトの検証条件であり、特定実機の完全な再現を意味しない。ページ全体の横はみ出し、入力欄とボタンの画面外配置、44px未満の操作領域、16px未満の入力文字を検出する。ログイン・作成・管理タブ・詳細設定・メニューをタップで操作し、表内のキーボード横スクロールも検証する。ページが縦に長いことや、入力欄内の長い値のスクロールは不具合とみなさない。

```text
dotnet test tests/E2ETests/E2ETests.csproj --no-restore --filter FullyQualifiedName~BrowserMobileLayoutTests
```

上記は既存の`E2E_BROWSER_ENABLED=true`、`E2E_WEB_URL`、`E2E_ADMIN_EMAIL`、`E2E_ADMIN_PASSWORD`とPlaywright Chromiumを使用する。合成プロジェクトを作成するため、隔離したローカル/CI環境で実行する。外部APIジョブや通知は実行しない。エミュレーションは実機iOS Safari/Android Chrome検証を代替しない。実機ではソフトウェアキーボード表示中の入力・保存、日本語IME、表のスワイプ、画面回転、ブラウザの戻る操作を別途確認する。Samsung Internetやアプリ内WebViewはこの自動テストの検証対象に含めない。

APIキーを実値で登録するBrowserE2Eは、空のキー参照名を入力するために詳細設定を開く必要はない。参照名を指定する経路を試す場合だけ詳細設定を開く。

### ブラウザQA不具合の回帰検証（2026-09-23）

- `BrowserQaRegressionTests`: 実際のRazorイベント処理から送信されるブリーフの排他項目、競合URL保持、AI既定ツール、保存済み応答取得を検証する。レンダリングしたAI画面でも、ジョブ更新による回答反映とプロジェクト切替による会話クリアを確認する。
- `AiAssistantIntegrationTests`: 受付/完了/失敗/キャンセル状態の応答取得、他プロジェクトの404、Secret非表示、GETによる二重生成防止を検証する。
- `KeywordDiscoveryIntegrationTests`: 非同期探索の完了結果GET、プロジェクト分離、再試行時の取得済み候補保持、結果を持たない旧ジョブの409と外部APIの再呼出し防止を確認する。Razor側でも「状態更新」から候補が表示されることを検証する。
- `ArtifactDownloadLinkTests`と`WebDownloadEndpointTests`: CSVを含む成果物リンクと認証済みWebダウンロードを検証する。
- `DashboardIntegrationTests.PostgreSqlDashboardSupportsPopulatedAndEmptyProjects`: 本番と同じNpgsqlでSQL変換、上位10件の降順、データあり/なしの応答を検証する。InMemoryだけではSQL変換エラーを検出できないため、修正確認時にはこのケースを必ず実行する。

最小確認コマンド:

```powershell
dotnet test tests/E2ETests/E2ETests.csproj --filter 'FullyQualifiedName~BrowserQaRegressionTests|FullyQualifiedName~ArtifactDownloadLinkTests'
# 専用の破棄可能なテストDBを指定する。本番DBは指定しない。
$env:TEST_POSTGRES_CONNECTION = '<PostgreSQL test connection string>'
dotnet test tests/IntegrationTests/IntegrationTests.csproj --filter 'FullyQualifiedName~DashboardIntegrationTests|FullyQualifiedName~AiAssistantIntegrationTests|FullyQualifiedName~WebDownloadEndpointTests'
```

PostgreSQLテストは指定DBにスキーマがなければ作成し、合成データを追加する。DBを削除/初期化しない。接続設定がない通常実行ではこの1件はスキップされる。

### フェーズごとの完了条件

| フェーズ | 完了条件 |
| --- | --- |
| MVP | AC-001、AC-002、AC-003、AC-008からAC-014、AC-019の対象テストが通過し、主要障害系が確認済み。 |
| Phase 2 | 競合、コンテンツ、記事ブリーフ、順位監視、Phase 2ダッシュボード拡張のE2Eと契約テストが通過。 |
| Phase 3 | P3-001のmigration、API土台、AI秘匿処理、共有URL共通処理のUnit/Security testが通過したうえで、AI、リライト、カニバリ、レポート、CSV/Excelインポート、外部連携スタブのE2E/統合テストと監査が通過。 |

## 12. ゲストデモの検証

ゲストログインは`WebGuestLoginTests`でCSRF、Cookie属性、オープンリダイレクト、Guest/Admin分離、全業務画面の表示、通常APIへ到達しないこと、ログアウト後のCookie再利用拒否を検証する。`GuestDemoSessionTests`はセッション/プロジェクト間の分離、期限・再起動、入力上限、Mockデータ、CSVの対象ジョブと数式対策を検証する。`BrowserGuestLoginTests`はChromiumでログイン→プロジェクト作成→探索→CSV取得→一括調査→ログアウト、別ゲストとの分離、390px幅のレイアウトを確認する。実行コマンドとデモの制限は`guest_login.md`を参照する。

ゲスト閲覧の回帰テストでは、リライト一覧・詳細の一致と別プロジェクト/セッション・未知IDの404、記事ブリーフの一覧・詳細・版履歴の`pending`一致を確認する。レポートは実WebホストでGuestには利用範囲を表示して通常APIを呼ばず、Adminには生成操作と通知履歴取得が残ることを確認する。

ブラウザでは、リライト詳細の状態・メモ、記事ブリーフの選択済みレビュー状態、レポートの初期表示を確認する。サイト正規URLの空欄・不正形式・http/https以外を送信前に拒否し、有効URLで保存できること、PCと360/375/393/412px幅で操作ラベルが1行に収まりページ全体が横にはみ出さないことを確認する。2026-09-23の公開環境QAと修正後のローカル再検証は`qa/guest-browser-2026-09-23.md`に記録する。


### UI/UX改修の回帰検証（2026-09-24）

- `BrowserQaRegressionTests`: 検索ボリュームの完了時結果取得、待機・実行・外部待ちから完了までの自動追跡、失敗/キャンセルで結果を取得しないこと、二重登録防止を検証する。追跡中のプロジェクト切替・入力クリア・画面破棄後に遅延結果を反映しないことも確認する。CSV受付後は実際の描画HTMLにダウンロードリンクが現れることを検証する。
- `BlazorUsabilityTests`: ブリーフのデモ形式（summary/headings）と生成形式（title/outline）、日本語表示、欠損・不正型の空状態を検証する。
- `WebGuestLoginTests`: 閲覧専用の8画面に案内があり、未対応アクションとクレジット消費案内が表示されず、通常APIへ到達しないことを確認する。通常ログイン時の操作は維持する。
- ブラウザ確認では、ログイン・メニュー開閉・設定・探索・検索ボリューム・CSVリンク・ブリーフ一覧と詳細・ダッシュボードを操作する。360/390/768/1280px幅で横はみ出し、操作領域、入力文字、詳細データの折りたたみを確認する。

```powershell
dotnet build src/SeoIntelligence.Web --no-restore
dotnet test tests/E2ETests --no-restore --filter 'Category!=BrowserE2E'
dotnet test tests/IntegrationTests --no-restore --filter 'FullyQualifiedName~WebGuestLoginTests|FullyQualifiedName~GuestDemoSessionTests|FullyQualifiedName~WebAuthenticationTests|FullyQualifiedName~WebAccountAuthorizationTests|FullyQualifiedName~WebDownloadEndpointTests'
```

BrowserE2Eの検索ボリューム操作では「CSV・調査条件」を開いて地域・言語を選択する。ゲストログアウト前には「設定・アカウント」を開く。

### モバイル改善の回帰検証（2026-09-24）

- `BlazorUsabilityTests`: 結果カードの主要値と詳細、loading/error/empty、日本語の地域・言語表示と未知コードの保持。
- `BrowserQaRegressionTests`: 完了時の結果導線・入力折りたたみ、失敗・キャンセル・結果取得エラー時の入力維持、入力クリアでの解除。マスタ取得失敗時の現在値保持と再取得導線。
- `GuestDemoSessionTests`: ブリーフのレビュー状態と検索文字を組み合わせたフィルター、結果とページ件数の一致。
- `BrowserMobileLayoutTests`/`BrowserSmokeFlow`/`BrowserGuestLoginTests`: 下部ナビ、設定ダイアログ、地域・言語のselect、ヘッダーのゲストバッジに合わせて既存セレクターを更新する。
- ブラウザでは360×640、375×667、390×844、1280×900の13画面で横はみ出しと操作領域を確認する。検索結果のカード詳細、結果へのフォーカス移動、CSVジョブの操作、フィルター、メニュー選択後の閉じる動作、設定シートのEscapeと背景クリック、844×390の横向き表示も確認する。
- 実機Safari/Androidのソフトキーボード・セーフエリア・回転、および実API/低速回線は別途確認対象とする。ブラウザ幅の変更を実機検証と記載しない。
