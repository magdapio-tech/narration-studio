# narration-studio

> Turn a PowerPoint deck and a script into a narrated, subtitled video in several languages.

[English](#english) · [日本語](#日本語)

![Demo: a slide deck becomes a narrated video with subtitles](docs/demo.gif)

> 🔒 Source code is private. **Available to prospective clients on request.** Contact me through [Magdapio Technology Solutions on GitHub](https://github.com/magdapio-tech).

---

## English

### The problem

Training courses, product tours, museum guides and company updates start as slide decks, but people want them as videos in their own language. Recording a voice-over for every slide is slow, re-recording after one small edit is worse, and every extra language multiplies the work. Subtitles are done by hand, and they drift out of sync.

### The solution

**Narration Studio** takes the PowerPoint you already have and a script, and produces a finished video: each slide is shown while a natural-sounding voice reads its part, with subtitles in sync. Add a language, translate the script with one click (Claude or OpenAI), choose a voice, and generate. Change one sentence and only that sentence is voiced again. A command-line batch mode processes a whole folder of decks overnight.

### Features

- **Upload a `.pptx`** (or start from speaker notes) and edit the narration slide by slide, with a live length estimate
- **Several languages from one deck:** English, Japanese, Spanish, French, German, Chinese, Korean; one script table, one video per language
- **AI translation** of the script with a switchable provider (Claude / OpenAI); works with your own key
- **Voices:** free Microsoft Edge neural voices, OpenAI voices, or an offline stand-in for testing; a different voice per language, adjustable speed
- **Subtitles that match the audio:** every sentence is voiced separately, so timing comes from the real audio. Burned into the picture (Japanese, Chinese, Korean text included) and exported as `.srt` / `.vtt`
- **Result page** with a player and a clickable slide timeline
- **Batch mode:** point it at a folder of decks; one broken file doesn't stop the rest
- **Fast re-runs:** voice clips are cached, so only edited sentences cost time or money
- **Pixel-perfect option:** use slide pictures exported from PowerPoint when a deck has charts or special fonts
- Web interface in English and Japanese, plus a CLI

### Screenshots

| Script editor, English | Same deck, Japanese script |
|---|---|
| ![Script editor](docs/2-script-en.png) | ![Japanese script](docs/3-script-ja.png) |

| Add a language and translate | Voice per language |
|---|---|
| ![Translate](docs/4-translate.png) | ![Voices](docs/5-voices.png) |

| Results: English and Japanese videos with a slide timeline |
|---|
| ![Results](docs/7-results.png) |

| Japanese interface |
|---|
| ![Japanese UI](docs/8-japanese-ui.png) |

_Fictional garden. All text and pictures in the sample deck were made for this demo. The GIF has no sound; the real video does._

### How it works

```
  deck.pptx ──▶ read slides, notes ─┐
                                    ├─▶ per sentence: text-to-speech ─▶ exact audio length
  script (CSV / editor / AI) ───────┘        │ (cached)                         │
                                             ▼                                  ▼
                              draw slide + caption  ──▶  ffmpeg  ──▶  video.<lang>.mp4 + .srt + .vtt
```

The script is split into sentences, each sentence is turned into speech on its own, and its true length decides how long the matching caption and picture are shown. That is why subtitles never drift. ffmpeg joins pictures and audio into the final MP4.

### Tech stack

Python 3.12 · python-pptx · Pillow · NumPy · ffmpeg · edge-tts · OpenAI API · Claude API · FastAPI · vanilla JavaScript · pytest

### My role

Sole developer: requirements, slide renderer, subtitle timing, voice and translation integrations, web interface, CLI and batch mode, automated tests (61, including real video builds).

### Need something like this?

I build tools that automate content production: narrated videos, AI voice, document and slide processing, and batch pipelines, including the interface your team uses. I can adapt this to your decks, languages and voices.
**Get in touch:** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

## 日本語

### 課題

研修、製品紹介、博物館のガイド、社内向けの連絡は、スライド資料として作られることが多い一方で、実際には自国語の動画が求められます。スライドごとにナレーションを録音するのは手間がかかり、少し直すたびの録り直しはさらに大変です。言語が増えれば作業も倍増し、字幕は手作業でずれが生じます。

### 解決策

**Narration Studio** は、お手持ちのPowerPointと原稿から完成した動画を作ります。各スライドを表示しながら自然な音声で読み上げ、字幕も同期します。言語を追加し、ワンクリックで原稿を翻訳（Claude または OpenAI）、音声を選んで生成するだけ。1文だけ直した場合は、その1文だけを再生成します。コマンドラインのバッチモードなら、フォルダ内の資料を夜間にまとめて処理できます。

### 主な機能

- **.pptx をアップロード**（またはスピーカーノートから開始）し、スライドごとにナレーションを編集。長さの目安を表示
- **1つの資料から複数言語**：英語・日本語・スペイン語・フランス語・ドイツ語・中国語・韓国語。原稿は1つの表、動画は言語ごとに1本
- **AI翻訳**：Claude / OpenAI を切り替え可能（ご自身のAPIキーで動作）
- **音声**：無料のMicrosoft Edgeニューラル音声、OpenAI音声、テスト用のオフライン音声。言語ごとに音声を選択、速度調整も可能
- **音声と一致する字幕**：1文ずつ音声化するため、実際の音声の長さから字幕のタイミングを決定。動画に焼き込み（日本語・中国語・韓国語も可）、`.srt` / `.vtt` も出力
- **結果画面**：プレーヤーとスライド単位のタイムライン（クリックでジャンプ）
- **バッチ処理**：フォルダ内の資料をまとめて処理。1ファイルが失敗しても他は続行
- **再実行が高速**：音声クリップをキャッシュするため、編集した文だけに時間とコストがかかります
- **高精度オプション**：グラフや特殊フォントを含む資料は、PowerPointから書き出した画像を使用可能
- Web画面は日本語／英語、CLIも用意

### 仕組み

原稿を文ごとに分割し、各文を個別に音声化します。その実際の長さに合わせて、対応する字幕と画像の表示時間を決めるため、字幕がずれません。最後にffmpegで画像と音声を結合してMP4にします。

### 技術スタック

Python 3.12 · python-pptx · Pillow · NumPy · ffmpeg · edge-tts · OpenAI API · Claude API · FastAPI · JavaScript · pytest

### 担当

要件定義、スライド描画、字幕タイミング、音声・翻訳サービスの連携、Web画面、CLIとバッチ処理、自動テスト（61件、実際の動画生成を含む）をすべて一人で担当。

### お問い合わせ

ナレーション動画、AI音声、資料・スライドの自動処理、バッチ処理など、コンテンツ制作を自動化するツールを、チームの皆さまが使う画面まで含めて開発します。お手持ちの資料・言語・音声に合わせてカスタマイズ可能です。
**ご連絡はこちら：** [github.com/magdapio-tech](https://github.com/magdapio-tech)

---

© 2026 Jay Arre Toque. All rights reserved. See [LICENSE](LICENSE).
