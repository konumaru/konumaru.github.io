---
title: "サイト公開後のSEO運用｜次に何を書くか、どこを直すか"
date: 2026-12-03T12:53:00+09:00
categories: ["marketing"]
tags: ["SEO", "テクニカルSEO", "Google Search Console", "Google Analytics"]
showtoc: true
tocopen: true
draft: false
---

## サイト公開後に繰り返すこと

自分なら、サイトを立ち上げたらまずLighthouseで代表ページを測る。記事を10本増やす前に、今の作りでGoogleが本文を読めるか、スマホで無理なく開けるかを確かめておきたい。ひな形や導線を変えたときも、同じページに戻って測る。

その後は競合を調べて、どの検索なら自分たちのページが選ばれそうかを考える。検索語の狙いが合ったかはSearch Console、訪れた人が予約まで進めたかはGA4を見る。競合調査から新しい記事を作る日も、GA4を見て既存ページの導線を直す日もある。

```mermaid
---
config:
  flowchart:
    nodeSpacing: 22
    rankSpacing: 36
    padding: 9
---
flowchart TD
    Check["Lighthouseで技術評価"] --> Publish["公開"]
    Plan["競合調査"] -->|記事を作る・磨く| Check
    GA["GA4<br/>回遊・予約"] -->|導線を直す| Check
    Publish --> SC["Search Console<br/>検索語・クリック"]
    SC -->|狙いを見直す| Plan
    Publish --> GA
```

## 1. Lighthouseでサイトの技術面を評価する

たとえばカメラのレンタル店なら、**機種一覧と機種詳細を1ページずつ**測って、最初の結果を残す。ひな形を変えたときや、表示が遅いと気づいたときに、同じURL・端末条件で測り直す。[Lighthouseの概要](https://developer.chrome.com/docs/lighthouse/overview?hl=ja)

- **SEO**ではスコアと未達の項目を見る。たとえば説明文の抜けが複数の機種にあれば、共通のひな形を確認する。
- **Performance**では表示にかかる時間を見る。LCP（画面内で最も大きな画像やテキストが表示されるまでの時間）が伸びたら、その要素が機種写真なのか本文なのかを確認する。

**公開ページの表示速度を繰り返し測るなら、PageSpeed Insights APIが使いやすい。** たとえば機種一覧のURLを `strategy=mobile` で測り、日付・Performanceスコア・LCPを残す。写真を差し替えた前後を比べるときも、同じ条件で数回測ると、たまたま遅かった1回に引きずられにくい。[PageSpeed Insights APIの使い方](https://developers.google.com/speed/docs/insights/v5/get-started?hl=ja)

技術スタックがSEOに向いているかは、実際にその仕組みが返すHTMLとリンクで確かめる。機種を1台追加したとき、一覧からそのURLをたどれて、料金まで読めるだろうか。

### Googleがページを見つけて、登録できる状態にする

```mermaid
flowchart LR
    A["URLを発見"] --> B["取得・描画"]
    B --> C["登録を判断"]
```

1. **発見できるか。** 機種一覧から詳細へ `<a href="…">` でリンクを張る。XMLサイトマップにも正規URLを載せ、`lastmod` を使うなら料金や仕様を実際に更新した日を入れる。[リンク](https://developers.google.com/search/docs/crawling-indexing/links-crawlable?hl=ja)／[サイトマップ](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap?hl=ja)
2. **本文を読めるか。** ログインせずに開き、HTMLが `200` を返すか、`robots.txt` が取得を妨げていないかを見る。GoogleはJavaScript実行後の本文も読める。機種名・料金・主要なリンクを最初のHTMLに含めておくと、JSの読み込みに失敗しても情報が届く。[JavaScript SEOの基本](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics?hl=ja)
3. **どのURLを登録してほしいか。** 公開前の `noindex` がHTMLやHTTPヘッダーに残っていないかを見る。同じ機種が複数のURLで開くなら、内部リンク・サイトマップ・`canonical` の向き先をそろえる。[正規URLの指定](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls?hl=ja)

### サイト構造のチェックリスト

Screaming Frogでトップからサイトを巡回する。自分なら、まず検索に出したいページについて次の6項目を見る。[クロール結果の見方](https://www.screamingfrog.co.uk/seo-spider/user-guide/tabs/)

- **孤立ページ**\
  サイトマップやCMSの公開URL一覧と巡回結果を照合し、たどり着けないページに関連ページからリンクを張る。[孤立ページの見つけ方](https://www.screamingfrog.co.uk/seo-spider/tutorials/find-orphan-pages/)
- **タイトルの重複**\
  `Page Titles → Duplicate` で同じタイトルのURLを並べる。機種名の入れ忘れが続くなら、ひな形を直す。
- **リンク切れ**\
  `Response Codes` で404などを絞り、`Inlinks` で修正するリンク元を特定する。
- **トップから4クリック以上かかる重要ページ**\
  `Crawl Depth` が4以上のURLを候補に、カテゴリや一覧から近道を作れないか考える。4クリックは導線を見直す目安。
- **説明文の未設定**\
  `Meta Description → Missing` で空欄を拾い、検索結果で伝えたいことを一文で書く。
- **canonicalの未設定**\
  `Canonicals → Missing` で拾う。同じ内容を複数のURLで開けるページから、代表URLを指定する。

繰り返す作業は自動化できる。ひな形を変えたときはLighthouse CIで代表URLを検査する。サイト全体は定期巡回のCSVを「指摘の種類＋URL」で前回と比べると、新しく発生した問題が分かる。[Lighthouse CI](https://googlechrome.github.io/lighthouse-ci/docs/getting-started.html)／[定期クロールの設定](https://www.screamingfrog.co.uk/seo-spider/user-guide/general/#scheduling)

## 2. 競合を調べ、競争力のあるコンテンツを作る

「初めてカメラを借りる人に、機種を選んで予約してほしい」とする。競合を見るときは、その店が誰向けで、自店とどこが重なるかを意識する。

この比較用に **SEO Intelligence（seoi）** というツールを作った。検索語ごとに「月間検索数の目安」「競合で順位がついたURL」「自店でその問いに答えるURL」を1行に並べる。競合を見たあと、どのページを開いて何を直すかまで決めたいからだ。

AhrefsやSemrushでも、競合のどのページがどんな検索語で表示されるかを調べられる。ラッコキーワードで関連語を広げたら、実際の検索結果を開く。作るページを選ぶときは、次の3つを考える。

1. **まだ答えが見つかりにくい問いを拾う。** たとえば「カメラ レンタル 日曜返却」の検索結果で営業時間しか分からず、自店にも休日の返却について問い合わせが来るなら、返却場所と締切時刻をまとめる価値がある。
2. **競合が強いテーマでも、より役に立つページを作る。** 「レンタル 2泊3日 料金」で比較表が選ばれているなら、その型は真似していい。日額だけの表より、送料・補償料まで含めた総額が機種ごとに分かる表のほうが、借りる人は決めやすい。
3. **自店の強みが出るニッチを狙う。** 「卒業式 カメラ」で広く競うより、「体育館の後ろの席からどう写るか」に絞る。実際に撮った写真を機種別に並べられるなら、自店の記事を読む理由になる。

記事ができたらプレビューでLighthouseを実行し、スマホで撮影例から機種詳細まで進んでみる。問題を直して公開したら、検索語の狙いが合ったかを後から確かめる。

## 3. 検索での反応と、訪問後の行動を見る

### Search Consoleで、狙った検索語と実際の検索語を比べる

「検索パフォーマンス」を公開したページで絞り、**どの検索語で何回表示され、何回クリックされたか**を見る。「卒業式 カメラ 選び方」を狙った記事が「卒業式 カメラ ズーム」でも表示されるなら、座席からの距離やズーム倍率を撮影例に添える候補になる。

登録済みでも表示が少なければ、競合調査に戻る。seoiでは、調べた検索語を「料金」「選び方」などにまとめ、月間検索数で重みをつける。そのうえで、テーマごとに**答えになるページがある割合**と**検索上位10位に入った割合**を別々に見る。

料金の問いには答えているのに上位に出ていないなら、既存の料金ページを競合の比較表と見比べる。対応ページをクロールで見つけられなかったときは、新しい記事を作る前にサイト内でも確かめる。

**公開しても検索に出ないときは、先に登録状況を見る。**

Search Consoleの「URL検査」に機種ページを入れる。**登録状況**はGoogleが前回確認した結果、**公開URLをテスト**は今のページを取得・描画できるかの検査。修正直後はこの2つで結果が違うこともある。[URL検査の見方](https://support.google.com/webmasters/answer/9012289?hl=ja)

- **URLを把握していない** → 一覧からリンクがあるか、サイトマップに載っているか。
- **検出 - インデックス未登録** → URLは発見済みで、取得はこれから。同じ状態が増え続けるならサーバーエラーも確認する。
- **クロール済み - インデックス未登録** → 取得はできている。描画後の本文が空になっていないか、他の機種と同じ説明だけになっていないか。
- **別のURLが正規ページに選ばれた** → 選ばれたURLを開く。意図と違えば `canonical` と内部リンクを見直す。

複数ページで同じ理由が続くなら、技術面の点検に戻る。共通のひな形を直したら代表URLで公開URLテストを行い、次のクロール後に登録状況を見直す。[ページのインデックス登録レポート](https://support.google.com/webmasters/answer/7440203?hl=ja)

### GA4で、よく読まれるページと予約までの道筋を見る

Google検索からの流入は両方のツールに現れる。Search Consoleは検索結果での**クリック**を数え、Google Analytics 4（GA4）はサイトに来てからの**セッション**を数える。同じページ・同じ期間でも件数には差が出る。[Googleによる2つのツールの使い分け](https://developers.google.com/search/docs/monitor-debug/google-analytics-search-console?hl=ja)

- **入口と人気ページ**を知りたい。ランディングページで最初に開かれた記事を、「ページとスクリーン」でサイト内全体の閲覧が多いページを確認する。
- **回遊**を知りたい。「経路データ探索」で選び方の記事から次に開かれたページを見る。機種詳細へ進む人が少なければ、撮影例のそばに機種へのリンクがあるかをスマホで試す。[経路データ探索](https://support.google.com/analytics/answer/9317498?hl=ja)
- **出口まで届いたか**を知りたい。検索流入に絞り、入口ページごとに予約完了のキーイベントを見る。機種詳細はよく読まれているのに予約が少なければ、料金表示や「空き状況を見る」ボタン（CTA）から予約完了までを点検する。

変更した日とURLを一行残す。次に見るときは同じ長さの期間を取り、その記事から機種詳細に進んだ割合や予約件数がどう変わったかを確かめる。

## SEOツールの主な機能

<div id="seo-tools">

| 機能 | 分かること | ツール例 |
| --- | --- | --- |
| キーワード<wbr>調査 | 読者が使う検索語とその関連語 | ラッコキーワード |
| 検索<wbr>ボリューム<wbr>調査 | 検索語ごとの月間検索数の目安 | Ahrefs、Semrush |
| 競合分析 | 競合の流入元と推定される検索語・ページ | Ahrefs、Semrush |
| コンテンツ<wbr>分析 | 上位ページに共通する情報や構成 | Google検索、Semrush |
| 被リンク分析 | 外部のどのサイトからリンクされているか | Ahrefs |
| テクニカル<wbr>SEO | HTML・内部リンクの問題、表示速度 | Lighthouse、Screaming Frog、PageSpeed Insights API |
| インデックス<wbr>分析 | Googleの登録状況と選ばれた正規URL | Search Console |
| 検索順位<wbr>計測 | 特定の検索語での掲載順位の推移 | Ahrefs、Semrush |
| 効果測定 | 検索での表示・クリック、訪問後の予約や購入 | Search Console、GA4 |

</div>
