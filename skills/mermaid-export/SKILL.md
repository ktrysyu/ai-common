---
name: mermaid-export
description: Render Mermaid diagrams as PNG images. Use this skill whenever the user wants to convert, render, export, or visualize Mermaid diagrams — from any source: .mmd files, Markdown files with mermaid blocks, inline mermaid code, or a directory of files. Triggers on phrases like "図を画像にして", "mermaidをエクスポート", "diagram to image", "render this diagram", "see the diagram", or when a PDF/preview is not showing diagrams correctly and the source contains Mermaid syntax.
allowed-tools: Bash, Read, Write
---

# Mermaid Export

Mermaid 記法のダイアグラムを PNG 画像に変換する。入力形式は問わない。

## 前提確認

```bash
which mmdc 2>/dev/null || echo "mmdc not found"
```

`mmdc` がなければ `npm install -g @mermaid-js/mermaid-cli` を案内して止める。

## ~/.puppeteer.json の確認・生成

Linux 環境ではサンドボックスエラーが出ることがある。なければ自動生成する：

```bash
[ -f ~/.puppeteer.json ] || echo '{"args":["--no-sandbox"]}' > ~/.puppeteer.json
```

## 入力の判定

ユーザーの入力に応じて処理を切り替える：

| 入力 | 処理 |
|------|------|
| `.mmd` ファイル | そのまま変換 |
| `.md` ファイル | mermaid ブロックを抽出して変換 |
| インラインコード（貼り付け） | 一時 `.mmd` ファイルに書いて変換 |
| ディレクトリ | 配下の `.mmd` / `.md` を再帰的に処理 |

引数が指定されていない場合はユーザーに確認する。

## 変換コマンド

```bash
mmdc -i <input.mmd> -o <output.png> -b white -p ~/.puppeteer.json -s 3
```

- `-s 3` はデフォルト（高画質）。ユーザーが指定すれば上書き
- 出力先省略時は入力ファイルと同じディレクトリ
- 出力ファイル名は `<入力ベース名>_diagram.png`（`.mmd` の場合はそのまま `.png`）

## .md ファイルからの抽出

複数ブロックがある場合は連番で出力する（`_diagram_1.png`, `_diagram_2.png`, ...）。1つなら連番なし。

```bash
# ブロック数確認
grep -c '```mermaid' input.md

# 複数ブロック抽出（awk）— print でそのまま出力先ファイルに書き込む
awk '
  /^```mermaid$/ { in_block=1; block_num++; outfile="/tmp/diagram_" block_num ".mmd"; next }
  /^```$/ && in_block { in_block=0; next }
  in_block { print > outfile }
' input.md
```

## 変換失敗時

よくある原因：
- `--no-sandbox` が効いていない → `~/.puppeteer.json` の内容を確認
- `mmdc` バージョン不一致 → `mmdc --version` を確認

エラーメッセージをそのままユーザーに伝える。

## 完了後

生成したファイルのパスと枚数を報告する。複数の場合はブロックのダイアグラムタイプ（`flowchart TD` など先頭行）も添える。
