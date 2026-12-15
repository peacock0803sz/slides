---
theme: ../../themes/on-air
title: "施策の前に分母を決める: SREにも統計的な根拠を"
titleTemplate: "%s: 2026-12-17 Kubernetes Novice Tokyo #43"
favicon: https://img.p3ac0ck.net/icons/Crest.png
layout: cover
lineNumbers: true
htmlAttrs:
  lang: ja
presenter: dev
seoMeta:
  ogTitle: 施策の前に分母を決める
  ogDescription: "Peacock (Yoichi Takai), at 2026-12-17 Kubernetes Novice Tokyo #43"
  ogImage: https://slides.p3ac0ck.net/k8snovice43/cover.png
  ogUrl: https://slides.p3ac0ck.net/k8snovice43/index.html
  twitterCard: summary_large_image
  twitterTitle: 施策の前に分母を決める
  twitterDescription: "Peacock (Yoichi Takai), at 2026-12-17 Kubernetes Novice Tokyo #43"
  twitterImage: https://slides.p3ac0ck.net/k8snovice43/cover.png
  twitterSite: https://slides.p3ac0ck.net/
  twitterUrl: https://slides.p3ac0ck.net/k8snovice43/index.html
hideInToc: true
---

# 施策の前に分母を決める

## ―  SREにも統計的な根拠を ―

### Peacock (Yoichi Takai) / GROOVE X, Inc.<br>2026.12.17 Kubernetes Novice Tokyo #43

<!--
タイトルだけ読んで、すぐ自己紹介へ
-->

---
layout: profile
image: https://img.p3ac0ck.net/icons/ohtsukawind21st-r.jpg
---

# 自己紹介: お前、誰よ

- 名前: Peacock (高井 陽一) / `peacock0803sz`
- 仕事: [GROOVE X 株式会社](https://groove-x.com/)、クラウドチーム
    - LOVOTのクラウドインフラの運用と最適化
- PyCon JPなどカンファレンス運営 (2020 -)
- 趣味: クラシック音楽、カメラ、ビール

<!--
20秒

GROOVE Xのクラウドチームで、2025年10月から、LOVOTのクラウドインフラの運用と最適化を担当している。  
今日は、その運用で入れた施策が効いたかどうかを測った話をする。

速めに通す。
-->

---
layout: summary
---

# [SRE](https://sre.google/)の施策も、3つを先に決めてから入れる

<v-clicks>

1. 分母
    - 件数は、稼働時間やリクエスト数で割って率にする
2. 比較相手
    - 施策の前の区間と、施策を入れた時刻を残す
3. 判定基準
    - どう動けば効いたとするかを、結果を見る前に書く

</v-clicks>

<!--
40秒

一番持ち帰ってほしいのはこの1枚。  
SREの施策も、効いたかどうかを統計的な根拠で判定できる。  
そのために、施策を入れる前に3つを決めておく。

[click] 1つ目は分母。  
件数は、稼働時間やリクエスト数で割って率にする。

[click] 2つ目は比較相手。  
施策の前の区間と、施策を入れた時刻を残す。

[click] 3つ目は判定基準。  
どう動けば効いたとするかを、結果を見る前に書く。

今日は施策を2つ比べる。  
1つ目は何も決めずに入れて、約4か月たっても効いたか分からなかった施策。  
2つ目は結果を見る前に3つを書いてから測り、判定まで出せた施策。
-->

---

# 背景: Spot VMは安いが、止まる可能性がある

- [LOVOT](https://lovot.life/)のバックエンド基盤は[GKE](https://cloud.google.com/kubernetes-engine)で動いている
- コストを下げるため、ほとんどのDeploymentをpreferredの[nodeAffinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)で[Spot&nbsp;VM](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/spot-vms)のノードへ寄せた
- Spot VMはGoogle Cloudの都合で止められる。これを**preempt**と呼ぶ
- 何台かまとめてpreemptされると、その上のPodも一斉に消える

<!--
40秒

LOVOTは家族型ロボットで、そのバックエンドがGKEで動いている。  
コストを下げるため、ほとんどのDeploymentをpreferredのnodeAffinityでSpot VMのノードへ寄せた。  
preferredなので、Spotのノードが無ければ普通のノードにも載る。

Spot VMは安い代わりに、Google Cloudの都合で止められる。  
GKEでは、止める通知から30秒で止まるのが既定。  
何台かまとめて止まると、そこに載っていたPodが一斉に消える。これが怖かった。
-->

---

# 最初の施策: on-demandノードを空にしない

- 一斉にpreemptされても、Podをすぐ載せられるノードを残したい
- [pauseコンテナ](https://github.com/kubernetes/kubernetes/tree/master/build/pause)1個だけのDeploymentを、Spot以外のノードに置いた

```yaml
nodeAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
    nodeSelectorTerms:
      - matchExpressions:
          - key: cloud.google.com/gke-spot
            operator: DoesNotExist
```

<!--
40秒

最初の施策は、on-demandのノードを空にしないこと。  
Spotがまとめて止まったときにon-demandのノードが0台だと、新しいノードが立ち上がるまでPodの行き場がない。  
そこで、pauseコンテナを1個だけ動かすDeploymentを作り、requiredのnodeAffinityでSpotのラベルが無いノードに置いた。  
requestsはCPU 10m、メモリ16Mi。  
これだけで、on-demandのノードプールが0台まで縮まなくなる。
-->

---

# 4回数えても、効いたかどうか分からなかった

- 施策のあと3か月で、preemptの件数を4回数えた
- 本番環境の1つでは、8月に1日83.7件まで増えた
- 台数が増えたせいか、取られやすくなったせいか、4回とも区別できなかった
- 分母も比較相手も判定基準も決めず、約4ヶ月経っても判定できなかった

<!--
50秒

ここが1つ目の失敗。  
施策を入れたあと、preemptの件数を3か月で4回数え直した。  
本番環境の1つでは、8月に1日83.7件まで跳ねた。  
それでも4回とも同じところで止まった。  
件数が増えたのは、Spotの台数が増えたからなのか、1台あたりが取られやすくなったからなのか、区別できなかった。

振り返ると、3つとも無かった。  
件数を稼働時間で割っていなかった。  
観測を施策の日から始めていて、施策の前を同じ物差しで測っておらず、環境ごとにいつ入ったかも控えていなかった。  
効いたとする基準も、前より縮んでいるはず、という向きの予想だけだった。

少し溜めてから、だから約4か月たっても判定できなかった、と言う。
-->

---

# 件数は、稼働時間と率のかけ算

<div class="definition">
preemptの件数 =
<span class="rhs">Spotの稼働時間 × 時間あたりのpreempt率</span>
</div>

- 件数だけを見ても、台数が増えたのか、取られやすくなったのかは区別できない
- Spotノードの稼働時間は、[Cloud Monitoring](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c)の`instance/uptime`から復元

<style>
div.definition {
    background: #fcfcfc;
    border-radius: 8px;
    font-size: 42px;
    font-weight: 700;
    /* The edges line up with the title's tally and the bullets, the text with the title's text */
    padding: 18px 28px;
    margin: 0 0 32px;
}

div.definition > .rhs {
    display: block;
    text-align: right;
}
</style>

<!--
40秒

ここから分母の話。  
preemptの件数は、Spotのノードが動いていた時間と、時間あたりのpreempt率のかけ算になる。  
台数が倍になれば、率が同じでも件数は倍になる。

5回目の計測で、Cloud Monitoringのuptimeのメトリクスをノードプールで絞り、1時間ごとに足し上げて稼働時間を復元した。  
件数をこれで割ると、100 instance-hoursあたりのpreempt率になる。  
この稼働時間を曝露量とも呼ぶ。
-->

---
layout: numbers
---

# 割ってみると、増えていたのは率だった

<v-clicks every="3">

## +527%

### 件数

1日あたりのpreempt<br>5-7月と8月前半の比較

## +15%

### 稼働時間

1日あたりの<br>Spotの稼働時間

## +443%

### 率

稼働時間あたりの<br>preempt

</v-clicks>

<!--
50秒

本番環境の1つで、5月から7月と8月前半を比べた数字。

[click] 件数は527%増えた。

[click] でも、稼働時間は15%しか増えていない。

[click] 率が443%増えていて、件数の増加はほとんど率で説明できる。  
その後の8月後半から9月は逆に、稼働時間が5%増えたのに、率は98%下がった。

台数の変化は2割に満たないのに、率は5倍以上に上がり、そのあと50分の1以下に下がった。  
同じ時期に、ほとんどのゾーンで率が上がっていた。  
Spotの置き場所を変えたせいではなく、8月にSpotの市場が逼迫していたと読める。

4回数えて分からなかったことが、割っただけで分かった。
-->

---

# 次の施策は、preempt時の終了処理を直すこと

- preemptされたノードでは、Podが止まる間際に届いたリクエストが<br />接続拒否になっていた
- 終了処理を3か所直した
    - アプリは[SIGTERM](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)の後も15秒受け付ける
    - LBと[readinessProbe](https://kubernetes.io/docs/concepts/workloads/pods/probes/)は、新しく作った`/readyz`を見て、<br />終了中のPodを先に外す
    - Spotノードの[停止猶予](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/)を30秒から120秒へ延ばす

<!--
40秒

2つ目の施策。  
preemptされたノードの上で、Podが止まる間際に届いたリクエストが接続拒否になっていた。

直したのは3か所。  
アプリはSIGTERMを受けても15秒は受け付けを続ける。  
LBとreadinessProbeは新しく作った/readyzを見て、終了中のPodを先に外す。  
Spotノードの停止猶予は、GKEの既定だと30秒で、通常のPodには15秒しか回ってこない。  
これを120秒に延ばし、通常のPodに90秒渡す。  
あわせて、Podの終了猶予も65秒にした。

ここは速めに通す。
-->

---

# 今度は、結果を見る前に3つを書いた

- 分母は、1万リクエストあたりと、preemptされたノード1台あたり
- 比較相手は、preempt直後の窓と、その24時間前の同じ長さの窓
    - その差を、施策前の54日間と施策後の28日間で比べる
- 判定基準は、前後の差の[95%信頼区間](https://ja.wikipedia.org/wiki/%E4%BF%A1%E9%A0%BC%E5%8C%BA%E9%96%93)が0未満なら改善
    - **信頼区間**は、推定のぶれを含めた差の幅。0をまたげば、効いたとは言えない

<!--
60秒

2つ目の施策では、測る前に3つを書いた。  
どの観測値が動くはずかは、施策を入れる前の9月に表にしてあった。  
preemptの前後で接続拒否が減るはず、という予想。  
細かい物差しは、施策を入れたあと、結果のデータを見る前にノートへ書いた。

分母は、リクエスト数と、preemptされたノードの台数。

比較相手は2段ある。  
まず、preemptの直後の窓と、同じ時刻の24時間前の窓を比べ、増えた分だけを数える。  
その増えた分を、施策前の54日間と施策後の28日間で比べる。  
施策前のログは90日で消えるので、最初に保存した。

判定基準は、差の95%信頼区間が0未満なら改善、0をまたぐか標本が少なすぎれば判定できない、と先に決めた。

ここは少しゆっくり話す。
-->

---

# 決めたことは、書き換えない実験ノートに残した

- [SAENM](https://lab.cmscom.jp/blog/2026/03/24/saenm-model-intro/)は、連番の実験ノートを追記だけで積み上げる考え方
- 過去のノートは書き換えず、結論を改めるときは新しいノートを足す
- 何をいつ決めたかと、どこで止まっていたかが後から追える
    - 分母が無いまま4回持ち越したことも、ノートを並べると読める
- 詳しい経緯は[技術ブログの記事](https://tech.groove-x.com/entry/sre-measurement-with-saenm)に書いた

<QRCode text="https://tech.groove-x.com/entry/sre-measurement-with-saenm" caption="技術ブログ" caption-side="right" />

<!--
30秒

結果を見る前に書いたことは、SAENMという考え方に沿って、Jupyterの実験ノートに残した。  
過去のノートは書き換えず、結論を改めるときは新しいノートを足す。  
だから、何をいつ決めたかが後から追えるし、最初の施策で分母が無いまま4回持ち越していたことも、ノートを並べると読める。
-->

---
layout: numbers
---

# 本番環境の1つでは、改善と判定できた

<v-clicks every="3">

## 2.18

### 施策前

1万リクエストあたり<br>24時間前より増えた<br>接続拒否

## 0.17

### 施策後

差の95%信頼区間は<br>-3.43から-0.84で<br>0をまたがない<br>残りはLBのヘルスチェック

## 1.3倍

### preempt率

同じ期間に、preemptは<br>むしろ増えていた

</v-clicks>

<!--
60秒

流量の多い本番環境の1つの結果。

[click] 施策前は、1万リクエストあたり、24時間前より増えた接続拒否が2.18。

[click] 施策後は0.17に下がった。  
差の95%信頼区間はマイナス3.43からマイナス0.84で0をまたがないので、先に決めた基準どおり改善と判定した。  
ノード1台あたりに直すと231件から20件で、残りはすべてLBのヘルスチェック。

[click] ここで分母が効く。  
同じ期間にpreemptの率は1.3倍に増えていたので、preemptが減ったから接続拒否が減ったわけではない。

ただし、これは3か所の変更を合わせた前後の差で、9月から10月と11月を比べている。  
季節やトラフィックの違いは統制していない。  
停止猶予だけの効果は、次のスライドのとおり分けられない。
-->

---

# 停止猶予だけの効果は、判定できないと書いた

- 停止猶予は、4環境に同じ日の8分間でまとめて入れていた
- 入れた時刻はPRにも残っておらず、[監査ログ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/audit-logging)から掘り起こした
- 直前の区間は長くても27時間しかなく、その間のpreemptは0件だった
- 次の施策は環境ごとに日をずらし、間にpreemptが何件か入るまで待つ

<!--
45秒

停止猶予を延ばしただけの効果は分からない。  
停止猶予は、4環境に同じ日の8分間でまとめて入れていた。  
入れた時刻はPRにもリポジトリにも残っておらず、GKEの監査ログから掘り起こした。

しかも、停止猶予の直前の区間は長くても27時間で、その間にpreemptが1件も無かった。  
比べる相手が無いので、先に決めた基準どおり、標本不足で判定できないと書いた。

比較相手は、測り方より前に、入れ方で決まる。  
次の施策は環境ごとに日をずらし、間にpreemptが何件か入るまで待ってから次の環境に入れる。
-->

---
layout: summary
---

# まとめ: 施策を実施する前に決めること

<v-clicks>

1. 分母
    - 件数は稼働時間やリクエスト数で割る。件数+527%の大半は率の上昇だった
2. 比較相手
    - 施策の前の区間を残し、入れる時刻は環境ごとにずらす
3. 判定基準
    - 結果を見る前に書く。信頼区間が0をまたげば、判定できないと言う

</v-clicks>

<!--
40秒

最後にもう一度。  
SREの施策も、統計的な根拠で判定できる。  
そのために、施策の前に3つを決める。

[click] 分母で割らないと、件数の527%増を、台数が増えたせいだと読み違えかねない。

[click] 比較相手は入れ方で決まるので、施策前の区間を残し、環境ごとに日をずらす。

[click] 判定基準は結果を見る前に書き、信頼区間が0をまたげば判定できないと言う。

懇親会で聞かれそうなこと

- 最初の施策は結局効いたのか。いまも判定できていない。一部の環境では、on-demandのノードが0台から1台になった日からrollout時刻を後で復元できたので、次の前後比較はその日を境にする
- なぜ各サービスの1Podずつをon-demandに固定しなかったのか。約24サービスの移し替えに5週間かかる見積もりで、一斉preemptで全滅しないという目的なら、ノードを空にしないだけで足りると判断した
- ほかの環境はどうだったか。同じ基準で判定できなかった。流量の少ないもう1つの本番環境は差の信頼区間が0をまたぎ、ステージングは施策前のログが残っておらず、開発環境は標本が足りなかった
- 窓の取り方で結果が変わらないか。窓を長くしても、比較相手を7日前の窓にしても、判定は変わらなかった
- LOVOTへの影響はどうか。ヘルスチェック以外の接続拒否は、preempt直後の窓の件数で、ノード1台あたり258件から0件になった。サーバ側のログの範囲なので、LBの手前で失敗した分は数えていない
- A/Bテストはしないのか。今回はしていない。前後比較でも、24時間前の窓を比較相手にして、日内の変動を打ち消している
- 信頼区間はどう出したか。日をまとめて再標本化するブートストラップを2000回
- 統計の知識はどこまで要るか。割り算と、差に幅を付けることの2つで始められる
- Spotをやめればよいのでは。コストとの兼ね合い。preemptの率は市場で上下するので、次に逼迫したときの被害を小さくする施策を選んでいる
-->
