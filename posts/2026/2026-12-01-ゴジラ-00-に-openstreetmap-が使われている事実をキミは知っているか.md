---
title: "ゴジラ-0.0 に OpenStreetMap が使われている事実をキミは知っているか？"
author: "Taichi Furuhashi"
medium_url: "https://medium.com/furuhashilab/%E3%82%B4%E3%82%B8%E3%83%A9-0-0-%E3%81%AB-openstreetmap-%E3%81%8C%E4%BD%BF%E3%82%8F%E3%82%8C%E3%81%A6%E3%81%84%E3%82%8B%E4%BA%8B%E5%AE%9F%E3%82%92%E3%82%AD%E3%83%9F%E3%81%AF%E7%9F%A5%E3%81%A3%E3%81%A6%E3%81%84%E3%82%8B%E3%81%8B-5bb44c45c006"
medium_guid: "5bb44c45c006"
published_at: "2026-12-01T11:27:11+00:00"
updated_at: "2026-12-01T20:32:17+00:00"
archived_at: "2026-12-01T20:32:17+00:00"
tags: ["taichifuruhashi", "godzilla", "openstreetmap"]
---

![](../../assets/images/2026-12-01-ゴジラ-00-に-openstreetmap-が使われている事実をキミは知っているか/001.jpeg)

“Glowing Godzilla”, photo by Hinako Terada, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)

こんにちは。  
古橋です。

好きな恐竜は[スピノサウルス](https://ja.wikipedia.org/wiki/%E3%82%B9%E3%83%94%E3%83%8E%E3%82%B5%E3%82%A6%E3%83%AB%E3%82%B9)です。  
[Jurassic World Alive](https://jurassicworldalive.com/) では[インドミナス・レックス](https://ja.wikipedia.org/wiki/%E3%82%B8%E3%83%A5%E3%83%A9%E3%82%B7%E3%83%83%E3%82%AF%E3%83%BB%E3%83%AF%E3%83%BC%E3%83%AB%E3%83%89#%E7%99%BB%E5%A0%B4%E3%81%99%E3%82%8B%E6%81%90%E7%AB%9C%E3%83%BB%E5%8F%A4%E7%94%9F%E7%89%A9)も大好きです。

そして、例に漏れず怪獣映画も大好きです。

そんな怪獣好きな皆さん、11月3日に公開された山崎貴監督の映画『[ゴジラ-0.0](https://ja.wikipedia.org/wiki/%E3%82%B4%E3%82%B8%E3%83%A9-0.0)』、もう観ましたよね？  
（ここから先は、多少ネタバレもあると思うで、まだ観ていない人はここまでとしたほうがよいかもしれません）

さて、前作『[ゴジラ-1.0](https://ja.wikipedia.org/wiki/%E3%82%B4%E3%82%B8%E3%83%A9-1.0)』の世界観を引き継ぎながら、戦後の日本の都市である松本から銀座まで、怪獣によって街が蹂躙される圧倒的な映像は、観終わった後でも心に焼き付くレベルで、少なくとも古橋はしばらくは身体から抜けなさそうです。とくにアカデミー賞視覚効果賞を取った前作の続編だけあって、VFXのクオリティはさらに上がってます。最大限楽しむには、IMAXシアターでの鑑賞がおすすめ。立体空間音響もとにかく迫力満点でした。

で、実際にゴジラ-0.0 を観られた方、  
エンドロールを最後までちゃんと見てましたか？

そうです。

「地図 © OpenStreetMap Contributors」

というテロップ（確かこんな表記だった…）が、しっかり入っています。

大事なことなので繰り返します。

**あのゴジラ映画のエンドロールに**[**OpenStreetMap**](https://www.openstreetmap.org/)（以下OSM）**のクレジットが入っている**のです。

ついつい、古橋も映画を観終わった瞬間に「実績解除！」と[X（旧Twitter）に投稿](https://x.com/mapconcierge/status/2119411396354121762?a=0x4FFXph8pzYp5ugxR4&s=20)してました。

<https://medium.com/media/0425150c6cf930fe676dd96935a78a02/href>

### # なぜゴジラにOSMが？

映画のVFX、特に街並みの背景や破壊シーンを作るには、リアルな地理データが必要になります。OSM は現代の地図ではありますが、時代背景に合わせて、道路や建物を適切に抽出し、当時の町並みのベースマップを作ったのだと想像されます。

![](../../assets/images/2026-12-01-ゴジラ-00-に-openstreetmap-が使われている事実をキミは知っているか/002.png)

[銀座周辺の OpenStreetMap 整備状況（Screenshot: 2026-12-01）](https://demo.f4map.com/#lat=35.6708803&lon=139.7669706&zoom=17&camera.theta=57.605&camera.phi=-10.886)

Googleマップや商用地図プラットフォームの地図データは[二次利用ライセンスが厳しく](https://www.google.com/intl/ja_ALL/help/terms_maps/)、特に商用利用での制限を乗り越えるにはいくつかのハードルがあります。このようなクリエイティブな映像作品などで自由に地図を改変しながら活用する場合は OSM のようなオープンデータは融通がききます。OSM のライセンスはオープンデータライセンスのひとつである ODbL（Open Database License）として定義され、商用利用でもクレジットを明記すれば許諾不要で、比較的自由に使えるのが強みです（ライセンスの継承だけは要注意）。

おそらくは：

- 戦後の銀座や松本の街並みのベース  
- ゴジラやキングギドラが暴れる際の都市モデルの下敷き  
- カメラワークや破壊シミュレーション用の地理参照データ

あたりで使われたのではないかと推測しています（詳細は制作会社に聞かないとわかりませんが）。

実は映画・ゲーム・VFXの世界では、OSMが「裏方」として使われるケースは以前からあります。位置情報ゲームのほとんどは OSM 地図データが使われているのも、自由度の高さが理由だと思います。ただ、ゴジラシリーズのような超大作のエンドロールに堂々と名前が出るのは、かなりレアで、OSM の地図更新に関わってきた古橋研究室としても嬉しい出来事です。

加えて、以下の過去の映画やTVでの利用事例リストにもある通り、意外とOSMのクレジット表記されている作品は多くありません。エンドロールにきちんとライセンス表記をしていただいた配慮ある対応と、すばらしい映画を完成させたすべての関係者の方々に、感謝しかありません。

* [Films](https://wiki.openstreetmap.org/wiki/Films)
* [TV series](https://wiki.openstreetmap.org/wiki/TV_series)

もし、タイムマシンで小学生の自分と出会ったならば、「信じられないかもしれないが、お前は将来、ゴジラ映画の地図を作ることになるぞ」と地図オタクの少年を勇気づけるでしょう。

### # なぜ我々は地図を作り続けるのか。

古橋研究室のモットーである「一億総伊能化」の話に戻ります。

伊能忠敬が全国を歩いて測量したように、今は誰でもスマホやドローン等で地図を作れる時代です。OSMは世界中のボランティアが日々更新している「生きている地図」で、2004年にイギリスのロンドン大学（UCL）の大学院生だった [Steve Coast](https://ja.wikipedia.org/wiki/%E3%82%B9%E3%83%86%E3%82%A3%E3%83%BC%E3%83%96%E3%83%BB%E3%82%B3%E3%83%BC%E3%82%B9%E3%83%88) が立ち上げた個人プロジェクトです。

古橋は、このOSMプロジェクトが世界的に認知されてきた2008年に地図製作ボランティア（通称：マッパー）として活動に参画しました。当時の日本地図は本当に白地図のようにスカスカで、実用的な地図になると信じる人は殆どいなかったことを記憶しています。

それが、約20年の時間を経て、今ではMapbox、Apple、TomTom、Uber、Grab、Microsoft、Amazon、Meta/Facebook/Instagram/WhatsApp、Niantic 等など多くの地図プラットフォームに採用され、災害時にはHumanitarian OpenStreetMap Team（HOT）が中心になって被災地を素早くマッピングし、国境なき医師団や国際赤十字、国連といった国際機関が活用して支援に使われ、近年の生成AIによる様々な生成コンテンツのベースとして人類の知としての世界地図にまで成長しました。

映画の中で怪獣に蹂躙される銀座や松本も、現実では「正確な地図がある」ことが、災害対応や都市計画、デジタルツイン（PLATEAUなど）の基盤となります。 地図がなければ始まらないのです。このような緊急事態に、怪獣との闘いで役務として駆り出された民間企業が利用規約が理由で便利な地図があるのに使えない状況は起きてはいけない。

つまり、**災厄（怪獣）と人類が闘うためにも、現実の街と人々を守るための地図が必要であり、**[**国土地理院の地理院地図**](https://maps.gsi.go.jp/)**や**[**国土交通省都市局のProject PLATEAU**](https://www.mlit.go.jp/plateau/)**、**[**東京都デジタルツイン**](https://info.tokyo-digitaltwin.metro.tokyo.lg.jp/)**に**[**OSM**](https://www.openstreetmap.org/)**といったオープンデータの地図プラットフォームがその下支えになっている**わけです。

オープンデータは目的を問わず自由に使えます。防災や減災だけでなく、普段遣いのナビゲーション、観光マップ、フードデリバリー、位置情報ゲームやゴジラのような映画コンテンツというエンターテインメントの世界でも、ルールを守れば商用利用でも許諾不要で自由に使えます。

古橋の授業でOSMの地図データ更新に関わったすべての学生へ。

「ゴジラ-0.0 のエンドロールに名前が載った」

と自信を持って 自慢しましょう。

© OpenStreetMap Contributors の “**Contributors**” はあなたと一緒にOSM地図データ更新に関わった1000万人以上の世界中の仲間たちを指す言葉です。そして、これからもその地図データが将来の映画やゲーム、災害対応に使われる可能性があるのです。

### # キミはどうする？

1. まだ観てない人は、ぜひ劇場で観てください。勿論エンドロールまで。
2. 観終わったら、[OSMを開いて](https://www.openstreetmap.org/)「自分の街」を眺めてみてください。
3. 気になったところがあったら、編集してみてください。建物の形、店の名前、歩道の有無…… 小さなコミットで十分です。自分でできないときは、古橋研のメンバーに聞くとやさしく教えてくれます。

古橋研究室では、これまでも学生たちがマッピングイベントやフィールドワークを通じてOSMに貢献してきました。   
「映画に使われた地図を、自分も少しだけ作った」 — — そんな体験ができるのが、今の時代です。

ゴジラが街を破壊する映像を見て圧倒された人ほど、逆に「この街をちゃんと地図に残しておきたい」と思うかもしれません。

知っていた人も、知らなかった人も、まずは劇場で確認を。そして、もし余力があれば、自分の街の地図を少しだけアップデートしてみてください。

Happy Mapping.   
（そして、ゴジラに負けない街づくりを）

![](../../assets/images/2026-12-01-ゴジラ-00-に-openstreetmap-が使われている事実をキミは知っているか/003.jpeg)

ゴジラの聖地・新宿東宝ビル [Photo © Edomura no Tokuzo, CC BY-SA 4.0](https://ja.wikipedia.org/wiki/%E6%96%B0%E5%AE%BF%E6%9D%B1%E5%AE%9D%E3%83%93%E3%83%AB#/media/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB:Shinjuku_Toho3.jpg)

— -

この記事は、以下のアドベントカレンダー2026 への投稿も兼ねています。

* [Furuhashi Lab. - Qiita Advent Calendar 2026 - Qiita](https://qiita.com/advent-calendar/2026/furuhashilab)
* [青山学院大学 GSC その１](https://adventar.org/calendars/13161)
* [OpenStreetMap - Qiita Advent Calendar 2026 - Qiita](https://qiita.com/advent-calendar/2026/osmjp)

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=5bb44c45c006)

---

[ゴジラ-0.0 に OpenStreetMap が使われている事実をキミは知っているか？](https://medium.com/furuhashilab/%E3%82%B4%E3%82%B8%E3%83%A9-0-0-%E3%81%AB-openstreetmap-%E3%81%8C%E4%BD%BF%E3%82%8F%E3%82%8C%E3%81%A6%E3%81%84%E3%82%8B%E4%BA%8B%E5%AE%9F%E3%82%92%E3%82%AD%E3%83%9F%E3%81%AF%E7%9F%A5%E3%81%A3%E3%81%A6%E3%81%84%E3%82%8B%E3%81%8B-5bb44c45c006) was originally published in [Furuhashi(mapconcierge)Lab.](https://medium.com/furuhashilab) on Medium, where people are continuing the conversation by highlighting and responding to this story.
