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

---

## 2026-12-20（2回目実行）

### ⚠️ 実行上の重大な制約（継続・2週連続）

前回に続き、今回も`clearai.jp`への到達がこのセッションの環境ポリシーでブロックされていた（`curl`は`CONNECT tunnel failed, 403`、`WebFetch`は`getaddrinfo ENOTFOUND`）。`googleapis.com`（PageSpeed Insights）へは到達できたが、今回も`429 Too Many Requests`でCore Web Vitalsは測定不可。**2週連続で同じブロッカー**のため、`blocked_by`として記録する：本番HTML差分確認・Search Consoleデータ・Core Web Vitals測定の3点は、このセッションのネットワーク／API許可設定が変わらない限り今後も実行できない。人による設定変更を推奨（Slackでも報告）。

このため今回も、本番HTMLで裏取りが必要な本文改稿は見送り、リポジトリ内の静的監査で高確度に判断できる修正のみ実施した。

### 前回把握

既存PR #75（`seo/2026-12-13-service-internal-links`、未マージ・draft）に本日分の変更を追加コミットする形で対応（新規PRを乱立させない運用に従った）。未マージSEO PRは1本のみのため、キュー整理優先の閾値（3本以上）には未到達。

### 監査で見つけた問題

1. **【新規発見・対応済み】Footer（全ページ共通）の事業リンクが4件のみで、7事業中3件（SNS運用代行・ホームページ制作・AIO）がフッターから到達不可**
   `src/components/Footer.tsx`の`services`配列は`softwareDev`/`robotRental`/`training`/`webMarketing`の4件のみ。一方`src/lib/i18n/translations.ts`にはフッター用に`sns`・`websiteProduction`・`aiConsulting`（AIOページ用ラベル）の翻訳キーが既に用意済みだが未使用だった。サイト全ページ下部に出るフッターからこの3サービスへの導線が欠けていたため、新規コピーを作らず既存の翻訳文言のみを使って3件を追加。
   - 効果仮説: サイト内で最も露出頻度が高いフッターに3事業への内部リンクが増えることで、クロール頻度とページ間のリンクエクイティ配分が改善する。
   - 対象クエリ/ページ: `/sns-management`, `/website-production`, `/aio`
   - 成功指標: GSCカバレッジでの3ページのクロール頻度・インデックス状況
   - 次回確認方法: GSCカバレッジレポートを確認し、前回（`/service`導線追加時）との変化を比較

2. **【新規発見・対応済み】`/service`のページ説明文が実際の表示件数と不一致（「4つの事業」）**
   前回PRで`SERVICES`配列は7件に増えたが、`PageHeader`の`description`文言「AIを現場で動く形にするために、**4つの事業**でご支援しています」が更新されておらず、実際に表示される7件と矛盾していた。表示件数に合わせて「7つの事業」に修正（新規の実績・数値の創作ではなく、既存の配列件数への同期）。

3. **【継続課題・引き続きBlocked】`/web-marketing`と`/meo`の重複コンテンツ**
   `blocked_by` = Search Console実績確認（本番・GSCともに到達不可のため今回も未実施）。今回追加で判明した事実：
   - 両ページの`<title>`・OGタイトルは完全一致（「Googleマップ・MEO支援」）。
   - `/meo`の`description`には実際の料金情報（月額30,000円・税別、最低契約期間6か月）が含まれるが、`/web-marketing`の`description`には料金記載がない → `/meo`の方が情報として新しい／詳しい可能性が高い。
   - サイト内リンクの重みは依然`/web-marketing`側が圧倒的に多い（Header固定ナビ、Footer、ホームページのロゴ付きカード、`sitemap-page`）。`/meo`側は`/meo/apply`・`/meo/terms`・`/service`のJSON-LD `ItemList`のみ。
   - 今回、フッターへの事業リンク追加にあたり、`/meo`を追加すると`/web-marketing`（既存リンク、ラベル「MEO事業」）と並んで実質同一内容への重複リンクになるため、**今回は`/meo`をフッターに追加しなかった**（問題を悪化させないための判断）。
   - 次回、GSCで両URLの表示・クリックを確認できる状態になった時点で、canonical統一・サイト内リンク向き先の統一（おそらく`/meo`への一本化、料金情報を含み`meo/apply`等の実務フローもこちらにあるため）を検討する。

### 検索意図ギャップ

前回（2026-12-13）のWebSearch調査から大きな変化が見られる新情報はなし。本番HTMLの本文を確認できないため、今回は新規のWebSearch調査は見送り、`/ai-consulting`の「選び方のポイント」セクション追加は次回以降（本番アクセスが回復し次第）の候補として維持する。

### 今回実施した改善

| # | 変更箇所 | 効果仮説 | 対象クエリ/ページ | 成功指標 | 次回確認方法 |
|---|---|---|---|---|---|
| 1 | `src/components/Footer.tsx`: 全ページ共通フッターにSNS運用代行・ホームページ制作・AIOへのリンクを追加（既存の未使用翻訳キーを使用） | サイト最大露出面のフッターからの内部リンクが増え、3ページのクロール頻度・インデックス安定性が改善する | `/sns-management`, `/website-production`, `/aio` | GSCカバレッジでの3ページのクロール頻度・インデックス状況 | GSCカバレッジレポートで前回・今回のクロール頻度を比較 |
| 2 | `src/app/service/page.tsx`: ページ説明文の「4つの事業」を実際の表示件数に合わせて「7つの事業」に修正 | ページ内の数値矛盾を解消し、E-E-A-Tの正確性シグナルを改善（ユーザー体験上の信頼性も向上） | `/service` | 該当なし（技術的正確性の修正） | 目視確認のみ |

### Blocked（2回以上指摘・未実装のため`blocked_by`を記録）

- **本番HTML差分確認・GSC確認・PageSpeed Insights計測が2週連続で実行不可**：`blocked_by` = このセッションの実行環境のネットワーク／API利用ポリシー。人による設定変更が必要。Slackで報告。
- **`/web-marketing`と`/meo`のcanonical統一**：`blocked_by` = GSC実績確認（2週連続未実施）。今回、料金情報の有無・内部リンク重みの追加証拠を収集済み（上記参照）。次回GSCが見られ次第、`/meo`への統一を軸に判断する。
- **AIコンサルティング（`/ai-consulting`）の孤立**：`blocked_by` = ナビゲーション構成の意図確認。`src/lib/i18n/translations.ts`に未使用の`navAiConsulting`（「AIコンサル・DX」）という翻訳キーが存在し、過去にヘッダーの別メニュー構成（`NavChild`型がdescription付きの子要素をサポート）でAIコンサルティングを含む複数事業を出していた可能性を示唆する。ただしヘッダー・フッターの現行ナビは意図的に4〜7事業に絞られているように見え、ここに割り込ませる判断は本番確認なしでは下せないため、今回も追加を見送った。

### 未対応の残課題（次回候補）

- `/web-marketing`と`/meo`のcanonical・サイト内リンク向き先の統一（GSC確認後、`/meo`への統一が有力）。
- AIコンサルティングをヘッダー・フッターのナビに含めるかの意図確認、および`/service`の8番目として追加するか。
- `/ai-consulting`に「選び方のポイント」セクションを追加する本文改善（本番アクセス回復後）。
- PageSpeed Insights / Core Web Vitals計測（API 429のため2週連続未実施）。
- **実行環境のネットワークポリシー**：`clearai.jp`・Search Console等への到達性を許可しない限り、本ルーチンの中核要件（本番HTML差分確認）を満たせない状態が継続する。
