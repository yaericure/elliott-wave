# F. 波浪的層級與標記

這一章回答一個問題：同一張圖上，為什麼會有人說「這是浪 (3)」，也有人說「這是浪 iii」，兩個人是不是在講同一件事。

## 浪級體系：九個層級，由大到小

艾略特理論把浪分成九個浪級（degree），由大到小排列如下。時間跨度是原始文獻針對道瓊工業指數給的概略舉例，不是放諸四海皆準的定義，換一個市場或資產，同一浪級對應的實際長度可能差很多。

| 浪級（英文） | 浪級（中文） | 大約時間跨度（僅供參考） |
|---|---|---|
| Grand Supercycle | 大超循環 | 數百年以上 |
| Supercycle | 超循環 | 數十年 |
| Cycle | 循環 | 數年到十餘年 |
| Primary | 主要 | 數月到數年 |
| Intermediate | 中級 | 數週到數月 |
| Minor | 小型 | 數週 |
| Minute | 細浪 | 數日 |
| Minuette | 微浪 | 數小時到一日 |
| Subminuette | 次微浪 | 數十分鐘到數小時 |

實務上很少有人真的從 Grand Supercycle 數到 Subminuette，九層列出來是為了讓你知道體系的全貌，日常分析只需要顧好相鄰三層，下一節會說明原因。

## 標準標記法

不同浪級要用不同符號標記，避免同一張圖上把兩個層級的「浪 3」混在一起看。常見的慣例是每三層一組，輪流用羅馬數字、阿拉伯數字、小寫羅馬數字，組內再用括號、圓括號、無括號區分。

| 浪級 | 動機浪標記 | 修正浪標記 |
|---|---|---|
| Grand Supercycle | [I] [II] [III] [IV] [V] | [A] [B] [C] |
| Supercycle | (I) (II) (III) (IV) (V) | (A) (B) (C) |
| Cycle | I II III IV V | A B C |
| Primary | [1] [2] [3] [4] [5] | [A] [B] [C] |
| Intermediate | (1) (2) (3) (4) (5) | (A) (B) (C) |
| Minor | 1 2 3 4 5 | A B C |
| Minute | [i] [ii] [iii] [iv] [v] | [a] [b] [c] |
| Minuette | (i) (ii) (iii) (iv) (v) | (a) (b) (c) |
| Subminuette | i ii iii iv v | a b c |

這套括號慣例是 Frost 與 Prechter 版本最常被引用的寫法，不同分析師與圖表軟體常有出入，有些平台乾脆全部不加括號、只靠顏色或圖層區分層級。記住的重點不是背下哪個括號對應哪一層，而是同一層級全程用同一種符號，不同層級不要混用。

實盤上真正需要的只有相鄰三層：比你目前這一層大一級的浪級（用來確認大格局走到第幾波）、你正在數的這一層、比這一層小一級的浪級（用來驗證子浪結構對不對）。硬記九層符號對日常分析幫助有限。

## 分形巢狀的實作意義

B 章示範過浪 1 放大後內部還是一組五波推動，這裡把同樣的概念延伸成三層。同一段走勢，月線圖上可能只是一個浪 III，把它放大看是週線圖上完整的浪 1 到浪 5，再把其中的浪 3 放大，才是日線圖上實際在數的浪 i 到浪 v。

<svg viewBox="0 0 600 300" role="img" aria-label="三層浪級巢狀標記示意圖：外層標記為浪III，中層標記1到5，浪3放大後內層標記i到v">
  <line x1="40" y1="25" x2="450" y2="25" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <line x1="40" y1="10" x2="40" y2="26" stroke="#adb5bd" stroke-width="1.5" />
  <line x1="450" y1="10" x2="450" y2="26" stroke="#adb5bd" stroke-width="1.5" />
  <text x="230" y="20" fill="#e8590c" font-size="20">III</text>
  <polyline points="40,260 120,190 160,215 320,60 360,100 450,50" stroke="#5c7cfa" stroke-width="3" fill="none" />
  <text x="125" y="180" fill="#e8590c" font-size="20">1</text>
  <text x="163" y="232" fill="#e8590c" font-size="20">2</text>
  <text x="300" y="50" fill="#e8590c" font-size="20">3</text>
  <text x="363" y="118" fill="#e8590c" font-size="20">4</text>
  <text x="453" y="42" fill="#e8590c" font-size="20">5</text>
  <rect x="150" y="50" width="180" height="175" fill="none" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <line x1="330" y1="150" x2="400" y2="180" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <rect x="395" y="155" width="180" height="130" fill="none" stroke="#adb5bd" stroke-width="1.5" stroke-dasharray="6 4" />
  <polyline points="400,270 430,230 445,245 500,175 515,195 560,165" stroke="#5c7cfa" stroke-width="3" fill="none" />
  <text x="432" y="222" fill="#e8590c" font-size="20">i</text>
  <text x="448" y="262" fill="#e8590c" font-size="20">ii</text>
  <text x="497" y="167" fill="#e8590c" font-size="20">iii</text>
  <text x="518" y="212" fill="#e8590c" font-size="20">iv</text>
  <text x="563" y="157" fill="#e8590c" font-size="20">v</text>
</svg>

*示意圖：外層虛線標出的整段走勢，對月線圖來說是浪 III；放大來看它本身是浪 1 到浪 5（對週線圖而言）；再把其中的浪 3 放大（右側方框內），對日線圖而言是浪 i 到浪 v。三個時間框架同時存在，標記符號要跟著換層，不能三層都寫成「浪 3」。*

這也是數浪最容易吵起來的地方：兩個人盯著同一段走勢，一個用日線圖數、一個用週線圖數，都說自己在講「浪 3」，卻是不同浪級的浪 3。判斷一段走勢絕對屬於哪個浪級，本身也帶有主觀性，沒有一個所有分析師都認可的錨點，這點 I 章談侷限與批評時會再展開。

## 本章重點

- 浪級由大到小共九層，從 Grand Supercycle 到 Subminuette，時間跨度只是概略參考
- 標記慣例用括號、圓括號、無括號搭配羅馬數字、阿拉伯數字、小寫羅馬數字輪流表示層級，但不同分析師與軟體常有出入
- 實盤只需要顧好相鄰三層：上一層、當前層、下一層，不必九層全記
- 分形讓同一段走勢在不同時間框架下對應到不同浪級的標記，這是數浪常見的混淆來源
- 判斷一段走勢屬於哪個浪級本身帶有主觀性，沒有絕對的錨點

## 下一章

G 章開始講費波納契關係：黃金分割怎麼用在回撤幅度跟目標價的估算上。
