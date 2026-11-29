# 設計

アプリ本体は `ADVテキスト管理.html` の1ファイルです。HTML・CSS・JavaScript（フレームワークなし）がすべて入っています。
この文書では、データの持ち方、画面の組み立て、主な処理の流れを Mermaid の図で説明します。

- [1. 全体構成](#1-全体構成)
- [2. データモデル](#2-データモデル)
- [3. 派生データの計算](#3-派生データの計算)
- [4. 画面の構成要素](#4-画面の構成要素)
- [5. 編集と保存の流れ](#5-編集と保存の流れ)
- [6. 日付の検証](#6-日付の検証)
- [7. 章のまとまり](#7-章のまとまり)
- [8. 話者の判定](#8-話者の判定)
- [9. Naninovelへの書き出し](#9-naninovelへの書き出し)
- [10. 工程表の列の組み立て](#10-工程表の列の組み立て)

---

## 1. 全体構成

アプリの内部は「状態（S）」「派生データ」「描画」「永続化」「書き出し」に分かれます。
状態 `S` だけが正本で、それ以外はすべて `S` から計算し直せるものです。

```mermaid
flowchart TB
  UI["画面操作<br/>クリック・入力・ドラッグ"] --> ACT["操作ハンドラ<br/>act / ioAct / pointer"]
  ACT -->|変更前| UNDO["元に戻す履歴<br/>snap：Sの複製を最大100件"]
  ACT -->|変更| S[("状態 S<br/>原本＋書き出し設定")]
  S --> NORM["norm<br/>読み込み時の正規化・移行"]
  S --> DER["派生データ<br/>reorder / buildMatcher"]
  DER --> R1["ノード画面<br/>renderNodes / renderEdges / renderGroups"]
  DER --> R2["左の一覧<br/>renderSide"]
  DER --> R3["編集欄<br/>renderPanel"]
  DER --> R4["工程表<br/>renderGantt"]
  S --> P1["touch<br/>変更の記録"]
  P1 --> P2["localStorage<br/>0.4秒後に控え"]
  P1 --> P3["自動保存<br/>1.5秒後にファイルへ"]
  S --> X1["buildNani<br/>.nani 書き出し"]
  S --> X2["scriptText<br/>台本テキスト"]
```

## 2. データモデル

保存ファイル（JSON）の構造です。項目の詳細は [data-format.md](data-format.md) にあります。
ID で参照し合う関係を線で示しています。

```mermaid
erDiagram
  PROJECT ||--o{ NODE : "nodes"
  PROJECT ||--o{ WIKI_ENTRY : "wiki"
  PROJECT ||--o{ WORLD : "worlds（最大9）"
  PROJECT ||--|| NANINOVEL_SETTINGS : "naninovel"
  NODE ||--o{ EDGE : "next"
  EDGE }o--|| NODE : "to"
  NODE ||--o| CHAPTER : "chap（章の開始のみ）"
  NODE }o--o| WIKI_ENTRY : "place（柱）"
  NODE }o--o{ WIKI_ENTRY : "chars（台詞なしの登場）"
  NODE }o--o{ WORLD : "worlds（空＝共通）"
  NANINOVEL_SETTINGS }o--o{ WIKI_ENTRY : "chars・places の対応"

  PROJECT {
    int v "スキーマ版（現在4）"
    string title "プロジェクト名"
    number savedAt "最後にファイル保存した時刻"
    number editedAt "最後に編集した時刻"
  }
  NODE {
    string id PK "内部ID"
    string sid UK "シーンID（変えない・ラベル名）"
    string title
    string text "本文（改行区切り）"
    string date "YYYY-MM-DD または空"
    string place FK "WIKI_ENTRY.id（場所）"
    number x "ノード画面の座標"
    number y
  }
  EDGE {
    string to FK "NODE.id"
    string label "選択肢の文言（任意）"
  }
  CHAPTER {
    string name "章の名前"
    string file UK "章ID＝書き出しファイル名"
    bool open "ノード画面で開いているか"
  }
  WIKI_ENTRY {
    string id PK
    string name
    string_array aliases "別名・表記ゆれ"
    string cat "人物・場所・用語・アイテム・その他"
    string body "説明（[[リンク]]可）"
  }
  WORLD {
    string id PK
    string name
    string memo "成立条件のメモ（実行しない）"
    string color
  }
  NANINOVEL_SETTINGS {
    map chars "WIKI_ENTRY.id → キャラクターID"
    map places "WIKI_ENTRY.id → 背景ID"
    string loose "章外シーンのファイル名"
    bool keep "台詞の「」を残すか"
  }
```

本文の中の話者や用語は、ID ではなく**名前の文字列**でWikiと結びつきます（[ADR-0006](adr/0006-speaker-detection-from-text.md)）。
そのためWiki項目の名前を変えると、本文中の古い名前は自動では追従しません。

## 3. 派生データの計算

`reorder()` が、状態 `S` から表示用のデータをまとめて計算します。
構造を変える操作（つなぐ・日付を変える・章を作るなど）のたびに実行されます。

```mermaid
flowchart TB
  S[("S.nodes")] --> T["トポロジカル順<br/>章の開始（日付順）を起点に<br/>合流は前のシーンがすべて済んでから"]
  T --> D["日付で安定ソート<br/>日付なしは末尾"]
  D --> ORD["ORD：表示順<br/>NUM：通し番号"]
  S --> PRED["PRED：前のシーン一覧"]
  PRED --> LIM["limit：日付のある最も近い祖先のうち<br/>いちばん遅いもの"]
  LIM --> BAD["BAD：前のシーンより<br/>前の日付になっているシーン"]
  S --> CH["CH：章の開始シーン<br/>（日付順）・CHI：章番号"]
  CH --> MEM["MEM：シーン→所属章<br/>（7章を参照）"]
  S --> WM["WM：シーン→世界線の集合<br/>空なら全世界線"]
  W[("S.wiki")] --> RX["buildMatcher<br/>名前・別名の正規表現（長い順）"]
  RX --> CAST["cast / mentions / lint<br/>シーンごとに必要時に計算"]
```

## 4. 画面の構成要素

```mermaid
flowchart LR
  subgraph Header["ヘッダー"]
    H1["プロジェクト名・検索"]
    H2["元に戻す・使い方・新規・開く・その他・保存"]
  end
  subgraph Side["左：一覧"]
    S1["時系列：章フォルダ → 日付 → シーン"]
    S2["Wiki：分類 → 項目（登場シーン数）"]
  end
  subgraph Center["中央"]
    C0["表示切替：ノード / 工程表<br/>世界線の選択"]
    C1["ノード画面<br/>カード・線・章の枠"]
    C2["工程表<br/>キャラ×日付・柱で色分け"]
  end
  subgraph Panel["右：編集欄（選択時のみ）"]
    P1["シーン：タイトル・シーンID・日付・章・世界線<br/>柱・登場キャラクター・本文（30字折り返し）<br/>書き方チェック・プレビュー・用語・次へ"]
    P2["Wiki：名前・別名・分類・説明・登場シーン"]
  end
  Header --- Side --- Center --- Panel
```

ダイアログは「その他（保存・書き出し）」「Naninovelへの書き出し」「世界線の編集」「作業フォルダ」「使い方」です。
編集欄の項目の説明は、すべて項目名の横の「?」ボタンにまとめています。

## 5. 編集と保存の流れ

### 文字入力

1文字ごとに全体を描き直すと長い作品で重くなるため、打っているシーンのカードだけを即時に更新します。
一覧と工程表は、打つ手が止まってから1回だけ更新します（[ADR-0009](adr/0009-partial-render-while-typing.md)）。

```mermaid
sequenceDiagram
  actor U as 書き手
  participant P as 編集欄
  participant S as 状態 S
  participant C as ノード画面
  participant L as 一覧・工程表
  participant B as localStorage
  participant F as 原本ファイル
  U->>P: 1文字入力
  P->>S: 本文を更新
  P->>P: プレビュー・字数・書き方チェック
  P->>C: renderCard（そのシーンのカードだけ）
  Note over L: 0.4秒入力がなければ
  P-->>L: renderSide / renderGantt
  Note over B: 0.4秒後
  S-->>B: 控えを書き込み
  Note over F: 1.5秒後（保存済みファイルがあり、書き込みが許可済みなら）
  S-->>F: 自動で上書き保存
```

### 初めての保存（作業フォルダ）

```mermaid
sequenceDiagram
  actor U as 書き手
  participant A as アプリ
  participant D as 作業フォルダ画面
  participant FS as ブラウザのファイル選択
  participant DB as IndexedDB
  U->>A: Ctrl+S
  alt 作業フォルダが未設定
    A->>D: HTMLの場所を表示して案内
    U->>D: フォルダを選ぶ
    D->>FS: showDirectoryPicker
    FS-->>D: フォルダの参照
    D->>DB: workdir として記憶
    U->>D: 続けて保存先を選ぶ
  end
  A->>FS: showSaveFilePicker（作業フォルダから開始・.jsonのみ）
  FS-->>A: ファイルの参照
  A->>DB: file として記憶
  A->>FS: JSONを書き込み
  opt 控えフォルダが設定済み
    A->>FS: プロジェクト名_日付-時刻.json を書き込み
  end
```

### 起動時の読み込み

```mermaid
flowchart TB
  O["ページを開く"] --> Q{"localStorage に<br/>控えがある？"}
  Q -->|ある| L1["控えを norm して読み込み"]
  Q -->|ない| L2["HTMLに埋め込んだサンプルを読み込み"]
  L1 --> R["描画"]
  L2 --> R
  R --> I["IndexedDB から<br/>file / workdir / bakdir / outdir の参照を復元"]
```

## 6. 日付の検証

日付は「確定」ボタンで決まります。前のシーンより前の日付は確定できません。
次のシーンより後になる場合は注意を出しますが、確定はできます（日付を先送りするときに、後ろから順に直す必要がないようにするため）。

```mermaid
flowchart TB
  IN["日付を入力"] --> L["limit：日付のある最も近い祖先<br/>（合流なら最も遅いもの）"]
  L --> C1{"入力 < 祖先の日付？"}
  C1 -->|はい| NG["警告を出し、確定ボタンを無効化"]
  C1 -->|いいえ| C2{"日付のある子孫の中に<br/>入力より前の日付がある？"}
  C2 -->|はい| W["注意を表示（確定は可能）"]
  C2 -->|いいえ| OK["確定可能"]
  W --> OK
  OK --> CH{"章の開始シーン？"}
  CH -->|はい| REQ["日付は必須（消せない）"]
  CH -->|いいえ| FREE["「日付を消す」も可能"]
```

## 7. 章のまとまり

章は「章の開始シーン」から決まります。章の開始シーンは日付が必須です（[ADR-0004](adr/0004-date-based-timeline-and-chapters.md)）。

```mermaid
flowchart TB
  A["章の開始シーンを日付順に並べる"] --> B["各章の開始シーンを<br/>その章の所属にする"]
  B --> C["章ごとに、開始シーンから<br/>「次へ」を幅優先でたどる"]
  C --> D{"たどった先は<br/>所属が決まっている？"}
  D -->|決まっている| E["そこで止まる<br/>（ほかの章の開始シーン、または先に処理した章）"]
  D -->|未定| F["この章の所属にして先へ進む"]
  F --> C
  E --> G["どの章からも届かないシーンは<br/>「章に入っていないシーン」"]
```

合流するシーンは、日付の早い章に入ります。

```mermaid
stateDiagram-v2
  [*] --> 通常シーン
  通常シーン --> 日付あり: 日付を確定
  日付あり --> 通常シーン: 日付を消す
  日付あり --> 章の開始_開: 章の開始にする
  章の開始_開 --> 章の開始_閉: たたむ
  章の開始_閉 --> 章の開始_開: ひらく／中のシーンを選ぶ
  章の開始_開 --> 日付あり: 章の開始を解除
  note right of 章の開始_開
    日付は消せない
    章ID（ファイル名）を持つ
  end note
```

たたんだ章は、開いたときの枠の左上と同じ位置に1枚のカードとして描かれます（ボタンの位置が変わらないようにするため）。
章の外へ出る線・入る線は、そのカードにまとめて描きます。

## 8. 話者の判定

本文の各行を、行頭の名前と直後の記号で判定します。

```mermaid
flowchart TB
  LN["本文の1行<br/>[[ ]] は表示名に置き換え"] --> M{"行頭が<br/>名前（1〜12字）＋ 「 『 （ ( ： :"}
  M -->|いいえ| N["地の文"]
  M -->|はい| W{"名前・別名が<br/>Wikiの「人物」に一致？"}
  W -->|はい| SP["登録済みの話者<br/>登場キャラクターに自動追加・台詞数を数える"]
  W -->|いいえ| U{"8字以内で<br/>助詞（は が を に と も で へ や）で終わらない？"}
  U -->|はい| UK["未登録の話者<br/>「人物に登録」を提案・書き方チェックで警告"]
  U -->|いいえ| N
```

## 9. Naninovelへの書き出し

本文とラベルだけを書き出し、分岐・条件・演出は Naninovel 側の手書きスクリプトに任せます（[ADR-0007](adr/0007-naninovel-text-only-export.md)）。

```mermaid
sequenceDiagram
  actor U as 書き手
  participant D as 書き出し画面
  participant B as buildNani
  participant FS as 書き出し先フォルダ
  U->>D: 「Naninovelへの書き出し…」
  D->>B: 現在の設定でチェック
  B-->>D: エラー・警告・ファイル一覧
  U->>D: キャラクターID・背景ID・ファイル名を入力
  D->>B: 入力のたびに再チェック
  U->>D: 書き出す（エラーがなければ有効）
  D->>B: ファイル内容を生成
  alt フォルダへ直接書ける（Chrome / Edge）
    D->>FS: ch01.nani … を上書き
  else それ以外
    D-->>U: zip をダウンロード
  end
```

1行ごとの変換は次のとおりです。

```mermaid
flowchart TB
  L["本文の1行"] --> E{"空行？"}
  E -->|はい| SKIP["出力しない"]
  E -->|いいえ| P["[[用語]] の括弧を外す"]
  P --> S{"登録済みの話者？"}
  S -->|はい| ID{"キャラクターIDが<br/>設定済み？"}
  ID -->|はい| OUT1["ID: 台詞<br/>（「」を残すかは設定）"]
  ID -->|いいえ| OUT2["; TODO コメント＋地の文として出力"]
  S -->|いいえ| OUT3["地の文として出力"]
  OUT1 --> ESC["[ ] { } をエスケープ<br/>行頭の @ # ; は [] を前置"]
  OUT2 --> ESC
  OUT3 --> ESC
```

## 10. 工程表の列の組み立て

```mermaid
flowchart TB
  A["日付のあるシーン（ORD順）"] --> B["最初の日付から最後の日付まで1日ずつ"]
  B --> C{"その日にシーンがある？"}
  C -->|ある| D["シーンの数だけ列を作る<br/>（同じシーンはどの行でも同じ列）"]
  C -->|ない| E{"空いた日が<br/>3日以上続く？"}
  E -->|いいえ| F["細い列を1日ずつ"]
  E -->|はい| G["斜線の列1つにまとめ「n日」と表示"]
  D --> H["日付のないシーンは右端にまとめる"]
  F --> H
  G --> H
  H --> I["行：Wikiの人物（初登場の早い順）<br/>先頭に「全シーン」の行"]
  I --> J["帯：柱の色・台詞なしは枠のみ<br/>章の開始は赤い太枠・選択中の世界線外は薄く"]
```
