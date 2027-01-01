# みちめぐり R2.15-review.2 — 収録データと第三者ライセンス

2027-01-01 資料確認。担当者によるレビューのための非公式・無料・非商用の候補版。紙のスタンプ帳や公式アプリを代替しない。公式ロゴ・スタンプ印影は収録していない。コードの MIT とデータの利用条件は別である。

| 収録内容 | 原典・ライセンス | 加工・確認 |
|---|---|---|
| 全国登録道の駅 1,234駅 | [国土交通省 登録一覧](https://www.mlit.go.jp/road/Michi-no-Eki/list.html)（2026-09-04）／[国交省サイト利用条件・PDL 1.0](https://www.mlit.go.jp/link.html) | R2.13の取得監査から名称・都道府県・市区町村・登録回・年月・独自既存IDのみ抽出。原本のExcelや第三者のURL・住所・座標等を再配布しない。2027-01-01に原本Excel（2026-09-04版）を取得し、1234行の5項目が全件一致（空白・全半角正規化）。別個の利用制限注記・コメントは検出されず、国交省サイトのPDL 1.0を適用する判断。第三者権利の例外に留意。営業状況は不明。 |
| 福井県14駅の緯度・経度 | 福井県「道の駅」 [LinkData 原典](https://linkdata.org/work/rdf1s1947i/mitinoeki.html)（[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/deed.ja)）／[県オープンデータポータル](https://steam.fukui.jp/opendata/pref-fukui/datasets/kanko-gourmet-ec7de36e/) | 2027-01-01閲覧。原典15行中、登録名一致の14駅の座標だけを採用し一覧と突合。旧称「わかさ小浜」は今回は保留。旧資料時点の代表点であり現地確認なし。原典の基準年月未確認。加工者：みちめぐり（村上徹）。 |
| 架空の施設4件・収集単位6件・ラリー2件 | みちめぐりによる独自作成 | 架空の名称・座標・ラリー編成。実在施設や押印場所ではない。 |
| オンライン背景地図 | [地理院タイル](https://maps.gsi.go.jp/development/ichiran.html)／[測量成果利用手続](https://www.gsi.go.jp/LAW/2930-index.html)、[VersaTiles 利用条件](https://versatiles.org/terms/)／[OpenStreetMap contributors・ODbL](https://www.openstreetmap.org/copyright) | 閲覧に必要なタイルを随時取得。タイル原本・オフライン地図パックは同梱しない。地図の出典表示を維持。VersaTilesの規約（2026-12-17改訂）はWebサイトでの無料利用を認め、アプリ・サーバーからの利用は運営者への通知を求める（許可・返信不要）。Pages版はWebサイト、単体HTMLのアプリ利用については通知を推奨。HTTP 429/Retry-Afterを尊重し通信を休止。大領域の先取り取得・中継CDN・負荷試験は行わない。地理院地図の広域表示の追加出典は下記。 |
| PMTiles 4.3.0（ライブラリ） | BSD-3-Clause / Protomaps LLC | PMTiles-LICENSE.txt およびHTML内の権利表示。 |
| みちめぐりコード・独自アイコン | MIT（LICENSE） | 外部データや第三者ライブラリにMITを適用しない。 |

### 地理院タイル広域表示の追加出典
- 海岸線：United States. National Imagery and Mapping Agency, Vector Map Level 0 (VMAP0), 1997, USGS Information Services.
- 海底地形：GEBCO Digital Atlas, BODC on behalf of IOC and IHO (2003), https://www.gebco.net ／海上保安庁許可第292502号（水路業務法第25条に基づく類似刊行物）。地理院タイル該当ズーム・範囲に限る。
- [公式タイル別出典・条件](https://maps.gsi.go.jp/development/ichiran.html)。試用版の地理院タイル画像出力はズーム9以上に限定。画像保存時は地理院の出典・URL・加工施設情報の出典を画像に添付し、私的利用等と不特定多数への公開・配布で測量法上の手続が異なる場合があることを表示する。OSM画像には著作権ページURLとODbL表記を添付。

### 収録しないもの
P35由来の座標（GeoNLP、二次資料由来も含む）、第三者地図由来座標、関東道の駅スタンプラリーと群馬・茨城パスポートの実際の施設・設置関係・営業時間・マーク、行政区域加工データ、既存オフラインパック、個人記録。行政区域N03の除外はライセンス違反の判断ではなく、実ラリーを外したための試用版範囲限定である。
