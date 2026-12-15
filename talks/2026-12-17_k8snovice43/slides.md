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

## SREにも統計的な根拠を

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

2025年10月からGROOVE Xのクラウドチームで、LOVOTのクラウドインフラの運用と最適化を担当している。  
今日は、運用を変えたときに、その効果をどう測ったかという話をする。

速めに通す。
-->

---
layout: summary
---

# [SRE](https://sre.google/)の施策を始める前に決める3つのこと

<v-clicks>

1. 分母
    - 件数は、稼働時間やリクエスト数で割って率に
2. 比較対象
    - 施策前のデータを保存し、環境ごとに導入時刻を記録
3. 判定基準
    - どの指標がどう変われば改善とみなすか、結果を見る前に書く

</v-clicks>

<!--
40秒

SREの施策に効果があったかを数字で判断するために、先に3つ決めておく。

[click] 1つ目は分母。  
件数は、稼働時間やリクエスト数で割って率にする。

[click] 2つ目は比較対象。  
施策前のデータを保存し、環境ごとに導入時刻を記録する。

[click] 3つ目は判定基準。  
どの指標がどう変われば改善とみなすか、結果を見る前に書いておく。

今日は施策を2つ比べる。  
1つ目はこの3つを決めずに始めたので、約4か月たっても効果が分からなかった。  
2つ目では結果を見る前に3つを書き出し、改善したかどうかを判定できた。
-->

---

# Spot VMのコストと一斉停止のリスク

- [LOVOT](https://lovot.life/)のバックエンド基盤は[GKE](https://cloud.google.com/kubernetes-engine)で動いている
- コストを下げるため、ほとんどのDeploymentで<br />[nodeAffinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)をpreferredに設定し、[Spot&nbsp;VM](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/spot-vms)のノードを優先した
- Google CloudがSpot VMを停止することを**preempt**と呼ぶ
- 複数のノードが同時にpreemptされると、そこで動くPodも一斉に止まる

<!--
40秒

LOVOTは家族型ロボットで、そのバックエンドがGKEで動いている。  
コストを下げるため、ほとんどのDeploymentでnodeAffinityを使い、Spotノードを優先するようにした。  
preferredにしたので、SpotノードがなければオンデマンドノードにもPodを配置できる。

Spot VMは安い代わりに、Google Cloudの都合で止められる。  
これを「preempt (プリエンプト)」といい、GKEの既定の設定では通知から30秒後に停止する。  
何台かまとめて止まると、そこに載っていたPodが一斉に消える。これが怖かった。
-->

---

# 最初の施策でオンデマンドノードを確保

- Spotノードが一斉に止まっても、すぐにPodを配置できるようにしたい
- [pauseコンテナ](https://github.com/kubernetes/kubernetes/tree/master/build/pause)を1個だけ動かすDeploymentを作り、<br />配置先をオンデマンドノードに限定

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

Spotがまとめて止まったときにオンデマンドノードが0台だと、新しいノードが立ち上がるまでPodの行き場がない。  
そこで、pauseコンテナを1個だけ動かすDeploymentを作り、requiredのnodeAffinityでSpotのラベルがないノードに置いた。  
requestsはCPUが10mで、メモリが16Mi。  
これだけで、オンデマンドのノードプールが0台まで縮まなくなる。
-->

---

# preemptの件数だけで何が分かるか

- 施策後の3か月間に、preemptの件数を4回集計した
- 本番環境の1つでは、8月に1日あたり83.7件まで増えた
- Spotノードが増えたのか、各ノードが止まりやすくなったのかは分からない
- 分母も比較対象も判定基準も決めておらず、約4か月後も効果は分からなかった

<!--
50秒

施策後の3か月間に、preemptの件数を4回集計した。  
本番環境の1つでは、8月に1日あたり83.7件まで跳ね上がった。  
何度数えても、Spotノードが増えたのか、1台あたりのpreempt率が上がったのかは区別できなかった。

まず、件数を稼働時間で割っていなかった。  
観測を始めたのは施策の当日で、同じ方法で測った施策前のデータも、環境ごとの導入時刻の記録もなかった。  
「前より短くなるはず」と予想しただけで、どれだけ短くなれば改善とみなすかも決めていなかった。

少し溜めてから、だから約4か月たっても判定できなかった、と言う。
-->

---

# preempt率の分母はSpotノードの総稼働時間

<div class="definition">
preemptの件数 =
<span class="rhs">総稼働時間 × 1時間あたりのpreempt率</span>
</div>

- preempt率が同じでも、総稼働時間が2倍になれば件数も2倍になる
- Spotノードの総稼働時間は[Cloud Monitoring](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c)の<br />`instance/uptime`から復元した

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

Spotノードごとの稼働時間を合計したものが分母になる。  
同じ時間だけ動くノードが倍になれば、preempt率が同じでも件数は倍になる。

5回目の計測で、Cloud Monitoringのinstance/uptimeをノードプールで絞り込み、1時間ごとに合計して総稼働時間を求めた。  
件数を総稼働時間で割り、100 instance-hoursあたりの件数に換算した。  
この総稼働時間を曝露量とも呼ぶ。
-->

---
layout: numbers
---

# 8月前半にpreemptが増えた理由

<v-clicks every="3">

## +527%

### preempt件数

1日あたりのpreempt件数<br>5〜7月と8月前半を比較

## +15%

### Spotノードの総稼働時間

1日あたりの<br>Spotノードの総稼働時間

## +443%

### preempt率

総稼働時間あたりの<br>preempt件数

</v-clicks>

<!--
50秒

本番環境の1つで、5月から7月と8月前半を比べた数字。

[click] 件数は527%増えた。

[click] でも、稼働時間は15%しか増えていない。

[click] 率が443%増えていて、件数の増加はほとんど率で説明できる。  
その後の8月後半から9月は逆に、稼働時間が5%増えたのに、率は98%下がった。

総稼働時間の変化は2割に満たないのに、率は5倍以上に上がり、そのあと50分の1以下に下がった。  
同じ時期に、ほとんどのゾーンで率が上がっていた。  
配置先の変更だけでは説明しにくく、8月はSpot VMの需給が逼迫していたと考えられる。

総稼働時間で割って初めて、preempt率の変化が見えた。
-->

---

# 2つ目の施策で見直したPodの終了処理

- preemptでPodが止まる直前にリクエストが届くと、接続を拒否することがあった
- 終了処理を3か所修正
    - アプリは[SIGTERM](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)を受けてからも15秒間はリクエストを受け付ける
    - ロードバランサー(LB)と[readinessProbe](https://kubernetes.io/docs/concepts/workloads/pods/probes/)で`/readyz`を確認し、<br />終了中のPodを転送先から外す
    - Spotノードの[停止猶予](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/)を30秒から120秒へ延ばす

<!--
40秒

2つ目の施策で減らしたかったのは、preemptでPodが止まる直前に起きる接続拒否。

直したのは3か所。  
アプリはSIGTERMを受けても15秒間はリクエストを受け付ける。  
LBとreadinessProbeは新しく作った/readyzを見て、Podが止まる前に転送先から外す。  
Spotノードの停止猶予は、GKEの既定だと30秒で、通常のPodが終了処理に使えるのは15秒しかない。  
これを120秒に延ばし、通常のPodに90秒を割り当てた。  
あわせて、Podの終了猶予も65秒にした。

ここは速めに通す。
-->

---

# 接続拒否の減少をどう判定するか

- 分母はリクエスト数とpreemptされたノード数の2通り
- preempt直後と24時間前の同じ長さの時間帯で、接続拒否の件数を比べる
    - 24時間前からの増加分を、施策前54日間と施策後28日間で比べる
- 施策後の増加分から施策前の増加分を引き、差の[95%信頼区間](https://ja.wikipedia.org/wiki/%E4%BF%A1%E9%A0%BC%E5%8C%BA%E9%96%93)の上限が0未満なら改善とする
    - **信頼区間**は推定のばらつきを表す。0を含む場合は改善と判定できない

<!--
60秒

施策前の9月に、どの指標がどう変わるかを予想して表にした。  
その一つが、preemptの前後に起きる接続拒否の減少だった。  
具体的な測り方と判定基準は施策後に、結果を見る前にノートに書いた。

分母は、リクエスト数と、preemptされたノードの台数。

比較は2段階に分けた。  
まず、preempt直後の接続拒否の件数から、24時間前の同じ長さの時間帯の件数を引く。  
その増えた分を、施策前の54日間と施策後の28日間で比べる。  
施策前のログは90日で消えるので、最初に保存した。

施策後の増加分から施策前の増加分を引くので、減っていれば差は負になる。  
差の95%信頼区間の上限が0未満なら改善とする。  
区間が0を含む場合や標本が少なすぎる場合は判定を見送る。

ここは少しゆっくり話す。
-->

---

# 判断の経緯を残す実験ノート

- [SAENM](https://lab.cmscom.jp/blog/2026/03/24/saenm-model-intro/)は、実験ノートに通し番号を付けて記録を残す方法
- 過去のノートは書き換えず、結論を改めるときは新しいノートを足す
- いつ何を決め、どこで行き詰まったかを後から辿れる
    - 最初の施策では、分母を決めないまま4回集計していた
- 詳しい経緯は[技術ブログの記事](https://tech.groove-x.com/entry/sre-measurement-with-saenm)に

<QRCode text="https://tech.groove-x.com/entry/sre-measurement-with-saenm" caption="技術ブログ記事" caption-side="top" />

<!--
30秒

結果を見る前に書いたことは、SAENM (セーン)という考え方に沿って、Jupyterの実験ノートに残した。  
過去のノートは書き換えず、結論を改めるときは新しいノートを足す。  
最初の施策のノートを読み返すと、4回とも分母を決めずに件数だけを集計していたことが分かる。
-->

---
layout: numbers
---

# リクエストの多い本番環境での接続拒否の変化

<v-clicks every="3">

## 2.18

### 施策前

24時間前と比べた<br>接続拒否の増加分<br>1万リクエストあたりの件数

## 0.17

### 施策後

差の95%信頼区間は<br>-3.43から-0.84<br>上限が0未満なので改善

## 1.3倍

### preempt率

施策前と比べた<br>施策後のpreempt率

</v-clicks>

<!--
60秒

リクエストの多い本番環境での結果。

[click] 施策前は、preempt直後の接続拒否が24時間前より1万リクエストあたり2.18件多かった。

[click] 施策後はこの増加分が0.17件に下がった。  
差の95%信頼区間はマイナス3.43からマイナス0.84で、上限も0を下回った。  
先に決めた基準どおり改善と判定した。  
ノード1台あたりに直すと231件から20件で、残りはすべてLBのヘルスチェック。

[click] 一方、同じ期間にpreempt率は1.3倍に上がっていた。

ただし、これは3か所の変更を合わせた前後の差で、9月から10月と11月を比べている。  
季節やトラフィックの違いは統制していない。
-->

---

# 停止猶予の延長だけを評価できなかった理由

- 4環境すべてで、同じ日のわずか8分の間に停止猶予を延長
- 変更時刻はPRにも残っておらず、[監査ログ](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/audit-logging)から特定
- 比較に使える変更直前の期間は最長でも27時間で、その間のpreemptは0件
- 次回は環境ごとに導入日をずらし、preemptが何件か起きるまで待つ

<!--
45秒

停止猶予を延ばしただけの効果は分からない。  
4環境すべてで、同じ日のわずか8分の間に停止猶予を延ばした。  
変更時刻はPRにもリポジトリにも残っておらず、GKEの監査ログから特定した。

比較に使える変更直前の期間は最長でも27時間で、その間にpreemptは1件もなかった。  
変更前と比べられないため、事前の基準に従って標本不足と記録し、判定を見送った。

比較に必要なデータを確保するため、次回は環境ごとに導入日をずらす。  
preemptが何件か起きてから、次の環境に導入する。
-->

---
layout: summary
---

# 施策の前に決める3つのこと

<v-clicks>

1. 分母
    - 件数は稼働時間やリクエスト数で割る (527%増の主因はpreempt率の上昇だった)
2. 比較対象
    - 施策前のデータを保存し、環境ごとに導入日をずらす (**対照実験**的な観点)
3. 判定基準
    - 結果を見る前に、改善とみなす条件と判定を見送る条件を明確化

</v-clicks>

<!--
40秒

施策の効果を数字で判断するために、先に3つ決めておく。

[click] 分母で割らないと、件数の527%増を、台数が増えたせいだと読み違えかねない。

[click] 比較対象を確保するために、施策前のデータを残し、環境ごとに導入日をずらす。

[click] 判定基準は結果を見る前に書き、差の信頼区間が0を含む場合は判定を見送る。

懇親会で聞かれそうなこと

- 最初の施策は結局効いたのか。いまも判定できていない。一部の環境では、オンデマンドノードが0台から1台になった日から導入時刻を復元できたので、次の前後比較はその日を境にする
- なぜサービスごとにPodを1つずつオンデマンドノードに固定しなかったのか。約24サービスの移し替えに5週間かかる見積もりで、一斉にpreemptされても全停止を避けるという目的なら、ノードを空にしないだけで足りると判断した
- ほかの環境はどうだったか。同じ基準で判定できなかった。流量の少ないもう1つの本番環境は差の信頼区間が0をまたぎ、ステージングは施策前のログが残っておらず、開発環境は標本が足りなかった
- 集計する時間の長さで結果が変わらないか。集計時間を延ばしても、比較対象を7日前に変えても、判定は変わらなかった
- LOVOTへの影響はどうか。ヘルスチェック以外の接続拒否は、preempt直後に限るとノード1台あたり258件から0件になった。サーバ側のログの範囲なので、LBの手前で失敗した分は数えていない
- A/Bテストはしないのか。今回はしていない。前後比較でも、24時間前の同じ時間帯と比べて、時間帯による変動の影響を抑えている
- 信頼区間はどう出したか。日単位で再標本化するブートストラップを2000回行った
- 統計の知識はどこまで要るか。割り算と、差に幅を付けることの2つで始められる
- Spotをやめればよいのでは。コストとの兼ね合い。preempt率は市場で上下するので、次に逼迫したときの被害を小さくする施策を選んでいる
-->
