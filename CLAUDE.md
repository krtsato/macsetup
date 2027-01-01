# CLAUDE.md

macOS 自動セットアップリポジトリ。Ansible ＋ シェルスクリプト ＋ Makefile で新しい Mac を開発環境にする。
設定ファイル自体は別リポジトリ（`~/dev/me/dotfiles`）が持ち、ここは**入れる手順**だけを持つ。

このファイルが AI エージェント向けの正本。`AGENTS.md` と `.github/copilot-instructions.md` はここへのシンボリックリンク
（壊さない）。人間向けの手順は次のファイルにあり、ここへ複製しない。

| 知りたいこと | 読む場所 |
| --- | --- |
| 新しい Mac を用意する手順・命令の一覧・ロール・手動作業 | [README.md](README.md) |
| 買い替えで夜間の自動実行を移す手順（14 手順・戻し方） | [docs/cutover.md](docs/cutover.md) |
| 点検 `make doctor` の見るものと PHASE ごとの期待 | [docs/doctor.md](docs/doctor.md) |
| 秘密と記録を運ぶ `make secrets-*` の動きと決まり | [docs/secrets.md](docs/secrets.md) |
| 入れるパッケージの一覧 | [.github/instructions/auto-setup/auto-setup.md](.github/instructions/auto-setup/auto-setup.md) |

## コマンド

```sh
# 初回セットアップ（Homebrew + Ansible 導入 → プレイブック実行）
make setup ANSIBLE_FLAGS='--ask-become-pass'

# プレイブック単体
make playbook ANSIBLE_FLAGS='--ask-become-pass'

# 点検（読むだけ。PHASE は pre-import / cutover / ready、既定 ready）
make doctor PHASE=ready

# 秘密と記録を暗号化イメージで運ぶ（list は読むだけ。合言葉は hdiutil が端末で尋ねる）
make secrets-list
make secrets-export OUT=<リポジトリの外の絶対パス.dmg>
make secrets-import IMAGE=<絶対パス.dmg>
make secrets-restore IMAGE=<絶対パス.dmg>
make secrets-recover   # 強制終了で止まった import・restore の跡を配置前へ戻す

# 切り替えの道具（どちらも読むだけ。手順は docs/cutover.md）
make cutover-trial                                  # 試し実行の gh workflow run を出す（起動はしない）
make cutover-check SINCE=<YYYY-MM-DD> RUNNERS=<新しい Mac の runner の名前,… または末尾>   # 完了の一覧（確認対象 29 件）の判定

# Markdown lint（編集後に必ず）
npx markdownlint-cli2 --config ~/dev/me/dotfiles/.markdownlint.yaml <file>
```

## 実行フロー

`make setup` → `scripts/install-brew-ansible.sh`（bootstrap）→ `ansible-playbook ansible/exec.yaml`

## ロールの順序と依存

| 順 | ロール | すること |
| --- | --- | --- |
| 1 | `dotfiles_repo` | `~/dev/me/dotfiles` を clone/pull → コミット前の認証情報検査（`core.hooksPath`）を設定 |
| 2 | `homebrew` | `~/dev/me/dotfiles/brewfile.me` から `brew bundle` → dump で同期 |
| 3 | `macos` | `osx_defaults` / NVRAM でシステム設定 |
| 4 | `dotfiles` | `link-symbolic-dotfiles.sh` でシンボリックリンク作成 |
| 5 | `github` | `gh auth` 確認 ＋ SSH 鍵の生成・登録 |
| 6 | `repos` | 夜間の自動実行が前提にする手元の複製 10 本を、無いものだけ複製（場所は GitHub の変数から読む。既存は触らない） |
| 7 | `mcp` | dotfiles の `mcp/apply.py` で、場所ごとの MCP サーバーの設定（Claude Code・Codex）を書き出す。公開できない値（`~/.config/mcp-servers/values.json`）が無い間は、値の要るサーバーだけ抜けて先へ進む |
| 8 | `mise` | `install-mise-tools.sh` で言語ツール |
| 9 | `uv_tools` | `uv tool install` で版を固定した道具（NotebookLM の `nlm`） |
| 10 | `go` | `go install` でバイナリ |
| 11 | `npm` | `npm install -g` でグローバルパッケージ（textlint など） |
| 12 | `agent_skills` | `npx skills add -g` で他人が配布する agent skill（Herdr の `herdr`）。本体は `~/.agents/skills/` |
| 13 | `vscode` | `install-vscode-extensions.sh` で拡張機能 |
| 14 | `runners` | 自前の runner（GitHub Actions の self-hosted runner）6 体を登録し、常駐の設定（plist）まで作る。**起動は `runners_enabled=true` のときだけ**（既定は停止。動いているものは決して止めない） |
| 15 | `nightly_launcher` | `krtsato/watcher` を取得し、その `plan.json` の枠ごとに LaunchAgent を生成・登録。**読み込むのは `nightly_launcher_enabled=true` か、既に読み込み済みの枠だけ** |
| 16 | `moomoo` | OpenD（moomoo の API ゲートウェイ）のログ掃除 LaunchAgent を入れ、SDK のコンテナ image が無ければ作る。OpenD 本体は手で入れる |

`exec.yaml` に入らないロール: `doctor`（`ansible/doctor.yaml`）・`secrets`（`ansible/secrets.yaml`）。

順序には依存がある。

| ロール | 先に済んでいること |
| --- | --- |
| `repos` | `gh` の認証（5）の後 |
| `mcp` | dotfiles（1）と `repos`（6）の後（`~/dev/me` などの場所が無いと書き出せない） |
| `runners` | `gh` の認証（5）と複製（6）・mise（8）の後 |
| `nightly_launcher` | `gh` の認証（5）と `go`（10） |
| `moomoo` | trade-moomoo の複製（6） |
| `agent_skills` | dotfiles のリンク（4。`~/.claude` が実体のディレクトリだとリンクを張れない）と mise の node（8） |

## 壊してはいけない決まり

| 決まり | 理由 |
| --- | --- |
| **公開リポジトリ**なので、秘密の値・イメージ・ハッシュ・NotebookLM のプロファイル名をコミットしない・出力へ出さない | 公開されて漏れる |
| `make doctor` は**読むだけ**（全タスク `changed_when: false`）。`exec.yaml` に入れない | 点検が状態を変えると、点検の結果が信用できなくなる |
| runner と夜間の起動は**既定で停止**（`runners_enabled: false`・`nightly_launcher_enabled: false`）。動いているものは決して止めない | 旧い Mac と同じ夜を二重に起動しない |
| secrets の合言葉は Ansible を通さない（引数・環境変数にも渡さない）。`hdiutil` が端末で尋ねる | Ansible・ログ・プロセス一覧に合言葉が残る |
| 切り替えの道具（`cutover-trial`・`cutover-check`）は読むだけ。起動も書き込みもしない | 本番の仕事を誤って動かさない |
| 時刻・順序・依存・曜日の正本は watcher の `plan.json`。ここへ書き写さない | 2 か所に書けば片方が古くなる |
| `AGENTS.md` と `.github/copilot-instructions.md` は `CLAUDE.md` へのシンボリックリンクのまま | 正本を 1 つにする |

## パッケージを足すとき — 3 か所を揃える

| 順 | ファイル | 役割 |
| --- | --- | --- |
| 1 | `~/dev/me/dotfiles/brewfile.me` | **正本** |
| 2 | `ansible/roles/homebrew/vars/main.yaml` | Ansible 変数（ドキュメント参照用の一覧） |
| 3 | `.github/instructions/auto-setup/auto-setup.md` | ドキュメント |

**いずれもアルファベット順。** 1 つだけ直すと、残りが黙って古くなる。

**書くのはコマンド名ではなく formula 名。** 両者が違うものがある。たとえば Google Workspace の `gws` は
`googleworkspace-cli` で入れる。`brew install gws` は git リポジトリをまとめて扱う別の道具で、同じ `gws` を入れて衝突する。

## 夜間の起動 — 正本は watcher にある

投資のパイプラインは GitHub の定期実行ではなく**この Mac から**起こす（GitHub の予定は 12 分〜10 時間遅れ、
時刻を選べない）。つまり **Mac の設定がパイプラインの一部**で、買い替えて忘れると夜が丸ごと消える。

| | |
| --- | --- |
| **時刻・順序・依存・曜日の正本** | **`krtsato/watcher` の `cmd/nightly-launcher/plan.json`**。ここには書かない |
| `nightly_launcher` ロールがすること | その `plan.json` を読み、枠ごとに LaunchAgent を生成して登録する |
| 設計と運用 | [watcher の docs/launcher.md](https://github.com/krtsato/watcher/blob/main/docs/launcher.md) |

**`plan.json` を変えたら `make playbook` を流す。** LaunchAgent は設定時に時刻を書き出すので、
流し忘れると Mac は古い時刻で起き、夜間の起動は「枠の時刻から離れすぎています」と言って**毎晩何もしない**。
見張りが数日後に報告するが、気づくのは遅れる。

## runner と夜間の起動 — 停止した状態で用意する

新しい Mac では**登録と常駐の設定までを作り、起動しない**。
旧い Mac と同じ夜を二重に起動しないよう、起動は切り替えの手順（[docs/cutover.md](docs/cutover.md) の手順 11・12）で、
旧い Mac が空になったのを確かめてから行う。

```sh
# 切り替えの時だけ。runner と夜間の起動を起動する
make playbook EXTRA_VARS='runners_enabled=true nightly_launcher_enabled=true'
```

| 決まり | |
| --- | --- |
| 一覧 | `roles/runners/defaults/main.yaml` の `runners_list`。`roles/doctor/vars/main.yaml` の `doctor_runners` と同じ内容（足し引きしたら両方直す） |
| 名前 | `<ラベル>-<Mac の名前>`（`scutil --get LocalHostName`、`runners_name_suffix` で上書き）。`--replace` は使わない |
| 取得 | `runners_version`（既定 `latest`、`2.338.0` のように固定も可）の配布物を `gh api` で取り、リリース本文の SHA-256 と照合。一致しない・無いときは展開せず失敗。固定しても自動更新は有効 |
| 途中の跡 | `.runner` が無いのに置き場が空でないときは、検証していない `config.sh` へ鍵を渡さないよう失敗する（消すのは人） |
| 冪等 | `.runner` がある（登録済み）なら取得も登録もしない。この Mac で流しても既存の runner は止まらない |
| 雛形と plist | 実体のある `bin*/actions.runner.plist.template` と常駐側の plist を `SessionCreate=false`・`KeepAlive=true`・`ThrottleInterval=60` に直す（`files/patch-plist.sh`）。`KeepAlive` が無いと、長い通信断で session が失効した runner は 0 で終了し、launchd が起こし直さない（2026-11-21 に 2 体）。読み込み済みの plist を直しても読み込み直さない（実行中の job を殺すため）。反映待ちは点検（`ready`）が「読み込み済みの設定に KeepAlive が効いていない」で失敗として出す。自動更新で増える `bin.<版>` の雛形は元に戻るが、点検が見るのは常駐側の plist |
| `.path` | 先頭を mise の shims にする（無ければ作り、あれば残りを保って先頭に足す）。`.env` は触らない |
| 起動 | `runners_enabled` が真のときだけ `launchctl bootstrap` し、今回起動したものは GitHub 上で online になるまで待つ（`runners_online_timeout` 既定 120 秒・`runners_online_interval` 既定 5 秒。来なければ名前つきで失敗）。偽のときは何もしない |
| 夜間の起動 | plist は常に作る。読み込むのは `nightly_launcher_enabled` が真か、その枠が既に読み込み済みのとき（この Mac は `plan.json` の変更後に読み直す動きを保つ） |
| 登録鍵 | 使い捨て。`no_log: true` で、`config.sh` へ渡すだけ。ファイルにもログにも残さない |
| 検査 | `scripts/test-nightly-launcher.sh`（夜間の起動の読み込み規則 4 通り）と `scripts/test-runners.sh`（偽の `gh`・`launchctl`・`config.sh` で、登録の引数・鍵が出力に出ないこと・SHA 不一致での失敗・起動が 1 回だけ・online 待ち・版の固定・途中の跡で止まること・登録済みで何もしないことを確かめる） |

## 切り替えの道具

手順書は [docs/cutover.md](docs/cutover.md)。道具は読むだけの 2 本で、起動も書き込みもしない。

| 項目 | 場所・決まり |
| --- | --- |
| 共有の部品 | `scripts/cutover-lib.sh`。完了の一覧 = 夜間の起動の予定表（watcher の `cmd/nightly-launcher/plan.json`）の仕事 ＋ 予定表に無い自前実行のワークフロー。runner を置くリポジトリは `roles/runners/defaults` の `runners_list` から読み、予定表とワークフローは各複製を `git fetch origin main` して **origin/main** から `git show` で読む（作業ツリーは読まない。複製・fetch・workflows の欠けは名指しで失敗。一覧を書き写さない） |
| `make cutover-trial` | `scripts/cutover-trial.sh`。`dry_run` の入力があれば `dry_run=true`（＋あれば `skip_audio`・`audio_dry_run`・件数=1）、入力が無く全 job の権限が**明示的に**読み取りだけなら入力なし（`permissions` の省略は対象外）。`dry_run` でも副作用が残るもの（`digest-author`・`note-author`・`daily-magazine-sync`・`daily-mediable-sync`・`ledger-sync`）は `cutover_trial_excluded` に理由つきで固定。出すだけ（今は試し実行 18・夜間 7） |
| `make cutover-check` | `scripts/cutover-check.sh`。各確認対象が SINCE 以降に新しい Mac の runner だけで成功したかを、run と**全ページの job** の `runner_name` で判定（空・旧い Mac の job が 1 つでもあれば数えない）。曜日限定は該当の曜日（日本時間）の run だけ数える。**同じワークフローを共有する確認対象は GitHub から見分けられない**ので、**1 晩**（各枠の `at`〜`deadline` の窓）に確認対象の数ぶんの新しい Mac での成功があり、窓に新しい Mac での成功以外の run（失敗・取り消し・実行中・旧い Mac での成功など）が無いときだけ全確認対象を done にする（別々の晩は足さない。`turnover-snapshot` 3・`daily-mediable-sync` 2・`valuation-snapshot` 2（枠 A と B））。pending があれば 0 以外で終わる |
| 検査 | `scripts/test-cutover.sh`（確認対象 29 件・試し実行 18 本・夜間 7 本を固定して定義の変化に気づく。判定の論理は偽の `gh`、読み先は一時の git リポジトリ） |

- 完了の判定に**試し実行は入れない**（run に入力は残らず、`dry_run` の成功も数えてしまう）。SINCE は試し実行の翌日にする
- ワークフローや予定表を意図して変えたら `scripts/test-cutover.sh` の期待を直す

## 点検 `make doctor`

`ansible/doctor.yaml`（ロール `doctor`）。読むだけで何も変更しない。見るものと PHASE ごとの期待は [docs/doctor.md](docs/doctor.md)。

| 項目 | 場所・決まり |
| --- | --- |
| 一覧の正本 | `ansible/roles/doctor/vars/main.yaml`（パス・分類・権限・用途・runner・入口ファイル。**中身の値は持たない**） |
| 点検の本体 | `ansible/roles/doctor/files/checks.sh`（グループごとに `FAIL\|`・`WARN\|` の行を出し、Ansible が溜めて最後に一覧と失敗にする） |
| PHASE | `doctor_phase` = `pre-import` / `cutover` / `ready`（既定 `ready`、不正値は即失敗） |
| テスト用の差し込み | `doctor_home`・`doctor_launchagents_dir`・`doctor_extra_config_files`・`doctor_clone_dir_overrides` |
| 壊して確かめる | `scripts/test-doctor.sh`（欠けた必須ファイル・存在しない複製・`SessionCreate=true` と `KeepAlive` の無い plist を名指しで検出するか） |

- **公開リポジトリなので**秘密の値・NotebookLM のプロファイル名を書かない。プロファイル名と複製の場所は GitHub の変数から実行時に読む
- 入口ファイルの一覧は、ワークフローの `$X_CLONE_DIR/...`・`git archive origin/main`・`git show` の使い方から導出する。呼び出し先が動いたらここも直す
- プロファイル名は `checks.sh` の shell 変数の中だけで持ち、出力・Ansible の変数へ出さない（`プロファイル1` などの別名で表示。`scripts/test-doctor.sh` が全出力を探して 0 件を確かめる）
- ログインは runner と同じ環境（`env -i` ＋ runner の `.path`）でも確かめる。キーチェーンのセッションの差は plist の `SessionCreate=false` の点検が受け持ち、launchd から起こした process での確認は切り替えの試し実行と夜間の本番でしかできない（launchd の仕事は作らない）
- OpenD は日本時間の日時で判定する。ready では土曜 01:30〜月曜 01:30 以外の閉鎖を失敗にする（`DOCTOR_NOW` / `doctor_now` で上書き可）
- GitHub の秘密 6 組は「移行に必須の組」であって全設定の棚卸しではない

## 秘密の持ち出し・持ち込み `make secrets-*`

動きと決まりの全体は [docs/secrets.md](docs/secrets.md)。`ansible/secrets.yaml`（ロール `secrets`）は入力 JSON を 0600 の一時ファイルへ書くだけ（`secrets_action=prepare`）。
本体は `ansible/roles/secrets/files/secrets.sh` で、Makefile が**端末へ繋いだまま直接実行**する（一時ファイルは recipe の trap で消す）。
**対話の端末から流す。Ansible・CI からは不可**（子プロセスは制御端末を持たず、`hdiutil` が合言葉を尋ねられない）。`exec.yaml` には入れない。

| 項目 | 場所・決まり |
| --- | --- |
| 一覧の正本 | `roles/doctor/vars/main.yaml` の `doctor_config_files`（複製しない）。`{profile}` は `NOTEBOOKLM_PROFILE` から実行時に展開し、`secrets.sh` の shell 変数の中だけで持つ（出力は `<プロファイル1>` の別名） |
| 動作 | `list`（表示のみ）/ `export`（旧い Mac。runner 6 体・夜間の起動 2 枠が読み込まれていたら拒否）/ `import`（衝突は 1 件でもあれば何も変えない。記録をたどって全部か何もなしか）/ `restore`（退避してから置換）/ `recover`（強制終了の跡を戻す） |
| 復旧 | 変更の前に意図を journal へ書く（書き込み先行）。復旧は実際の状態で各行を判断し冪等。跡（`.macsetup-import.*`）が残る間は import・restore を拒否して `make secrets-recover` を案内 |
| 停止の確認 | 読み込み済みの label・`.runner` が有るのに `.service` が無い・`bin*/Runner.Listener` が動いている、のどれでも拒否（確かめられなければ止まっているとみなさない） |
| 出力 | 全出力を別名への置き換えフィルタ経由にする（長い名前から）。道具のエラーのパスにも本物の名前を出さない |
| 合言葉 | 引数・環境変数で渡さない。`hdiutil` が端末で尋ねる。テスト専用で `SECRETS_TEST_STDINPASS=1`（標準入力の `-stdinpass`） |
| テスト用の環境変数 | `SECRETS_HOME`・`SECRETS_PROFILES_OVERRIDE`・`SECRETS_PATH_PREFIX`（偽の `launchctl`）・`SECRETS_TEST_FAIL_AFTER`・`SECRETS_TEST_SKIP_DOCTOR`・`SECRETS_TEST_KILL_AFTER_MOVE` |
| 壊して確かめる | `scripts/test-secrets.sh`（往復・衝突・途中の失敗・許可外・拒否・restore・取り外し・擬似端末での対話入力・出力に名前や中身が出ないこと） |

- **公開リポジトリなので**イメージ・秘密・ハッシュ・プロファイル名をコミットしない。イメージはリポジトリの外、権限 0600
- 運ぶのは許可一覧だけ（`.DS_Store`・`.lock` は除外）。Claude と gh のログインはキーチェーンにあり運ばない。watcher の `.launcher` の再開記録も運ばない

## 規約

### Ansible

- `ansible.builtin.shell` では **PATH を明示的に制限する**: `/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin`
- `changed_when` / `failed_when` を必ず定義し、冪等性を確保する
- sudo が必要なタスクは **askpass ヘルパーパターン**（一時ヘルパースクリプト経由）を使う
  — `ansible/roles/homebrew/tasks/main.yaml` 参照

### シェルスクリプト

- 先頭に `set -euo pipefail`
- ログは `log()` 関数で `==>` を付ける
- 非対話モードは環境変数（`SKIP_CONFIRM=1` など）で制御する

### 言語

**コメント・コミットメッセージ・ドキュメントはすべて日本語。**
文書とコメント、利用者に見えるメッセージには、この文書に無い造語（作業中だけ通じる呼び名・番号付きの工程名）を使わない。
読み手が知っている語（runner・OpenD・LaunchAgent・`make doctor` など）で書く。

### Markdown

編集後に必ず `npx markdownlint-cli2 --config ~/dev/me/dotfiles/.markdownlint.yaml <file>`。

## 変更後に流す検査

| 命令 | 確かめること |
| --- | --- |
| `scripts/test-repos.sh` | 手元の複製の取得 |
| `scripts/test-runners.sh` | runner の登録 |
| `scripts/test-nightly-launcher.sh` | 夜間の起動の読み込み規則 |
| `scripts/test-cutover.sh` | 切り替えの道具 |
| `scripts/test-secrets.sh` | 秘密と記録の持ち出し・持ち込み |
| `scripts/test-doctor.sh` | 点検（遅い） |
| `make doctor` | この Mac の点検で失敗 0 件 |

利用者に見えるメッセージを変えたら、それを確かめるテスト（`scripts/test-*.sh`）の期待も同じ変更で直す。

## ディレクトリ構成

```text
macsetup/
├── Makefile                    # オーケストレーション
├── docs/
│   ├── cutover.md              # 切り替えの手順書
│   ├── doctor.md               # 点検 make doctor の詳細
│   └── secrets.md              # 秘密と記録を運ぶ make secrets-* の詳細
├── ansible/
│   ├── exec.yaml               # メインプレイブック（ロールの順序はここ）
│   ├── doctor.yaml             # 点検プレイブック（読むだけ）
│   ├── secrets.yaml            # 秘密と記録の持ち出し・持ち込み
│   ├── hosts                   # localhost のみ
│   └── roles/                  # 18 ロール
│       ├── dotfiles_repo/      # dotfiles の clone/pull + hooks 設定
│       ├── homebrew/           # Brewfile によるパッケージ管理
│       ├── macos/              # macOS システム設定
│       ├── dotfiles/           # シンボリックリンク作成
│       ├── github/             # GitHub CLI 認証 + SSH 鍵
│       ├── repos/              # 夜間の自動実行が前提にする手元の複製
│       ├── mcp/                # 場所ごとの MCP サーバーの設定（正本は dotfiles の mcp/servers.json）
│       ├── mise/               # 言語ツール
│       ├── uv_tools/           # 版を固定した uv の道具（nlm）
│       ├── go/                 # Go バイナリ
│       ├── npm/                # グローバルパッケージ
│       ├── agent_skills/       # 他人が配布する agent skill（herdr）
│       ├── vscode/             # VSCode 拡張機能
│       ├── runners/            # 自前の runner の登録と常駐設定（起動は切り替えの時だけ）
│       ├── nightly_launcher/   # 夜間の起動の LaunchAgent
│       ├── moomoo/             # OpenD のログ掃除と SDK の image
│       ├── doctor/             # 点検（exec.yaml には入れない）
│       └── secrets/            # 秘密の持ち出し・持ち込み（exec.yaml には入れない）
└── scripts/                    # Ansible から呼び出されるスクリプト群と、切り替えの道具（cutover-*.sh）
```
