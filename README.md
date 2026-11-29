# ADR（設計判断の記録）

このアプリの設計で下した判断と、その理由を記録しています。
書式は「背景・決定・結果・検討した代案」です。判断を変えたときは、新しいADRを追加するか、状態を更新します。

| 番号 | タイトル | 状態 |
|---|---|---|
| [0001](0001-single-html-local-app.md) | 単一HTMLのローカルアプリとして作る | 採用 |
| [0002](0002-single-json-source-of-truth.md) | 原本は1つのJSONファイルで管理する | 採用 |
| [0003](0003-file-system-access-and-work-folder.md) | ファイル保存に File System Access API を使い、作業フォルダを1回だけ選ぶ | 採用 |
| [0004](0004-date-based-timeline-and-chapters.md) | 時系列は物語内の日付で並べ、章は日付必須の開始シーンで区切る | 採用 |
| [0005](0005-world-lines-as-scene-property.md) | 世界線はシーンの属性として持つ | 採用（以前の案を置き換え） |
| [0006](0006-speaker-detection-from-text.md) | 話者は本文の行頭から自動で判定する | 採用 |
| [0007](0007-naninovel-text-only-export.md) | Naninovelへは本文とラベルだけを書き出す | 採用 |
| [0008](0008-staging-deferred.md) | 演出の管理は保留する | 保留 |
| [0009](0009-partial-render-while-typing.md) | 文字入力中は打っているシーンのカードだけ描き直す | 採用 |
| [0010](0010-30-char-line-wrap.md) | 本文は全角30字で折り返す | 採用 |
| [0011](0011-keep-naninovel-as-engine.md) | ゲームの土台は Naninovel を使い続ける | 採用 |
