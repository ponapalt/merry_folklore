# GHOST.md

このゴーストに固有の情報です。AI エージェントは作業の前に、`ukagaka-developer` スキルの指示（`AGENTS.md` のスタブが案内します）とあわせて読みます。
作者が自由に書き換えるファイルで、スキルの更新で上書きされることはありません。

## このゴーストについて

- 名前（`ghost/master/descript.txt` の `name`）: メリーさんの電話
- キャラクター（`sakura.name` / `kero.name`）: `\0` メリー（都市伝説のメリーさん）、`\1` デンワ仮面（据え置き電話「イエデンワ」の頭をした男）
- 作者（`craftman` / `craftmanw`）: [SSPBT/GL09]Team Merry=san Telephone / [SSPBT/GL09]Team あなたの画面に居るの。ディレクター兼雑用係はぽな@ばぐとら（`readme.txt` に担当の一覧がある）
- 配布先・ネットワーク更新の URL: https://ponadocs.shillest.net/merry_folklore/ （GitHub Pages。nar は `merry_folklore.nar`、Releases の `latest` にもある）
- バルーン: `merry_denwa`（専用バルーン。自分の `homeurl` と更新ファイルを持ち、単独の nar でも配る。下の「配布」）
- 元にしたテンプレートやゴースト: YAYA の「紺野ややめ」のテンプレートと、あやりりす / あやりりす EX（簡易記法）
- SHIORI: YAYA（`yaya.dll` は 600 系の Tc608-11）。文字コードは UTF-8（下の「文字コード」）
- YAYA の仕様書: https://yaya-shiori.github.io/yaya-docs/ （文法と関数は推測で書かず、ここで確かめる）
- 公開先: https://github.com/ponapalt/merry_folklore （もとは SVN の `svn://svn.shillest.net/merry_folklore/trunk`。GitHub への移行時に r152 の export から始めた。履歴は引き継いでいない）

## ライセンス

- 辞書: `ghost/master/` 以下のスクリプトはすべて自由に利用できる（`readme.txt`）。システム辞書（`ghost/master/system`）は yaya-dic（Public Domain）
- シェル: 作者は帽子屋さん。`readme.txt` の著作権意識の表では、マスターシェルの改変物の配布と、マスターシェルを素材として使うことは不可（`×`）。追加シェルとバルーンの配布は可。したがって **`shell/master/` の画像は編集しない**
- スクリーンショットの転載は可。metainfo のプレビュー（`.ukagaka/preview/`）は、SSP が合成した立ち絵の画像で、`scripts/dump-surface.ps1` で作った

## 文字コード

- 辞書（`ghost/master/` の `yaya.txt`、`yaya_*.txt`、`*_config.dic`、`system_config.txt`、`lilith_config.txt`）、`descript.txt`、`install.txt`、`readme.txt` は **UTF-8**。`yaya.txt` の先頭に `charset, UTF-8` がある
- セーブファイル `yaya_variable.cfg` は、見出し `//savefile_charset,UTF-8` の付いた UTF-8。見出しの無い旧形式のセーブは Shift_JIS だったので、`yaya.txt` の `charset.save.old, Shift_JIS` で読む
- **例外: `ghost/master/mop/*unit.txt` は Shift_JIS のまま**（能力値やスキルを書いたユニットデータで、SSP が読むものではなく、読み手の文字コードが不明のため）。UTF-8 前提の道具で編集しない
- もとは辞書もすべて Shift_JIS だった。古いブランチや SVN の履歴から取り込むときは変換が要る

## 辞書の構成

- 読み込む辞書（`ghost/master/yaya.txt` の `dic` / `dicdir`、`include`）:
  - `system_config.txt`: 設定辞書 `yaya_config.txt` を最初に読み、続けて yaya-dic の `system/yaya_base/shiori3.dic`、`optional.dic`、`lint.dic` を読む（`compatible.dic` は読まない）
  - `lilith_config.txt`: `aya_lilith_config.dic`、`aya_lilith_ex_config.dic` のあと、`dicdir, system/aya_lilith` で あやりりす / あやりりす EX の本体を読む
  - このゴーストの辞書: `yaya_word.txt` `yaya_string.txt` `yaya_aitalk.txt` `yaya_bootend.txt` `yaya_change.txt` `yaya_mouse.txt` `yaya_menu.txt` `yaya_etc.txt` `yaya_anchor_lib.txt` `yaya_anchor.txt`
- 緊急モード（`yaya_emerg.txt`）: 無い
- システム辞書（`ghost/master/system`）: YAYA-shiori/yaya-dic の **git submodule**。中身は変えない（変更が要るなら上流へ）
  - `config.dic` は読まない。代わりに、このゴースト側の `yaya_config.txt` が `#globaldefine` を持つ（`SHIORI3FW.AUTO_DATA_CONVERT` は従来どおり 1。新しい yaya-dic の既定は 0）。yaya-dic の `config.dic` に設定が足されたときは、`yaya_config.txt` に写す
  - SVN 時代の `system/` は、フォークした古い yaya-dic（`yaya_shiori3.dic` などが直下にある構成）だった。上流の履歴と照らして、手を入れた跡が無いことを確かめて移した
  - 利用者の手元に残る旧 `system/*.dic` は `delete.txt` で消す
  - 更新: `scripts/update-shiori.ps1`（yaya.dll とシステム辞書）。submodule を更新したら、ゴーストのリポジトリで `ghost/master/system` の変更もコミットする

## イベントと辞書ファイルの対応

| ファイル | 主な中身 |
|---|---|
| `yaya_aitalk.txt` | ランダムトーク（`新規追加ランダムトーク` など。あやりりす EX の簡易記法） |
| `yaya_bootend.txt` | 起動・終了トーク（初回、曜日、時間帯）、名前入力の初回、バルーンの導入（`OnBalloonBootTimeCheck`） |
| `yaya_change.txt` | シェルの切り替え、他のゴーストとの切り替え |
| `yaya_mouse.txt` | マウス反応（`なでなで0Head`、`ダブルクリック1Bust` など。名前は当たり判定） |
| `yaya_menu.txt` | 右クリックメニュー、トーク間隔、名前入力のメニュー、メニューの画像の指定 |
| `yaya_etc.txt` | 種々のイベント（インストール、消滅、BIFF、ネットワーク更新、`OnTranslate`、`OnSurfaceRestore`、キー入力） |
| `yaya_anchor.txt` `yaya_anchor_lib.txt` | アンカー単語（バルーンのリンクで解説を出す仕組み） |
| `yaya_word.txt` | 単語群 |
| `yaya_string.txt` | リソース（`On_homeurl`、ポータルの一覧、リンク集のボタン） |

新しいイベントに反応させるときに書く場所: 起動・終了なら `yaya_bootend.txt`、マウス反応なら `yaya_mouse.txt`、上のどれにも当たらない SHIORI イベントは `yaya_etc.txt`。ランダムトークは `yaya_aitalk.txt` の `新規追加ランダムトーク` に足し、先頭の日付文字列（`'2018/12/15-1'` の形）を更新する。

## キャラクターとサーフェス

| スコープ | キャラクター | 人物像（一人称、口調、性格） | 使えるサーフェス |
|---|---|---|---|
| `\0` | メリー | （未記入。トークから読み取れる範囲で作者が書き足す） | 0〜9、110、120〜126、140、141、150〜154、170、171、190（`shell/master/surfacetable.txt`） |
| `\1` | デンワ仮面 | （未記入） | 10、1002、1004、1005、1007、1014 |

| 番号 | キャラクター | 表情・内容 | 使い方の例 |
|---|---|---|---|
| 0 | メリー | 素 | `\0\s[0]` |
| 10 | デンワ仮面 | 素 | `\1\s[10]` |
| 1002 / 1004 / 1005 / 1007 / 1014 | デンワ仮面 | 驚 / 哀 / 喜 / 怒 / 爆発四散 | 台詞の `イ１００２：` のように、`イ`（`\1`）に続けて番号を書く |

- 表情の全一覧と名前は `shell/master/surfacetable.txt`。`__disabled` の組（90、91、3000、3010〜3012、4000、5000、5002、5004、5005、5007、5014）は着せ替えやアニメーション用の部品で、トークでは使わない
- 着せ替え: `\0` のアクセサリ（サンタ帽）と眼鏡（茶色・赤色・丸縁なし）、`\1` のアクセサリ（サンタカラー）。`shell/master/descript.txt` の `bindgroup`
- 当たり判定（`surfaces.txt` の `collision`）: `yaya_mouse.txt` の関数名にある `Head`、`Bust`、`Hand`、`Skirt`、`Face`（`\0`）、`EROTICA_SEVEN`、`Bust`、`Beard`、`Hand`（`\1`）。位置は `scripts/dump-surface.ps1 -Surface 0 -Collision` で見られる
- シェルの一覧: `shell/master/`（作者は帽子屋さん）。`shell/` には `master` だけが入っている

## トークの書き方

トークは、あやりりす EX の簡易記法で書く（`aya_lilith_ex_config.dic` で設定。書き方は `ghost/master/system/docs/manual_aya_lilith_ex.md`）。次は、そのマニュアルで確かめた規則。

- 形は「ヘッダ + サーフィス番号 + 区切り + 本文」。ヘッダの `メ`（または `め`）が `\0`（メリー）、`イ`（`い`、`で`、`デ`）が `\1`（デンワ仮面）。区切りは `：`（全角のコロン）か `「」`
- サーフィス番号は全角・半角のどちらでもよい（`メ０５：`、`メ05：`、`メ５：`）。**既存のトークは全角で統一されている**ので、それに合わせる
- 番号を省略したとき（`メ：`）は、前のサーフィスを引き継ぐ。トークの最初の発言で省略したときは、標準表情（`\0` は 0、`\1` は 10。`aya_lilith_ex_config.dic` の `あやりりすEX標準表情0` と `1`）になる
- 同じ話し手の続きの行は、ヘッダと番号を省いて `：` だけで始められる（改行が入る）。話し手が変わると、自動で改行とウエイトが入る
- `改行無し`、`待ち無し` などを行頭に付けて、改行やウエイトを変えられる（例: `改行なしメ１４１：`、`待ちなしイ１００２：`）
- `\0` にサーフィス 10〜19、`\1` に 0〜9 を書いても、`あやりりすEXSurfaceTranslate` が自動で直す
- ランダムトークは `<<'` から `'>>` で囲む（変数は展開されない）。マニュアルは、起動・終了・メニュー・マウス反応などには `<<"` から `">>` を使う（`%(変数)` が展開される）としている
- 例（`yaya_aitalk.txt` から）:

```
	<<'
	イ１０：イエデンワにも、そろそろ何か新機能がほしいな。
	メ４：据え置き電話に何の機能つけるっていうのよ。
	イ１００５：例えば、最近の流行を取り入れて、電子決済機能だ。
	おサイフケータイ機能とかな…
	メ１４１：それ、コンビニとかまで持っていくの？
	'>>
```

- 上の例の 4 行目のように、ヘッダの無い行が既存のトークにある（前の話し手の続きとして使われているように見えるが、マニュアルに書かれた規則ではなく、確かめていない）。新しく書くときは、規則どおり `：` で始める
- 辞書のインデントはタブ

## 配布

- ネットワーク更新は GitHub Pages（https://ponadocs.shillest.net/merry_folklore/）。`.github/workflows/auto_check.yml`（辞書チェック）に成功すると `auto_deploy.yml` が走る
- `auto_deploy.yml` は、ゴーストの nar と更新ファイル（`updates2.dau`、`updates.txt`）、バルーンの更新ファイル（`merry_denwa/updates2.dau` など）、metainfo（`.ukagaka/`）を Pages に出す。バルーンだけの nar（`merry_denwa/merry_denwa.nar`）は `auto_deploy.yml` 自身が作り、Releases の `latest` にもゴーストの nar と並べて置く
- バルーンは自分の `homeurl`（`https://ponadocs.shillest.net/merry_folklore/merry_denwa/`）を持つので、ゴーストとは別に更新できる。ゴーストの更新ファイルには入れない（`.updateignore` の `/merry_denwa/`）。ゴーストの nar にはバルーンも同梱する（`install.txt` の `balloon.directory`）
- `homeurl` は 3 か所をそろえる: `ghost/master/descript.txt`、`ghost/master/yaya_string.txt` の `On_homeurl`、`merry_denwa/descript.txt`
- バルーンが入っていないときに `yaya_bootend.txt` がインストールする nar の URL も、Pages のバルーンの nar を指す
- 旧配布先（ssp.shillest.net / ms.shillest.net）から更新している利用者を新しい `homeurl` へ移す作業は、サーバー側の設定で、このリポジトリでは扱わない
- metainfo: `.ukagaka/`（UUID は `https://ponadocs.shillest.net/merry_folklore/.ukagaka/` から計算）。`ghost/master/descript.txt` の `metainfo` でそこを指す

## 独自のルール

- 辞書を変えたら `scripts/check.ps1` を通す。`lint` の指摘（未使用の関数、未定義の変数）は、既存のトークのものなので、頼まれるまで直さない
- `shell/master/` の画像は編集しない（ライセンス）。`ghost/master/system`（submodule）の中身も編集しない
- `ghost/master/mop/` は、能力値やスキルを書いたユニットデータと画像（SSP が読むものではない）。読み手が不明なので触らない
