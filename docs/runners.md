# runner と夜間の起動

この Mac で動く GitHub Actions の runner と、投資のパイプラインを決まった時刻に起こす LaunchAgent の説明です。

## 起動する — 切り替えの時だけ

新しい Mac では、runner（`runners`）と夜間の起動（`nightly_launcher`）は**登録と常駐の設定まで作り、起動しません**
（旧い Mac と同じ夜を二重に起動しないため）。旧い Mac が止まって空になったのを確かめてから、次を流します。

```sh
make playbook EXTRA_VARS='runners_enabled=true nightly_launcher_enabled=true'
```

登録済みの Mac（この Mac など）で既定のまま流しても、動いている runner は止まりません。

## 夜間の起動

夜間の起動とは、決まった時刻に投資のパイプラインを起こす LaunchAgent（`nightly_launcher` ロールが作ります）です。
投資のパイプラインは、GitHub の定期実行ではなく**この Mac から**決まった時刻に起こします
（GitHub の予定は 12 分〜10 時間遅れ、時刻を選べないため）。つまり **Mac の設定がパイプラインの一部**で、
買い替えて設定を忘れると夜が丸ごと消えます。

| | |
| --- | --- |
| **時刻と順序の正本** | **`krtsato/watcher` の `cmd/nightly-launcher/plan.json`**。ここには書きません |
| ロールがすること | その `plan.json` を読み、**枠ごとに** LaunchAgent を生成して登録する |
| 設計と運用 | [watcher の docs/launcher.md](https://github.com/krtsato/watcher/blob/main/docs/launcher.md) |

**正本をここに置かないのは、2 か所に書けば必ず片方が古くなるからです。** 時刻・順序・依存・曜日は
夜間の起動のコードが解釈するものなので、そのコードの隣に置いています。

**`plan.json` を変えたら `make playbook` を流してください。** LaunchAgent は設定時に書き出されるので、
流し忘れると Mac は古い時刻で起き、夜間の起動は「枠の時刻から離れすぎています」と言って**毎晩何もしません**。
見張り（`krtsato/watcher`）が数日後に報告しますが、気づくのは遅れます。

## 保守する人向けの決まり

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
