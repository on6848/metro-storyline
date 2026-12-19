# 路線図×ストーリーラインの試作

![画面](og.png)

文豪12人の居住の移り変わり（1883〜1930年）を、実在の地理と年表の両方が1枚で読める図にする試作である。各地域の枠の中は、横軸を年とした小さなストーリーラインになっている。

公開ページ：https://on6848.github.io/metro-storyline/

- `real-morph.html`：平面の図。α で、地理寄りの配置と普通のストーリーラインを行き来する。ドラッグで表示範囲を動かす。
- `real-globe.html`：回せる球の図。拡大の度合いで、国／都道府県・州／町・地区の粒度が切り替わる。
- `dir-compare.html`：転居の向きの表し方6通りの比較。
- `data/bungo-residences.json`：居住の記録（出典は `data/README.md`）。

地図の出典：© OpenStreetMap contributors、Natural Earth、地球地図日本（国土地理院。dataofjapan/land が変換したもの）。
