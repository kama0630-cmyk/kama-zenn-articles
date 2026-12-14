---
title: "Wan 2.2は今も「ローカルで動く最後のオープンウェイトWan」なのか｜ComfyUI実践ガイド"
emoji: "🎬"
type: "tech"
topics: ["comfyui", "ai", "localai", "video", "opensource"]
published: true
---

ComfyUIのコミュニティでは、毎週のように同じ質問が繰り返されています。

> 「Wan 2.5のローカル用ウェイトはどこからダウンロードできますか？」

[Wan 3.0が2026年8月に正式リリース](https://www.alibabacloud.com/en/news/product/video-generation-model-wan30-officially-launched-nsb)された現在でも、ダウンロードできるウェイトファイルは存在しません。

Alibabaは[Wan 2.2](https://github.com/Wan-Video/Wan2.2)を最後にウェイトの一般公開を終了し、Wan 2.5、2.6、2.7、[Wan 3.0](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference)はいずれもAlibaba Cloud Model Studio上のホスト型APIモデル（動画秒数に応じた従量課金、ファインチューニング非対応）として提供されています。手元に保存することも、オフライン実行することもできません。

つまり、汎用的なテキストto動画・画像to動画において、自分のマシンで所有しオフラインで動かせる最新のオープンウェイトWanは、いまも**[Wan 2.2（Apache 2.0）](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)**です（[ComfyUI公式チュートリアル](https://docs.comfy.org/tutorials/video/wan/wan2_2)）。

![Wan 2.2 のローカルオープンウェイトと Wan 2.5〜3.0 のクラウドAPI比較](/images/wan22-last-local-open-weight-wan/01_board_16x9.png)

## 6つのリリース、ダウンロードできるのは1世代だけ

| バージョン | リリース時期 | ウェイト | 一次情報 |
| :--- | :--- | :--- | :--- |
| Wan 2.1 | 2025年2月 | 公開（Apache 2.0） | [Wan-Video/Wan2.1](https://github.com/Wan-Video/Wan2.1) |
| **Wan 2.2** | **2025年7月** | **公開（Apache 2.0）** | [Wan-AI/Wan2.2-TI2V-5B](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) |
| Wan 2.5 | 2025年9月（プレビュー） | 非公開 | [Alibaba Wan 2.5 公式ドキュメント](https://www.alibabacloud.com/help/en/model-studio/wan2-5-t2v) |
| Wan 2.6 | 2025年12月 | 非公開 | [Alibaba Wan 2.6 公式ドキュメント](https://www.alibabacloud.com/help/en/model-studio/wan2-6-t2v) |
| Wan 2.7 | 2026年4月 | 非公開 | [Alibaba Wan 2.7 公式ドキュメント](https://www.alibabacloud.com/help/en/model-studio/wan2-7-t2v) |
| Wan 3.0 | 2026年8月 | 非公開 | [Wan 3.0 公式発表](https://www.alibabacloud.com/en/news/product/video-generation-model-wan30-officially-launched-nsb) |

Alibaba系の[HappyWanモデル（最大45秒・ネイティブ音声対応）](https://comfyui-wiki.com/en/news/2026-12-08-happywan)も同じ扱いであり、パートナーAPIノード専用でローカルウェイトは配布されていません。

Wan 2.2自体も単一ファイルではなくファミリー構成です。テキスト/画像to動画の`TI2V-5B`、2エキスパート構成の`T2V-A14B`と`I2V-A14B`、音声駆動の`S2V-14B`、キャラクター制御の`Animate-14B`が[Wan-AI組織](https://huggingface.co/Wan-AI)で公開されており、[ComfyUI公式チュートリアル](https://docs.comfy.org/tutorials/video/wan/wan2_2)の最初にも挙げられている`TI2V-5B`は、[モデルカード](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)でもコンシューマー向けGPUでの利用を想定しています。

## 30秒で自分で確かめる方法（2026-12-14 実測スナップショット付き）

この記事をそのまま信じる必要はありません。アカウント不要の公式APIクエリ2本だけで事実確認ができます。

1つ目はHugging Face上のAlibaba公式組織（[`Wan-AI`](https://huggingface.co/Wan-AI)）の全リポジトリ取得：

```bash
curl -s 'https://huggingface.co/api/models?author=Wan-AI&limit=100'
```

2つ目はGitHub上の公式コード組織（[`Wan-Video`](https://github.com/Wan-Video)）の全リポジトリ取得：

```bash
curl -s 'https://api.github.com/orgs/Wan-Video/repos?per_page=100'
```

*（2026年12月14日時点の実測応答サマリー）*：

```text
Hugging Face (author=Wan-AI): 全27リポジトリ（すべてWan2.1 / Wan2.2系）
- 直近作成4件:
  2026-08-06 | Wan-AI/Wan2.2-Animate-2-14B-Distilled-Diffusers
  2026-08-06 | Wan-AI/Wan2.2-Animate-2-14B-Diffusers
  2026-07-14 | Wan-AI/Wan2.2-Animate-2-14B
  2026-07-10 | Wan-AI/Wan-Dancer-14B

GitHub (orgs/Wan-Video/repos): 全6リポジトリ（すべてApache-2.0）
- 2025-02-25 | Wan2.1
- 2025-02-27 | diffusers
- 2025-07-28 | Wan2.2
- 2026-03-31 | Wan-skills
- 2026-07-13 | Wan-Dancer
- 2026-07-13 | Wan-Animate-2
```

どちらの公式組織にも`Wan2.5`・`Wan2.6`・`Wan2.7`・`Wan3.0`は存在せず、Alibabaからそれらの推論コードも公開されていません。

## 「最後のオープンウェイトWan」の正確な意味

ネット上には半端な訂正も多いため、ここは厳密に整理します。

2025年7月以降も`Wan-AI`組織から追加のオープンモデルが公開されていますが、すべて**Wan 2.2**のバックボーン上にあります。`Wan2.2-S2V-14B`（2025年8月）、`Wan2.2-Animate-14B`（2025年9月）、`Wan-Dancer-14B`（2026年7月）、そして[`Wan2.2-Animate-2-14B`](https://huggingface.co/Wan-AI/Wan2.2-Animate-2-14B)（HFリポジトリ作成2026年7月14日、Diffusers版公開2026年8月6日、コードは[Wan-Video/Wan-Animate-2](https://github.com/Wan-Video/Wan-Animate-2)）はいずれもApache 2.0のWan 2.2派生です。

したがって正確には、**汎用のT2V・I2Vにおける最後のオープンウェイトWanがWan 2.2**であり、それ以降のナンバリング（2.5 / 2.6 / 2.7 / 3.0）はすべてAPI専用です。

## 2026年末のローカル動画エコシステムにおける立ち位置

「オープンウェイトのWanは2.2が最後」であっても、ローカル動画の選択肢がWan 2.2だけという意味ではありません。

* **オープンウェイトで音声同時生成を最優先するなら**：2026年7月公開の[MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3)（4〜15秒、ステレオ音声同時生成、[ComfyUI公式テンプレート](https://docs.comfy.org/tutorials/video/minimax/minimax-h3)あり、MiniMax H3 Community License）が有力です。一部地域では事前申請が必要なため、商用利用前にライセンスを確認してください。
* **高速な音声同時生成・マルチショット用途**：2026年8月発表の[LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)（ComfyUIノードは[Lightricks/ComfyUI-LTXVideo](https://github.com/Lightricks/ComfyUI-LTXVideo)、Lightricks独自ライセンス）や、無音系で人気の[HunyuanVideo-1.5](https://huggingface.co/Comfy-Org/Hunyuan-Video-1.5)も選択肢に入ります。
* **Wan 2.2内部のコミュニティ構成**：kijai氏の[`ComfyUI-WanVideoWrapper`](https://github.com/kijai/ComfyUI-WanVideoWrapper)、14B A14B系向けの4ステップ蒸留LoRA[`lightx2v/Wan2.2-Lightning`](https://huggingface.co/lightx2v/Wan2.2-Lightning)、モデルごとに`mag_ratios`を較正して使う[MagCache](https://github.com/Zehong-Ma/ComfyUI-MagCache)、フレーム補間の[`ComfyUI-GIMM-VFI`](https://github.com/kijai/ComfyUI-GIMM-VFI)なども広く使われています。

それでも多くの制作者がWan 2.2を手元に残すのは、独特のモーション表現と人物の質感、Apache 2.0の自由度、そして豊富なLoRA・FunControl資産があるからです。

## 単一統合ワークフローでWan 2.2 5Bを安定運用する設計

素のWan 2.2グラフは、ステップ数の増加、縦横比の崩れ、色味の変化、急な振り向き時の顔破綻を起こしがちです。私たちのスタジオでは日常運用の補正を1つのオープンパック **[ComfyUI-Wan22-5B-Video-Studio](https://github.com/kama0630-cmyk/ComfyUI-Wan22-5B-Video-Studio)**（`v2.1.0`）にまとめました。ComfyUI-Managerで導入できる定番コミュニティノード（`rgthree` / `KJNodes` / `VideoHelperSuite` / `Easy-Use` / `bleh` / `ReActor` / `Frame-Interpolation`）を組み合わせた69ノード統合ワークフローで、**Install Missing Custom Nodes**から一括導入できます。5B用FastWan LoRAと補間ノードは通常のローダー構成なので、お好みで`rife417`や`ComfyUI-GIMM-VFI`へ差し替えやすい構造です。

### ① FastWan 10ステップ + WanVideoNAG + SageAttention 2

FastWan（`0.70`）と`10 steps / CFG 1.0`、SageAttention 2、WanVideoNAG（`4.0`）を組み合わせることで、`CFG 1.0`でもネガティブプロンプトを効かせながら少ないステップで試行錯誤できます。

### ② 0.90MPエリア自動比率と4n+1フレームの厳守

縦長・正方形・ワイドのどの画像を入れても、`ImageScaleToTotalPixels`（`0.90MP`、`align=32`）が`704x1280`、`960x960`、`1280x736`へ歪みなく合わせ、`MathExpression`がWan必須の`4n + 1`フレーム（`3s = 73f`、`5s = 121f`）を計算します。`start_image`を外せばT2Vにも切り替わります。

### ③ 3段モニターウォール：TAEWプレビュー、MKL + SmartFaceBlend、SeedVR2 2x

シード探しのたびに重いフルデコードを待つ必要はありません。

- **Stage 1（24fps）**：`BlehTAEVideoDecode`（`taew2_2.pth`）で動きと構図を即時確認。
- **Stage 2（48fps、既定ON）**：タイルVAEデコード、`MKL`カラーマッチによる肌色・配色の固定、既定ONの顔固定`Option D`（`ReActor` + `CodeFormer` + `SmartFaceBlend`、非人物時は`[2-3]`でOFF）、および実測で安定した`rife49`補間（24→48fps、`rife417`や`ComfyUI-GIMM-VFI`へ置換可能）。
- **Stage 3（SeedVR2 3B INT8 2x、既定OFF）**：採用シードを固定してからStage 3だけをONにして時間軸ディフュージョン復元をかけます。

`SmartFaceBlend`はフレームごとに3D頭部姿勢・瞬き・検出信頼度を判定し、強い横顔や髪のかぶりでは交換した顔を元のデコードフレーム側へ滑らかに戻すことで、動きの中のゴースティングや不自然な合成感を抑えます。

![StageパイプラインとSmartFaceBlendのプレビュー](/images/wan22-last-local-open-weight-wan/02_stage_pipeline.png)

### ④ FunControlモーション転送（GGUF Q8_0 + GPU DWPose）

Mode 2では`Wan2.2-Fun-5B-Control-Q8_0.gguf`とCUDA版`DWPreprocessor`（`yolox_l.torchscript.pt`、スタジオ計測約18.2ms/フレーム）へ切り替わり、無音の駆動動画を読んでも`ffmpeg`エラーを起こしません。

### ⑤ 長尺化と品質ガードをワントグルで切り替え

EasyCache + CFGZeroStar、6秒以上の動きを伸ばすRifleX RoPE、FETAはいずれもキャンバス上部に整理され、必要なときだけONにできます。

![0.90MP自動比率とFunControlの概要](/images/wan22-last-local-open-weight-wan/03_autoratio_funcontrol.png)

## ワンクリック導入

ComfyUI Managerで`Wan 2.2 5B Video Studio`を検索するか、Comfy CLIからインストールします。

```bash
comfy node install wan22-5b-video-studio
```

Gitで直接導入する場合：

```bash
git clone https://github.com/kama0630-cmyk/ComfyUI-Wan22-5B-Video-Studio.git
```

`workflows/Wan22_Video_Studio_v2.1.json`をキャンバスへドラッグ＆ドロップし、不足ノードがあれば**Install Missing Custom Nodes**をクリックしてください。

## まとめ

クラウド動画AIは今後も進歩し続け、ローカルで音声同時生成を狙うなら`MiniMax-H3`や`LTX-2.5`という選択肢もあります。それでも、Apache 2.0のもとでオフライン再現性を保ち、LoRA・FunControl資産を活かしながらコストゼロで回せる**Wan 2.2**は、いまなおローカル動画制作の頼れる基盤です。

- **GitHub**：[ComfyUI-Wan22-5B-Video-Studio](https://github.com/kama0630-cmyk/ComfyUI-Wan22-5B-Video-Studio)
- **Comfy Registry**：[wan22-5b-video-studio](https://registry.comfy.org/nodes/wan22-5b-video-studio)
- **アートブックと支援（Ko-fi）**：[ko-fi.com/kamaprostudio](https://ko-fi.com/kamaprostudio)
- **最新情報（X）**：[@kamaprostudio](https://x.com/kamaprostudio)

## 出典

- Alibaba Cloud Model Studio（Wan 2.5 / 2.6 / 2.7 / 3.0 APIドキュメント）：https://www.alibabacloud.com/help/en/model-studio/wan2-5-t2v / https://www.alibabacloud.com/help/en/model-studio/wan2-6-t2v / https://www.alibabacloud.com/help/en/model-studio/wan2-7-t2v / https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference
- Alibaba Cloud「Wan3.0 正式リリース」（2026年8月24日）：https://www.alibabacloud.com/en/news/product/video-generation-model-wan30-officially-launched-nsb
- Hugging Face `Wan-AI` 組織（2026-12-14 時点27リポジトリ確認）：https://huggingface.co/Wan-AI
- GitHub `Wan-Video/Wan2.2`（Apache 2.0）：https://github.com/Wan-Video/Wan2.2
- `Wan-AI/Wan2.2-TI2V-5B` モデルカード：https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B
- `Wan-AI/Wan2.2-Animate-2-14B` & GitHub：https://huggingface.co/Wan-AI/Wan2.2-Animate-2-14B / https://github.com/Wan-Video/Wan-Animate-2
- ComfyUI Wan 2.2 公式チュートリアル：https://docs.comfy.org/tutorials/video/wan/wan2_2
- HappyWan（パートナーAPI専用、2026年12月）：https://comfyui-wiki.com/en/news/2026-12-08-happywan
- MiniMax-H3 & ComfyUIチュートリアル：https://huggingface.co/MiniMaxAI/MiniMax-H3 / https://docs.comfy.org/tutorials/video/minimax/minimax-h3
- LTX-2.5、ComfyUI-LTXVideo & HunyuanVideo-1.5：https://huggingface.co/Lightricks/LTX-2.5 / https://github.com/Lightricks/ComfyUI-LTXVideo / https://huggingface.co/Comfy-Org/Hunyuan-Video-1.5
- コミュニティWan 2.2、MagCache & VFI関連：https://github.com/kijai/ComfyUI-WanVideoWrapper / https://huggingface.co/lightx2v/Wan2.2-Lightning / https://github.com/Zehong-Ma/ComfyUI-MagCache / https://github.com/kijai/ComfyUI-GIMM-VFI
