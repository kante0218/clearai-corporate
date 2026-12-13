# 本番反映キュー

mainにマージされたSEO改善は、`vercel --prod`による手動デプロイまでは本番に反映されない。このファイルで未反映PRを管理する。

| PR | status | target_urls | expected_html_marker | verify_command |
|---|---|---|---|---|
| https://github.com/kante0218/clearai-corporate/pull/75 | open (draft) | /service | `<a href="/sns-management"`, `<a href="/website-production"`, `<a href="/aio"` が `/service` のHTMLに含まれる。MEO事業の`<a>`が`href="/meo"`になっている | `curl -sL https://clearai.jp/service \| grep -oE 'href="/(sns-management\|website-production\|aio\|meo)"'` |

## メモ

- 未反映SEO PRが3本以上溜まった場合は新規実装よりキュー整理・競合解消を優先する運用（今回は初回実行のため該当なし）。
- `verify_command`はこのセッションのネットワークポリシーで`clearai.jp`に到達できなかったため未実行。本番反映後、別環境またはポリシー許可後に実行して確認すること。
