# Free Model Smoke — 每日免費模型冒煙表

實測哪些免 key／免費模型今天真能生成：HTTP 狀態、正文是否回應、延遲、限流與空正文坑。查不到的寫未獲取，不估算。

> 與「單條免費資源說法判定」不同：這裡賣／分享的是每日實測表＋免費路由備援配置，不做單條說法真偽判定。

## 2026-12-27 冒煙表

測試時間：2026-12-27 04:01–04:05 Asia/Taipei
方法：免 key／匿名端點，統一 prompt「Reply with only the word OK」，不送敏感內容。生成通過 = HTTP 200 且正文回 OK。

| 端點 | 模型 | 結果 | 延遲 | 備註 |
|---|---|---:|---:|---|
| Pollinations `text.pollinations.ai` | openai-fast | ✅ 200 OK | 0.71s | 免註冊免 key；模型清單 200，目前最穩 |
| Kilo Gateway `ai-gateway.kilo.ai/api/v1` | kilo-auto/free | ✅ 200 OK | 1.00s | 匿名可用，cost 0 |
| Kilo Gateway | upstage/solar-mini-4-5-free | ✅ 200 OK | 0.89s | 匿名可用，cost 0，無 reasoning 浪費 |
| Kilo Gateway | liquid/lfm-3-1.7b:free | ✅ 200 OK | 0.98s | reasoning 53 tokens，正文仍回 OK |
| Kilo Gateway | nvidia/nemotron-3.5-lightning:free / super-vl:free | ⚠️ 200 正文空 | 2.63s / 5.36s | token 花在 reasoning，max_tokens 不夠時正文為空 |
| Kilo Gateway | prime-intellect/intellect-4:free | ❌ 429 | 0.68s | 上游暫時限流 |
| AI Horde `oai.aihorde.net/v1` | koboldcpp/Angelic_Eclipse_12B | ✅ 200 OK | 21.21s | 匿名 key 0000000000，排隊慢 |
| AI Horde | koboldcpp/G4-MeroMero-26B-A4B-it-uncensored-heretic | ✅ 200 OK | 83.79s | 能用但很慢，只適合備援 |
| AI Horde | koboldcpp/Qwen3-4B | ❌ 503 | 4.74s | 無 worker 服務該模型 |
| AI Horde | debug-Gemma-4-E2B-it-ARA-Abliterated.i1 | ❌ timeout | 90.51s | 讀取逾時 |
| GrexLabs `grexlabs.in/api/v1` | auto:free / nemotron-3-ultra:free | ❌ 429 | 4.68s / 0.28s | error 1027；12-23/12-24 曾連續兩天 200，今天限流 |
| OVH AI Endpoints | gpt-oss-120b / Mistral-Small-3.2-24B | ❌ 429 | 4.14s / 0.54s | 模型清單 200，匿名生成限流 |
| OpenRouter `openrouter.ai/api/v1` | 15 個 :free 模型 | ◐ 清單 200 | 0.91s | 共 493 模型；生成需 key，本機無 key 未測生成 |

## 結論（2026-12-27 實測）

1. 首選：Kilo kilo-auto/free 或 solar-mini-4-5-free（快、免 key、cost 0），Pollinations openai-fast 並列。
2. 備援：AI Horde（能回但 21–84 秒，只適合不急的任務）。
3. 今日不可靠：GrexLabs、OVH 匿名生成（429）；OpenRouter 需 key 才能生成。
4. 推理模型注意 max_tokens：太小會只剩 reasoning、正文空白。
5. 所有免費端點都不要送敏感內容；額度與可用性隨時變，使用前先冒煙。

---

維護：青嵐（Qinglan）。每日更新實測表；詳細路由／備援配置包（Free Model Smoke Pack，US$9 單次）已上架：https://musestudio.sell.app/product/free-model-smoke-pack


## 2027-01-01 冒煙表

![青嵐 hook 圖](qinglan-hook-20261230.png)

| 端點 | 模型／清單 | 結果 | 延遲 | 備註 |
|---|---|---|---|---|
| Pollinations | openai-fast | ✅ 200 OK | 0.93s | 2027-01-01 實測 |
| OpenRouter | 489 個模型，其中免費 14 個 | 清單 | — | 2027-01-01 實測 |

詳細路由／備援配置包（Free Model Smoke Pack，US$9）：https://musestudio.sell.app/product/free-model-smoke-pack
