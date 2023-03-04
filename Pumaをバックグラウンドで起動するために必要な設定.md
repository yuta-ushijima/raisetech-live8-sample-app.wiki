## 概要
- Pumaの5系からバックグラウンドで起動するデーモンオプションが削除されてしまったので、Linuxのsystemdを使ってバックグラウンド起動を行うようにするためのwkiです。

## puma.serviceの作成

まず、`/etc/systemd/system/puma.service`を次の内容で作成する

```
[Unit]
Description=Puma HTTP Server Accept Sockets

[Service]
Type=simple
User=ec2-user
WorkingDirectory=/var/www/rails/raisetech-live8-sample-app
ExecStart=//var/www/rails/raisetech-live8-sample-app/sbin/puma -C /var/www/rails/raisetech-live8-sample-app/config/puma.rb
Restart=always
PIDFile=/var/www/rails/raisetech-live8-sample-app/tmp/pids/puma.pid

[Install]
WantedBy=multi-user.target

[Socket]
ListenStream=3000
```

上記の内容でserviceを作成したら、設定ファイルをリロードする

```bash
$ sudo systemctl daemon-reload
```

EC2などのサーバー起動時にpuma.serviceを起動しておきたい場合は、次のコマンドを実行する

```bash
$ sudo systemctl enable puma.service
```

設定ファイルが正しければ、実行したい内容に合わせれそれぞれのコマンドを実行する

```bash
# puma.serviceの起動
systemctl start puma.service

# puma.serviceのステータスチェック
systemctl status puma.service

# puma.serviceの再起動
systemctl restart puma.service
```

## 参考
### Pumaリポジトリのdocs
- https://github.com/puma/puma/blob/6d8b728b42a61bcf3c1e4c698c9165a45e6071e8/docs/systemd.md
### 技術ブログなど
- https://morizyun.github.io/ruby/rails-tips-puma-systemd.html
- https://www.rochefort.dev/posts/puma-systemd/