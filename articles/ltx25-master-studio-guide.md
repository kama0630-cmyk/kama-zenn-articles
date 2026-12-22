---
title: "LTX-2.5 Master Studio 図解ガイド: やさしく始める3Dカメラと照明演出"
emoji: "🎨"
type: "tech"
topics: ["comfyui", "ai", "video", "ltx"]
published: true
---

どうぞ椅子を引いて、ひと息ついてから始めてみてください。もし103ノードのComfyUIグラフを開いた瞬間に肩が少しこわばったとしても、心配はいりません。

**LTX-2.5 Master Studio v1.0**は、下に整頓された引き出しが付いた木製のイーゼルのような構成です。裏側には**103ノード・13グループ・188リンク**と**19個の`LTX25Studio*`コントローラ**が収まっていますが、普段の制作で触るのはいちばん上の穏やかな1画面だけです。**左の`STEP 0`から中央、そして右の`OUT-2`へ**と順番に進むだけで映像が仕上がります。

失敗作になることはありません。拡張オプションはすべて最初は静かにオフになっているので、最初の一本を落ち着いて試せます。

![LTX-2.5 Master Studioの上段コックピット全体図。左にSTEP 0、中央にControl Tower、右にFinal Master Outputを配置](/images/ltx25-master-studio-guide/01_cockpit_map_16x9.png)

## 1. パレットを整える（3分セットアップ）

筆を持つ前に、赤いエラーが出ないよう必要な道具だけ順番に並べましょう。

### カスタムノードパック（必須4つ・任意2つ）

ComfyUI-Manager（または`ComfyUI/custom_nodes/`への`git clone`）で本体パックを入れ、あわせて以下の関連パックを揃えます。

| パック名 | 役割 | 区分 |
| :--- | :--- | :---: |
| **`ComfyUI-LTX25-Pro-Studio`** | 19個のコントローラ、3DステージUI、LEDコックピット | **必須** |
| **`ComfyUI-KJNodes`** | 蒸留ネガティブ制御（`LTX2_NAG`） | **必須** |
| **`ComfyUI-VideoHelperSuite`** | `VHS_VideoCombine`（`save_metadata=True`）と`VHS_LoadVideo` | **必須** |
| **`rgthree-comfy`** | `Power Lora Loader`と`Fast Groups Bypasser` | **必須** |
| `comfyui_controlnet_aux` | Mode 8用のPose / Depth（`vits`, Apache-2.0）/ Canny | 任意（初期OFF） |
| `ComfyUI-ReActor` | Option A用の顔固定（`face_restore_model="none"`） | 任意（初期OFF） |

### Gatedモデルの準備

LTX-2.5の重みはHugging Faceでgated公開されています。ログイン後、**`Lightricks/LTX-2.5`**（Mode 7を使う場合はあわせて`Lightricks/LTX-2.5-22b-IC-LoRA-Ingredients`）で**Agree and Access**を押してから、以下のファイルを所定フォルダへ配置します。

- `models/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors`
- `models/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors`
- `models/vae/ltx-2.5-video-vae-bf16.safetensors`
- `models/vae/ltx-2.5-audio-vae-bf16.safetensors`
- `models/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors`
- *(任意 48fps)* `models/latent_upscale_models/ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors`
- *(任意 Duration Head)* `models/model_patches/ltx-2.5-duration-head-bf16.safetensors`
- *(任意 Mode 7)* `models/loras/ltx25/ltx-2.5-22b-ic-lora-ingredients-0.9.safetensors`
- *(任意 Option E)* `models/diffusion_models/seedvr2_3b_int8_convrot.safetensors`、`models/vae/seedvr2_ema_vae_fp16.safetensors`

配置してComfyUIを再起動すると、初回環境でもつまずかないよう次の2点が自動で整います。

1. 無音プレースホルダ（`input/ltx25_silence_05s.wav`）が自動生成され、音声ローダーのファイル不足エラーを防ぎます。
2. `#413`（`ingredients_lora`）の初期値が**`"None (Disabled)"`**になっているため、Mode 7用LoRAを入れなくてもMode 1〜6とMode 8がそのまま動きます。

---

## 2. Step 0 & Step 1: 物語の始まり方を選ぶ

左上のモード選択と中央上のプリセットを見るだけで、最初の一枚の準備はほとんど完了します。

![左側の8モードカードとStart Image枠、中央の5プリセットDeckとScene Prompt欄](/images/ltx25-master-studio-guide/02_modes_and_presets_16x9.png)

### `[M-4]`でモードカードを1つ選ぶ

ちょっとしたコツとして、ComfyUIではノードが未選択の場合、1回目のクリックでノードを選択し、2回目のクリックでLEDカードが反応します。

- **`1: T2V`**: 言葉だけで白いキャンバスから描き始めます。風景や2人会話にぴったりです。
- **`2: I2V`**: お気に入りの1枚を`[M-1]`に入れます。もっとも安定した人物固定ができます。
- **`3: FLF`**: 開始フレーム（`[M-1]`）と終了フレーム（`[M-3]`）のあいだを滑らかにつなぎます。
- **`4: Loop`**: `[M-1]`から始まって同じ絵へ戻るループ映像です。`48fps`やOption Cと相性が良いモードです。
- **`5: A2V`**: `[M-1]`の画像と`[M-A]`の音声からリップシンクを生成します。
- **`6: Multi`**: 開始・中間・終了の3枚（`[M-1]`〜`[M-3]`）でストーリーボードを組みます。
- **`7: Ingredients`**: 顔アップ（`[M-1]`）・全身衣装（`[M-2]`）・背景（`[M-3]`）を`768x448`のグリッドへ合成し、Stage 2で`1536x896`に仕上げます。
- **`8: V2V Control`**: 参照動画（`[M-V]`）の動きを`[M-V0]`（`Raw` / `Pose` / `Depth` / `Canny`）で取り込みます。

### `[STEP 1]`はまず`Fast 3st`（公式3ステップ）のまま

すぐ隣には5つのプリセットが並んでいます。

- **`Fast 3st`（`CRF 18`・初期値）**: 公式の`3-step`蒸留ブループリント準拠（**`euler_ancestral`**）で、もっとも鮮明かつ軽快に仕上がります。
- **`Cinema 8st`（`CRF 18`）**: 長めのセリフや掛け合いに向けた8ステップの滑らかな選択肢です。
- **`Crisp 6st`（`CRF 14`）**: 動きの少ないポートレートをくっきり仕上げたいときに使います。
- **`Action 8st`（`CRF 18`）**: 動きの大きいシーンやスピード変化にバランスの良い設定です。
- **`Pro / Dev`**: 必要に応じて9個の手動ウィジェット（`S1`/`S2`独立サンプラー、シグマ、動画/音声デュアルCFG、`img_strength`、`CRF 0-45`）を開けます。

準備ができたら**`[STEP 2a]` Scene Prompt**に、英語またはGemma 4経由の自然な言葉で「誰が・どんな空気感で・どんな小さな動きをするか」を1〜2文だけ添えてみてください。

---

## 3. Step 2b: シーンにやさしい声を添える

静かな風景やBGMだけのカットなら、**`[STEP 2b]` Dialogue & Voice Director**は**`Off`**のままで大丈夫です。セリフを入れたいときは、急がず心地よいテンポで話してもらいましょう。

![Dual 2PモードでSpeaker AとSpeaker Bの入力欄を表示したDialogue & Voice Director](/images/ltx25-master-studio-guide/03_dialogue_director_16x9.png)

1. 1人なら**`Solo 1P`**、掛け合いなら**`Dual 2P`**を選びます。
2. 言語設定は**`Auto`**にしておくと、入力した自然な言葉がそのまま活かされます。
3. セリフは短く会話調にするのがコツです。2人で話すときはStep 3の長さを**`7s`**にすると、呼吸の間が自然に残ります。
4. まずは近接マイク＋**`None (Clean Voice)`**でクリアな発音を確認してから、空間の響きを足してみてください。

---

## 4. Step 2c: 3Dカメラと光球で演出を描く

私のお気に入りの場所です。追加パックも追加モデルも不要で、**`[STEP 2c]` 3D Stage & Light Director**はMITライセンスの軽量オフライン3Dコンソールとしてノード内部で完結します。

![左にCamera A→Bの3D Virtual Stage、右に3D Light Sphere、下部にリアルタイムPreviewバーを備えた3D Stage & Light Director](/images/ltx25-master-studio-guide/04_3d_stage_and_light_16x9.png)

### 左パネル: 3D Virtual Stage（Camera A → B）

- **エメラルド色のCamera A**を撮影開始位置へドラッグします。
- **アンバー色のCamera B**を到着位置へドラッグします。
- 上で`Dual 2P`を選んでいると、ステージ上に2人分のシルエットが表示されるのでフレーミングがとても分かりやすくなります。
- 高さ（`Low` / `Eye` / `High`）、レンズ（`24` / `35` / `50` / `85mm`）、**`Orbit`**カード、**`A=B`**固定、**`Reset`**を気軽に試してみてください。

### 右パネル: 3D Light Sphere

- 光る球体をドラッグして、主光源の向きと高さを直感的に決めます。カメラからの相対角度は自動計算されます。
- 色温度プリセット（`Off` / `Gold` / `Studio` / `Blue` / `Neon` / `Candle`）を選び、肩の輪郭を浮かせる**`Rim`**や強さ**`Int`**（`Soft` / `Mid` / `Strong`）で表情を整えられます。

### 安心のライブ`Preview:`バーと`framing_guard`

2つの3Dパネルのすぐ下に、現在のカメラと照明がどんな演出指示になるかをリアルタイムで表示する**`Preview:`**バーがあります。Runボタンを押す前に目で確認できるので安心です。

また、**`framing_guard`は初期値でON**になっています。頭上余白やショットの距離感を安定させ、少しずつズームが寄ってしまう現象を防ぎます。あえて寄り引きの変化を残したいときだけチェックを外してください。従来の7つのドロップダウンは、パネル内の**`Lists`**を押すといつでも開けます。

---

## 5. Step 3〜Out: 画角・音・静かな拡張引き出し

あと少しで完成です。中央下段と右側の出力エリアを順番に見ていきましょう。

![AutoSize、Stage品質・FPSルーター、Audio Master、Option A〜Fスイッチ、ContinueLoader、Accel Router、Anti-Flicker、Final Master Video出力の全体構成](/images/ltx25-master-studio-guide/05_output_options_16x9.png)

### 画角と音のバランスを合わせる

- **`[STEP 3]` AutoSize**: 入力写真に近いアスペクト比（初期値`target_megapixels=1.0`、全身写真には`3:4 Flagship 1024x1280`がおすすめ）を選ぶと、顔の鮮明さと余白を保てます。解像度とフレーム数は`64px`・`8k+1`へ自動調整されます。
- **`[STEP 4a]` Quality / FPS**: 迷ったら**`Stage 2 Crisp`**のまま。下描きは`1x`、滑らかな動きやループには`2x Spat+Temp 48fps`が向いています。
- **`[STEP 4b]` Audio Master**: LTX-2.5の48kHzステレオ音声を使う場合は**`Native`**のままでOKです（`A2V`では自動で`Ext/A2V`へ切り替わります）。

### 拡張Option A〜Fは必要なときだけ開ける

**`[STEP 5]`**の6つのオプションはすべて**初期OFF**です（Option A〜Eは右端の4列目に横並びで分離され、Option FはStage 1の下に配置）。使いたいときだけスイッチを入れてみてください。

- **Option A**: 顔固定（`ReActor` `face_restore_model="none"`＋`SmartFaceBlend`）。
- **Option B**: RAFT双方向オプティカルフローのデフリッカー。
- **Option C**: 追加のRIFE `4.26` 2倍補間＋`LoopSeamMaster`。
- **Option D**: `ACE-Step 1.5` Turbo AIOによるAI BGM生成と外部WAV/MP3ミックス。
- **Option E**: **`SeedVR2` 2倍ピクセル超解像**（`ImageScaleBy 2x`・`1-step` KSampler固定・`SeedVR2TemporalChunk` / `Merge`自動分割）。専用出力ノードへ分かれているため、メイン動画の書き出しを守ります。
- **Option F**: **`Voice Lock`**（`LTX25StudioVoiceLock`）。複数カット間で声質をつなぐ、`LTXVReferenceAudio`の安全なラッパーです。

### マルチショット接続（AV-Extend）

気に入ったカットを続けたいときは、**`[OUT-1]` Shot Handoff**をONにして`scene01_shot01`のような名前を付けます。最終フレーム`last.png`と48kHzステレオの`tail.wav`が保存されるので、次のカットで**`[STEP 5c]` Continue**を同じ名前でONにし、必要に応じて**`Option F` Voice Lock**を有効にします。参照音声が見つからない場合もクラッシュせず安全に通過します。

### 右側の出力エリアと穏やかな補助機能

- **`[STEP 5b]` Accel / Speech Router**: 初期値の**`Pure Clean`**は`ChunkFFN`＋Denseアテンションで顔ディテールとセリフ品質を最優先にします。速度重視なら**`Balanced`**（`FFN + sol-attn`）、蒸留環境でネガティブを効かせたいときは**`NAG Pro`**、素の挙動は**`Pure Native`**へ切り替えてみてください。
- **`[DEC-4]` 3-Layer Anti-Flicker**: 細かなちらつきを和らげるため初期ONになっています。
- **`[OUT-2]` Final Master Video**: 3列目のいちばん下に配置され、下側が完全に空いているため、縦長映像でも上のノードを隠しません。完成した`24fps` / `48fps`映像が**`save_metadata=True`**付きで保存されます。

さあ、深呼吸して**Run**を押してみましょう。本書き出し前に構図と動きを手早く確認したいときは、**`Fast 3st`** + **`Stage 1 Fast`**で`[OUT-2]`にクリアな下描きを出してみてください。

---

## 6. 困ったときの小さなヒント

- **Mode 8（`V2V Control`）の`Pose` / `Canny`で画面が暗くなる**: `[1-5]`にLTX IC-LoRA Union Control LoRAが入っていない場合、黒背景ガイドの影響で暗くなりやすいです。Union Control LoRAを使うか、Apache-2.0の**`depth_anything_v2_vits.pth`**を使う**`Depth`**、または`Raw`で`v2v_strength`を`0.35-0.55`付近に下げて試してみてください。
- **セリフが少し窮屈に聞こえる**: `Cinema 8st`を試し、一文を短めにし、`Close-Mic Studio`＋`None (Clean Voice)`または`[STEP 5b]`の**`Pure Clean`**を試します。
- **縦長写真の頭が切れる**: `[STEP 3]`を入力写真の比率に合わせ、`[STEP 2c]`の**`framing_guard`**をONにしてください。
- **任意LoRAが見つからないと出る**: 使わないOptionグループをOFFにし、`#413 ingredients_lora`が`"None (Disabled)"`になっているか確認してください。

### 公開前のLTX-2.xチェックリスト

- 公式の**`Lightricks/LTX-2.5` Community License**（商用利用時の年間収益`< $10M`基準を含む該当条項）を確認してください。
- **`save_metadata=True`**（`[OUT-2]`、Option E利用時は`[E-10]`も）を維持し、再エンコード時にもメタデータを残してください。
- 公開時のAI生成表記例:
  - **JA**: `AI生成映像（LTX-2.5を使用）。`
  - **EN**: `Generated with AI (LTX-2.5).`

---

## リポジトリとギャラリー

- **Civitai ワークフロー**: [LTX-2.5 Master Studio — Virtual Stage & Directing Suite (#3090944)](https://civitai.com/models/3090944)
- **ノードパック & ワークフロー（MITコード・JSON）**: [ComfyUI-LTX25-Pro-Studio（GitHub）](https://github.com/kama0630-cmyk/ComfyUI-LTX25-Pro-Studio)
- **Comfy Registry**: [comfyui-ltx25-pro-studio](https://registry.comfy.org/publishers/kama0630/nodes/comfyui-ltx25-pro-studio)
- **公式2Kアートブックギャラリー**: [kama0630-cmyk.github.io](https://kama0630-cmyk.github.io/)
- **最新情報**: [X (@kamaprostudio)](https://x.com/kamaprostudio) · [Facebook](https://www.facebook.com/1432942253243113)

ここに正解はありません。**3Dカメラと光球を使って、最初にどんな静かな5秒間のワンカットを描いてみたいですか？** ぜひコメントで教えてください。
