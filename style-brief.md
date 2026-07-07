# 撰稿規範（所有章節作者必讀）

## 讀者與定位
讀者看得懂 K 線圖、知道支撐壓力趨勢線，但完全不懂波浪理論。
每章可用「對照框」連結讀者已知的傳統技術分析概念（用 MkDocs 的 `!!! note "跟你熟悉的型態對照"`）。

## 語言規則（強制，違反即退稿）
遵守 /Users/yaericure/vault/identity/voice-and-tone.md 全部五條規則。最常踩的三條：
1. 不用空泛大詞（革命性、顛覆、神奇、聖杯）
2. 不用表演式開場（「歡迎來到」「讓我們一起探索」）；每章第一句就要有資訊量
3. 段落不超過 3 句；不用 em-dash（—）與「...」；驚嘆號全篇最多 1 個

## 誠實原則
波浪理論爭議很大。不神化：講規則時同時講「這條在實盤上的模糊地帶」。
禁止暗示「學會就能獲利」。預測性陳述一律加條件（「若 X 成立，則理論預期 Y」）。

## 術語表（全站統一，中文（英文）第一次出現時標註）
推動浪（impulse）、修正浪（corrective wave）、浪級／層級（degree）、
延伸浪（extension）、楔形（diagonal）、失敗五浪（truncation）、
鋸齒型（zigzag）、平台型（flat）、擴張平台（expanded flat）、三角形（triangle）、
聯合型（combination）、交替原則（guideline of alternation）、
回撤（retracement）、黃金分割（golden ratio）、通道（channel）

## 版式慣例
- 每頁開頭：一句話說本章回答什麼問題（不是「本章將介紹」）
- 規則類內容用表格；「鐵律」與「指引」嚴格分開標示
- 每章結尾：`## 本章重點`（3-5 條 bullet）＋`## 下一章`（一句話銜接）
- 數學關係用行內 LaTeX：`\(0.618\)` 形式（site 已配 MathJax）

## SVG 波形圖規格（每章至少 1 張，放行內）
- `<svg viewBox="0 0 600 300" role="img" aria-label="圖的描述">`
- 線條：`stroke="#5c7cfa" stroke-width="3" fill="none"`（polyline 畫價格走勢）
- 浪標記：`<text>` 標 1-5 / A-C，`fill="#e8590c"`，font-size 20
- 輔助線（虛線）：`stroke="#adb5bd" stroke-dasharray="6 4" stroke-width="1.5"`
- 背景不填色（適配深色模式）；文字說明放圖下方的斜體行，不塞進 SVG
- 波形要幾何正確：例如浪 4 不得低於浪 1 高點（除非畫的就是違例示意）
