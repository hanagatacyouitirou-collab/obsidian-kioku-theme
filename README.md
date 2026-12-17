# Kioku

Thin, quiet letters on black. A dark theme for Obsidian, made for writing in Japanese.

Body text is set much lighter than the default (200 instead of 400), so dense Japanese characters stay open and easy to read. Only three colors.

![Kioku](screenshot-large.png)

## Philosophy

Subtract rather than add. Kioku keeps the number of colors small and keeps every one of them soft.

| Role | Color |
| --- | --- |
| Title and body text | Icy white |
| Headings, links, tags | Soft blue to cyan |
| Italics and fold arrows | Pale rose |
| Accent (cursor and active note only) | Apricot |

- The lighter body text appears as Hiragino Sans W2 on macOS. Headings stay heavier (600) so the structure is still clear.
- Wider line spacing (1.75) and slightly tighter letter spacing on macOS, tuned for Japanese. Code blocks keep normal spacing.
- Column dividers use a soft teal line.
- Two extra callouts for Japanese notes: `> [!確定]` (decided, green check) and `> [!進行中]` (in progress, teal clipboard).
- Level-2 headings get a thin line that fades from left to right.
- The theme only overrides Obsidian's default CSS variables, so it stays friendly with plugins.

## Notes

- Dark mode only. In light mode, Obsidian's default look is used.
- Tuned and tested with Japanese text on macOS.

## Customizing

Edit the `--kioku-*` variables at the top of `theme.css`, or override them in a CSS snippet:

```css
.theme-dark {
  --kioku-heading: #7ac6ff; /* headings */
}
```

---

## 日本語

日本語が読みやすいように、文字を細くしました。
黒地に、色は3つだけ。書くことに目を向けるための、静かなダークテーマです。

### 考え方

足すより、引く。
画面にある色を減らし、どれも淡く落ち着かせています。
差し色の淡いオレンジは「いまの位置」を示す2か所だけに使っています。

| 役割 | 色 |
| --- | --- |
| 表題・本文 | 白に少しだけ水色 |
| 見出し・リンク・タグ | 淡い青〜シアン |
| 斜体・折りたたみの三角 | 薄い赤 |
| 差し色（カーソル／開いているノート） | 淡いオレンジ |

- 本文の太さは200（標準は400）。macOSではヒラギノ角ゴ W2で表示され、画数の多い漢字もつぶれにくくなります。
- 行間は1.75と広めに、Macでは字間を少しだけ詰めています（コードブロックはそのまま）。
- カラムの境界線は、太字の青緑を淡くした線です。
- `> [!確定]`（緑のチェック）と `> [!進行中]`（青緑のクリップボード）のボックスが使えます。
- 見出し2には、左から右へ消えていく細い線を引いています。
- Obsidian 標準テーマの変数を上書きしているだけなので、プラグインとの相性を崩しにくい作りです。

### 対応

- ダークモード専用です。ライトモードでは Obsidian 標準の見た目になります。
- 日本語の文章を書く人に向けて調整しています（macOS のヒラギノ角ゴで確認）。

### 色を変えたいとき

`theme.css` 冒頭の「色の定義」にある `--kioku-*` の値だけを書き換えれば、全体の色が変わります。
CSS スニペットで同じ変数を上書きしても構いません。

## License

MIT © Kioku Labo
