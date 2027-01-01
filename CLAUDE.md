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

## ロール

役割・順序・依存は [docs/roles.md](docs/roles.md)。順序の正本は `ansible/exec.yaml`。`doctor` と `secrets` は `exec.yaml` に入れない。
ロールを足すときは、依存を確かめて `exec.yaml` へ入れ、同じ変更で `docs/roles.md` の表を直す。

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

## 触る前に読む文書

| 触る物 | 読む場所 |
| --- | --- |
| `roles/runners`・`roles/nightly_launcher` | [docs/runners.md](docs/runners.md) |
| `scripts/cutover-*.sh` | [docs/cutover-tools.md](docs/cutover-tools.md) |
| `roles/doctor` | [docs/doctor.md](docs/doctor.md) の「保守する人向けの決まり」 |
| `roles/secrets` | [docs/secrets.md](docs/secrets.md) の「保守する人向けの決まり」 |
| `roles/mcp` | dotfiles の `docs/mcp.md` |

`runners_list`（`roles/runners/defaults/main.yaml`）と `doctor_runners`（`roles/doctor/vars/main.yaml`）は同じ内容にする。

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
