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

`backgrounds/` に4枚入っています。

- `0-hakodate-tartan.jpg` — タータン柄を全面に敷き、紺のベールで落ち着かせた壁紙
- `1-hakodate-tartan-band.jpg` — 静かな紺地に、タータンの帯を一本引いた壁紙
- `2-hisao-juran-beer-bar.jpg` — ビアバーのカウンターで作家・久生十蘭が飲んでいる光景のデッサン。右下に「Mais où sont les neiges d'antan ?」
- `3-glay-hachimanzaka.jpg` — 函館・八幡坂を談笑しながら歩くGLAYのメンバーを描いたモノクロの絵

## インストール

Omarchyメニューの *Install > Style > Theme* から、このリポジトリのURLを指定してください。

手動で入れる場合:

```bash
git clone https://github.com/mokjeon/omarchy-hakodate-tartan-theme ~/.config/omarchy/themes/hakodate-tartan
omarchy-theme-set hakodate-tartan
```

## ライセンス

MIT
