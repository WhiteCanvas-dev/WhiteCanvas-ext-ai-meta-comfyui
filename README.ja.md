[English](README.md) | **日本語**

# AI Meta — ComfyUI

ComfyUI が PNG に保存したワークフローから、プロンプト・モデル・生成の設定を読み取ります。右パネルやビューアーで見られ、検索にも使えます。

## できること

- ワークフローを KSampler ノードからたどってポジティブ・ネガティブのプロンプトを見つけ、モデル（チェックポイント）、LoRA、Embedding、ステップ数・CFG スケール・サンプラー・シード・Clip skip・拡大（Hires）の設定を読み取る
- 右パネルとビューアーに、整理した表示（Structured Data）と元のテキスト（Source Text）を切り替えて出す
- LoRA・Embedding や `(word:1.2)` のような重み付けの書き方を強調する
- タグを押すとそのタグだけ、コピーのボタンでプロンプト全体、上のボタンですべてをコピーする
- `prompt:` `negative:` `model:` で検索できる。プロンプトはふつうの全文検索の対象にもなる
- 書庫をバーチャル展開した中の PNG にも対応する

表示と設定は AI Meta — Stable Diffusion / A1111 と同じです。

## 設定

設定 → Extension → AI Meta — ComfyUI で変えられます。変えるとすぐに反映され、再スキャンはいりません。

| 項目 | 内容 | 既定 |
|---|---|---|
| 長文プロンプトを折りたたみ表示 | 長いプロンプトを短くし、「Show more」のボタンを出します | オフ |
| エスケープされた括弧 \\( \\) を強調表示 | `artoria pendragon \(lancer\)` のような名前の中の括弧を緑で出します | オン |
| 重み付け構文 ( ) をバッジ表示 | オフにすると、`(word:1.4)` の括弧と数値を消します | オン |
| LoRA/Embedding の強調表示 | オフにすると、`<lora:name:0.8>` をふつうの灰色のバッジで出します | オン |
| LoRA/Embedding の重みをバッジ表示 | オフにすると、`:0.8` の部分だけを消します | オン |

どれも「Structured Data」の表示だけを変えます。「Source Text」は常に元のままです。

## 知っておくとよいこと

- 読み取るのは PNG だけです。
- 分かるのは標準のノードです: KSampler / KSamplerAdvanced、CLIPTextEncode、CheckpointLoader(Simple)、LoraLoader、CLIPSetLastLayer、LatentUpscaleBy、UpscaleModelLoader。プロンプトの文は CLIPTextEncode からだけ読むため、ほかの（カスタム）ノードに書いた文は見つけられません。
- ワークフローに KSampler が複数あるときは、そのうち 1 つからだけプロンプトを読みます。
- ComfyUI はモデルのハッシュを保存しないため、ハッシュは出ません。
- プロンプトは、画像を取り込んだときに読み取ります。この Extension を入れる前に取り込んだ画像は、右クリックの「再スキャン」で読み取れます。

## ソース

入口は `manifest.json` と `plugins/main.js` です。パネルの見た目は `panel.css` にあります。
