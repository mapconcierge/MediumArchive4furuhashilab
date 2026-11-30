---
title: "続・Blenderでアニメーション作成！Part1【デザイン1週報】"
author: "USUI CHIHANA"
medium_url: "https://medium.com/furuhashilab/%E7%B6%9A-blender%E3%81%A7%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E4%BD%9C%E6%88%90-part1-%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B31%E9%80%B1%E5%A0%B1-d197eb3590df"
medium_guid: "d197eb3590df"
published_at: "2026-11-30T02:56:43+00:00"
updated_at: "2026-11-30T13:01:13+00:00"
archived_at: "2026-11-30T13:01:13+00:00"
tags: []
---

こんにちは、臼井です。

もう12月になっていて本気で焦ります。ゼミで記事を書くのももう数えるほどしかないのでは？

前回、Blenderでカービィのアニメーションを作りましたが、まだまだアニメーションを作ってみたい！という事でふるはしくんの3Dモデルを動かしてアニメーションを作ってみることにしました。

[GitHub - furuhashilab/furuhashikun: ふるはしくん 3Dデータ](https://github.com/furuhashilab/furuhashikun)

モデリングは既に完成しているので、ボーンを作り、スキニング、ウエイトペイントまで終わらせるのが今回の目標です。

**ちはな**

今回はウエイトペイントまで無事に終わらせることが出来ました！

最初の箱で出来た簡易的なモデルや、カービィのウエイトペイントは実際にカーソルを動かし、塗り分けをするというよりはっきり塗り分ける作業だったので本格的にウエイトペイントをするのは初！だと思います。

まず、最初に統合の作業を行っていたらなにこれ？みたいな立方体と円があったのですが、消していいものか分からず無視して進めました。

![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/001.png)

見にくいけど真上と画面左寄りの真ん中に点がある

まずはボーンを作り、自動でスキニングを行いました！……が、パーツがバラバラだったり、意図しないところが動いたりとめちゃくちゃでした。

![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/002.png)![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/003.png)![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/004.png)

髪が！耳が！

ウエイトペイントで調節作業を行う際にはなぜかブラシの半径を上げると塗れなくなる現象が発生しました。

Claudeに聞いたところ、「減衰」というタブの「前面」にチェックが入っていたことで上手く塗れなくなっていたようでした。

丸みを帯びた物を塗るには「前面」をオフにしておいた方がよさそうです。

![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/005.png)![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/006.png)

左）塗れない⇔ 右）塗れた

なんやかんやあって無事にウエイトペイントまで終わりました。完成形が↓です。

![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/007.png)![](../../assets/images/2026-11-30-続blenderでアニメーション作成part1デザイン1週報/008.png)

ウエイトペイント完了

目に見えて大きい破綻はないのですが、腕が下向きで体にくっついているため急な角度にしようとすると、くっついていた部分がうにょーんと引き延ばされて破綻が生じます。

脚は問題ないですが腕の可動域は狭めです。

次回、アニメーションを付ける時は違和感が出ないように動かしたいです！

**みあ**

**みひろ**

**かのこ**

今回はアニメーション作成の第二弾という事で操作に段々慣れてきたな、という感じがします。

次回のアニメーションを作る作業も精力的に行いたいです！

#### グラレコ

![](https://medium.com/_/stat?event=post.clientViewed&referrerSource=full_rss&postId=d197eb3590df)

---

[続・Blenderでアニメーション作成！Part1【デザイン1週報】](https://medium.com/furuhashilab/%E7%B6%9A-blender%E3%81%A7%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E4%BD%9C%E6%88%90-part1-%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B31%E9%80%B1%E5%A0%B1-d197eb3590df) was originally published in [Furuhashi(mapconcierge)Lab.](https://medium.com/furuhashilab) on Medium, where people are continuing the conversation by highlighting and responding to this story.
