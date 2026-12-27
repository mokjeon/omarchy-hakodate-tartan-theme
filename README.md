# Hakodate Tartan — an Omarchy theme

函館タータンの柄をモチーフにした、[Omarchy](https://omarchy.org/) 向けテーマです。

深い紺地に、深紅・プラム・オリーブ／カーキの糸、そして淡いラインが交差するタータンの配色を、そのままデスクトップの色に移しました。

![Preview](preview.png)

## 配色

| 役割 | 色 | 由来 |
| --- | --- | --- |
| background | `#101e33` | タータンの紺地を沈めた色 |
| foreground | `#e8dde0` | 淡い糸のライン |
| accent | `#c23b40` | 深紅の格子 |
| green | `#8a8f5c` | オリーブの糸 |
| yellow | `#c2a15c` | カーキの糸 |
| blue | `#3d6a9e` | 紺地を持ち上げた色 |
| magenta | `#9a5a78` | プラム |

全22色は [`colors.toml`](colors.toml) に定義されています。ターミナル、Waybar、Hyprlandの枠、btop、通知などへ自動で反映されます。

## 壁紙

`backgrounds/` に10枚入っています。

- `0-hakodate-tartan.jpg` — 赤地の函館タータン柄を全面に敷き、少し落ち着かせた壁紙
- `1-hisao-juran-beer-bar.jpg` — ビアバーのカウンターで作家・久生十蘭が飲んでいる光景のデッサン。右下に「Mais où sont les neiges d'antan ?」
- `2-glay-hachimanzaka.jpg` — 函館・八幡坂を談笑しながら歩くGLAYのメンバーを描いたモノクロの絵
- `3-motomachi-kyujo.jpg` — 雪の夜、酒肴処「元町九条」前で立ち話をする栗本鋤雲とメルメ・カション、和服姿で歩いてくる女性を描いた絵
- `4-kikusui-koji.jpg` — 雪の菊水小路を背景に、榎本武揚を中央にジュール・ブリュネとジャーコモ・ファルファラが両脇に並ぶデッサン
- `5-shiryokaku.jpg` — 四稜郭の空中写真をモチーフに、スーラの点描画風に描いた星形土塁と森

- `6-motomachi-park.jpg` — 元町公園で深瀬鴻堂、森鴎外、アーネスト・サトウが談笑するデッサン。高城高さんの「坂の上の対話」にインスピレーションを受けました

- `7-urayakei.jpg` — 函館山の逆側の山から見た函館の裏夜景です。印象派の画風で描きました

- `8-hasegawa-brothers.jpg` — 公立はこだて未来大学前の芝生で寛ぐ長谷川海太郎・潾二郎・濬・四郎の4兄弟のスケッチ

- `9-tsutaya-starbucks.jpg` — 函館蔦屋書店のスターバックスで向かい合ってコーヒーを飲むフィリップ・グロード神父とカール・レイモン

## インストール

Omarchyメニューの *Install > Style > Theme* から、このリポジトリのURLを指定してください。

手動で入れる場合:

```bash
git clone https://github.com/mokjeon/omarchy-hakodate-tartan-theme ~/.config/omarchy/themes/hakodate-tartan
omarchy-theme-set hakodate-tartan
```

## ライセンス

MIT
