---
title: "海底データセンターProject Natick: サーバー864台、故障は陸上の約8分の1"
tags: [system-design, データセンター, 信頼性, ProjectNatick, インフラ]
private: false
---
本記事は System Design Simple の英語記事の日本語版です。原文: https://systemdesignsimple.com/microsoft-project-natick-underwater-data-center/

MicrosoftのProject Natickは、海底にデータセンターを2年間置きました。乾燥した窒素を詰めた密閉した鋼鉄の筒で、場所はスコットランドのオークニー諸島沖、水深117フィートです。中のサーバーの故障率は、陸上の対照群の約8分の1でした。

筒の中身はサーバー864台。比較に使われた855台のうち故障したのは6台で、陸上は135台中8台です。理由のほうは、チーム自身もまだ仮説として扱っています。私たちも、その線引きを崩さずに数字を見ていきます。

## なぜ海底に置くのか

きっかけは2014年のThinkWeek、社内の突飛なアイデアを出す場だったと、Microsoftの2020年9月14日の記事にあります。狙いは置き場所です。海底なら沿岸の都市のすぐそばに置けます。Microsoftによれば、世界の人口の半分以上が海岸から120マイル以内に住んでいます。冷たい海水で、潜水艦のような熱交換の配管を使った省エネな冷却もできます。

![Microsoft SourceのProject Natick記事。沿岸人口、近くの都市への低遅延、潜水艦式の冷却について](https://systemdesignsimple.com/img/posts/microsoft-project-natick-underwater-data-center/coast-120-miles.webp)

光ファイバーの中を光は1ミリ秒に約200 km進みます。120マイル、約193 kmなら、直線で片道およそ1 msです。実際の経路はもっと長いので、これは下限として見てください。考え方としては、視聴者の近くに置くCDNキャッシュと同じで、[Netflixがカトマンズで止まらない理由](https://systemdesignsimple.com/why-netflix-doesnt-buffer-in-kathmandu/)で扱っています。一方で海底の拠点は、陸へつなぐ電力と光ファイバーのケーブルに依存します。その代償は[アジアへのケーブルが切れたらどうなるか](https://systemdesignsimple.com/cable-to-asia-breaks/)の話です。

最初の筒は2015年に太平洋で105日間動きました。フェーズ2は、この案が実用的だと示すための実験です。

## 筒の中身

| 項目 | Microsoftの報告 |
|---|---|
| サーバー | 864台、12ラック、冷却システム込み |
| 筐体 | 水密の鋼鉄の筒、輸送コンテナほどの大きさ |
| 雰囲気 | 乾燥した窒素を詰めて、投入前に密閉 |
| 場所 | オークニー諸島沖の海底、水深117フィート、バラスト入りの三角の台座の上 |
| 投入 | 2018年春、ガントリー台船から降ろして片道まる1日 |
| 回収 | 2020年夏、薄い藻とフジツボをまとって |
| 比較 | 陸上の対照群 |

2年間、誰も中に入りませんでした。部品を交換する技術者もいなければ、外の空気を入れる扉もありません。

## 本当に陸上より壊れにくかったのか

この実験では、そうです。プロジェクトの責任者はMicrosoftに「水中での故障率は陸上の8分の1です」と語っています。

![Microsoft Sourceの記事。レドモンドへ送られた故障サーバーとケーブル、窒素と人についての仮説、8分の1という数字](https://systemdesignsimple.com/img/posts/microsoft-project-natick-underwater-data-center/redmond-hypothesis-one-eighth.webp)

2020年のMicrosoftのページが出すのは比率だけです。台数のほうは、[2021年のDatacenterDynamicsのインタビュー](https://www.datacenterdynamics.com/en/analysis/project-natick-microsofts-underwater-voyage-discovery/)から来ています。

| グループ | 故障 | サーバー | 期間中の故障割合 |
|---|---|---|---|
| 海底 | 6 | 855 | 0.70% |
| 陸上の対照群 | 8 | 135 | 5.9% |

0.70%を5.9%で割ると約0.12で、8分の1に近い値です。855という数字にも注意してください。筒に載っていたのは864台で、比較に使われているのはそのうち855台です。故障は合計14台だけなので、陸上で2台増減するだけで比率は大きく動きます。インタビューでは、使ったのが古めの機器だったので、今のサーバーにそのまま当てはまらないかもしれない、という留保も付いています。1つの筒、1つの場所での、1つの結果として読むのが正直なところです。

## 乾燥した窒素が腐食を遅らせる仕組み

チームの仮説は2つです。窒素は酸素より腐食しにくいこと。そして、中に人がいないので部品をぶつけないこと。3つ目の違いとして、外の海が温度を一定に保つこともあります。全部が同時に変わっているので、この実験ではどれが効いたのかを切り分けられません。ただ、腐食のほうには、よく文書化された仕組みがあります。

サーバーメーカーが書いた[ASHRAE TC 9.9の汚染ガイドライン](https://www.ashrae.org/File%20Library/Technical%20Resources/Publication%20Errata%20and%20Updates/2011-Gaseous-and-Particulate-Guidelines.pdf)は、データセンターでよくある腐食故障を2つ挙げています。1つは銅のクリープ腐食で、硫黄を含むガスと湿気が基板上の銅を硫化銅に変え、それが広がって近くの回路を短絡させます。もう1つは、硫黄ガスが抵抗のような小さな表面実装部品の中の銀を食べて、回路が開いてしまうものです。ほこりも3つ目の経路で、湿度がある程度を超えると水を吸って導電性を持ちます。

外の空気は、ろ過しなければ腐食性のガスや粒子を持ち込みます。密閉した筒は新しい汚染を限って、窒素充填は酸素と湿気を減らしました。もっとも、ケーブルやプラスチックから中に出るガスもチームは調べています。Natickで報告された故障が腐食によるものだったとは、誰も示していません。この仕組みが言えるのは、乾燥した密閉雰囲気が効いた可能性は筋が通る、ということまでです。

## 修理なしで予備をどう数えるか

Microsoftの「ライトアウト」という説明では、艦隊はおよそ5年周期で丸ごと交換され、早く死んだサーバーは電源を切られます。その場で死なせる、というやり方です。死んだサーバーはラックに残って、誰も直しません。修理なしの設計は、故障分を予備サーバーとして先に買っておく必要があります。

![Microsoft Sourceの記事。ライトアウト型データセンターの説明、5年周期の交換と早期故障の切り離し](https://systemdesignsimple.com/img/posts/microsoft-project-natick-underwater-data-center/lights-out-taken-offline.webp)

ここからの数字は、私たちの計算例です。各サーバーが同じ年間故障率で独立に壊れ、修理はなく、5年後に約1,000台動いていてほしい、と置きます。

```text
Illustrative AFR 4%:    survive 5 years = 0.96^5  = 0.815
                        install 1,000 / 0.815 = about 1,227 for 1,000 on average
                        about 1,260 for an approximate 97.5% probability of 1,000

Illustrative AFR 0.5%:  survive 5 years = 0.995^5 = 0.975
                        install 1,000 / 0.975 = about 1,026 for 1,000 on average
                        about 1,036 for an approximate 97.5% probability of 1,000
```

1,026台入れても、1,000台残るのは平均の話で、半分くらいの確率で少し足りなくなります。97.5%の行は、独立故障のモデルで二項分布のばらつきに標準偏差の約2倍を足した近似です。どちらの故障率もNatickで測ったものではありません。実際の艦隊は独立の前提を破ります。[USENIX FAST '07のディスク交換の研究](https://www.usenix.org/conference/fast-07/disk-failures-real-world-what-does-mttf-1000000-hours-mean-you)は、現場の交換率がデータシートの数字を大きく上回り、交換が時期的に固まることを示しました。共有の電源やネットワークスイッチがラックごと落とすこともあるので、密閉設計にはその分の余裕も要ります。

予備のハードウェアは半分です。ソフトウェアのほうも、ヘルスチェックの欠落で死んだサーバーを見つけ、仕事を振るのを止めて、別の場所で再開しなければなりません。[メインサーバーが午前3時に死んだらどうなるか](https://systemdesignsimple.com/main-server-dies-at-3am/)の話です。残りのサーバーがその負荷を受け止められるかは、計画した余裕次第です。これは一般的な設計手順で、Natick自身のソフトウェアがどう動いていたかの説明ではありません。

## 私たちの見方

![Project Natickサイトのフェーズ2結果パネル。陸上対照群との信頼性比較など](https://systemdesignsimple.com/img/posts/microsoft-project-natick-underwater-data-center/natick-phase-2-results.webp)

この実験では、海底のグループのほうが報告された故障は少なかった。それが言えることです。どの環境の違いが差を生んだのか、別の場所で効果がどれくらいになるのかは、この結果からは決まりません。故障14台で正確な倍率も支えられません。陸上のシステムへの教訓は、ASHRAEの腐食ガイドラインのほうに寄っています。必要な場所では湿度を管理し、腐食性のガスと粒子をろ過すること。修理なしで設計するなら、予備を先に買い、ソフトウェアに死んだサーバーを迂回させることです。

| 選択肢 | 向いていること | 代償 |
|---|---|---|
| 技術者のいる陸上データセンター | 修理、更新、あらゆるハードウェア変更 | 触る回数が多い、外の空気、温度の揺れ |
| 密閉したライトアウトの筒 | この実験では故障が少ない、冷たい水、沿岸に近い | 修理なし、予備を先買い、投入と回収に海でまる1日 |

Project Natickの事実はMicrosoftの公開ページと、リンクした2021年のインタビューからで、2026年11月20日に確認しました。艦隊の大きさ、故障率、遅延の数字は、私たちの前提と計算です。どこの会社の非公開システムの説明でもありません。

出典:

1. Microsoft Source, Project Natick underwater datacenter, 2020年9月14日。[news.microsoft.com](https://news.microsoft.com/source/features/sustainability/project-natick-underwater-datacenter/)
2. Microsoft Research, Project Natick。[natick.research.microsoft.com](https://natick.research.microsoft.com/)
3. DatacenterDynamics, Project Natick interview, 2021年。[datacenterdynamics.com](https://www.datacenterdynamics.com/en/analysis/project-natick-microsofts-underwater-voyage-discovery/)
