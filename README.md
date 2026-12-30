# dialektike

思想書を読みながら、引用・要約・自分の意見を書き、気になった二箇所をつないで論証をたどるための読書ノートです。

**設計段階です。** 以下は開発予定の操作例です。最初のリリースでは、一冊の中で書く・つなぐ・読み返す・推敲するところまでを扱います。

[開発ロードマップ](https://github.com/hib2018/dialektike/issues/15) · [最初の実装](https://github.com/hib2018/dialektike/issues/19) · [MVPの通し確認](https://github.com/hib2018/dialektike/issues/1)

## 一冊のノートでできること

一冊につき一つの編集欄を使います。読んだ内容は自分で入力し、関係の種類と範囲も自分で決めます。分類や階層を先に作る必要はありません。書きながら以前のメモを開いたり、読み返しながら新しい意見を加えたりできます。

### 1. 発言者を区別して書く

架空の本『自由を考える』の著者Aが、思想家Bの言葉を引用して自分の定義を示す例です。

```text
p.34 @思想家B
::q 自由とは、他者に妨げられずに行動できることだ。

---

p.35 @著者A
自由 ::= 自分の行動を自分で決められること

::! 選択肢を知らなければ、妨害がなくても自分で決められないのではないか。
```

p.34で引用したのはA、発言したのはBです。引用だけでAがBに賛成したとは判断しません。p.35はAの考えを読み手が要約したものです。最後の疑問は自分の意見として同じノートの別枠に表示します。

| 入力 | 扱い |
|---|---|
| 改行・空行 | 自由に入力できる。空行だけではメモを分けない |
| 単独行の `---` | メモの区切り。通常の本文ではMarkdownの水平線より優先する |
| 行頭の `p.12` / `p.12-15` | 次の指定までページを引き継ぐ |
| `@人物名` | 発言者を補完。候補にない人物も追加できる。指定がなければ本の著者 |
| 指定なし / `::q` / `::!` | 要約 / 引用 / 自分の意見 |

出典や記述の種類は、任意の範囲を選択して後から変更できます。書きかけの記号もそのまま保存します。

### 2. 二つの範囲をつなぐ

p.34の「他者に妨げられずに行動できること」を選び、**⇄ 対比**を指定します。接続元を保持したままp.35へ移動し、「自分の行動を自分で決められること」を選んで確定します。自分の意見も同じ手順でつなげられます。

キーボードでは `::` で候補を開くか、次の記号を直接入力します。確定後は記号だけを表示し、通常の文章にある等号や矢印は関係として扱いません。

| 入力 | 表示 | 左右の読み方 |
|---|---|---|
| `::=` | ＝ 定義 | 概念 ＝ 定義文 |
| `::->` | → 帰結 | 前提 → 結論 |
| `::<-` | ← 根拠 | 主張 ← 根拠 |
| `::<>` | ⇄ 対比 | 記述A ⇄ 記述B |
| `::x` | × 批判 | 主張 × その主張への反論 |
| `::~` | ≒ 類似 | 記述A ≒ 記述B |

追加の関係は `【具体例】` のように日本語で表示します。`【` や `::具体例` から選べる固定候補と、逆方向から見たときの文言は[関係一覧のIssue](https://github.com/hib2018/dialektike/issues/3)で管理します。

### 3. 本文の直下で論証をたどる

普段は関係のある箇所に細い下線を引きます。下線を開くと、直下に接続先が一段だけ表示されます。

> **p.35　著者A｜要約**  
> 自由 ＝ 自分の行動を自分で決められること
>
> ↳ **⇄ 対比　p.34　思想家B｜引用**  
> 他者に妨げられずに行動できること

- 一度つなげば両側から開けます。主張からは「根拠」、根拠からは「支える主張」と読めるようにします。
- 必要な枝を一段ずつ展開・折りたたみできます。同じ経路で既出の箇所はリンクで示します。
- 文章の挿入・修正・移動に関係が追従します。接続した範囲を完全に削除するときだけ解除を確認します。

## 実装計画

| 段階 | 確認する動作 |
|---|---|
| 基盤 | [Reactの起動](https://github.com/hib2018/dialektike/issues/19)、[Goの疎通](https://github.com/hib2018/dialektike/issues/20)、[PostgreSQLの初期化](https://github.com/hib2018/dialektike/issues/21) |
| 一冊の記録 | [本棚](https://github.com/hib2018/dialektike/issues/13)から[Tiptap](https://github.com/hib2018/dialektike/issues/5)を開き、[保存・復元](https://github.com/hib2018/dialektike/issues/24)する |
| 出典 | [ページ](https://github.com/hib2018/dialektike/issues/25)・[発言者](https://github.com/hib2018/dialektike/issues/26)・[記述の種類](https://github.com/hib2018/dialektike/issues/14)を[後から直す](https://github.com/hib2018/dialektike/issues/27) |
| 関係 | [範囲選択](https://github.com/hib2018/dialektike/issues/29)と[記号入力](https://github.com/hib2018/dialektike/issues/30)でつなぎ、[多階層に展開](https://github.com/hib2018/dialektike/issues/31)する |
| 推敲 | [部分編集](https://github.com/hib2018/dialektike/issues/32)・[移動](https://github.com/hib2018/dialektike/issues/33)・[完全削除](https://github.com/hib2018/dialektike/issues/34)を試し、[一冊で通し確認](https://github.com/hib2018/dialektike/issues/1)する |

**MVP後**に[書籍をまたぐ接続](https://github.com/hib2018/dialektike/issues/35)、[接続先への移動と復帰](https://github.com/hib2018/dialektike/issues/36)、[全文検索](https://github.com/hib2018/dialektike/issues/37)、[検索と最近の記述からの接続](https://github.com/hib2018/dialektike/issues/38)、[スマホ操作](https://github.com/hib2018/dialektike/issues/6)、[本人のデータへのアクセス制御](https://github.com/hib2018/dialektike/issues/39)、[端末間同期](https://github.com/hib2018/dialektike/issues/10)を扱います。振り返りは全文検索に絞り、専用の比較画面や関係別フィルターは保留します。

## 技術構成

| 領域 | 採用技術と役割 |
|---|---|
| ブラウザ | TypeScript・React・Tiptap で入力、補完、選択範囲の追従、インライン展開を扱う |
| API | Go で書籍・ノート・関係を検証し、保存・取得する |
| データベース | PostgreSQL に本文、出典、選択範囲、関係を保存する |

[保存形式の例](https://github.com/hib2018/dialektike/issues/12)をフロントとAPIで共有します。MVPでは接続先を同じ本に限定しつつ、両端をノートIDと範囲IDで識別し、将来の書籍横断に備えます。
