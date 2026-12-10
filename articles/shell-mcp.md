---
title: "Desktop Commanderの代替に、ツール1個だけのMCPサーバをRustで作った"
emoji: "🐚"
type: "tech"
topics: ["個人開発", "MCP", "Rust", "Gemini"]
published: true
---

## 何を作ったか

MCP（Model Context Protocol）サーバ「shell-mcp」を作って公開しました。

- GitHub: https://github.com/souta-lab/shell-mcp

やっていることは単純で、ツールは `run_shell` の1個だけ。シェルコマンドを実行して、stdout・stderr・終了コードを返す。それ以外は一切ない。自宅 PC で systemd 常駐させていて、Web 版 Gemini のチャットや Task から自分のパソコンにつながる状態になっています。

もともとこの用途には Desktop Commander MCP を使っていました。その代替です。

## なぜ作ったか

理由は2つあります。

1つ目は、ツールが多すぎること。Desktop Commander はファイル操作やプロセス操作など30個以上のツールを持っていて、そのスキーマ定義だけで毎セッションかなりのコンテキストを食います。でも実際にやらせたいことは、ファイルを読む・書く、コマンドを回す、ビルドする、git を触る、の全部が結局シェルでできることでした。ツール1個にすれば、定義は引数5個と説明文少しで終わります。

2つ目は、Remote 版の経路。リモートで使う場合、呼び出しが提供元のリレーサーバを経由します。自分のパソコンのシェルを叩く経路が第三者のサーバを通るのは、やっぱり気持ちが悪い。自前で持てるものなら自前で持ちたい、というのが動機です。

## 設計: ツールは1個、引数は5個

`run_shell` の引数はこれだけです。

- `command`（必須）: 実行するコマンド文字列
- `shell`: 使うシェル。既定は `$SHELL` か `/bin/bash`。POSIX シェルは `-c`、PowerShell は `-Command`、cmd.exe は `/C` で実行
- `cwd`: 作業ディレクトリ
- `env`: 継承した環境変数にマージする環境変数
- `timeoutMs`: タイムアウト。0 で無制限、上限なし

地味に気を使ったのはプロセスの始末で、コマンドは自前のプロセスグループ（`setsid`）で起動し、タイムアウトしたらツリーごと `killpg` で落とします。子プロセスが残ってゾンビ化する、みたいな事故を避けるためです。あと、終了コードが非ゼロでも MCP のエラーにはしません。シェルの結果はシェルの結果としてそのまま返すのが自然、という判断です。

## 権限は最初から最大。守るのは入口だけ

このサーバには allowlist も sandbox も確認ステップもありません。サーバプロセスの OS 権限そのままで何でも実行できます。危ないと言えば危ない。

ただ、考え方として「中で細かく制限する」のではなく「入れる相手を入口で絞る」ほうを取りました。シェルへのアクセス権そのものなので、中途半端な制限リストで安心するより、認証と公開範囲で守るほうが正直だと思っています。公開するときは必ず TLS の内側（トンネルやリバースプロキシの後ろ）に置く前提です。

出力の上限も付けていません。でかい出力を返すコマンドを打てば、でかいまま返ってきます。普通の CLI でもそうだし、絞るのは打つ側の仕事だろう、というのが結論です（メモリを守るための保持上限だけは底に置いてあります）。

## 実測で比べてみた

机上の話だけだと弱いので、同じマシン（s0u7a-optiplex3060）上で shell-mcp と Desktop Commander を同時に実行して比べてみました。環境確認、エラー出力＋終了コードの検証（わざと終了コード 42 で終わるコマンド）、4秒待機するコマンド、の3パターンです。

| 比較項目 | shell-mcp（自作） | Desktop Commander |
|---|---|---|
| 出力の構造 | 標準出力・標準エラーを完全分離 | 標準出力と標準エラーが混在 |
| 終了コード | 明示的に取得可能（42 を正確に返却） | 返ってこない（成否判定が不確実） |
| 3秒超えの処理 | タイムアウト指定で1回で完結（4秒処理も1往復） | 3秒で打ち切られ、再取得の往復が必要 |
| 実行環境指定 | 作業ディレクトリ・環境変数を直接指定可能 | 指定不可（毎回 `cd` や変数定義が必要） |
| 軽快さ・トークン効率 | 1〜2ms、ツール定義が極小で迷わない | 約20ms、ツール数・説明文が膨大 |
| 特殊機能 | シェル実行に特化（シンプル） | 対話セッション、画像閲覧、PDF/Office編集 |

地味に効いたのは終了コードと stdout/stderr の分離で、「コマンドが成功したのか、どこで失敗したのか」をモデルが結果だけで判断できるようになりました。逆に、対話セッションや Office 編集みたいな特殊機能は shell-mcp にはありません。そこは割り切った部分です。

## 一番の学び: Web版Geminiの認証は「固定できない」

実装で一番時間を食ったのはシェル実行ではなく認証でした。

Web 版 Gemini のカスタムコネクタは、固定の Client ID / Secret を設定に埋め込む方式ではありません。接続してきたクライアントが、その場で動的に登録（Dynamic Client Registration）してくる前提の世界です。最初はここが分からなくて、「認証情報を固定して持たせる」設計で考えて詰まりました。

結局、OAuth 2.1 の認可サーバ側を自前で実装しています。

- `/.well-known/oauth-protected-resource` と `/.well-known/oauth-authorization-server` のメタデータ
- `POST /register`（動的クライアント登録、RFC 7591）
- `GET/POST /authorize`（持ち主のパスワードを貼るだけの小さなフォーム。認可コードは10分・単回・PKCE 紐づけ）
- `POST /token`（authorization_code + PKCE、refresh token はローテーション）

もう1つ工夫が要ったのが永続化です。動的登録はサーバが覚えていないと、再起動のたびにコネクタが切れて繋ぎ直しになります。なので登録されたクライアントと refresh token はファイル（権限 0600）に保存して再起動後も読み戻すようにしました。access token はメモリ上だけですが、切れても refresh で静かに再発行されるので実用上は問題になりません。

CLI 側（Gemini CLI や agy、Claude）向けには、静的な Bearer トークンで叩ける経路も補助として残してあります。ただし Web 経路がそれに依存することはありません。

## 使い方

サーバ側は systemd のユーザーサービスで常駐させるのが手軽です。

```ini
# ~/.config/systemd/user/shell-mcp.service
[Unit]
Description=shell-mcp (single-tool MCP server, full shell access)
After=network-online.target

[Service]
ExecStart=%h/.local/bin/shell-mcp
Environment=HOST=127.0.0.1
Environment=PORT=3000
Environment=SHELL_MCP_TOKEN=change-me
Environment=SHELL_MCP_PUBLIC_URL=https://your-tunnel-host.example
Restart=on-failure

[Install]
WantedBy=default.target
```

```sh
cargo build --release
cp target/release/shell-mcp ~/.local/bin/
systemctl --user daemon-reload
systemctl --user enable --now shell-mcp
```

`127.0.0.1:3000` を、Tailscale Funnel や Cloudflare Tunnel などで HTTPS で外に出します。僕は Tailscale Funnel で公開しています。

Gemini 側は、[カスタムコネクタ](https://gemini.google.com/customize/connectors)で「+ Custom」から MCP サーバ URL（`https://<公開ホスト>/mcp`）を登録し、Client ID と Client Secret は**空のまま**にします。開いた認可ページでオーナーパスワードを貼れば接続完了で、あとは普通のチャットや Task から `run_shell` が呼ばれるようになります。

## まとめ

- ツールは1個だけ。シェルでできることはシェルでやる、が一番コンテキストに優しい
- 権限は最大のままにして、守備は認証と公開範囲に寄せる
- Web 版 Gemini に繋ぐなら、認証は「固定できない」前提で、動的登録を受ける側の実装が要る

コードは全部公開してあるので、同じようなことをしたい人の参考になれば。

- shell-mcp: https://github.com/souta-lab/shell-mcp
