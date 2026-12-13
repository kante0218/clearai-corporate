# SEO改善ログ

このファイルはclearai.jpのSEO週次改善ルーチン（監査→改善PR→Slack報告）の引き継ぎ記録。毎回の実行で追記する。

---

## 2026-12-13（初回実行）

### ⚠️ 実行上の重大な制約

本番サイト `clearai.jp` へのネットワークアクセスがこのセッションの実行環境ポリシーでブロックされていた（`curl`は403、`WebFetch`はDNS解決失敗）。そのため本ルーチンが必須とする「変更対象URLごとの本番HTML取得・差分確認（実装前後）」が**実行できなかった**。

- 影響: 本文（body）コンテンツに触れる変更は今回見送った。今回実装したのはリポジトリ内の静的監査のみで判断できる、メタデータ・内部リンクの技術的修正に限定している。
- `googleapis.com`（PageSpeed Insights API）へは到達できたが、キー不要枠で`429 Too Many Requests`が継続し、Core Web Vitals測定は実施できなかった。
- 次回以降、ネットワークポリシーで`clearai.jp`を許可するか、本PRの内容を人手で本番HTMLと突き合わせてからマージすることを推奨。

### 監査方法

- 本番クロールが不可のため、`src/app/`以下のmetadata・JSON-LD・内部リンク構造をリポジトリ内で静的監査。
- 検索意図ギャップはWebSearchで「AI内製化研修」「ヒューマノイドロボット レンタル 法人」「AI導入コンサルティング 中小企業 費用」を調査。

### 監査で見つけた問題（新規発見）

1. **`/service`（事業内容一覧）の内部リンク欠落・構造化データ不整合【対応済み】**
   `src/app/service/layout.tsx`のJSON-LD `ItemList`と meta description は「7事業（システム・ソフトウェア開発、ロボットレンタル、AIO、Codex研修、ホームページ制作、SNS運用代行、Googleマップ・MEO支援）」を宣言していたが、`src/app/service/page.tsx`の実際の表示内容（`SERVICES`配列）には4事業（システム・ソフトウェア開発、ロボットレンタル、Codex研修、MEO事業）しかなかった。
   - `/ai-consulting`・`/sns-management`・`/website-production`・`/aio`の4ページは、サイト内で`/service`・ホームページ・ヘッダーナビからのリンクが一切なく、`/flow`や`/faq`など1〜2箇所からしか到達できない孤立ページだった。
   - MEO事業の表示リンクは`/web-marketing`を指していたが、同じレイアウトのJSON-LDは`/meo`を指しており、このページ単体でも構造化データと表示内容が食い違っていた。
   - **対応**: `SERVICES`配列にSNS運用代行・ホームページ制作・AIOの3件を追加（コピーは各ページ自身のmetadata description・本文の既存文言のみを根拠とし、数値・実績の新規創作はなし）。MEO事業のリンク先を`/meo`に修正し、このページ内のJSON-LDとの整合を取った。AIコンサルティングは既存の「7事業」宣言に含まれていないため、今回は追加せず据え置き（下記Not Implemented参照）。

2. **`/web-marketing` と `/meo` の重複コンテンツ・canonical方針の不整合【未対応・要判断】**
   両URLは同一コンポーネント（`MeoContent`）で同一内容を表示し、それぞれが自己参照canonicalを持ち、両方が`sitemap.xml`にpriority 0.9で掲載されている。さらにサイト内の参照先が割れている：
   - `/web-marketing`側：`Header.tsx`、`Footer.tsx`、`HomeContent.tsx`、ルート`layout.tsx`のJSON-LD（`SiteNavigationElement`・`Offer`×2）、`sitemap-page`、お問い合わせフォームの`validators.ts`
   - `/meo`側：`meo/apply`、`meo/terms`、`service/layout.tsx`のJSON-LD `ItemList`
   どちらを正とすべきかはGoogle Search Consoleの実際の表示・クリック実績を見ないと判断できないため、**今回はcanonicalの変更を見送った**（本番アクセス不可のため実測確認もできなかった）。次回、Search Consoleで両URLのインデックス状況・クリックを確認してから、canonical統一とサイト内リンクの向き先統一を検討する。

3. **PageSpeed Insights（Core Web Vitals）計測不可**
   キー不要枠で`429 Too Many Requests`。APIキー取得を検討するか、次回別時間帯で再試行。

### 検索意図ギャップ（WebSearch調査メモ、取得日2026-12-13）

- **AI内製化研修**：競合記事は「内製化の主体は自社」「コンサルへの丸投げ失敗」を強調する解説記事が上位。clearaiの`/training/codex`は実務題材の実践研修という方向性で大きな乖離はなし。今回はアクション見送り。
- **ヒューマノイドロボット レンタル 法人**：競合（Robo Renta/FINEXT、GMO AI&ロボティクス商事）は「1泊から」「全国配送」「Unitree機体名の明示」を訴求。`/robot-rental`は既にUnitree R1・G1・Go2、1泊2日〜、補償付きを明記済みで競合と同水準。今回はアクション見送り。
- **AI導入コンサルティング 中小企業 費用**：競合メディアは「選び方・費用相場比較」の解説記事が多数（Know/Compare意図）。`/ai-consulting`は自社プラン・FAQは充実しているが、一般的な「選び方の観点」セクションが薄い可能性。本文追加は本番差分確認ができない今回は見送り、次回候補とする。

### 今回実施した改善

| # | 変更箇所 | 効果仮説 | 対象クエリ/ページ | 成功指標 | 次回確認方法 |
|---|---|---|---|---|---|
| 1 | `src/app/service/page.tsx`: SNS運用代行・ホームページ制作・AIOの3サービスを`/service`に追加リンク、MEO事業リンクを`/meo`に修正 | 孤立していた3サービスページへの内部リンク（PageRank・クロール導線）が増え、`/service`経由の発見・インデックス頻度が上がる。構造化データと表示内容の不整合解消によりリッチリザルト評価の信頼性が上がる | `/service`, `/sns-management`, `/website-production`, `/aio` | GSCで対象4ページのクロール頻度・インデックス状況、`/service`からの内部遷移数 | 次回実行時、GSCカバレッジレポートで4ページの状態を確認し、クロール頻度の変化を比較 |

### Blocked（2回以上指摘見込み・要判断のため今回見送り）

- `/web-marketing` と `/meo` のcanonical統一：`blocked_by` = GSCでの実績確認（本番アクセス不可のため今回未実施）。次回、GSCパフォーマンスレポートで両URLのクリック・表示を比較してから判断。

### 未対応の残課題（次回候補）

- AIコンサルティングを`/service`の8番目として追加するか（meta description「7事業」とJSON-LD `ItemList`の同時更新が必要）→ 事業側の意図確認が先。
- `/web-marketing` と `/meo` のcanonical・サイト内リンク向き先の統一（GSC確認後）。
- `/ai-consulting`に「選び方のポイント」セクションを追加する本文改善（検索意図ギャップ調査より）。
- PageSpeed Insights / Core Web Vitals計測（API 429のため未実施）。
- 本番HTML差分確認フロー自体：このセッションのネットワークポリシーで`clearai.jp`への到達性がない状態が続く場合、次回以降も同じ制約を受ける。ポリシー側の対応を推奨。
