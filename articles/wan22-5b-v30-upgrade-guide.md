---
title: "Wan 2.2 5BをComfyUI 0.49+に完全対応：LEDコックピット・音声統合・実戦で潰した6つの罠"
emoji: "🎬"
type: "tech"
topics: ["comfyui", "wan22", "aiart"]
published: true
---

**Wan 2.2 5B Video Studio `v3.0.1`** を出しました。ComfyUI `0.49+` 対応として `v2.1.0` から始めた作業でしたが、終わってみれば互換対応の範囲をだいぶ超えていました。

グラフは **69ノードから91ノード**へ。カスタム `Wan22Studio*` ノードは 5→10、ワンクリック自動取得ローダーは 9→13です。外部 RIFE パックへの依存は外しました。**実機 E2E テストは 9/9 通過**（キャッシュ済み音声の再合成 `4.1s` から、全オプションONの負荷テスト `200.0s` まで）。そして地味に効いたのが音声の修正で、短尺 AI BGM のほぼ無音問題を **`+42.5 dB`** 引き上げています。スマホのスピーカーで再生したとき、音楽が聞こえるかどうかはここで決まります。

前提の話は前回の記事（[Wan 2.2 は今でもローカルで動かせる最後のオープンウェイト](https://zenn.dev/kamaprostudio/articles/wan22-last-local-open-weight-wan)）に書きました。今回はその続きです。`v3.0.1` で何を変えたか、ComfyUI `0.49+` で実際に踏んだ6つの罠、公開できる範囲の E2E 計測結果、そして採用と見送りを分けたライセンス監査をまとめます。

## `v2.1.0` から `v3.0.1` で何が変わったか

大きなモデルを追う話は目立ちます。でも日常で効くのは、5B のローカル動画環境が毎回同じように動くかどうかです。そこで `v3.0.1` ではサードパーティ製ノードを積み増す代わりに、処理を ComfyUI `0.49+` のコアへ寄せて、グラフの前に専用のコックピットを置きました。

![Wan 2.2 5B Video Studio v2.1 から v3.0.1 へのアーキテクチャ差分](/images/wan22-5b-v30-upgrade-guide/01_arch_delta_16x9.png)

| 項目 | `v2.1.0` | `v3.0.1` | 変更の狙い |
| :--- | :---: | :---: | :--- |
| **ノード / グループ / リンク** | `69 / 11 / 88` | **`91 / 14 / 120`** | Option E/F/G、LED コックピット、ループ・引き継ぎ統合 |
| **`Wan22Studio*` カスタムノード** | `5` | **`10`** | `FirstLastFrameLatent`, `PresetDeck`, `LoopSeamMaster`, `ShotHandoff`, `AudioRouter` (`lazy=True`) を追加 |
| **外部 RIFE パック依存** | 必須 (`ComfyUI-Frame-Interpolation`) | **撤去済み** | コア `FrameInterpolate` + 公式 Comfy-Org `rife_v4.26.safetensors` へ移行 |
| **オプティカルフロー (Deflicker)** | なし | **Option F (任意)** | コア `OpticalFlowLoader` + `VideoDeflicker` (`raft_large`) |
| **スパースアテンション** | なし | **Option E (任意)** | コア `BlockSparseAttention` (`spark-attn`、追加学習不要) |
| **音声 / BGM** | 未接続 (手動配線) | **`[2-3b]` 内蔵スタジオ** | `lazy=True` で無音 / `ACE-Step 1.5 Turbo AIO` (MIT) / 任意 WAV・MP3 / Mode 2 元音声を切替 |
| **Mode 2 Depth** | DWPose + Canny | **+ Depth V2 Small** | `depth_anything_v2_vits.pth` (Apache-2.0 限定、初期ミュート) |
| **モデルローダー (`properties.models`)** | `9` | **`13`** | 公式 Comfy-Org `.safetensors` を含むワンクリック取得対応 |
| **コックピット UI JS** | なし | **`wan22_studio_cockpit.js`** | 言語非依存 LED デッキ (`[2-0]`, `[2-3b]`, `[M1-3]`, `[3-7b]`) と安全ガード A/B |

設計で効いたのは、主にこの2つです。

1. **言語に依存しない LED コックピット。** 社内マスターは韓国語、公開版は英語です。なので `wan22_studio_cockpit.js` はノードタイトルを一切見ません。`[2-0]` や `[2-3b]` のような固定タグだけを参照するので、同じ JS を両版で差分ゼロのまま共有できます。二重管理が消えるのは地味ですが大きいです。
2. **使わない分岐は実行しない音声ルーティング。** 無音、AI BGM (`ACE-Step 1.5`)、手持ちの WAV・MP3、Mode 2 の元音声。どれを選んでも、使わない上流ブランチは評価されません。映像がキャッシュ済みなら音声の差し替え再合成は `4.1s`。毎回の作業で体感できる速さです。

## ComfyUI `0.49+` で実戦を踏んで潰した6つの罠

この6件は、チェックリストを眺めていて見つけたものではありません。実際のクリップを回して、「これで完成」と言いかけたタイミングで出てきたものばかりです。`v3.0.1` に入れた回避策と一緒にそのまま載せます。

![ComfyUI 0.49+ で遭遇した6つのバグと回避策](/images/wan22-5b-v30-upgrade-guide/02_bugs_fixes_16x9.png)

### 1. `0.49.0` で `comfy.model_management.is_directml_enabled()` が削除された

**起きたこと:** `ComfyUI-KJNodes` (`ApplyRifleXRoPE_WanVideo`、Option B) が `KSampler` の中でこの関数を呼んでいて、`0.49.0` ではクラッシュします。`2026-12-21` 時点の upstream `HEAD 01cec8f` でも未修正でした。

**入れた対処:** 自パッケージの `__init__.py` 先頭に5行の互換シムを入れました。ワークフローを開くために外部リポジトリを手で書き換えさせるのは、やらせたくありません。

```python
import comfy.model_management as _comfy_mm

if not hasattr(_comfy_mm, "is_directml_enabled"):
    _comfy_mm.is_directml_enabled = lambda: False
```

### 2. フロントエンド専用の `rgthree` ノードでは `beforeRegisterNodeDef` が発火しない

**起きたこと:** `Fast Groups Muter` / `Fast Groups Bypasser` の操作に安全ガードを連動させたくて、`nodeType.prototype.onMouseUp` をフックしました。結果は何も起きません。エラーも警告もなしです。`rgthree` はクライアント側だけで登録するため `/object_info` が `{}` を返し、フック自体が発火していませんでした。

**入れた対処:** 拡張の `setup()` で `document` レベルのデバウンス付き `pointerup` と `keyup` (`m` / `b`) を監視します。きれいな方法ではありませんが、操作を全部拾えます。

```javascript
const scheduleSync = () => {
  clearTimeout(timer);
  timer = setTimeout(syncCockpitGuards, 80);
};
document.addEventListener("pointerup", scheduleSync);
document.addEventListener("keyup", (e) => {
  if (e.key === "m" || e.key === "b") scheduleSync();
});
```

### 3. 無音 `VHS_LoadVideo` と `lazy=True` の音声クラッシュ

**起きたこと:** 音声で2回続けて踏みました。Mode 1 では `#502 VHS_LoadVideo` がミュートされているため、`mode2_audio` を要求すると下流の動画書き出しごと静かにスキップされます。Mode 2 では無音 MP4 を渡すと `LazyAudioMap` が `ffmpeg` 例外で落ちます。入口は違っても、行き着く先は同じでした。

**入れた対処:** **JS ガード A** で Mode 1 中の `Source Audio` 選択を自動リバートし、`Wan22StudioAudioRouter` 側にも `try/except` のフォールバックを敷きました。無音ファイルは、ユーザーが実際に持っているファイルそのものです。

```python
try:
    audio = source_audio.get("audio") if source_audio else None
except Exception:
    audio = None
```

### 4. コア `FrameInterpolationModelLoader` が旧 `.pth` 重みを弾く

**起きたこと:** `ComfyUI-Frame-Interpolation` を外してコア `FrameInterpolate` へ切り替えた初回、従来の `rife49.pth` / `rife417.pth` が `Unrecognized frame interpolation model format` で弾かれました。

**入れた対処:** 公式 Comfy-Org 配布の **`rife_v4.26.safetensors`** (`22.7 MB`、MIT) に差し替えました。コアローダーで読めるうえ、`properties.models` でワンクリック自動取得もできます。外部パックが1つ減るのもありがたいところです。

### 5. ComfyUI V3 `DynamicCombo` はフラットなドット区切りキーを要求する

**起きたこと:** これは GUI では出ません。ヘッドレス E2E 検証のように `/prompt` API から `BlockSparseAttention` や `SeedVR2TemporalChunk` を叩くと、ネストした JSON 辞書がバリデーションで弾かれます。

**入れた対処:** ノードの `inputs` 直下に、フラットなドット区切りキーで渡します。形さえ分かれば簡単です。その形にたどり着くまでが長かったのですが。

```json
{
  "selection": "spark-attn",
  "selection.keep_percent": 20.0
}
```

### 6. `ACE-Step 1.5` 短尺生成の「ほぼ無音」罠 (`v3.0.1` 修正)

**起きたこと:** `ACE-Step 1.5 Turbo AIO` に `3s` の BGM を直接生成させると、返ってくるのはイントロの静かな部分だけでした。**`-57.1 dB` RMS / `-37.6 dB` ピーク**。スマホでは、静かな音楽ではなく無音です。

**入れた対処 (`v3.0.1`):** 最低 `15s` 生成（`gen_sec = max(15, a)`）して、動画尺に合う一番エネルギーの高い区間をスライド切り出し（`0.08s` コサインフェードイン）、**`-1.5 dBFS`** へ自動ピーク正規化します。同じ3秒条件で **`-14.6 dB` RMS / `-1.5 dB` ピーク**（`+42.5 dB` 改善）になりました。ユーザーにこの仕組みを知ってもらう必要はありません。再生したら音楽が聞こえる、それで十分です。

> **もう1つ知っておくとよいこと:** ComfyUI 公式ドキュメントの注意通り、`SeedVR2 3B INT8` と FlashAttention の併用は黒フレームの原因になります。Stage 3 では SDPA / SageAttention か FP16 重みを使ってください。

## ライブ E2E 計測結果と商用ライセンス監査

最後に全9パターンを単一ローカル環境で通しました。黒フレームはゼロ。公式 `.safetensors` のスモーク検証（`rife_v4.26` + `raft_large`, `256x256`, `5f -> 9f` を `1.60s`）もエラーゼロです。

![E2E 実行時間とライセンス監査マトリクス](/images/wan22-5b-v30-upgrade-guide/03_benchmark_license_16x9.png)

| テスト | シナリオ | 解像度 / 尺 | 出力結果 | 所要時間 |
| :--- | :--- | :--- | :--- | :---: |
| **Test B** | Option G 外部 WAV 再合成 (映像キャッシュ) | `1280x736` / `3s` | `aac 44.1kHz 2ch 3.02s` (`-21.8 / -12.2 dB`) | **`4.1s`** |
| **E2E-2** | 1クリックループ + 8f クロスフェード + Handoff | `1280x736` / `3s` | `137f @ 48fps` + 最終フレーム PNG/JSON | **`96.8s`** |
| **E2E-1** | ベースライン Stage 1+2 (10step + Core RIFE 4.26) | `1280x736` / `3s` | `145f @ 48fps`、黒フレーム 0 | **`99.0s`** |
| **E2E-3** | Option E (`spark-attn`) + Option F (`VideoDeflicker`) | `1280x736` / `3s` | `145f @ 48fps`、フリッカー安定化 | **`105.3s`** |
| **Test C** | ポートレート + Option D (`ReActor + SmartFaceBlend`) | `960x960` / `2s` | `97f @ 48fps` | **`105.6s`** |
| **Test A (`v3.0.1`)** | Option G AI BGM (`ACE-Step 1.5`, `max(15, a)` + 正規化) | `1280x736` / `3s` | `145f @ 48fps`、`aac 48kHz 2ch 3.01s` (`-14.6 / -1.5 dB`) | **`108.1s`** |
| **Test D** | Mode 2 (`FunControl GGUF Q8_0` + `DWPose` + Opt D) | `960x960` / `2s` | `97f @ 48fps` (無音安全) | **`125.5s`** |
| **Stress** | **全ON**: Preset 2 (20st, CFG 5) + Opt A〜G + ループ | `960x960` / `3s` | `137f @ 48fps`、`aac 48kHz 2ch 2.84s` | **`200.0s`** |
| **E2E-4** | Stage 3 `SeedVR2 3B INT8 2x` (Core RIFE 4.26) | `2560x1472` / `1s` | `49f @ 48fps`、輝度安定 | **`212.7s`** |
| **Smoke** | 公式 Comfy-Org `rife_v4.26` + `raft_large` | `256x256` / `5f` | `9f` 出力、エラー 0 | **`1.60s`** |

速度は判断材料の半分でしかありません。もう半分は、その重みを公開パックに入れてよいかどうかです。デモが良くても線引きに引っかかるものは外しました。

| コンポーネント | ライセンス | `v3.0.1` での扱い |
| :--- | :--- | :--- |
| **`rife_v4.26.safetensors` (Comfy-Org)** | MIT | 採用 (コア `FrameInterpolate`) |
| **`raft_large_C_T_SKHT_V2-ff5fadd5.safetensors`** | BSD-3-Clause | 採用 (Option F `VideoDeflicker`) |
| **`ace_step_1.5_turbo_aio.safetensors`** | MIT | 採用 (Option G AI BGM) |
| **`depth_anything_v2_vits.pth` (Small のみ)** | Apache-2.0 | 採用 (Mode 2 `[M2-3d]`、初期ミュート) |
| **`seedvr2_3b_int8_convrot.safetensors`** | Apache-2.0 | 採用 (Stage 3 2x アップスケール) |
| **`Wan2.2-TI2V-5B-Turbo`** | CC BY-NC-SA 4.0 | 除外 (非商用) |
| **`Depth Anything V2 Base / Large / Giant`** | CC-BY-NC-4.0 | 除外 (非商用) |
| **`RelayVSR x2`** | 未明示 (`x4` のみ Apache-2.0) | 除外 |
| **`ACE Music V1 Flash`** | コミュニティ制限あり | 除外 (ACE-Step 1.5 MIT を使用) |
| **`MMAudio`** | VGGSound NC | 除外 |

## `v3.0.1` の入手先

- **GitHub (`v3.0.1` / `a6843fb`)**: https://github.com/kama0630-cmyk/ComfyUI-Wan22-5B-Video-Studio
- **Comfy Registry (`wan22-5b-video-studio 3.0.1`)**: https://registry.comfy.org/publishers/kama0630
- **Civitai モデルページ (`#3072567`)**: https://civitai.com/models/3072567
- **関連記事 (Wan 2.2 ローカル運用の現在地)**: https://zenn.dev/kamaprostudio/articles/wan22-last-local-open-weight-wan
- **公式スタジオギャラリー**: https://kama0630-cmyk.github.io/
- **X (`@kamaprostudio`)**: https://x.com/kamaprostudio
- **Facebook**: https://www.facebook.com/1432942253243113

ComfyUI `0.49+` で私たちが踏んでいない互換崩れ、特に音声周りで何かあれば教えてください。バグ報告で知るより、コメントで先に聞きたいです。
