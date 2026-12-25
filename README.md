# 路線図×ストーリーラインの試作

文豪の居住の移り変わりを、実在の地図と年表の両方で1枚に読める図にした試作である。

**公開ページとリンク**

<!-- readme-links:start -->
- サイト：[路線図×ストーリーラインの試作](https://on6848.github.io/metro-storyline/)
- 論文：[草稿（第 1 版）。claude.ai の非公開ページであり、作成者だけが開ける](https://claude.ai/artifact/NqLJU2wsecHQ2Zgtkgc3x3)
<!-- readme-links:end -->

![地図の図（平面）：文豪14人の居住](docs/real-globe.png)

図1　`real-globe.html`：世界地図の上に居住の枠を置いた図（文豪14人、1867〜1948年）

## 概要

- **課題**：人物の時間の流れを描く Storyline 可視化では、場所は縦に並ぶ帯になり、実際の地理の位置関係が失われる。一方で、地図に転居の線を引くと、いつ誰が同じ場所にいたかを読み取れない。
- **作ったもの**：地図上の各地域に枠を置き、枠の中を横軸＝年の小さな Storyline 可視化にした図である。転居は枠どうしを結ぶ線で描く。スライダー α で、地理寄りの配置（α＝0）と普通の Storyline 可視化（α＝1）を連続的に切り替えられる。
- **工夫した点**：転居の線は、格子の上の A* 探索で経路を選ぶ。経路の費用には、曲がり、ほかの線と同じ向きに重なること、ほかの線を直角に横切ること、枠を通ることを加え、全員の線を引いた後で1人ずつ引き直す。東京の外の居住地は、東京の中心から見た実際の方角に置き、距離 r を対数で縮める（r′＝1430＋484・ln(r/1430) px）。地図の図（`real-globe.html`）では、拡大率に応じて枠の粒度（国・地方・都道府県と州・町と地区）を切り替える。
- **規模・成果**：実データは文豪14人の居住の記録135件（1867〜1948年、出典つき）である。公開ページは一覧を含めて17枚あり、実データの図5枚と、架空のデータで描き方を比べた試作11枚から構成される。

## 使った技術

```mermaid
flowchart LR
  subgraph src["元のデータ"]
    s1["文豪の居住地・結社・交流<br>JSON"]
    s2["OpenStreetMap<br>Natural Earth<br>地球地図日本<br>国土数値情報"]
  end
  subgraph gh["GitHub Pages"]
    html["HTML・CSS<br>データを埋め込んだページ"]
  end
  subgraph br["ブラウザ（JavaScript）"]
    proj["地図の投影<br>メルカトル図法・正射図法"]
    astar["枠の配置と<br>A* による経路探索"]
    svg["SVG の図"]
    proj --> svg
    astar --> svg
  end
  s1 & s2 --> html
  html --> proj & astar
```

| 技術 | 用途 |
|---|---|
| JavaScript（ライブラリなし） | 枠の配置、A* による経路探索、交差の数の計算、地図の投影（メルカトル図法・正射図法） |
| SVG | 図の描画 |
| HTML・CSS | ページの構成 |
| OpenStreetMap、Natural Earth、地球地図日本、国土数値情報 | 東京の河川・濠・鉄道・皇居の形、陸と国境・州の境界、都道府県の形、鉄道の線 |
| GitHub Pages | 公開 |

公開ページ：https://on6848.github.io/metro-storyline/

## ページの構成

公開ページの一覧（`index.html`）から、実データの図と、架空のデータで描き方を比べた試作に進む。`real-morph.html` は、文豪の居住の記録（`data/bungo-residences.json`）と東京の地物のデータ（`data/osm-features.json`）を読み込んで描く。

```mermaid
flowchart LR
  idx["index.html<br>ページの一覧"]
  subgraph real[実データ：文豪の居住]
    rm["real-morph.html<br>α で地理寄り⇄ストーリーライン"]
    rg["real-globe.html<br>平面・球の地図"]
    dc["dir-compare.html<br>転居の向きの表し方6通り"]
  end
  subgraph fake[架空のデータの試作]
    tl["timeline.html<br>最初の試作"]
    geo["geo.html<br>地理×年表の4案"]
    mo["morph.html・morph-ports.html<br>α による補間"]
    etc["plan1-*.html・columns.html・<br>ports-columns.html・map-storyline.html・<br>story-geo.html・axis-compare.html"]
  end
  j[("data/bungo-residences.json<br>居住・結社・交流の記録")] --> rm
  o[("data/osm-features.json<br>川・鉄道・皇居の形")] --> rm
  rm -- "静止画 img/dir-*.png" --> dc
  idx --> real & fake
```

## 実データの図

| ページ | 内容 |
|---|---|
| `real-morph.html` | 文豪12人の東京の居住（1883〜1930年）。α で、地理寄りの配置（案1）と普通のストーリーラインを行き来する。ドラッグで表示範囲を動かす |
| `real-globe.html` | 文豪14人の居住（1867〜1948年）。平面（メルカトル図法）と球（正射図法）を切り替える。拡大の度合いで、国／都道府県・州／町・地区の粒度が切り替わる |
| `dir-compare.html` | `real-morph.html` の同じ範囲を、転居の向きの表し方6通りで撮った静止画の比較 |
| `real-morph-narrow.html` | 枠の幅 130px の旧版（比較用） |
| `real-globe-v0.html` | `real-globe.html` の初期版 |

![東京の地域の枠を並べた図](img/dir-taper-a0.png)

図2　`dir-compare.html` の1枚：α＝0（案1）、転居の向き＝先細り（千駄木・小石川・本郷のあたり）

## 架空のデータの試作

`index.html` の下半分にある試作は、架空の人物・場所のデータで描き方を比べた図である。最初の試作（`timeline.html`）は、路線＝登場人物、駅＝場面、横軸＝時刻とした路線図型のストーリーラインである。

![路線図型ストーリーライン](og.png)

図3　`timeline.html`：最初の試作（架空のデータ）

## データ

- `data/bungo-residences.json`：文豪の居住地と期間、所属した結社・同人誌、記録に残る交流。出典と形式は `data/README.md` に示す。
- `data/osm-features.json`：東京の地図に描く川（隅田川・神田川・日本橋川）・濠・鉄道（山手線・中央線）・皇居の座標。

地図の出典：© OpenStreetMap contributors、Natural Earth、地球地図日本（国土地理院。dataofjapan/land が変換したもの）、国土数値情報（鉄道データ、国土交通省）。
