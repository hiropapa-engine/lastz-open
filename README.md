# lastz-open

Last Z をアプリで開くためのリンクページです。

`index.html` を開くと、端末にインストールされている Last Z が起動します。
Discord などのメッセージにはアプリのリンクを直接置けないため、このページを経由します。

## ⚠️ index.html は手で編集しない

`index.html` は **生成物** です。埋め込まれている URL スキームは別リポジトリの設定値を
唯一の定義として生成しているため、ここを直接書き換えると設定と実物が食い違います。

変更するときは、生成元の設定を直してから再生成してください。

```bash
# 生成元 (adb-autopilot) 側で
python3 tools/build_launch_page.py --out <このリポジトリ>/index.html
```

- 定義値: `config/config.yaml` の `app_launch.scheme`
- 生成ロジック: `src/notify/launch_page.py`
- CLI: `tools/build_launch_page.py`

URL スキームは Last Z の提供元が決めるもので、予告なく変わることがあります。
変わった場合も、直すのは生成元の設定 1 行だけです。
