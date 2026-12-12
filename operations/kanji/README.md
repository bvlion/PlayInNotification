# 難読漢字の継続作成・監査

Issue [#130](https://github.com/bvlion/PlayInNotification/issues/130)、[#140](https://github.com/bvlion/PlayInNotification/issues/140)、[#143](https://github.com/bvlion/PlayInNotification/issues/143) を仕様の正とする。これはCodex CLI 0.162.1で検証する運用であり、問題データの正本を移動するものではない。

## 起動

Issue専用worktree内で `./scripts/run-kanji-workflow.sh` を実行する。Python 3を使用してCLI 0.162.1以降か検査する。複数のCLIが導入されている場合は `KANJI_CODEX_BINARY=/path/to/codex ./scripts/run-kanji-workflow.sh` で実行ファイルを指定する。Mac miniで検証した0.162.1は `/Users/iwai/.asdf/installs/nodejs/22.17.0/bin/codex` にあり、通常の `codex` が旧Homebrew版0.148.0を指すシェルがある。個人のPATHやインストール設定は変更しない。新規worktreeは既存の `scripts/create-agent-worktree.sh codex <short-task-name>` で作成する。CLIに同じworktreeを信頼する設定が必要な場合は、ユーザーがCodexの通常の信頼確認を行う。個人の認証・設定をリポジトリへ保存しない。プロジェクト設定が読み込まれずカスタム担当が見つからない場合は停止し、標準担当へ置換しない。

管理役のモデル指定は専用起動スクリプトのCLI引数だけで行い、リポジトリ共通のmodel・model_reasoning_effortは設定しない。担当数上限とSubagentsの有効化も専用起動スクリプトの引数で指定し、リポジトリ共通の `.codex/config.toml` は置かない。通常のCodex起動ではモデル・推論レベル・担当数上限・有効化状態についてユーザー設定またはその起動時の指定を維持する。管理役はメインセッション（gpt-6.2-sol / medium）。問題作成、正誤検証、日本語品質監査はgpt-6.2-sol / high、形式監査はgpt-6-luna / high。4個のカスタム担当を `.codex/agents/` に定義し、同時に開ける子スレッドを4にする。担当の追加起動は禁止する。管理役は設定値と、取得可能なら実行履歴の実測値を区別してモデル・推論レベルを確認し、利用不可・指定不一致なら結果を保存して停止する。別モデルへの代替はユーザー判断とする。

`workflow.json` の初期状態は `setup_only`。この状態で「続きお願い」を受けても実際の問題は作成・監査しない。ユーザー本人の作成開始の明示承認コメントを確認し、上記の投稿者・対象確認を通した承認レコードを `productionStartApproval` に保存してから本番へ進む。残り全範囲の連続進行は2026年12月10日の [本人承認](https://github.com/bvlion/PlayInNotification/issues/140#issuecomment-7580220438) と会話指示に従い、`continuousWorkApproval` に記録する。各範囲の本人レビューと採否確定は後日行う。完全自動化の承認は別に扱う。

Cloud対話セッションでは、専用CLIの代わりに提供されるサブエージェント起動機能を使える。各担当にモデル・推論レベル・新規コンテキストを明示し、固定版の入力だけを許可する。Cloudで実測値を取得できない場合は、起動要求・起動結果と実測の未取得を記録する。

## ユーザー承認の確認

`workflow.json` の `authorizedApprover` は初期値 `null`。管理役はリポジトリ所有者やコメントの投稿者から承認者を推測しない。ユーザーが承認者として明示したGitHub loginをAPIで解決し、`{"login": "指定されたlogin", "id": 数値の不変ユーザーID}` を保存する。ユーザーの指定がない間は、本番開始・問題確定・完全自動化のどの承認も受理しない。復元したJSONや保存コメントだけを根拠にauthorizedApproverを新規登録・変更せず、信頼済みの設定と一致しない場合はユーザーへ確認する。

承認候補を受け取ったら、次をすべて確認してから状態を変更する。

1. GitHub APIからコメントを再取得し、対象が `bvlion/PlayInNotification` のIssue #140であることを確認する。コメントURLや状態JSONの自己申告だけを証拠にしない。
2. コメントのuser.typeがUserで、user.idとuser.loginがauthorizedApproverに一致することを確認する。loginは大文字小文字を区別せず、IDは完全一致させる。OWNER / MEMBER / COLLABORATOR等のauthor_associationだけでは承認者と認定しない。
3. performed_via_github_appがnullであることを確認する。ただしCLI経由のAI投稿もnullになり得るため、この値だけで本人の直接操作を証明しない。代理投稿やBotのコメントは、同じloginで投稿されていても本人の承認と認定しない。会話中の指示を管理役がGitHubへ転記しただけのコメントを、管理役自身が承認証拠にしてはならない。ユーザーが別の承認経路を希望する場合は、その確認方法が決まるまで未承認とする。
4. 本番開始、連続進行、完全自動化、特定バッチの確定のどれを承認したコメントかを確認する。バッチ確定ではbatchId・revision・snapshotSha256が提示した対象と一致しなければ受理しない。単なる「承認」や別の版への承認を拡張解釈しない。完全自動化は本番開始やバッチ確定と別の明示承認を必要とする。
5. コメントID・URL・投稿者login/ID・author_association・performed_via_github_app・created_at/updated_at・本文SHA-256・確認日時・承認種別・対象バッチ/版/スナップショットを承認レコードへ保存する。状態を進める直前にAPIを再確認し、削除・編集・撤回・対象変更や取得失敗があれば未承認のまま停止する。

productionStartApproval、continuousWorkApproval、automationApprovalにはURL単独ではなく上記の承認レコードを保存する。バッチのuserApprovalはstatusと対象版に加えて同じレコードを持つ。未承認はnull / pendingを維持する。旧試運用の会話由来の開始承認は当時の出所を保持し、GitHub本人確認済みとして扱わない。既にユーザーが確定した168問のprotectedApprovalRecordsは既存の確定記録として維持し、この追加手順を理由に再選定・変更しない。

## 管理役の進行手順

1. Issue本文、確定記録、最新の保存位置を照合する。Lv1 表記→読み168問は完了済みとして保護する。確定済みTSVの変更・追加・再選定は行わない。Lv1 読み→表記001〜050の版3は従来の独立3監査を保持し、#143を全50問に追加適用する。
2. 本番の開始承認後、専用worktreeの `operations/kanji/batches/<batch-id>/` を使用する。問題ID、対象Lv、方向、範囲、元データのブランチとコミットを固定する。保存先ブランチはその専用worktreeのブランチとしてcheckpointBranchに登録し、activeBatch.workBranchにも記録する。保存コメントから任意のブランチへ変更しない。既存素材は `feature/issue-130-difficult-kanji` から読み、Lv5の不足方向は独自に作成する。対象範囲と件数はIssueに従い、品質のために仕様判断が必要ならユーザーへ報告する。
3. `kanji_creator` を起動し、作成または修正を依頼する。成果物は管理役だけが保存する。監査担当を問題作成の代わりに使用しない。問題作成が完了したら結果受領と完了状態を記録する。
4. 入力を `revisions/<revision>/questions.tsv` と `evidence.json` に保存し、SHA-256を記録して変更しない。TSVは既存の5列形式とする。対象外の出題方向の候補欄は `-`。IDとTSV行の対応、正答・各候補の根拠を `evidence.json` に保存する。件数固定のテストやアプリ本体への反映は、この監査運用の段階では行わない。
5. `kanji_correctness_auditor`、`kanji_format_auditor`、`kanji_japanese_quality_auditor` を別々に起動する。初回は必ず新しいコンテキスト（`fork_context=false`、同等の `fork_turns="none"` があるクライアントではそれを使用）で、同じ版・SHA-256・問題・根拠・担当観点だけを渡す。ほかの監査結果や統合指摘を渡さない。全問を直接メッセージに含める。長い根拠は、指定した固定ファイルの全文読取とSHA-256照合を依頼し、その入力方式を記録する。監査担当に保存先ディレクトリを探索させない。各担当が返るまで入力を変更しない。読み→表記の形式監査では、字種の並びが同じでも、画面に出る送り仮名や語の途中の仮名そのものが提示読みと合わずに両誤答を消せる組を確認する。漢字の読みを知ることが前提の差は区別する。
6. 全員の結果を `audits/<revision>/<role>.json` に保存する。管理役は問題IDと論点で指摘を統合し、原指摘との対応を残す。担当間の見解相違を多数決で消さず、根拠を確認できるまで未解決にする。根拠不明、未完了、担当エラー、監査版違いも合格にしない。初回監査完了後は全担当の完了状態を記録する。クローズ機能があるクライアントでは担当を閉じる。機能がない場合は未クローズを記録し、上限に達したら途中保存して新しい管理セッションから不足担当を起動する。
7. 未解決があれば統合指摘を問題作成担当へ渡す。修正は新しい版へ保存する。全監査担当を新規コンテキストで起動し、修正版の全問・全候補を再確認する。旧指摘の解消だけでなく、それぞれの担当観点全体を再確認する。必要な回数この手順を繰り返す。担当の読める入力と指示を管理役が制限する方式であり、OS上の読み取り権限を担当ごとに隔離する方式ではない。
8. 最新版の全監査と指摘への対応を確認して `reviewQueue` に保存する。未解決指摘ゼロの範囲は `awaiting_user_approval`、AI監査を終えて本人判断が残る範囲は `needs_user_decision` とし、根拠と再開条件を添える。監査未完了の範囲はその状態を保持する。ユーザーへ全問と監査結果を提示し、その版に対する明示承認コメントを上記の投稿者・対象確認で検証するまで確定しない。監査担当や管理役の合格はユーザー承認にならない。修正されたら旧承認は適用せず、全監査とユーザーレビューをやり直す。
9. 検証済み承認レコードと版を記録してその範囲を `approved` とする。連続進行が承認済みの間は、レビュー待ちや本人判断待ちを記録して次の範囲へ進む。アプリ反映は別の明示された作業として既存の統合ブランチとPull Requestを使用し、勝手にmerge・Issue closeしない。

## 難易度と出題方向

Lv1は小学生にも楽しめる易しい入口、Lv2は中学生程度、Lv3は高校生程度、Lv4は一般向けの高度な語・読み、Lv5は最も難しい語・読みを目安とする。表記と読みの組合せを対象の出題方向と選択肢で評価する。漢字単体の学年で分類せず、Lv1の平易さだけで除外しない。外部資料は読みの正誤や独自判断の参考に使う。問題ごとにLv適合、出題方向への適合、誤答候補の自然さを別々に記録し、差し替えた語も改めて評価する。

`remainingScope` のLv1読み→表記とLv2〜Lv5の両方向を原則50問ずつ扱う。先行範囲との重複確認に支障がない出題方向は並行して着手できる。300問は各方向の現時点の方針。品質を満たす問題が足りない場合は不足数と理由を記録する。

## 保存する記録

`workflow.json` にauthorizedApprover・本番開始承認・連続進行承認・自動化承認・保護対象・次の対象・レビュー待ち範囲・確定範囲を保存する。`activeBatch` は未開始なら `null`、進行中なら次の情報を持つオブジェクトにする。

- `batchId`、`difficulty`、`direction`、`range`、`sourceBranch`、`sourceCommit`、`workBranch`
- `revision`、`snapshotPath`、`snapshotSha256`、`status`、`nextAction`
- `assignments`: 担当名、モデル、推論レベル、スレッドID（取得不可なら `null` と担当パス）、状態、監査結果のパス
- `unresolvedFindings`: 指摘ID、元監査担当、問題ID、候補、理由、根拠・出典URL、状態、解消を確認した版
- `userApproval`: `status`（`pending` / `approved`）、対象版、検証済みの承認レコード（未承認は `null`）

CLIの起動結果がスレッドIDや実測モデルを返さない場合は、設定値を実測値と偽らず未取得として保存する。同じ端末では対象セッションのrolloutの `session_meta` と `turn_context` から担当パス・親ID・model・effortを確認できる。認証ファイルや生の会話ログをGitHubへ保存しない。

各監査結果は `role`、`revision`、`snapshotSha256`、`status`（`completed` / `incomplete`）、`findings` を持つ。指摘は安定したID、問題ID、対象候補、理由、根拠、出典URLを持つ。問題がなくても空の `findings` と確認範囲を返す。検証の模擬記録は `verification/` に隔離し、本番状態や承認に転用しない。

## GitHubへの途中保存

管理役だけがファイルとGitHubを更新する。作成完了時、各監査結果の受領時、統合時、修正完了時、承認待ち・中断時に状態を保存する。途中で一部担当だけが完了しても、その結果と未完了担当を保存する。

1. 対象ファイルを明示して `git add`、`git diff --cached --check`、英語命令形の件名でcommitし、専用ブランチをpushする。問題・根拠・監査結果・未解決指摘・状態を同じcommitに含める。
2. push成功を確認してから、Issue #140へ `<!-- kanji-workflow-checkpoint -->` を含むコメントを投稿する。モード（本番 / 検証）、保存ブランチ、完全なコミットID、状態ファイルのGitHubリンク、現在の版、未解決数、未完了担当、承認状態、次の作業を記載する。コメント本文はファイルから `gh issue comment --body-file` で送信する。
3. 失敗時はローカルに残った未保存分を報告し、GitHub保存成功とみなさない。連続進行中はレビュー待ちの保存後に次の範囲へ進む。承認や新しいreviewを待ってsleep・pollingしない。

Mac miniのCLI 0.162.1で、`workspace-write`・ネットワーク許可・`approval_policy=never`の非対話セッション自身による保存は、共有Git管理領域の `index.lock` 作成拒否で停止した。worktreeの `.git` ポインターの参照先も読み取り専用に保護される [公式仕様](https://learn.chatgpt.com/docs/agent-approvals-security#protected-paths-in-writable-roots) に一致する。

通常の対話CLI（`workspace-write`・`on-request`・承認先user）では、今回の模擬1ファイルの操作をユーザーが明示許可した後、管理役自身のcommit・push・Issueコメント1件と、新規管理セッションのGitHubからの復帰が成功した。各コマンドの今回限りの承認は、外側の検証者が許可範囲を照合して入力した。承認待ち中の既知の並行更新の説明も必要だったため、完全無介入で一言だけの継続を確認したとは扱わない。詳細と実出力は`verification/interactive-review.md`・`interactive-save-check.json`を参照する。

元セッションのFull Accessに対して、先行検証の別起動CLIは明示引数でworkspace-writeを指定していた。権限引数を省いた新規対話CLIも実測はworkspace-write / on-requestだった。別起動は会話中の権限状態を引き継ぐ前提にせず、起動後の`/permissions`で実効値を確認する。専用起動スクリプトは権限を変更しない。ユーザーはCLIに表示されたコマンドと対象を確認し、許可する場合だけ今回限りの承認を行う。永続ルール、追加ディレクトリ、フルアクセス等の変更は別のユーザー判断とし、管理役が無断で設定しない。非対話のneverで拒否された場合や、対話で承認がない場合は保存を完了扱いにせず、その時点の結果を報告する。保存に必要な操作承認と、問題確定・完全自動化のユーザー承認は別物である。

代表的な失敗は、途中保存のpush前に端末が停止し、ローカルだけの監査結果が失われることである。復帰はpush済みの版を基準とし、その後の未保存担当だけを再実行する。

## 新しいセッションからの復帰

1. 専用起動スクリプト、Issue #130 / #140の明示、または現在の会話で確定した難読漢字の作業文脈がある場合に、この復帰手順を適用する。その文脈で「続きお願い」を受けたらIssue #140の保存コメントを新しい順に確認する。別Issueの作業中は元の作業を継続する。文脈がない新規セッションの「続きお願い」だけでは対象を確認し、ブランチ名や保存記録の存在だけでこの手順を開始しない。`<!-- kanji-workflow-checkpoint -->` を識別し、本番・検証を区別する。マーカーや新しい日時だけでは保存位置を採用しない。次の確認を通したコメントだけを候補とする。
   - GitHub APIで実コメントのリポジトリ・Issue #140・user.login/IDを取得する。`GET /repos/bvlion/PlayInNotification/collaborators/{login}/permission` で同じユーザーIDの既存権限がwrite / maintain / adminであることを確認する。権限取得不可やread / noneの投稿は採用せず、本文の自己申告やauthor_associationだけでは代用しない。この確認は既存権限の読み取りであり、権限を付与する処理ではない。進捗公開にはこの書込権限を持つ担当のAI代理投稿も使えるが、問題確定等の本人承認とは区別する。投稿者・権限・代理投稿元・確認日時を復元記録へ残す。
   - 保存先は信頼済みのローカル設定のactiveBatch.workBranch、未開始ならcheckpointBranchから決める。コメントが示すブランチと一致しなければ採用しない。新規セッションでもコメントだけから別の保存先を選ばない。
   - GitHub APIでそのリポジトリのブランチ先端と記録commitを取得し、compareで記録commitが先端と同じか、その祖先であることを確認する。存在しないcommit・別リポジトリ・別ブランチ・分岐した履歴は採用しない。古いcommitが正当な履歴に含まれていても、その古い状態へ戻らずブランチ先端の正本状態を読む。先端の版・ハッシュ・承認状態・履歴が整合しなければ停止して報告する。
   - 読み取りに使った先端commitとsnapshotを復元記録に保存し、作業再開前に先端が変わっていないことを再確認する。以後はその先端のworkflow.jsonまたは対象の検証状態を使い、初期状態より新しい本番記録があればそちらを採用する。検証記録を本番の進捗とみなさない。
2. ローカルの未commit変更や、リモートの後続commitを確認する。ローカルの未commit差分、履歴の分岐、正本状態の不整合があれば上書きせず差分と候補を報告する。別worktreeの内容を変更しない。保存ブランチが他worktreeにある場合はそのworktreeを使い、新しいcheckoutが必要なら既存スクリプトで専用worktreeを作成して保存済みcommitを取り込む。
3. スナップショットSHA-256、版、担当、未解決指摘、authorizedApproverと承認レコードを照合し、投稿者・本文・対象をAPIで再確認する。ローカルの古いセッションIDだけに依存しない。
   - 版3の従来監査は `activeBatch.assignments`、#143追加監査は `activeBatch.difficultyReview.assignments` を確認する。旧監査の完了を追加監査の完了に転用しない。
   - 並行で着手した範囲は `nextTarget.assignments` 、`queuedCreation.assignments`、`additionalBatches` の各範囲の担当も確認する。新版や固定済み案の不足監査は対象範囲の `currentAuditAssignments` を確認し、旧版の完了と区別する。旧担当が稼働中か確認できない場合は、GitHubに受領結果がある担当だけを完了として再利用し、同じ入力で不足担当を再起動する。
4. `creating` は保存済み作成結果を確認して不足分を作成担当へ渡す。`auditing` は同じ版に対する完了済み独立監査を再利用し、不足担当だけを新規起動する。`revising` は統合指摘から修正を再開する。修正完了後は全監査担当を再実行する。`awaiting_user_approval` と `needs_user_decision` はレビュー待ち記録を確認し、連続進行承認が有効なら次の範囲を進める。`setup_only` は実際の問題作成開始の指示を待つ。
5. CLIの `codex resume <session-id>` / `codex exec resume <session-id>` は同じ端末に履歴がある場合の補助とする。GitHub記録からの新規セッション復帰を正とする。

## 検証と公式仕様

検証では実際の問題を扱わず、`verification/` に版と3担当用の根拠欄だけを持つ模擬記録を使う。作成担当の起動、3担当の独立監査、指摘統合、途中push、新規管理セッションでの復元、修正担当の再起動、全監査担当の再確認、承認待ちを確認する。これは問題品質や50問処理の評価ではない。

- [Subagentsとカスタム担当の公式仕様](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [プロジェクト設定と優先順位](https://learn.chatgpt.com/docs/config-file/config-basic)
- [設定項目](https://learn.chatgpt.com/docs/config-file/config-reference)
