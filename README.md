# 野球ポータル（baseball-bookmarks）

NPB・MLBの配信、試合情報、成績、セイバーメトリクス、契約情報へ素早くアクセスするための個人用野球ポータルです。

## 目的

野球に関する調査、分析、翻訳、コメント添削、データ整理、ブックマーク管理を一元化し、日常的に使える入口として継続改善します。

## 現在のサイト

- 登録サイト: 28件
- お気に入り: MLB.TV、パ・リーグ.com
- 表示分類: 試合を見る、今日を追う、選手を調べる、成績を見る、データを深掘り、公示・編成を見る、分析ツール
- リーグ表示: 各カードのMLB・NPBバッジ
- 公開URL: https://mizusan2007.github.io/baseball-bookmarks/
- GitHubリポジトリ: https://github.com/mizusan2007/baseball-bookmarks

### 主な機能

- サイト名、用途、タグを対象にしたリアルタイム検索
- 用途カテゴリとMLB・NPBによる絞り込み
- お気に入りと最近開いたサイトをまとめた「すぐ開く」
- 具体的な行動から選べる7つの用途ランチャー
- 一覧性を優先した同じ高さのコンパクトカード
- NPB・MLBをすぐ切り替えられるリーグスイッチ
- iPhone用4項目ボトムナビゲーション
- 端末内だけに保存する「最近開いたサイト」
- キーボードの `/` で検索、`Escape` で検索・絞り込み解除
- JavaScript無効時の主要リンクと `bookmarks.md` への導線

## サイトの探し方

[野球ポータルを開く](https://mizusan2007.github.io/baseball-bookmarks/) → 「やりたいこと」で用途を選ぶ → 必要に応じてNPB・MLBで絞り込む。サイト名が分かるときは上部の検索欄に直接入力します。

検索対象は登録したサイト名、説明、用途、リーグ、タグです。選手名で成績を調べるときは、まず「選手を調べる」から選手検索サイトを開き、リンク先で名前を入力します。前の条件が残っている場合は「条件を解除」で一覧に戻れます。

### 守備を調べるときの使い分け

- **NPB選手の守備成績を探す** → 「デルタ」で検索し、[DELTA（1.02）](https://1point02.jp/op/index.aspx)を開きます。守備の評価を見るときはUZR、打撃などを含む総合的な貢献を見るときはWARを参照します。
- **MLB選手の複数の守備指標をまとめる** → 「計算機」で検索し、[統合守備得点計算機](https://mizusan2007.github.io/baseball-tools/)を開きます。同じ選手・期間のFRVとDRSを用意し、DRPもある場合は3指標版を選びます。ポジションを指定して、タンゴ方式・BlueBirdBaty方式・単純平均の結果を比較できます。

このリポジトリで管理するのはポータルのリンクと表示です。計算式や入力画面は別プロジェクトの [baseball-tools](https://github.com/mizusan2007/baseball-tools) で管理しています。

## 用途別ガイド

登録先のURLとお気に入り設定は[ブックマーク一覧](bookmarks.md)で確認できます。下のサイト名からも直接開けます。

### 試合を見る

| サイト | リーグ | こんなときに使う |
| --- | --- | --- |
| [MLB.TV](https://www.mlb.com/tv) | MLB | MLBの試合をライブや見逃し配信で観る。 |
| [パ・リーグ.com](https://pacificleague.com/) | NPB | パ・リーグの試合映像や球団ニュースをチェックする。 |
| [MLB Film Room](https://www.mlb.com/ja/video) | MLB | 試合全体を見直さずに、特定の選手やプレーの映像を探す。 |

### 今日を追う

| サイト | リーグ | こんなときに使う |
| --- | --- | --- |
| [MLB.com](https://www.mlb.com/) | MLB | MLB公式の日程、結果、ニュースを確認する。 |
| [Yahoo!スポーツ](https://sports.yahoo.co.jp/) | NPB | スポーツ総合トップからプロ野球の試合速報を追う。 |
| [The Athletic](https://www.nytimes.com/athletic/) | MLB | 取材記事を読み、移籍やチームの動きの背景を調べる。リンク先はスポーツ総合トップ。 |

### 選手を調べる

| サイト | リーグ | こんなときに使う |
| --- | --- | --- |
| [Baseball Reference](https://www.baseball-reference.com/) | MLB | MLBの選手やチームの年度別成績、通算記録を調べる。 |
| [NPB選手検索](https://npb.jp/bis/players/all/index.html) | NPB | 現役・OBの名前からNPB公式の個人年度別成績を引く。 |
| [NPBase](https://npbase.jp) | NPB | 試合速報とあわせて選手・チームの記録を調べる。 |

### 成績を見る

| サイト | リーグ | こんなときに使う |
| --- | --- | --- |
| [Baseball Freak](https://baseball-freak.com/) | NPB | 試合や選手に関連するプロ野球の記録を探す。 |
| [Baseball Data](https://baseball-data.com/) | NPB | NPBの成績ランキングから選手同士を比較する。 |
| [Short-Stop](https://short-stop.jp/) | NPB | 年度とリーグを選び、打撃・投手成績をOPSやK-BB%などで比較する。 |

### データを深掘り

| サイト | リーグ | こんなときに使う |
| --- | --- | --- |
| [FanGraphs](https://www.fangraphs.com/) | MLB | MLBの選手成績をWARなどの指標で比較し、関連記事を読む。 |
| [Baseball Savant](https://baseballsavant.mlb.com/) | MLB | Statcastで投球・打球データを調べ、分布や傾向を見る。 |
| [TJStats](https://tjstats.ca/) | MLB | MLBとマイナーのデータを調べる。投手の球質評価を探すときは「Stuff+」。 |
| [LouisAnalysis](https://louisanalysis.be/) | MLB/NPB | MiLBの有望株の評価や成績予測を調べる。MLB・NPBの選手データや投球の3D表示も確認できる。 |
| [FanGraphs Depth Charts](https://www.fangraphs.com/depthcharts.aspx?position=Team) | MLB | チームごとの戦力や予測WARを見る。シーズンの実績値とは区別する。 |
| [NPB Basement](https://npbbasement.com) | NPB | NPBの選手評価を打撃・守備・投球の各データから調べる。 |
| [NPB Scholar](https://baseballscholar.com/) | NPB | 移転先のBaseball Scholarで選手成績や独自指標を比較する。ポータルには旧名で登録。 |
| [DELTA（1.02）](https://1point02.jp/op/index.aspx) | NPB | NPBの1軍・2軍のデータや分析記事を探す。守備はUZR、総合評価はWARが入口。 |
| [お股ニキ 投手分析](https://moonomt.com/pitcher/frederic-tarnok/2025) | MLB | 投手の球種・球質を調べる。登録先はFrederic Tarnokの2025年の個別ページ。 |

### 公示・編成を見る

| サイト | リーグ | こんなときに使う |
| --- | --- | --- |
| [NPB公示](https://npb.jp/announcement/roster/) | NPB | 日付を指定し、出場選手登録・登録抹消をNPB公式で確認する。 |
| [Cots Contracts](https://legacy.baseballprospectus.com/compensation/cots/) | MLB | MLBの契約年数、年俸、オプションの条件を調べる。 |
| [MLB Trade Rumors](https://www.mlbtraderumors.com/) | MLB | 移籍・契約の報道を追う。正式決定の確認には球団やリーグの発表を使う。 |

### 分析ツール

| サイト | リーグ | こんなときに使う |
| --- | --- | --- |
| [Game Strategy Explorer](https://baseballsavant.mlb.com/game-strategy-explorer) | MLB | 試合状況に応じて勝利確率や得点期待値を調べ、戦術を検討する。 |
| [統合守備得点計算機](https://mizusan2007.github.io/baseball-tools/) | MLB | 手元の守備指標を入力し、ポジションや評価方式によって統合値がどう変わるかを見る。 |
| [NPB Pitch Profile](https://npbpitchprofile-stjm6eueundydvjbqfxlbv.streamlit.app) | NPB | NPB投手の球種構成や球質を調べる。 |
| [NPB Bat Profile](https://npbbatprofile-7knoehzqmixokxxxj2weeq.streamlit.app) | NPB | NPB打者の打撃プロフィールや打球データを調べる。 |

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | ページ構造、メタ情報、JavaScript無効時の主要リンク |
| `styles.css` | 用途ランチャー、コンパクトカード、レスポンシブ表示、ナビゲーション |
| `app.js` | 28件のブックマークデータ、検索、絞り込み、最近開いた履歴 |
| `apple-touch-icon.png` | iPhoneホーム画面およびfavicon用の180×180アイコン |
| `bookmarks.md` | 登録内容を確認するための人間向け一覧 |
| `proposals.md` | 未承認の追加・変更候補。HTMLには未反映 |
| `CHANGELOG.md` | 実施済み変更の履歴 |
| `ideas.md` | 改善案と対応状況 |

外部フレームワークやビルド工程はありません。GitHub Pagesへそのまま配置できます。

## ブックマークの更新方法

実際のサイト表示に使うデータは `app.js` 冒頭の `bookmarks` 配列に集約しています。

1. `app.js` の `bookmarks` 配列へ項目を追加、変更、削除する。
2. `id` は重複しない英数字、`url` はHTTPSを使用する。
3. `category` は既存7分類から選び、`league` は `MLB`、`NPB`、両方に表示する場合は `MLB/NPB` とする。
4. [ブックマーク一覧](bookmarks.md)とこのREADMEの用途別ガイドを同期する。件数が変わったら `index.html`、`app.js`、READMEの固定表記も更新する。
5. `CHANGELOG.md` に変更理由を記録する。
6. 検索、絞り込み、390px・768px・1440pxの表示を確認する。

未承認の候補は `app.js` に追加せず、先に `proposals.md` へ記録します。

## GitHub Pagesへの反映方法

1. このディレクトリの公開ファイルを `baseball-bookmarks` リポジトリのPages公開元へ配置する。
2. `index.html`、`styles.css`、`app.js`、`apple-touch-icon.png` が同じ階層にあることを確認する。
3. 変更をコミットし、Pages対象ブランチへプッシュする。
4. GitHub Pagesの更新後、公開URLでキャッシュを更新して表示とリンクを確認する。

リポジトリ名とPages設定を維持すれば、公開URLは変わりません。

## iPhoneホーム画面への追加方法

1. iPhoneのSafariで公開URLを開く。
2. 共有ボタンをタップする。
3. **ホーム画面に追加** を選ぶ。
4. 表示名「野球ポータル」を確認して追加する。

ホーム画面では `apple-touch-icon.png`、濃紺のテーマカラー、iPhoneのセーフエリア設定が使用されます。

## 運用方針

- 数字、データ、公式サイトなどの一次情報を優先する。
- 事実、解釈、推測を区別する。
- 登録サイトを勝手に削除しない。
- 追加候補は運営状況、無料範囲、既存サイトとの重複を確認する。
- 機能追加より、少ない操作で目的に到達できることを優先する。
