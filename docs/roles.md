# ロールの役割と順序

`make setup`（`make playbook`）は、次の順に実行します。

| 順序 | ロール | 役割 |
| --- | --- | --- |
| 1 | `dotfiles_repo` | `~/dev/me/dotfiles` を clone/pull（Brewfile 取得含む） |
| 2 | `homebrew` | Brewfile でインストール → 同ファイルに dump |
| 3 | `macos` | `osx_defaults` で macOS 設定適用（ダークモード固定、キーリピート高速(InitialKeyRepeat=13/KeyRepeat=1)、トラックパッド速度最速、Dock アプリ初期化、Finder 表示(隠しファイル/拡張子/ステータスバー/パスバー)、バッテリー残量表示、スクショ保存設定(名前img/日付なし/~/Desktop/tmp)など） |
| 4 | `dotfiles` | `./scripts/link-symbolic-dotfiles.sh` を非対話実行 |
| 5 | `github` | gh ログイン確認 → `setup-github-ssh.sh` で鍵登録 |
| 6 | `repos` | 手元の複製 10 本（runner を置く 6 本・変数が指す 6 本・watcher の和）を無いものだけ SSH（`git@github.com:krtsato/<name>.git`）で複製。場所は、変数が指す 6 本は GitHub の repo variable `*_CLONE_DIR` を実行時に読み、残り 4 本は `repos_root` の下に置く。既存の複製は pull もせず、git でない・origin が違うときは止める |
| 7 | `mcp` | dotfiles の `mcp/apply.py` で、場所ごとの MCP サーバーの設定（Claude Code・Codex）を書き出す。公開できない値（`~/.config/mcp-servers/values.json`）が無い間は、値の要るサーバーだけ抜けて先へ進む |
| 8 | `mise` | `./scripts/install-mise-tools.sh` |
| 9 | `uv_tools` | `uv tool install` で版を固定した道具を入れる（NotebookLM の `nlm` 0.9.6。版は `roles/uv_tools/defaults`） |
| 10 | `go` | Go ツールを `go install`（mise shims を PATH に含めて実行） |
| 11 | `npm` | npm グローバルパッケージを `npm install -g`（mise shims を PATH に含めて実行）。textlint は Homebrew に formula がないため npm で導入する |
| 12 | `agent_skills` | 他人が配布する agent skill を `npx skills add <配布元> --skill <名前> -g` で入れる（Herdr の `herdr`）。入っていないものだけ。一覧は `roles/agent_skills/defaults` |
| 13 | `vscode` | `./scripts/install-vscode-extensions.sh` |
| 14 | `runners` | 自前の runner（GitHub Actions の self-hosted runner）6 体を登録し、常駐の設定（plist）まで作る。起動は `runners_enabled=true` のときだけ（既定は停止） |
| 15 | `nightly_launcher` | `krtsato/watcher` を取得し、その `plan.json` の枠ごとに LaunchAgent を生成して登録。読み込むのは `nightly_launcher_enabled=true` か、既に読み込み済みの枠だけ |
| 16 | `moomoo` | trade-moomoo の定義から OpenD（moomoo の API ゲートウェイ）のログ掃除 LaunchAgent を入れ、SDK のコンテナ image `moomoo-sdk:latest` が無ければ作る（Docker Desktop が動いていなければ知らせて先へ進む） |

別の命令で動くロール（`make playbook` には入りません）:

| ロール | 命令 | 役割 |
| --- | --- | --- |
| `doctor` | `make doctor` | 点検（読むだけ）。[docs/doctor.md](doctor.md) |
| `secrets` | `make secrets-*` | 秘密と記録の持ち出し・持ち込み。[docs/secrets.md](secrets.md) |

## 順序の理由

| ロール | 先に済んでいること |
| --- | --- |
| `repos` | `gh` の認証（5）の後 |
| `mcp` | dotfiles（1）と `repos`（6）の後（`~/dev/me` などの場所が無いと書き出せない） |
| `runners` | `gh` の認証（5）と複製（6）・mise（8）の後 |
| `nightly_launcher` | `gh` の認証（5）と `go`（10） |
| `moomoo` | trade-moomoo の複製（6） |
| `agent_skills` | dotfiles のリンク（4。`~/.claude` が実体のディレクトリだとリンクを張れない）と mise の node（8） |
