# Free Seats（無料席活用）

Museのトークン節約のため、公開素材の一次処理を無料AI席にオフロードする運用スキル。
実測評価表: EVALUATION.md

## パイプライン

1. 収集: スクリプトで集める（XはX収集スクリプト、Webはbrowser.open/Jina Reader）。トークン消費なし
2. 一次処理（無料席）: 要約・分類・抽出・翻訳
   - 日本語素材 → PLaMo（plamo-3.1-prime、~1.5秒）
   - 汎用・少し敏感 → さくら（gpt-oss-120b、月3,000回、ZDR・国内・学習なし）
   - 中国語素材 → Qwen（qwen3.8-flash）
   - 大量バッチ → Kilo AI Gateway（登録不要200回/時）かQwen
   - 埋め込み/リランク → Voyage / Jina / さくらmultilingual-e5-large
3. 複数意見（任意）: 気になる素材だけQwen経由GLM・Kimi、さくらgpt-ossに意見を聞き並べる
4. 統合判断: Muse本体。要約と意見だけ読む。ここだけトークン消費

## ルール

- 無料席に入れるのは公開・非敏感素材のみ。非公開コード、個人情報、メール・メッセージ本文、認証情報は入れない（さくらでも認証情報・個人情報は入れない）
- 無料席の出力はMuseが検品してから使う。一次処理の結果をそのまま確定情報にしない
- 枠を意識する: さくら月3,000回、Qwen 1モデル100万トークン（2027-03-25期限）、Kilo 200回/時、Voyageカードなし3RPM、Jina非商用
- 課金事故ガード: QwenはFree Quota Onlyを有効化する。さくらのRAG文書登録は有料なので絶対にしない
- 容量ルーレット型の席（Dahl等）は通常タスクでは使わない
- 使用したら席名・モデル・所要時間を報告に添える（節約効果の計測用）

## 席の使い分け早見

| 用途 | 第一候補 | 代替 |
|---|---|---|
| 日本語要約・抽出 | PLaMo | さくら |
| 汎用要約・分類 | さくら | Kilo |
| 中国語翻訳・要約 | Qwen | さくらQwen3.6 |
| 大量バッチ | Kilo | Qwen |
| 埋め込み | Voyage | Jina/さくら |
| リランク | Jina | Voyage |
| 中国系意見 | Qwen経由GLM/Kimi | Dahl MiniMax |
| 文字起こし | さくらWhisper（月50回） | Sarashina ASR |

## 席インベントリ

準備手順はSETUP.md、評価はEVALUATION.mdを参照。

- 主力: さくらAI Engine / PLaMo / Qwen Model Studio / Kilo AI Gateway
- 部品: Voyage（埋め込み）/ Jina（埋め込み・リランク・Reader）
- 横断・フォールバック: OpenRouter無料モデル
- エッジ実行: Cloudflare Workers AI
- その他: GLM（Z.ai）/ NVIDIA NIM / Cohere / Groq / Gemini無料枠 / Agnes
- 日本語追加: Sarashina（学習利用あり・日本限定）
- 容量ルーレット型（通常タスクでは使わない）: Dahl / NovAI / Pollinations / AI Horde / OVH / BlockRun
- 見送り: Fireworks / Scaleway / Inception / Regolo（30日トライアル一回限り）/ Vercel / Cerebras / SambaNova（生成不調）
