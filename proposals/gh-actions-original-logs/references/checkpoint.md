# 回収・部分再開票（公開可能な情報のみ）
## #38 適用時の必須チェックポイント
```text
[checkpoint v0.1.0]
work_id: UNKNOWN
checkpoint_id: UNKNOWN
previous: UNKNOWN
recorded_at: UNKNOWN
observed_at: UNKNOWN
actor: UNKNOWN
environment: UNKNOWN
target: UNKNOWN
authorization: UNKNOWN
base_sha: UNKNOWN
head_sha: UNKNOWN
tree_sha: UNKNOWN
work_state: UNKNOWN
ci_state: UNKNOWN
quality: UNKNOWN
freshness: UNKNOWN
last_progress_at: UNKNOWN
completed: UNKNOWN
current: UNKNOWN
next: UNKNOWN
next_check_at: UNKNOWN
blockers: UNKNOWN
evidence: UNKNOWN
```
空欄にせず確認値、UNKNOWN、NA等を適切に記入。CIの結論はci_stateとは別に記載。詳細引継ぎとして目的・対象・非対象、工程別の完了／未完了、Runとcheckout、事実／仮説／UNKNOWN、取得／保存／復元、再開条件と禁止対象、引継ぎ元／先・受領確認・次担当を併記する。

## 工程08と親への受渡し
- 取得方式 `GITHUB_NEW` / `SAVED_REREAD`、取得元、保存来歴、各受渡し段階、実ファイル受領：
- 各401：サービス `GITHUB` / `HANDOFF` / `UNKNOWN`、操作、認証段階、根拠、原因（未確認はUNKNOWN）：
- 親から受領役への引継ぎ：対象／工程別判定と根拠／許可操作／未確認事項／再開条件／受領内容の読み戻し：
- 次工程：目的・操作／その工程に必要な条件と各判定・根拠／依存しない残条件／許可済み代替またはHOLD：
- 実案件の次スキル：有無・場所／必要入力・環境／起動権限／既存起動照合／手順書に基づく作業・スキル実起動・処理完了を個別記録（未整備は未整備）：
- 再実行禁止対象／起動結果不明時の実態確認：
- 案件／repo／PR・Issue／Run URL・ID／attempt／suite／workflow／必要job：
- 期待HEAD・tree／Run HEAD／job別実checkoutと根拠／照会時刻：
- 証拠種別・対象ID／適用用途・契約版／既存受領票と適格性：
- 実行環境・経路／認証種類・実効読取／到達段階（初回・転送・UI完了・実ファイル受領）：
- サイズ・SHA-256／ZIP構造・CRC全件／必要job／checkout照合：
- CI：／公式原ZIP取得：／原物照合：／認定先保存：／別担当の直接再取得・復元：／正式保全：／用途別受入：／現用EAM登録：
- 各判定の根拠・既存票の再利用範囲／旧判定と変更理由：
- 停止検知・条件解消・再開時刻と根拠：／記録間隔（実時間と区別）：
- 再CI／再承認／再取得／手動介入／部分再開の観測回数：
- 未成立条件／別経路の資格・受渡し可否／再試行上限・次回確認時刻／次担当と次工程：

公開票には資格情報、署名URL、Cookie、非公開保存先IDやACL実値、原ログ本文を含めない。本人用の正式受領票は案件ルールに従い別途管理する。
