---
title: "Z-Image Pro Studio: 二つの心臓を1つのワークフローへ (Base x Turbo Cross-World)"
emoji: "⚡"
type: "tech"
topics: ["comfyui", "zimage", "ai", "lora"]
published: true
---

Base学習のLoRAをZ-Image Turboに載せたのに、思ったように画風が変わらなくて戸惑ったことはありませんか。私たちも同じ現象に出くわし、実際に条件をそろえて計測しました。Base用・Turbo用・GGUF用とファイルを分ける代わりに、**Z-Image Pro Studio v3.0**では2つのエンジンを1本のLazy読み込みワークフローにまとめ、オプションの **Cross-World** 合成ゾーン（`BiRefNet-general`, MIT）を追加しています。以下に実測結果と運用ガイドをまとめました。

![Z-Image Pro Studio v3.0: Two Hearts, One Workflow](/images/zimage-v3-two-hearts-guide/banner_zimage_pro_studio.png)

---

## 1. なぜ「二つの心臓」なのか (Base x Turbo)

2つのエンジンを1ファイルに統合することで、用途ごとのファイル切り替えを減らせます。

- **Z-Image Base (`z_image_bf16`)**: 複雑な構図の理解、有効なネガティブプロンプト、Base学習LoRAの再現に強みがあります。一方で標準20ステップは下書き確認に時間がかかります。
- **Z-Image Turbo (`z_image_turbo_bf16`)**: 8ステップで高速に生成できますが、CFGが`1.0`固定でネガティブが効かず、私たちのテストではBase学習LoRAの画風が十分に移りませんでした。

v3.0の設計を決めたポイントは2つです。

1. **`RenormCFG`を外すと霧っぽい印象が消えた**: 公式の`Comfy-Org`テンプレート（`res_multistep / simple`、AuraFlow `shift=3.0`、`RenormCFG`・`CLIPSetLastLayer`なし）と比べた結果、私たちの環境では`RenormCFG(1.0)`を外したほうがクリアな描写になりました。
2. **`Z-Image-Fun-Lora-Distill-8-Steps-2603`でBaseも8ステップ化**: このApache-2.0蒸留LoRAを`z_image_bf16`に組み合わせた`Fast Base`により、Turboに近い速度でBase学習LoRAをそのまま使えるようになりました。

`[2-8]`はLazy読み込みのため、選択したモードに必要なモデルだけを読み込みます。

---

## 2. モード別の使い方 (4モードデッキと2スイッチルール)

初回は初期値のままRunを押すだけで動作し、細かく調整したいときだけ`[2-8]`の詳細パネルを開けます。

### `[2-8]` 4モード Lazy エンジンデッキ

| モード | エンジン構成 | ステップ / CFG | 主な用途 |
| :--- | :--- | :---: | :--- |
| **`1. Fast Base`** (初期値) | `z_image_bf16` + `Fun-Lora-Distill-2603` | `8 steps` / `CFG 1.0` | 普段使いの標準モード、Base LoRAの高速利用 |
| **`2. Master Base`** | 純粋 `z_image_bf16` | `20 steps` / `CFG 4.0` | ネガティブプロンプトを活かした精密生成 |
| **`3. Hybrid ZiB -> ZiT`** | 単一Latent Split-Sigma (`Base -> Turbo`) | `14 steps` (分割 `8`) | Baseの構図をTurbo仕上げへ引き継ぐ選択肢（高速モードではなく、私たちの計測では`19.7s`） |
| **`4. Pure Turbo`** | 単体 `z_image_turbo_bf16` | `8 steps` / `CFG 1.0` | 高速試行、Turbo学習LoRAの利用 |

- Steps、CFG、Hybrid分割、Sampler、Schedulerは`[2-8]`の**`Expand Advanced Tuning`**の中に折りたたんでいます。
- 初期設定では過度なシャープネスやフィルムグレインを入れません。私たちが検証した5ジャンル（人物、建築、アニメ、ベーカリーデザイン、アルプス風景）では、初期値の`Fast Base`で安定した出力を得られました。

### 2スイッチルール: `[2-7] WHICH` x `[2-6] WHEN`

1. **`1. Fast Preview`** (初期値): オプション11ゾーンはすべてOFF。下書きはRAMと`ComfyUI/temp/`に入り、`ComfyUI/output/`を汚しません。
2. **`2. Instant Save`**: 気に入った下書きをStage 1スキップですぐ保存します。
3. **`3. Polish & Save`**: `[2-7]`で必要なゾーン（`4-0` Cross-World、`4-1..4-5` Detailer、`5-1`/`5-2` SeedVR2）だけONにして実行します。
4. **`4. External Image`**: `[2-5]`に読み込んだ外部画像に、ONにしたゾーンだけを適用します。

> **救出のヒント (`ComfyUI/temp/`)**: 保存を忘れて次のシードを回してしまっても、ComfyUIを再起動する前なら同じセッションのMode 1プレビューが`ComfyUI/temp/`に残っています。

![Visual Quick-Start Cheat Sheet](/images/zimage-v3-two-hearts-guide/showcase_3_visual_quickstart.png)

---

## 3. ゾーン `4-0`: Cross-World デュアルエンジン合成 (`BiRefNet-general`, MIT)

`4-0`は初期値OFFのオプションで、公開操作を3つだけに絞っています。

1. **`[4-0a]` Layer 2 スタイルプロンプト**（マスク側を置き換えるスタイル）
2. **`[4-0c]` 再描画強度 (`denoise`)**（初期値`0.78`、`ZiT` 8ステップ）
3. **`[4-0b]` `invert_output` 切り替え**（前景の被写体と背景の世界を入れ替え）

内部では`BiRefNet-general` (MIT) が被写体を分離し、`DifferentialDiffusion`が境界をなじませ、`ImageCompositeMasked`が反対側の領域を維持します。

- **Set A (実写の雨通り -> 2Dアニメ人物, `F2`)**: フル実行 **`19.00s`**（ブラウザ検証でLayer 1キャッシュ時は **`12.55s`**）。初期PoCでは最大`37.2s`かかっていましたが、Layer 2を`ZiT` 8ステップ化したことで約半分に短縮しました。
- **Set B (逆方向: 2Dアニメ駅 -> 実写人物, `F1`, `invert_output=True`)**: v3.0 8ステップのフル実行で **`19.36s`**（初期PoCのキャッシュ時は`11.3s`）。

![Zone 4-0 Cross-World Dual-Engine Fusion](/images/zimage-v3-two-hearts-guide/showcase_1_preview_vs_polish.png)

---

## 4. LoRA運用ルール (2シリーズ実測結果)

「Base学習LoRAはTurboに載せても少し強めれば効く」「Turbo学習LoRAをBaseに載せるとノイズで崩れる」という通説は、**私たちの実測では再現しませんでした。**

**実測条件（一般化する前にご確認ください）**:
- 同一シリーズのBase/Turboペア2種: `Ars MidJourney Watercolor` (`#551903`、トリガー`ArsMJStyle, Watercolor`) と `Realistic Skin Texture v2.1` (`#580857`)
- コミュニティ製Turboモデルおよび公式Apache-2.0バニラ`z_image_turbo_bf16`の両方
- 人物1ジャンル、単一シード`42069`、`896x1152`、AuraFlow `shift=3.0`、`res_multistep / simple`
- *以下の秒数は1台のローカル環境・`896x1152`での計測値であり、別のGPUや解像度にはそのまま一般化できません。*

| テスト項目 | エンジン + LoRA | ステップ | 実測時間 (`896x1152`) | 観察結果 |
| :--- | :--- | :---: | :---: | :--- |
| **Base基準 (`P1`)** | `z_image_bf16` + `WatercolorZBase (0.65)` | `20s` | **`33.42s`** *(Fast Baseの約4.3倍)* | 白余白のある水彩イラスト表現 |
| **順方向 `B -> T` (`P2..P4`)** | コミュニティTurbo + `WatercolorZBase (0.65 / 0.85 / 1.00)` | `8s` | **`7.41s`〜`7.61s`** | 実写のまま変化が弱い (`P2`対`P4` `MAE 7.94`) |
| **バニラ `B -> T` (`V2..V3`)** | 公式`z_image_turbo_bf16` + `WatercolorZBase (0.65 / 1.00)` | `8s` | **`7.46s` / `7.63s`** | 強度`1.00`でも実写のまま |
| **Turbo基準 (`P7` / `V4`)** | Turbo + `WatercolorZ (0.65)` | `8s` | **`7.43s` / `7.49s`** | すぐに水彩表現へ変化 (`V3`対`V4` `MAE 45.31`) |
| **Fast Base (`P6`)** | `z_image_bf16` + `Distill 2603` + `WatercolorZBase (0.65)` | `8s` | **`7.84s`** *(Turboの約1.05倍)* | `P1`に近い水彩表現を高速に再現 |
| **逆方向 `T -> B` (`P8`)** | `z_image_bf16` + `WatercolorZ (0.65)` | `20s` | **`33.26s`** | このペアではノイズ崩壊なし（構図のみ変化） |
| **実写肌 `B -> T` (`S3`)** | バニラTurbo + `Skin Base v2.1 (1.00)` | `8s` | **`7.51s`** | 基準との差はごく小さい (`MAE 5.99`) |
| **実写肌 Turbo基準 (`S4`)** | バニラTurbo + `Skin Turbo v2.1 (0.65)` | `8s` | **`7.53s`** | 基準との差が約2倍 (`MAE 11.50`) |
| **実写肌 Fast Base (`S2`)** | `Fast Base (Distill 8s)` + `Skin Base v2.1 (0.65)` | `8s` | **`7.82s`** *(Turboの約1.04倍)* | 毛穴質感が強く出る（柔らかめにする場合は強度を下げる） |

### 運用の推奨

`B -> T`ブリッジ効果は私たちの実測では再現しなかったため、v3.0ではスロットを分けています。

- **Base学習LoRA**: **`[1-4]` ZiBスロット**に入れて**`1. Fast Base` (8s)**で使う。
- **Turbo学習LoRA**: **`[1-7]` ZiTスロット**に入れて**`4. Pure Turbo`**または**`3. Hybrid`**で使う。

![Round 2 LoRA Transfer Board (896x1152, seed 42069, ArsMJStyle, Watercolor)](/images/zimage-v3-two-hearts-guide/showcase_2_auraflow_and_daemon.png)
*条件: Round 2 水彩ペア、`896x1152`、シード`42069`、トリガー`ArsMJStyle, Watercolor`（1台のローカル環境での計測値）。*

![Supplement Board: Official Vanilla z_image_turbo_bf16 and Realistic Skin Texture v2.1](/images/zimage-v3-two-hearts-guide/board_lora_bridge_supplement_v3.png)
*条件: 公式`z_image_turbo_bf16`（上段）と`Realistic Skin Texture v2.1`ペア（下段）、`896x1152`、シード`42069`（1台のローカル環境での計測値）。*

---

## 5. 実測に基づく採用・除外まとめ

| 項目 | v3.0で採用した構成 | 除外した候補と理由 |
| :--- | :--- | :--- |
| **サンプリング / ガイダンス** | `res_multistep / simple`、`shift=3.0`、`RenormCFG`なし | `RenormCFG(1.0)`（外したことで霧っぽさが解消） |
| **日常の高速モード** | `Fast Base` (`z_image_bf16` + `Fun-Lora-Distill-2603`, 8s) | `NAGuidance` (`CFG 1.0`で無効)、`FreSca`、`z-image-detailer` |
| **2Kアップスケール (`5-1`/`5-2`)** | `SeedVR2 3B INT8` (中立初期値) / `7B Sharp FP8` (選択式) | `LatentUpscale 2-Pass`（出力が甘く時間も遅い） |
| **Cross-World (`4-0`)** | `BiRefNet-general` (MIT) + `ZiT` 8s (`denoise=0.78`) | Layer 2の`Fast Base`（透明傘に滲み）、`RMBG-2.0`（商用ライセンス制限） |

![Genre-Neutral Quality Across 4 Engine Modes](/images/zimage-v3-two-hearts-guide/showcase_4_glam_2k_restoration.png)

---

## 6. インストール手順（モデル準備からノード導入まで）

日本の環境でも迷わず進められるよう、先にモデルとライセンスの注意点を並べました。

1. **モデルの準備とライセンス確認**
   - ワークフロー内の14ローダーに`properties.models` URLを埋め込んであるため、ComfyUIのMissing Modelsポップアップから1クリックで取得できます。手持ちのZ-Image系モデルを使う場合はポップアップを閉じて差し替えてください。
   - CLIヘルパー（GitHubのみ収録）: `download_optional_models.py` (`--group encoders / distill / detailers / controlnet / seedvr2 / all`)。
   - **`ae.safetensors`**: FLUX.1 devではなく、`https://huggingface.co/Comfy-Org/z_image_turbo/resolve/main/split_files/vae/ae.safetensors`（**Apache-2.0**, Tongyi-MAI / Comfy-Org）に固定しています。`THIRD_PARTY_NOTICES.md`、`ZImage_Pro_Studio_v3.0.json`、`download_optional_models.py`の3か所で一致しています。
   - `z_image_bf16`、`z_image_turbo_bf16`、`Fun-Lora-Distill-2603`、`ControlNet Union/Tile 2.1`、`qwen_3_4b`、`SeedVR2 3B/7B`はいずれも**Apache-2.0**、`BiRefNet-general`は**MIT**です。
2. **カスタムノードの導入**
   - [`ZImage_Pro_Studio_v3.0.json`](https://github.com/kama0630-cmyk/ComfyUI-Z-Image-Pro-Studio/blob/main/workflows/ZImage_Pro_Studio_v3.0.json)をComfyUIへドロップし、`Install Missing Custom Nodes`を押すか、以下を実行します。
     ```bash
     comfy node install z-image-pro-studio
     ```
3. **関連コミュニティパック**
   - **必須**: `rgthree-comfy`
   - **オプション**: `ComfyUI-RMBG`（ゾーン`4-0`用）。*※パック名に`RMBG`と入っていますが、実際に読み込むモデルは`RMBG-2.0`ではなく**`BiRefNet-general` (MIT)**です。*
   - **オプション**: `ComfyUI-Impact-Pack` + `Subpack`（ゾーン`4-1..4-5`用）。*※オプションのゾーン`4-5`に各自で`.pt`検出器を入れる場合は、そのモデルのライセンスを各自でご確認ください。*
4. **初回実行**
   - `[2-6]`を`1. Fast Preview`、`[2-8]`を`1. Fast Base`、オプション11ゾーンをOFFのままRunを押してください。


---

### リンク

- **公式スタジオギャラリー**: https://kama0630-cmyk.github.io/
- **ワークフロー & ノード (GitHub)**: https://github.com/kama0630-cmyk/ComfyUI-Z-Image-Pro-Studio
- **Comfy Registry**: https://registry.comfy.org/publishers/kama0630
- **X (更新情報・ガイド)**: https://x.com/kamaprostudio

Cross-Worldの組み合わせや検証メモがあれば、ぜひコメントで教えてください。
