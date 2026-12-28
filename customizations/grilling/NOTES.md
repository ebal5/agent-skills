# grilling customization notes

- Upstream: `mattpocock/skills` (path: `skills/productivity/grilling`。
  84fdeffd で本文が `skills/productivity/grill-me` から移動した)
- 2026-08-13 (PR #44) までは当リポジトリでも `grill-me` という名前だった。
  以前の経緯は下の古いエントリを参照
- 各 upstream-sync PR の merge ごとに、最新が上になるよう追記する

## Entries

### 2026-12-28 — upstream a4351dd7 (PR #73)

6634aff3 → a4351dd7 の sync。この区間の `grilling` は正味の差分なし。
PR #70〜#72 の変更を本 PR でまとめて取り込み、3 件とも本 PR merge 後に
クローズする想定。

- upstream の変更点: 終了条件を変える #1651（要約で止まり、明示の依頼が
  あってから動く）が入ったが、#1653 で同区間内に revert された。
- 当リポジトリの対応: #70・#71・#72 の follow-up commit を本 PR に積み直し、
  `metadata.upstream-sha` を a4351dd7 に更新（bot commit）。
- ATTRIBUTION.md: 更新不要。
- 次回 sync 時の注意: #1651 は revert 済みなので取り込まないこと。

### 2026-12-21 — upstream 6634aff3 (PR #72)

dc4eb4d7 → 6634aff3 の sync。dc4eb4d7 以降、`grilling` 配下に upstream 差分は
なく（wayfinder / out-of-scope 等の他 skill の変更のみ）、内容は PR #71 と同じ。
PR #70 (→ 3e16bfae) と #71 (→ dc4eb4d7) の変更を本 PR でまとめて取り込み、
両 PR は本 PR merge 後にクローズする想定。

- 当リポジトリの対応: #70・#71 の follow-up commit を本 PR に積み直し、
  `metadata.upstream-sha` を 6634aff3 に更新（bot commit）。
- ATTRIBUTION.md: 更新不要。

### 2026-12-14 — upstream dc4eb4d7 (PR #71)

3e16bfae → dc4eb4d7 の sync。PR #70 (→ 3e16bfae) の内容も含めて本 PR で
取り込むため、#70 は本 PR merge 後にクローズする想定。

- upstream の変更点: 終了条件の文に「every fact looked up」を追加
  （upstream #1574 "grilling: done means every fact looked up"）。
  事実の調査を残したまま session を終えないことを明示する意図。
- 当リポジトリの対応: 同じ句を追加して取り込み（~80 char 幅で re-wrap）。
  `metadata.upstream-sha` を更新（bot commit）。
- ATTRIBUTION.md: 更新不要。

### 2026-12-07 — upstream 3e16bfae (PR #70)

255351f0 → 3e16bfae の sync。

- upstream の変更点: 事実調査の段落から「Don't block on it: a running
  exploration is an unsettled prerequisite, ... ask the rest of the frontier
  now.」の 1 文を削除（upstream #1553 "grilling: stop asking questions while
  sub-agents explore"）。sub-agent の調査中に残りの frontier を先に質問する
  運用をやめる意図。
- 当リポジトリの対応: 同じ 1 文を削除して取り込み。ローカル独自の
  「look it up yourself, and dispatch a sub-agent ... when the search is broad
  enough to be worth it」の言い回しと ~80 char 幅の wrap 方針は維持。
  `metadata.upstream-sha` を更新（bot commit）。
- ATTRIBUTION.md: 更新不要。
- 補足: 前回の PR #69（4ae2317d → 255351f0）は `grilling` 配下に upstream
  差分がなく、`metadata.upstream-sha` の更新のみだった（NOTES 未記載分）。

### 2026-11-02 — upstream 4ae2317d (PR #65)

5beb35b0 → 4ae2317d の sync。

- upstream の変更点: 事実調査の sub-agent 指示に "with a fresh context window"
  を追加（1 文の語句追加のみ）。
- 当リポジトリの対応: 該当箇所（sub-agent を dispatch する文）に同句を取り込み
  （~80 char 幅の wrap 方針は維持）。`metadata.upstream-sha` を更新。
- ATTRIBUTION.md: 更新不要。

### 2026-10-25 — upstream 5beb35b0 (PR #64)

49dd158d → 5beb35b0 の sync。

- upstream の変更点: `skills/productivity/grilling` 配下に差分なし。
  この区間の変更は `in-progress/chief-of-staff`（wiki 記憶の追加）のみで
  `grilling` には無関係。取り込むべき本文変更はなし。
- 当リポジトリの対応: `metadata.upstream-sha` の更新のみ（bot commit）。
- ATTRIBUTION.md: 更新不要。
- SkillSpector: 本文変更なしのため手動監査は省略し CI に任せる。

### 2026-10-12 — upstream 49dd158d (PR #62)

c55ee460 → 49dd158d の sync（PR #61 の 24fe0ef7 は #62 に置き換えられクローズ）。

- upstream の変更点: `SKILL.md` に 1 文追加のみ。
  「Word each question so "yes" accepts your recommended answer.」
  （質問文を「yes」で推奨回答を受け入れられる形にする。upstream #706）。
- 当リポジトリの対応: 上記 1 文を round フォーマット例の直後に取り込み
  （~80 char 幅の wrap 方針は維持）。`metadata.upstream-sha` を更新。
- ATTRIBUTION.md: 更新不要。
- SkillSpector: 追加文は無害な文体指示のみのため、手動監査は省略し CI に任せる。

### 2026-09-20 — upstream c55ee460 (PR #59)

3cca18b3 → c55ee460 の sync。

- upstream の変更点: `skills/productivity/grilling/SKILL.md` は 3cca18b3 と
  c55ee460 で完全一致（バイト単位で同一。diff なし）。この区間の upstream
  commit は `retro` skill の `deterministic-checks` 更新と新設の `pr` skill
  （`in-progress/pr`）関連のみで、`grilling` には無関係。取り込むべき本文
  変更はなし。
- 当リポジトリの対応: `metadata.upstream-sha` の更新のみ（bot commit）。
  本文・frontmatter のそれ以外の変更なし。
- ATTRIBUTION.md: 更新不要（PR #44 の判断を継続）。
- SkillSpector: 本文変更なしのため追加の手動監査は実施せず、CI の静的
  スキャン任せとする。
- 次回 sync 時の注意: 差分を見るときは `grilling` を見ること。

### 2026-09-06 — upstream 3cca18b3 (PR #58)

6654f6b6 → 3cca18b3 の sync。

- upstream の変更点: `skills/productivity/grilling/SKILL.md` は 6654f6b6 と
  3cca18b3 で完全一致（バイト単位で同一。diff なし）。この区間の upstream
  commit は `CLAUDE.md` の記述更新と `scripts/link-skills.sh` の
  `misc/` 除外対応のみで、`grilling` には無関係。取り込むべき本文変更はなし。
- 当リポジトリの対応: `metadata.upstream-sha` の更新のみ（bot commit）。
  本文・frontmatter のそれ以外の変更なし。
- ATTRIBUTION.md: 更新不要（PR #44 の判断を継続）。
- SkillSpector: 本文変更なしのため追加の手動監査は実施せず、CI の静的
  スキャン任せとする。
- 次回 sync 時の注意: 差分を見るときは `grilling` を見ること。

### 2026-08-30 — upstream 6654f6b6 (PR #55)

5b15a47f → 6654f6b6 の sync。

- upstream の変更点: `skills/productivity/grilling/SKILL.md` は
  5b15a47f と 6654f6b6 で完全一致（バイト単位で同一。diff なし）。
  この区間の upstream commit はリポジトリ内の別スキル (`skills/in-progress/retro`
  の新設) のみで、`grilling` には無関係。取り込むべき本文変更はなし。
- 当リポジトリの対応: `metadata.upstream-sha` の更新のみ（bot commit）。
  本文・frontmatter のそれ以外の変更なし。
- ATTRIBUTION.md: 更新不要（PR #44 の判断を継続）。
- SkillSpector: 本文変更なしのため追加の手動監査は実施せず、CI の静的
  スキャン任せとする。
- 次回 sync 時の注意: 差分を見るときは `grilling` を見ること。

### 2026-08-23 — upstream 5b15a47f (PR #54)

068b6e0c → 5b15a47f の sync。

- upstream の変更点 (upstream PR #917 "Separate questions in a round with an
  HR"): フォーマット例を 1 問だけのものから、`---` で区切った 2 問構成の
  ラウンド全体を示す例に拡張。あわせて見出し文言も
  "Each question should be formatted like so:" →
  "Format a round like so:" に変更。ロジック・frontmatter の変更はなし。
- 当リポジトリの対応: 同じ変更をローカルの再ラップ済み本文にも適用した
  （見出し文言の変更、および Q1 の後に `---` 区切りと Q2 の例を追加）。
  本文冒頭で「フロンティア全体を 1 ラウンドでまとめて聞く」ことは既に
  明記済みのため、意味的な矛盾はない。
- `allowed-tools` / `model` / `effort` / `metadata` / attribution コメント /
  ~80 char re-wrap は従来どおり維持。
- ATTRIBUTION.md: 更新不要（PR #44 の判断を継続）。
- SkillSpector: 例のフォーマットのみの変更でツール権限や挙動に変化はない
  ため、CI の静的スキャン任せとし追加の手動監査は実施せず。
- 次回 sync 時の注意: 差分を見るときは `grilling` を見ること。

### 2026-08-18 — upstream 068b6e0c (PR #53)

84fdeffd → 068b6e0c の sync。

- upstream の変更点: 本文中の em dash (`—`) をコロン / セミコロンに置き換える
  句読点クリーンアップのみ（"standardizes skill-invocation punctuation for
  clearer plain-text/AI reading" 系のリポジトリ横断コミットの一部）。
  frontmatter・ロジックの変更はなし。
- 当リポジトリの対応: 同じ置き換えをローカルの再ラップ済み本文にも適用した
  （4 箇所: "settled — the questions" → "settled: the questions"、
  "reshapes the tree — settled" → "reshapes the tree: settled"、
  "worth it — don't ask" → "worth it; don't ask"、
  "wait for the result — ask" → "wait for the result; ask"、
  "user's — put each" → "user's: put each"）。
  独自に緩めた「事実調査は自分で / 範囲が広いときは sub-agent」の文面は
  upstream 側でも変更されていないため維持。
- `allowed-tools` / `model` / `effort` / `metadata` / attribution コメント /
  ~80 char re-wrap は従来どおり維持。
- ATTRIBUTION.md: 更新不要（PR #44 の判断を継続）。
- SkillSpector: CI の `skillspector` チェックが green（句読点のみの変更で
  ツール権限や挙動に変化なしのため、追加の手動監査は実施せず）。
- 次回 sync 時の注意: 差分を見るときは `grilling` を見ること。

### 2026-08-13 — upstream 84fdeffd (PR #44) / `grill-me` → `grilling` に改名

be55a797 → 84fdeffd の sync。**upstream が grill-me を分割した**ため、
本文をまるごと差し替え、併せてスキル名も upstream 側の実体に合わせた。

- upstream の再編: `skills/productivity/grill-me/SKILL.md` は
  `description: A relentless interview to sharpen a plan or design.` /
  `disable-model-invocation: true` と本文 1 行 ``Run a `/grilling` session.``
  だけのランチャーに縮小され、実体が新スキル
  `skills/productivity/grilling/SKILL.md` に移った。同時に本文も大幅改稿。
- 当リポジトリの対応: **`grilling` だけを取り込み、ランチャーは持たない**。
  upstream の `grill-me` は `/grill-me` という別名を用意するためだけの
  スタブで、`grilling` の description が "grill" 系トリガーを含むため、
  ランチャーが無くても自動発火・`/grilling` 起動とも成立する。
  1 スキル単位で配布する当リポジトリで 2 本に分ける利点がない。
  `disable-model-invocation: true` も不採用 (自動発火を残したい)。
- 改名の実務: `skills/grill-me/` → `skills/grilling/`、
  `customizations/grill-me/` → `customizations/grilling/`、
  `install-sets/common.txt` のエントリ、`markdown-check` / `teach-me` /
  `review-loop` 本文中の言及も更新した。**インストール済みマシンでは
  古い `grill-me` が残るので手で消すこと**。
- `description` は upstream `grilling` の内容に寄せつつ、"grill me" という
  トリガー語を明示して従来の呼び出し方を維持した。
- 取り込んだ本文の変更点 (upstream `grilling` 由来):
  - 「1 問ずつ聞く」→ **rounds / frontier 方式**。前提が解決済みの質問を
    frontier としてまとめて 1 ラウンドで出し、回答を待ってから再計算する。
  - 質問の書式を明示 (`❓ **Q1** - **<title>**: ...` と `➡️ <推奨案>`)。
  - 事実調査は「ユーザーに聞かずエージェント側が取りに行く」、調査中の
    ブロックを避け downstream の質問だけ待たせる、という指示を追加。
  - 終了条件が「frontier が空」に明文化され、ユーザーの合意確認までは
    実装に着手しないことが明示された。
- ローカルで調整した点:
  - 事実調査の一文: upstream は無条件に「sub-agent を dispatch しろ」だが、
    数回のツール呼び出しで済む調査まで委譲するのは
    グローバル CLAUDE.md の委譲方針に反するため、
    「自分で調べる / 範囲が広いときは sub-agent」に緩めた。
  - `allowed-tools` に `Agent` を追加。sub-agent の記述を残す以上、
    ツールが無いと指示が実行不能になる (2026-08-13 の `Task` と同じ穴)。
    なお 2026-08-13 に外したのは「自分の作業を検証させる subagent」であり、
    ここでの事実調査の委譲は Opus 5 の指針とは衝突しない。
  - コードブロックに言語指定 `text` を付与 (markdownlint MD040 対策)。
  - 本文を ~80 char に re-wrap。attribution コメント、`license: MIT` /
    `metadata` ブロック、`model: sonnet` / `effort: high` は従来どおり維持。
- `metadata.upstream-path` を `skills/productivity/grill-me` →
  `skills/productivity/grilling` に変更。本文の出所を指す情報フィールドで、
  `check_upstreams.py` は repo HEAD の SHA しか見ないため sync 動作には影響しない。
- セキュリティスキャン (SkillSpector v2.9.4, `--no-llm`): **8/100 LOW / SAFE**。
  MEDIUM の EA2 (Autonomous Decision Making) が 1 件、「事実は自分で調べる」の
  行に出たが誤検知と判断した。決定は必ずユーザーに戻す設計
  (`The _decisions_ are the user's` / `Do not act on it until the user confirms`)
  で、ツールも読み取り系に限られている。ゲート (>50) は通るため baseline には
  登録せず、シグナルとして残す。
- 次回 sync 時の注意: 差分を見るときは `grill-me` ではなく **`grilling`**
  を見ること。upstream の `grill-me` はランチャーのままのはず。

### 2026-08-13 — upstream be55a797 (PR #35)

aaf2453f → be55a797 の sync。事後記録 (当時 NOTES への追記が漏れていた)。

- 確認: upstream の `skills/productivity/grill-me/SKILL.md` は aaf2453f と
  be55a797 で**完全一致**。取り込むべき本文変更はなし。
- 変更は `metadata.upstream-sha` の更新 (bot commit) のみ。

### 2026-08-13 — ローカル変更のみ（upstream sync ではない）

独自セクション `## Checkpoint evaluation` を **削除**した。upstream との
差分を減らす方向の変更で、`upstream-sha` は aaf2453f のまま据え置き。

- 削除理由: Claude Opus 5 のプロンプティング指針
  (<https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5>)
  が「サブエージェントを自分の作業の検証・二重チェックに使わない」
  「明示的な検証指示は over-verification を招く」としており抵触するため。
  加えて本文が指定していた `Task` ツールは現行ハーネスに存在せず
  (`Agent` が該当)、指示自体が実行不能だった。
- 併せて frontmatter の `allowed-tools` から `Task` を除去し
  `Read, Glob, Grep` に縮小。
- 維持: attribution コメント、`license: MIT` / `metadata` ブロック、
  ~80 char re-wrap。
- 次回 sync 時の注意: 本セクションは upstream 由来ではないため、
  upstream 側に対応する記述は存在しない。復活させないこと。

### 2026-06-02 — upstream aaf2453f (PR #32)

651eab03 → aaf2453f の sync。

- 確認: upstream の `grill-me/SKILL.md` 本文は 651eab03 と aaf2453f で完全一致。
  取り込むべき本文変更はなし。
- upstream の唯一の関連変更はリポジトリ再編で、skill の置き場所が
  `grill-me/` → `skills/productivity/grill-me/` に移動した。
- 維持（既存カスタマイズ）: frontmatter 追加分、attribution コメント、
  独自セクション `## Checkpoint evaluation`、~80 char re-wrap をすべて継続。
- 追加/変更:
  - `metadata.upstream-sha` を aaf2453f に更新（bot commit）
  - `metadata.upstream-path` を `grill-me` → `skills/productivity/grill-me`
    に修正（upstream の移動に追従。SHA 算出には未使用の情報フィールドだが
    今後の diff 確認のため正確に保つ）
- ATTRIBUTION.md: grill-me は専用 ATTRIBUTION.md を持たず、attribution は
  本文先頭のコメントと `license: MIT` / `metadata` で表現しているため更新不要。
- 補足: #26–#31 は同じ 651eab03 起点の旧 weekly sync PR。本 PR (#32) が
  最新 SHA を取り込むため、merge 後にまとめてクローズした。

### 2026-04-17 — upstream 651eab03 (PR #7)

初回 sync。この時点で既に積まれていた独自変更を記録する。

- 採用: upstream `mattpocock/skills` の `grill-me` 本文ロジックを 651eab03 時点でそのまま取り込み
- 維持（既存カスタマイズ）:
  - Frontmatter 追加: `allowed-tools: Read, Glob, Grep, Task` / `model: sonnet` /
    `effort: high` / `license: MIT` / `metadata` ブロック
    (`origin`, `upstream`, `upstream-path`, `upstream-ref`)
  - Body 先頭の attribution コメント
    `<!-- Based on https://github.com/mattpocock/skills ... -->`
  - 独自セクション `## Checkpoint evaluation`（Sonnet ループの要所で
    Opus subagent による監査をかける運用）
  - 本文を ~80 char 幅に re-wrap（内容変更なし）
- 追加/変更:
  - `metadata.upstream-sha` を 651eab03 に設定（bot commit）
  - `metadata.upstream-path` を `skills/grill-me` → `grill-me` に修正
    （mattpocock/skills はリポジトリ直下に skill を置いているため）
