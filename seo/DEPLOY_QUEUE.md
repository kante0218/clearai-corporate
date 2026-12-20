# 本番反映キュー

mainにマージされたSEO改善は、`vercel --prod`による手動デプロイまでは本番に反映されない。このファイルで未反映PRを管理する。

| PR | status | target_urls | expected_html_marker | verify_command |
|---|---|---|---|---|
| https://github.com/kante0218/clearai-corporate/pull/75 | open (draft) | /service, 全ページ共通フッター（例: /, /about, /contact） | `/service`のHTMLに`<a href="/sns-management"`,`<a href="/website-production"`,`<a href="/aio"`、MEO事業の`<a>`が`href="/meo"`。全ページ共通フッターのHTMLに`<a href="/sns-management"`,`<a href="/website-production"`,`<a href="/aio"`（フッター内、`<footer`〜`</footer>`の範囲）。`/service`の本文に「7つの事業」の文言（「4つの事業」ではない） | `curl -sL https://clearai.jp/service \| grep -oE 'href="/(sns-management\|website-production\|aio\|meo)"'` および `curl -sL https://clearai.jp/ \| grep -A200 '<footer' \| grep -oE 'href="/(sns-management\|website-production\|aio)"'` |

## メモ

- 未反映SEO PRが3本以上溜まった場合は新規実装よりキュー整理・競合解消を優先する運用（2026-12-20時点で未反映SEO PRは1本のみのため該当なし）。
- `verify_command`はこのセッションのネットワークポリシーで`clearai.jp`に到達できなかったため、2026-12-13・2026-12-20とも未実行。本番反映後、別環境またはポリシー許可後に実行して確認すること。
- 2026-12-20: PR #75に追加コミットする形でフッター内部リンク修正・`/service`文言修正を取り込んだ（新規PRは作成していない）。target_urls・expected_html_markerを更新。
