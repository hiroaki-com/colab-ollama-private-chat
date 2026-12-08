# Ollama Colab Private Chat

[![Python](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Colab](https://img.shields.io/badge/platform-Google%20Colab-orange.svg)](https://colab.research.google.com/github/hiroaki-com/colab-ollama-private-chat/blob/main/ollama_colab_private_chat_ja.ipynb)
[![Ollama](https://img.shields.io/badge/Ollama-compatible-blueviolet.svg)](https://ollama.com/)

[English](./README.EN.md) | [日本語](./README.md)



https://github.com/user-attachments/assets/c6e13476-5acc-4a16-ba42-b7dae86225f2



### 概要

Google Colab の GPU 上で Ollama を動作させ、同一ノートブック内でローカル LLM とプライベートにチャットできます。外部 API への送信なし、ログ保存なし。ブラウザリロードで即時消去されるステートレス設計です。

> Web 検索を ON にしたときだけ、検索クエリを外部の検索エンジンへ送ります。また、チャット UI は marked.js・DOMPurify（cdnjs）と Google Fonts を読み込みます。

#### 通信フロー

**Upstream（リクエストフロー）**

```mermaid
flowchart LR
    subgraph UI_Layer ["Client UI Layer"]
        UI_D[Colab Cell UI<br>Inline]
        UI_S[Standalone<br>Browser UI]
    end
    subgraph Route_Direct ["1. Inline Mode"]
        Kernel[Python Kernel]
    end
    subgraph Route_Standalone ["2. Standalone Mode"]
        Edge_2[Cloudflare Edge]
        CF_2[cloudflared]
        FastAPI[FastAPI 11435<br>/api/chat · /api/search]
    end
    Ollama[Ollama Server<br>localhost:11434]
    %% Data Flow
    UI_D -- "invokeFunction<br>(Colab RPC)" --> Kernel
    Kernel -- "HTTP POST" --> Ollama
    UI_S -- "HTTPS fetch" --> Edge_2
    Edge_2 --> CF_2
    CF_2 --> FastAPI
    FastAPI -- "HTTP POST" --> Ollama
```

**Downstream（レスポンスフロー）**

```mermaid
flowchart RL
    Ollama[Ollama Server<br>localhost:11434]
    subgraph Route_Direct ["1. Inline Mode"]
        Kernel["Python Kernel<br>(Job store / chunks)"]
    end
    subgraph Route_Standalone ["2. Standalone Mode"]
        FastAPI["FastAPI 11435"]
        CF_2[cloudflared]
        Edge_2[Cloudflare Edge]
    end
    subgraph UI_Layer ["Client UI Layer"]
        UI_D[Colab Cell UI<br>Inline]
        UI_S[Standalone<br>Browser UI]
    end
    %% Data Flow
    Ollama -. "NDJSON stream" .-> Kernel
    Kernel -. "JSON chunks<br>(poll reply)" .-> UI_D
    Ollama -. "NDJSON stream" .-> FastAPI
    FastAPI -. "StreamingResponse" .-> CF_2
    CF_2 -. "Tunnel stream" .-> Edge_2
    Edge_2 -. "ReadableStream chunk<br>(TextDecoder)" .-> UI_S
```

| 構成要素 | 役割 |
|:---|:---|
| **Chat UI — Inline** | Colab 出力セル内に描画。Colab のカーネル内部通信で Ollama とやり取りする |
| **Chat UI — Standalone** | ブラウザ別タブで動作する独立 UI。Cloudflare Tunnel 経由で他端末からもアクセス可能。公開するのはチャットと検索の API だけ |
| **Ollama Server** | `localhost:11434` で起動し、外部には公開しない。Flash Attention・KV キャッシュ最適化済み |
| **Cloudflare Tunnel** | 登録・トークン不要で公開 URL を発行。Standalone モードの FastAPI（ポート 11435）だけを公開 |
| **Web Search RAG** | ddgs による Web 検索（DuckDuckGo・Brave・Yahoo などのメタ検索）の結果をコンテキストとして LLM に渡す RAG 機能。UI のトグルで ON/OFF 可能 |
| **Model (VRAM)** | T4 GPU の VRAM にロード。起動時にウォームアップまで自動実行 |

#### 主な特徴

- 完全無料・外部 API 非依存・ローカル推論によるプライバシー保護
- ログを一切保存しないステートレス設計（ブラウザリロードで即時消去）
- Cloudflare Tunnel を使用するため、ngrok アカウント・トークン不要
- モデルを UI で選択し、プルからウォームアップまで自動実行
- Inline と Standalone の 2 つのチャットモードを選択可能
- **ddgs による Web 検索 RAG 機能**（DuckDuckGo・Brave・Yahoo などのメタ検索。UI トグルで ON/OFF、検索結果の出典リンクを表示）
- 思考（thinking）対応モデルでは、思考の ON/OFF を UI トグルで切り替え可能（既定は OFF で高速に応答）
- メッセージのコピー・編集・リトライ、Markdown レンダリングをサポート

### クイックスタート

#### 実行環境

```
https://colab.research.google.com/github/hiroaki-com/colab-ollama-private-chat/blob/main/ollama_colab_private_chat_ja.ipynb
```

#### 基本的な実行手順

1. Google Colab でノートブックを開きます
2. Runtime > Change runtime type > **T4 GPU** を選択します
3. `Model Registry` セルでモデルリストを読み込み、起動するモデルを選択します
4. `Server` セルを実行します（初回はモデルのダウンロードに数分かかります）
5. チャットモードを選択して実行します
   - `Chat UI — Inline`：Colab 出力セル内でチャット
   - `Chat UI — Standalone`：ブラウザ別タブ・他端末からチャット

### チャットモード

#### Inline モード

Colab の出力セル内で動作します。Colab のカーネル内部通信を使うため、高速で安定しています。

#### Standalone モード

ブラウザの別タブで動作する独立した UI です。FastAPI サーバーと専用 Cloudflare Tunnel が起動し、表示される URL にアクセスするだけで使用できます。スマートフォンなど他の端末への共有も可能です。

> ⚠️ 発行される URL には認証がありません。URL を知る人は誰でも利用できるため、共有する相手に注意してください。

### Web 検索 RAG

https://github.com/user-attachments/assets/cf1d710a-5874-42d7-9c35-97fbb8198ca9

`Server` セルの実行時に Web 検索（ddgs）が初期化され、Chat UI のトグルボタン（🔍 Web検索）で ON/OFF を切り替えられます。

ON にした状態でメッセージを送信すると、LLM が直前の会話を踏まえて検索クエリを作成し、ddgs（DuckDuckGo・Brave・Yahoo などのメタ検索）で検索した結果をコンテキストとして付加した上で回答を生成します。AI の応答には参照した出典リンクが表示されます。

#### 検索パラメータ

`Server` セルの冒頭で以下のパラメータを設定できます。

| パラメータ | 説明 | デフォルト |
|:---|:---|:---:|
| `SEARCH_MAX_RESULTS` | 取得する検索結果の最大件数 | `5` |
| `SEARCH_BODY_LENGTH` | 各検索結果から切り出す本文の最大文字数 | `300` |
| `SEARCH_TIME_LIMIT` | 検索対象の期間フィルター（制限なし／当日／1週間／1ヶ月／1年） | `制限なし` |
| `SEARCH_REGION` | 検索対象の地域・言語（日本／全世界／米国 など） | `日本` |

出典 URL を含む結果が得られなかった場合は、検索エンジンを変えて自動的に再検索します。検索結果は 5 分間キャッシュされます。検索エンジンのレート制限が発生した場合は、少し時間を置いて再試行してください。

### 思考（thinking）モード

選択したモデルが思考（thinking）に対応している場合、Chat UI にトグルボタン（🧠 思考）が表示されます。

- **OFF（既定）**：思考を省いてすぐに回答します
- **ON**：回答の前にモデルが考える過程を折りたたみ欄に表示します。回答が始まると欄は閉じ、クリックで再度開けます。考えるぶん応答は遅くなります

会話履歴には回答だけが残り、思考の内容は次の質問には送られません。

### モデル設定

`Model Registry` セルで、起動するモデルをカンマ区切りで指定します。

```python
model_list = "qwen3.5:4b, gemma4:e4b, nemotron-3-nano:4b, qwen3.5:0.8b"
num_ctx    = 8192
```

既定のリストは、T4 GPU で快適に動く軽量なチャット向けモデルです。

| モデル | サイズ | 特徴 |
|:---|:---:|:---|
| `qwen3.5:4b` | 3.3 GB | 既定。日本語に強く、思考に対応 |
| `gemma4:e4b` | 6.6 GB | Google 製。思考に対応 |
| `nemotron-3-nano:4b` | 2.8 GB | NVIDIA 製の小型モデル |
| `qwen3.5:0.8b` | 1.3 GB | 最軽量。動作確認向け |

モデル名は [https://ollama.com/search](https://ollama.com/search) でご確認いただけます。

**T4 GPU 環境での推奨モデルサイズ**

| サイズ | パフォーマンス | 備考 |
|:---:|:---:|:---|
| 4B | 最速 | 推奨 |
| 8B | 高速 | 推奨 |
| 14B | 中速 | 実用範囲 |
| 20B+ | 低速 | 非推奨 |

### トラブルシューティング

外部サービスの一時的な失敗は、セル内で自動的に再試行します（Ollama のインストールは最大 3 回、Cloudflare Tunnel の URL 取得は待ち時間を延ばしながら最大 3 回）。それでも止まった場合は、次をお試しください。

| 症状 | 対処 |
|:---|:---|
| `Ollama のインストールに失敗しました` | 少し待ってから `Ollama Server` セルを再実行します |
| `Cloudflare Tunnel の URL 取得に失敗しました` | trycloudflare の混雑（429）が主な原因です。数分おいて `Chat UI — Standalone` セルを再実行します。急ぐ場合は Inline モードを使います |
| Standalone の URL にすぐつながらない | DNS の反映に数秒〜数十秒かかることがあります。少し待ってから再読み込みします |
| 再実行しても直らない | 「ランタイム」→「ランタイムを接続解除して削除」で環境を作り直し、上のセルから順に実行します |

### 技術スタック

- Runtime: Google Colab (Python 3.10+)
- LLM Engine: Ollama
- Tunnel: Cloudflare Tunnel (cloudflared)
- Standalone Server: FastAPI / uvicorn / httpx
- Web Search RAG: ddgs（DuckDuckGo・Brave・Yahoo などのメタ検索）
- UI: ipywidgets · marked.js · DOMPurify

### ライセンス

MIT License. 詳細は [LICENSE](LICENSE) を参照してください。

### クレジット

- [Ollama](https://ollama.com/) — ローカル LLM 実行エンジン
- [Google Colab](https://colab.research.google.com/) — 無料 GPU 環境
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) — 登録不要のセキュアトンネリング
- [ddgs](https://pypi.org/project/ddgs/) — 複数の検索エンジンを横断するメタ検索ライブラリ

### サポート

- バグ報告: [Issues](../../issues)
- 質問・議論: [Discussions](../../discussions)
