---
title: "FLUX.2 Klein Pro Studio v2.0 ガイド：今日はあなたが監督です"
emoji: "🎬"
type: "tech"
topics: ["comfyui", "flux", "ai", "imagegeneration"]
published: true
---

はい、お静かに！ 本番いきます。

役者は窓辺に立ち、カメラは左下へ。照明さん、太陽を背中側に！ いいですね。ところが、この場面を英語のプロンプトにしようとした途端、手が止まります。「low angle」だったか、「from below」だったか。

今日からその悩みはスタッフに任せましょう。v2.0では、カメラと照明をマウスでドラッグすると、ワークフローが代わりに文章を書いてくれます。監督は椅子に座って「アクション！」と言うだけです。

![v2.0の最初の画面](https://raw.githubusercontent.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio/main/assets/guide/v2_first_screen.png)

---

## 1. 最初の撮影

初日からすべての機材に触る必要はありません。まずは初期設定のまま、1カットだけ撮ってみましょう。インストールがまだの方は、先に7番の「撮影準備」をご覧ください。

1. `[2-1]` に、撮りたい場面を普通の文章で書きます。`(tag:1.4)` のような重み付けは不要です。
2. `[2-3]` で画像サイズを選びます。
3. `[2-6]` が `1. Fast Preview` になっていることを確認して実行します。アクション！
4. `[3-1]` に出た画像が気に入ったら、`[2-6]` を `2. Instant Save` に変えてもう一度実行します。カット、OK！

**OKを出していないカットは `output` フォルダに保存されません。**

うっかり忘れたときは、ComfyUIを終了する前に `ComfyUI/temp/` を確認してください。再起動するまではフィルムが残っています。

---

## 2. カメラ、照明、視線 `[2-S]`

ここが今日のセットです。最初は明かりが消えていますが、カメラや照明をドラッグするか、視線を選ぶとすぐに点きます。気に入らなければ `Reset` を。セットが最初の状態に戻ります。

### カメラと照明

| 監督の注文 | 操作 |
| :--- | :--- |
| 「カメラ、横に回って！」 | 左のステージでカメラをドラッグ |
| 「もっと低く！ 見上げて！」 | ステージ横の縦のスライダーを下げる |
| 「いつものアングルで！」 | `Front`、`Low-L`、`High-R`、`Rear`、`Close`、`Wide` |
| 「光をあっちへ！」 | 右の球体で明るい点をドラッグ |
| 「逆光でいこう！」 | `Backlight` |

カメラ、視線、照明は別々に動かせます。構図はそのままで、逆光だけを足すこともできます。

![左下から、近めに、逆光で](https://raw.githubusercontent.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio/main/assets/guide/v2_stage.png)

### 役者の視線：`Gaze`

後ろ姿を撮りたいのに、役者がつい振り向いてしまう。カメラが好きすぎるんですね。そんなときは視線を指示しましょう。

- **`Look Away`**：「カメラを見ないで」。`Rear` と組み合わせると後ろ姿を撮れます。
- **`At Camera`**：「こっちを見て」。`Rear` と組み合わせると振り返る場面になります。
- **`Auto`**：視線の文言を加えません。山やコーヒーカップに演技指導は要らないので、このままでどうぞ。

![RearとLook Away、RearとAt Camera](https://raw.githubusercontent.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio/main/assets/guide/v2_gaze.png)

それでも顔が見えるときは、プロンプトから目、表情、肌の描写を減らしてみてください。顔の話をたっぷり書かれると、役者も見せたくなるものです。

### 構図をもっとしっかり決めたいとき：`Pose Lock`

言葉だけでは構図が決まらないとき、代役を立てる機能です。カメラ位置に合わせた人体モデルの深度画像も参考にして生成します。まだ実験的な機能です。

1. [`Actual Depth Control for Klein 9b`](https://civitai.com/models/2693012) から `depth_control_klein9b_01.safetensors` をダウンロードし、`ComfyUI/models/loras/` に入れます。
2. `[2-0]` で9Bを選びます。
3. ステージでアングルを決め、`Pose Lock` をオンにして生成します。

代役ができるのは立ちポーズだけです。風景や物を撮るときはオフにしてください。9B専用で、参照画像 `R-1`～`R-3` とは併用できません。肩や服の形が不自然なときは、`depth_strength` を1.0より少し下げてみてください。

### 監督が知っておきたいこと

- ステージは、プロンプトの末尾に文言を加える仕組みです。角度を度単位で正確に固定するものではありません。
- 台本には「正面のクローズアップ」、ステージは `Rear`。これでは役者も混乱します。構図と照明は、どちらか一方だけで指定してください。
- ステージの設定は、新しい画像を生成するときに反映されます。設定を変えたら `1. Fast Preview` で撮り直してください。

---

## 3. モデル、速度、仕上げ `[2-0]`

### どのカメラで撮るか

| 撮りたいもの | おすすめの出発点 |
| :--- | :--- |
| 肌、葉、金属、紙の質感 | 9B、10ステップ（初期設定） |
| 手早い絵コンテや、やわらかい雰囲気 | 9B、4ステップ |
| 参照写真の人物に似た顔 | まず9B、4ステップ |
| Apache-2.0のモデル | 4B |

私たちのテストでは、4ステップは10ステップの約4倍の速さでした。顔と服を参照した4シードの比較では、顔の似具合も4ステップのほうが安定していました。正解はないので、両方撮って選んでください。最終編集権は監督にあります。

![9B 10ステップ、9B 4ステップ、4B 4ステップ](https://raw.githubusercontent.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio/main/assets/guide/v2_steps.png)

ネガティブプロンプトは、4ステップでは効きません。10ステップでも普段は空のままにして、本当に必要なときだけ使ってください。

### メイクさんを呼ぶ

1. `Refine Parts` で、`Face`、`Eyes`、`Hands`、`Feet` のうち必要な部位をオンにします。
2. `Strength` で `Light`、`Normal`、`Strong` のいずれかを選びます。最初は `Normal` が無難です。
3. `[2-6]` を `3. Polish & Save` に変えて実行します。

**メイクさんは `1. Fast Preview` には出勤しません。**

気に入ったカットを先に選び、3番のモードで仕上げてください。

![仕上げの強さ比較：Original、Light、Normal、Strong](https://raw.githubusercontent.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio/main/assets/guide/v2_refine.png)

数値で直接調整したい場合は、各ディテイラーの `denoise` を変更します。強さの表示は `Custom` に変わり、入力した値はそのまま保たれます。

---

## 4. セットを広げる `[2-4]`

いいカットなのに画面が窮屈。そんなときは撮り直さず、セットを広げましょう。

1. `[2-4]` で `Outpaint` を選びます。
2. `[2-5]` に画像を入れます。
3. 方向を `Left`、`Right`、`Top`、`Bottom`、`All` から選びます。
4. サイズを25%か50%に決めて実行します。

プロンプトは不要です。ワークフローが専用の文言を使うため、`[2-1]` に書いた内容はこの機能には反映されません。

`All` は四方すべてを広げます。25%を選ぶと、幅と高さがそれぞれ1.5倍になります。最初は一方向に25%だけ広げてみてください。セットの工事は少しずつ進めるのが安全です。

元の画像は、縁だけが新しい領域となじむように混ざり、内側はそのまま保たれます。単色の背景で新しい領域の色が少し違って見えるときは、シードを変えて作り直してみてください。

![Outpaintの前後比較：Right +50%とAll +25%](https://raw.githubusercontent.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio/main/assets/guide/v2_outpaint.png)

9Bは追加ファイルが不要です。4Bでは、[falのOutpaint LoRA](https://huggingface.co/fal/flux-2-klein-4B-outpaint-lora)（Apache-2.0）を `ComfyUI/models/loras/` に入れる必要があります。ダウンロードするファイルは `LyNiaZ53Tudg0J6sT8Xbx_pytorch_lora_weights_comfy_converted.safetensors` です。

---

## 5. キャスティング `R-1`～`R-3`

役者、衣装、小道具、背景、ポーズを、最大3枚の写真から連れてくることができます。`[2-7]` で必要な枠をオンにし、プロンプトでは `image 1`、`image 2`、`image 3` と呼んでください。

> The woman from image 1 wearing the coat from image 2, walking through a quiet market street.

（image 1の女性がimage 2のコートを着て、静かな市場の通りを歩いている、という指示です。）

衣装の写真は、首から下だけに切り抜くのがおすすめです。服だけ借りるつもりが、持ち主までキャスティングしてしまう事故を減らせます。

---

## 6. 2K上映版を作る `5-1`、`5-2`

- **`5-1` だけオン**：元のサイズのまま、細部の描写を引き出します。
- **`5-1` と `5-2` を両方オン**：幅と高さが2倍の画像を保存します。896x1152は1792x2304になります。

`[2-7]` でオンにしたら、`[2-6]` の `3. Polish & Save` で実行してください。以前作った画像も、`[2-5]` に入れて `4. External Image` で実行できます。いわばリバイバル上映です。

---

## 7. 撮影準備：インストールとモデルファイル

ここは冗談抜きでいきます。機材リストは正確でなければいけませんから。

### ワークフローのインストール

1. ComfyUI-Managerで `FLUX.2 Klein Pro Studio` を検索してインストールするか、[Comfy Registry](https://registry.comfy.org/nodes/flux2-pro-studio) から導入します（コマンド：`comfy node install flux2-pro-studio`）。
2. [`FLUX2_Pro_Studio_v2.0.json`](https://github.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio/blob/main/workflows/FLUX2_Pro_Studio_v2.0.json) をComfyUIの画面にドラッグ＆ドロップします。
3. `Install Missing Custom Nodes` で足りないノードをインストールし、ComfyUIを再起動します。

`rgthree-comfy` と `ComfyUI-KJNodes` は必須です。仕上げ機能を使う場合は、`ComfyUI-Impact-Pack` と `ComfyUI-Impact-Subpack` もインストールしてください。

### モデルファイル

**9Bと4Bは、どちらか一方だけで使えます。**

共通のVAEはどちらの場合も必要です。9Bのセットは、ComfyUIのMissing Modelsウィンドウからもダウンロードできます。

| 区分 | ファイル | `ComfyUI/models/` 内のフォルダ |
| :--- | :--- | :--- |
| 共通 | [`flux2-vae.safetensors`](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/main/split_files/vae/flux2-vae.safetensors) | `vae/` |
| 9B | [`flux-2-klein-9b_int8_convrot.safetensors`](https://huggingface.co/Botoni/Flux-2-Klein-INT8-ConvRot-Collection/resolve/main/transformers/flux-2-klein-9b_int8_convrot.safetensors) | `diffusion_models/` |
| 9B | [`qwen_3_8b_fp8mixed.safetensors`](https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors) | `text_encoders/` |
| 4B | [`flux-2-klein-4b.safetensors`](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/main/split_files/diffusion_models/flux-2-klein-4b.safetensors) | `diffusion_models/` |
| 4B | [`qwen_3_4b.safetensors`](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/main/split_files/text_encoders/qwen_3_4b.safetensors) | `text_encoders/` |

仕上げと2K出力に必要なファイルは、[GitHubの案内](https://github.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio)で確認してください。

### 手持ちのチェックポイントとLoRAを使う

9Bのチェックポイントは `[1-1]`、4Bは `[1-1b]` で選び、LoRAは `[1-8]` に入れます。9B用と4B用のLoRAに互換性はありません。

---

## 8. NG集

NGのない現場はありません。

| NGシーン | 監督の処方箋 |
| :--- | :--- |
| 「確かに撮ったのに、ファイルがありません」 | `[2-6]` が `1. Fast Preview` になっていないか確認し、2番か3番に変える |
| 「メイクさんが来ていません」 | 部位をオンにしたか、`3. Polish & Save` で実行したかを確認 |
| 「カメラを動かしたのに、絵が変わりません」 | ステージがオンか確認し、`1. Fast Preview` で生成し直す |
| 「後ろ姿なのに、役者が振り向いてしまいます」 | `Gaze` を `Look Away` に変え、プロンプトの顔の描写を減らす |
| 「`Pose Lock` がオンになりません」 | 9Bを選んでいるか、`R-1`～`R-3` がオフかを確認 |
| 「モデルとテキストエンコーダーが合わないと言われます」 | 9Bは `qwen_3_8b`、4Bは `qwen_3_4b` を選んでいるか確認 |
| 「シードを変えても、毎回似た構図になります」 | `[2-7]` で `[1-B] Seed Variance` をオンにする |

---

## ライセンス

ワークフローと専用ノードはMITライセンスです。モデルファイルは含まれていません。

- **FLUX.2 Klein 9B**：[FLUX Non-Commercial License](https://huggingface.co/black-forest-labs/FLUX.2-klein-9b-kv/blob/main/LICENSE) が適用されます。商用利用の前に全文を確認してください。
- **FLUX.2 Klein 4B**：Apache-2.0です。
- **その他のモデルとLoRA**：各配布ページの条件に従ってください。

このワークフローは個人制作のプロジェクトであり、Black Forest Labsの公式製品ではありません。

---

本日の撮影はここまでです。お気に入りのカットが撮れたら、ぜひコメント欄で試写会を開いてください。選んだアングルと照明も一緒に教えていただけるとうれしいです。

カット！ お疲れさまでした。

**[ワークフローを入手 (GitHub)](https://github.com/kama0630-cmyk/ComfyUI-FLUX2-Pro-Studio)** · [Civitai](https://civitai.com/models/3079410) · [Comfy Registry](https://registry.comfy.org/nodes/flux2-pro-studio) · [ギャラリー](https://kama0630-cmyk.github.io/) · [X](https://x.com/kamaprostudio)
