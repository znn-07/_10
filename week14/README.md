# 課程總結：從 Jack 編譯器一路走到 NAND 閘

##  總結

> 這門課讓我親手把「一行高階程式」和「一顆 NAND 閘」用一條完整工具鏈接起來：**Jack 程式 → 編譯器 → VM → VM 翻譯器 → 組合語言 → 組譯器 → 16-bit 機器碼 → CPU → ALU → 加法器 → 邏輯閘 → NAND**。學到的不是單一工具，而是**「分層抽象 + 逐層翻譯 + 逐層驗證」**這套蓋電腦（也是蓋真實晶片）的方法。

---

## 1. 課程理念與方法

nand2tetris 的核心哲學只有兩句話：

1. **抽象化（abstraction）**：每一層只暴露介面，隱藏實作。上層永遠不需要知道下層怎麼做。
2. **逐層建構、逐層驗證（build & test every layer）**：每一層都用「上一層已經驗證過」的零件組出來，而且每一層都有自己的模擬器與測試。

這兩點合起來，就是為什麼一個人（不是一個團隊、不是一座晶圓廠）也能「從零蓋出一台會跑遊戲的電腦」。

| 原則 | 在本課的體現 |
|------|--------------|
| 分層抽象 | Jack → VM → asm → machine → CPU → ALU → gate，每層各自定義介面 |
| 逐層驗證 | `.hdl` 用 HardwareSimulator、`.hack` 用 CPUEmulator、`.vm` 用 VMEmulator、組譯/編譯輸出用 TextComparer 對 `.cmp` |
| 由下而上建立、由上而下理解 | 硬體是往上疊；但整個系統的「故事」是由上往下讀最清楚 |

---

## 2. 全流程圖

每一列 = 一層 = 一個「輸入 → 轉換工具 → 輸出」。

```
┌──────────────────────────────────────────────────────────────────────┐
│ L9 應用程式     Main.jack / PongGame.jack / Square.jack      (專案 9) │
│     輸入: 人類寫的 Jack 原始碼                                        │
└───────────────────────────────┬──────────────────────────────────────┘
                                 │  Jack 編譯器 (專案 10 + 11)
                                 │  Tokenizer→Parser→語意/符號表→CodeGen
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ L8 VM 程式      push constant 7 / add / call / return …      (專案 7,8)│
│     輸入: 堆疊式虛擬機指令（.vm）                                     │
└───────────────────────────────┬──────────────────────────────────────┘
                                 │  VM 翻譯器 (專案 7 + 8)
                                 │  堆疊運算 / 記憶體區段 / 流程控制 / 函式呼叫
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ L7 組合語言     @2 / D=A / D=D+A / @LOOP / 0;JMP            (專案 6)  │
│     輸入: Hack 組合語言（.asm）                                       │
└───────────────────────────────┬──────────────────────────────────────┘
                                 │  組譯器 (專案 6)
                                 │  Pass1 收標籤 → Pass2 翻 A/C 指令
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ L6 機器碼       0000000000000010 / 1110110000010000 …       (專案 4,6)│
│     輸入: 16-bit 二進位指令（.hack）                                  │
└───────────────────────────────┬──────────────────────────────────────┘
                                 │  指令集架構 ISA（Hack 16-bit，馮紐曼）
                                 │  A-instruction 0vvv… / C-instruction 111a cccc ccdd djjj
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ L5 電腦        Computer = CPU + Memory + ROM，fetch-decode-execute (5)│
│     輸入: reset；內部: instruction ↔ data 記憶體                      │
└───────────────────────────────┬──────────────────────────────────────┘
                                 │  微架構 (專案 5)
                                 │  A/D 暫存器、ALU、PC、跳躍/寫回控制
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ L4 晶片        ALU / Add16 / Register / RAM / PC             (專案 2,3)│
│     輸入: 16-bit 資料線 + 控制線 + clock                              │
└───────────────────────────────┬──────────────────────────────────────┘
                                 │  邏輯設計（組合 + 時序）
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ L3 邏輯閘      Not/And/Or/Xor/Mux/DMux、多 bit/多路           (專案 1) │
│     輸入: 0/1 位元                                                     │
└───────────────────────────────┬──────────────────────────────────────┘
                                 │  只用一個原語：NAND
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│ L2 NAND 閘  →  L1 電晶體  →  矽晶片  →（EDA 合成/佈局/製造）   (week8)  │
└──────────────────────────────────────────────────────────────────────┘
```

反過來說，這張圖也可以「由下往上」讀：NAND 疊成閘、閘疊成 ALU、ALU 疊成 CPU、CPU 執行機器碼、機器碼由組合語言組譯、組合語言由 VM 翻譯、VM 由 Jack 編譯而來——**整台電腦就是這樣一層一層長出來的。**

---

## 3. 逐層 / 逐專案詳解

### 專案 1：邏輯閘（Gate）— 一切的起點

**目標**：只用 `Nand` 一個原語，實作出所有基本閘與多 bit / 多路變體。

**做了什麼**（`01/`）：
- 基本閘：`Not`、`And`、`Or`、`Xor`、`Mux`、`DMux`。
- 多 bit：`Not16`、`And16`、`Or16`、`Mux16`。
- 多路：`Or8Way`、`Mux4Way16`、`Mux8Way16`、`DMux4Way`、`DMux8Way`。

**關鍵原理**：
- `Xor` 不是原語，而是 `(a & !b) | (!a & b)` 組合出來的（`01/Xor.hdl:16-22`）。
- `Mux`（選擇器）是整個 CPU 的靈魂：`out = sel ? b : a`，用 `Not + And + Or` 就能做出（`01/Mux.hdl:16-22`）。之後在 CPU 裡「A 要載入指令還是 ALU 結果」「ALU 要算 A 還是 M」全靠 Mux。
- **多 bit 晶片的做法**：把 16 個 1-bit 的閘並排，位元對位元。這就是「位元寬度」只是「複製幾份」的概念。
- **一條重要結論**：NAND 是功能完備（functionally complete）的——只要有 NAND，就能造出所有布林函式，也就能造出整台電腦。

**踩過的坑**：`Mux` 的 `sel` 要同時接到「選 b」與「反相後選 a」兩條路，漏掉反相就會兩個輸入同時導通。

---

### 專案 2：算術邏輯單元（ALU）— 讓電路會「算數」

**目標**：做出 `HalfAdder`、`FullAdder`、`Add16`、`Inc16`，最後組成 16-bit ALU。

**做了什麼**（`02/`）：
- `HalfAdder`：`sum = a xor b`、`carry = a and b`。
- `FullAdder`：把「進位」也當第三個輸入相加。
- `Add16`：把 16 個 FullAdder 串成**漣波進位加法器（ripple-carry adder）**，前一顆的 carry 接到下一顆（`02/Add16.hdl:18-34`）。
- `ALU`：用 6 個控制位元 `zx, nx, zy, ny, f, no` 組合出 `+ - & | ! …` 等 18 種運算（`02/ALU.hdl:29`）。

**關鍵原理**：
- **二補數（two's complement）**：減法不需要額外的減法器，`x - y = x + (!y) + 1`。ALU 只要「先選擇性取補數、再相加」就能同時做加與減。
- ALU 的固定套路（`02/ALU.hdl:44-104`）：
  1. `zx/zy` 用 Mux 把輸入清成 0；
  2. `nx/ny` 用 Mux 選擇是否取 `Not16`；
  3. `f` 選擇 `And16` 或 `Add16` 的結果；
  4. `no` 選擇最後是否 `Not16`；
  5. `zr`（結果為 0）用兩個 `Or8Way` + `Or` + `Not` 判斷；`ng`（結果為負）直接取輸出的最高位元（sign bit）。
- **為什麼 `zr/ng` 很重要**：CPU 的條件跳躍（`JGT/JEQ/JLT`）就是看這兩個旗標，等於硬體層的「if」。

**踩過的坑**：`ng` 不是「算出來的」，而是輸出 `out[15]`（符號位）；`zr` 要把 16 個位元全部 OR 起來再反相。

---

### 專案 3：時序邏輯（Sequential Logic）— 讓電路有「記憶」

**目標**：做出 `Bit`、`Register`、`RAM8/64/512/4K/16K`，以及 `PC`。

**做了什麼**（`03/`）：
- `Bit` = 1-bit 暫存器：`Mux(舊值, 新值, load)` 的輸出回饋進 `DFF`（`03/a/Bit.hdl:18-20`）。**load=1 才更新，否則保持**。
- `Register` = 16 個 `Bit` 並排，共用同一個 `load`（`03/a/Register.hdl:17-32`）。
- `RAM8` = `DMux8Way` 把 load 依位址分給 8 個 Register + `Mux8Way16` 依位址選輸出（`03/a/RAM8.hdl:19-32`）。
- RAM 往上疊：`RAM8 → RAM64 → RAM512 → RAM4K → RAM16K`，每層都是「低位址選閘、高位址選 bank」的相同模式。
- `PC`：程式計數器（`03/a/PC.hdl` 目前仍是骨架，見第 7 節自我檢核）。

**關鍵原理**：
- **組合邏輯 vs 時序邏輯**：閘（And/Or）是「即時反應」；加上 `DFF`（D 正反器）後才有「記住上一個時刻」的能力。`DFF` 是這門課唯一允許直接使用的內建時序原語。
- **clock 的角色**：狀態只在時脈邊緣更新，這是「暫存器」和「記憶體」能穩定運作的基礎。
- **記憶體就是用位址去選暫存器**：`DMux` 決定「寫哪一格」、`Mux` 決定「讀哪一格」。RAM 的階層式建構（8→64→…→16K）是「用小的堆大的」的經典範例。

---

### 專案 4：機器語言（Machine Language）— 第一次「寫程式給 CPU 跑」

**目標**：用 Hack 組合語言寫兩支程式：乘法 `Mult.asm` 與螢幕填色 `Fill.asm`。

**做了什麼**（`04/`）：
- `Mult.asm`：`R2 = R0 * R1`。硬體/指令集沒有乘法，所以用「重複加法」：把 `R0` 當迴圈次數，每次 `R2 += R1`，次數減到 0（`04/mult/Mult.asm:20-39`）。
- `Fill.asm`：監看鍵盤 `KBD`（24576）。有按鍵就寫 `-1`（全黑）塗滿螢幕，否則寫 `0`（全白）。螢幕是記憶體映射，從 `SCREEN`（16384）逐字寫到 `KBD`（`04/fill/Fill.asm:14-63`）。

**關鍵原理**：
- **這個 CPU 只會加、減、位元運算與跳躍**。乘、除、比較大小，全都是「用迴圈 + 加減」湊出來的——這正是之後 OS 的 `Math.multiply` 在做的事。
- **記憶體映射 I/O（memory-mapped I/O）**：螢幕與鍵盤不是特殊指令，而是「特定記憶體位址」。寫 `M[16384..24575]` 就是在畫像素，讀 `M[24576]` 就是讀鍵盤。
- **組合語言的結構**：`@value`（A-指令）負責載入位址/常數，`dest=comp;jump`（C-指令）負責運算與控制流程，`(LABEL)` 是跳躍目標。

---

### 專案 5：電腦架構（Computer Architecture）— 把零件接成一台電腦

**目標**：做出 `CPU`、`Memory`，再組出 `Computer`（CPU + ROM32K + Memory）。

**做了什麼**（`05/`）：
- `CPU.hdl`（`05/CPU.hdl:28`）：實作 fetch-decode-execute 的核心。
  - 用 `instruction[15]` 判斷 A-指令還是 C-指令（`05/CPU.hdl:46-47`）。
  - A 暫存器：A-指令載入指令本身，C-指令載入 ALU 結果（`05/CPU.hdl:63-64`）。
  - 第二運算元由 `instruction[12]`（a-bit）選 A 或 M（`05/CPU.hdl:70`）。
  - ALU 接 `instruction[6..11]` 當 6 個控制位元（`05/CPU.hdl:83-93`）。
  - `writeM` = C-指令且 `d3=1`（`05/CPU.hdl:96`）。
  - 跳躍：把 ALU 的 `zr/ng` 組出 `LT/EQ/GT`，再依 `j1j2j3` 決定 PC 是否 `load`（`05/CPU.hdl:106-122`）。
- `Memory.hdl`（`05/Memory.hdl:25`）：用 `address[14]`、`address[13]` 兩層 DMux/Mux，把位址空間切成 `RAM16K`（0–16383）、`Screen`（16384–24575）、`Keyboard`（24576）（`05/Memory.hdl:34-59`）。
- `Computer.hdl`（`05/Computer.hdl:17`）：`ROM32K` 依 `pc` 吐指令給 CPU，CPU 讀寫 `Memory`，`pc` 再回饋給 ROM（`05/Computer.hdl:23-38`）。

**關鍵原理**：
- **馮紐曼架構（von Neumann）**：指令與資料共用記憶體、共用匯流排，靠 `pc` 依序抓指令。
- **fetch → decode → execute 循環**：`ROM[pc]` → 解碼 → ALU 計算/寫回 → 更新 `pc`（跳躍或 +1）。整個 CPU 本質上就是一顆大 Mux 網路加上暫存器與 ALU。
- **條件跳躍是硬體的 if**：ALU 算完順便產生 `zr/ng`，CPU 拿它和指令裡的 jump bits 做 And/Or，決定 `PC.load`。
- **I/O 只是記憶體**：`Memory` 晶片把「位址範圍」翻譯成「RAM / 螢幕 / 鍵盤」，所以程式不必學新的指令就能做 I/O。

---

### 專案 6：組譯器（Assembler）— 組合語言 → 機器碼

**目標**：寫一支程式，把 `.asm` 翻譯成 16-bit 的 `.hack`。

**做了什麼**（`06/`）：
- 設計文件 `06/README.md`：Parser（去空白/註解、拆欄位）、Code（comp/dest/jump 對照表）、SymbolTable（符號→位址），以及**兩階段組譯**（`06/README.md:92-118`）。
- 測試資料：`add/`、`max/`、`rect/`、`pong/` 的 `.asm` 與 `.hack`。例如 `Add.asm`（`06/add/Add.asm:8-13`）會被翻成 6 條 16-bit 指令。

**關鍵原理**：
- **A-指令編碼**：`0` + 15-bit 數值。`@2` → `0000000000000010`。
- **C-指令編碼**：`111` + `a` + `comp(6)` + `dest(3)` + `jump(3)`。例如 `D=A` → `1110110000010000`。
- **符號（Symbol）**：`R0..R15`、`SP/LCL/ARG/THIS/THAT`、`SCREEN/KBD` 是預定義；`(LABEL)` 記住「下一行在 ROM 的位址」；其他 `@var` 從 `RAM[16]` 開始配。
- **為何要兩階段（Two-Pass）**：因為 `@label` 可能**先用後定義**（forward reference）。Pass 1 先掃一遍只收標籤位址；Pass 2 才真正翻指令，這時所有標籤都已知道。

**踩過的坑**：Pass 1 **不能**把標籤行算進 ROM 行號；註解與空白必須先清掉；變數與標籤要分開處理。

---

### 專案 7–8：VM 翻譯器（VM Translator）— 堆疊機 → 暫存器機

**目標**：把 VM 指令（`.vm`）翻成 Hack 組合語言（`.asm`）。7 做算術與記憶體存取，8 做流程控制與函式呼叫。

**做了什麼**（`07/`、`08/`）：
- 專案 7：`StackArithmetic`（`SimpleAdd.vm`、`StackTest.vm`）與 `MemoryAccess`（`BasicTest`、`PointerTest`、`StaticTest`）的測試。
- 專案 8：`ProgramFlow`（`BasicLoop`、`FibonacciSeries`）與 `FunctionCalls`（`SimpleFunction`、`NestedCall`、`FibonacciElement`、`StaticsTest`）。
- 例：`SimpleAdd.vm` 的 `push constant 7 / push constant 8 / add`（`07/StackArithmetic/SimpleAdd/SimpleAdd.vm:8-10`）會被翻成「在 `SP` 位置寫 7、SP++、寫 8、SP++、把兩數從堆疊取出相加、結果放回」。

**關鍵原理**：
- **堆疊機模型**：VM 是「後進先出」的計算模型；所有運算都是 `pop pop 運算 push`。翻譯器的工作就是把「抽象堆疊」對應到 RAM 上的實際記憶體（`SP` 指標）。
- **記憶體區段（segments）**：`argument / local / this / that / constant / static / pointer / temp`，每種都對應到 RAM 的一個區域或一個指標。
- **流程控制**：`label / goto / if-goto` → 組譯器的 `(LABEL)` 與 `0;JMP`、條件跳躍。
- **函式呼叫（最關鍵）**：`call f n` / `function f k` / `return` 要實作**呼叫堆疊與堆疊框架（stack frame）**：
  1. 推回傳位址、推 caller 的 `LCL/ARG/THIS/THAT`；
  2. 設 `ARG = SP - 5 - n`、`LCL = SP`；
  3. `goto f`；函式開頭配置 k 個 local 為 0；
  4. `return` 把結果放到 `ARG` 指向的位置，還原 `SP` 與 caller 的暫存器，再跳回回傳位址。
- 例：`FibonacciElement` 用遞迴 `Main.fibonacci`（`08/FunctionCalls/FibonacciElement/Main.vm:12-31`），由 `Sys.init` 先 `push constant 4` 再 `call`（`08/.../Sys.vm:12-16`）；VM 翻譯器還會自動產生 bootstrap 碼（`SP=256; call Sys.init`）。

**踩過的坑**：`return` 的還原順序很容易錯；`call` 時 `ARG` 的算法（`SP-5-n`）與 `LCL=SP` 的時機；遞迴時每個 frame 的 `LCL` 必須各自獨立。

---

### 專案 9：高階語言（Jack）— 用物件導向寫應用

**目標**：用 Jack 寫應用程式，驗證整條工具鏈真的能跑。

**做了什麼**（`09/`）：
- `Pong`（`Main.jack`、`PongGame.jack`、`Ball.jack`、`Bat.jack`）、`Square`（含 `SquareGame`）、`Average`、`ComplexArrays`、`ConvertToBin`、`Fraction`、`HelloWorld`、`List`。
- 例：`PongGame` 有 `constructor`、`method`、`field`、`static`，用 `while`、`if`、`do`、`let` 控制遊戲（`09/Pong/PongGame.jack:8-135`）；`Main.main` 只負責建立並啟動遊戲（`09/Pong/Main.jack:10-17`）。

**關鍵原理**：
- **物件就是記憶體配置**：`constructor` 會 `Memory.alloc` 一塊空間，`field` 是物件內的欄位；`method` 的第一個隱藏參數是 `this`（之後在編譯器看得到 `pop pointer 0`）。
- **應用程式完全不知道硬體**：它只呼叫 `Screen`、`Keyboard`、`Output`、`Math` 等 OS 類別。
- 這一步是「由上而下」的終點：**同一份 Jack 程式，最後會變成 NAND 閘的開關**。

---

### 專案 10：編譯器前端（Tokenizer + Parser）

**目標**：把 Jack 原始碼切成 token，再剖析成語法樹（XML）。

**做了什麼**（`10/`）：
- 三個測資集：`Square`、`ArrayTest`、`ExpressionLessSquare`。
- 產物：`*T.xml`（token 串）與 `*.xml`（語法樹）。
  - 例：`SquareT.xml` 把 `class Square { field int x, y; ... }` 拆成 `<keyword>`、`<identifier>`、`<symbol>`（`10/Square/SquareT.xml:1-13`）。
- 語法樹 `Square.xml` 則把程式結構化成 `class → classVarDec → subroutineDec → …`。

**關鍵原理**：
- **詞法分析（lexical analysis）**：把字元流切成 token，順便去掉空白與註解，並區分 keyword / symbol / identifier / int / string。
- **語法分析（parsing）**：用**遞迴下降（recursive descent）**，每個語法規則寫成一個函式（`parseClass`、`parseSubroutine`、`parseStatement`、`parseExpression`…），照 Jack 文法一層層往下拆。
- **為什麼先產生 XML**：因為語法樹把「程式結構」明確化，之後產生程式碼（專案 11）只要「走訪這棵樹」即可，不必再重新剖析字串。

---

### 專案 11：編譯器後端（Code Generation）— Jack → VM

**目標**：把語法樹編譯成 VM 程式碼（`.vm`）。

**做了什麼**（`11/`）：
- 測資：`Seven`、`Average`、`ComplexArrays`、`ConvertToBin`、`Square`、`Pong`，每個都有 `.jack` 與編譯出的 `.vm`。
- 例：`Square.vm`（`11/Square/Square.vm:1-15`）看到 `constructor` 變成 `call Memory.alloc 1` + `pop pointer 0`，`field` 存取變成 `this 0/1/2`，方法呼叫變成 `call`。

**關鍵原理**：
- **符號表（symbol table）分兩層**：class 層（static / field）與 subroutine 層（argument / local）。編譯時靠它把變數名翻成「區段 + 索引」。
- **運算式 → 堆疊運算**：`a + b` 編成 `push a; push b; add`；賦值 `let x = e` 編成「算 e 放堆疊，再 `pop` 到 x 的位置」。
- **控制結構 → label/goto**：`if` 編成 `if-goto` + `goto`；`while` 編成 label + 條件跳躍 + 回跳（`11/Square/Square.vm:75-88`）。
- **物件導向翻譯**：`constructor` → `Memory.alloc`；`method` 多一個 `this`；`field` → `this i`；`static` → `static i`。
- 至此，**「編譯器」這層完成**：高階語法正式變成 VM 指令，接下來就交給專案 7–8 的 VM 翻譯器往硬體走。

---

### 專案 12：作業系統（Hack OS）— 用高階語言寫系統呼叫

**目標**：用 Jack 實作 8 個 OS 類別：`Math`、`Array`、`Memory`、`String`、`Screen`、`Output`、`Keyboard`、`Sys`。

**做了什麼**（`12/`）：
- 類別骨架：`Math.jack`、`Array.jack`、`Memory.jack`、`String.jack`、`Screen.jack`、`Output.jack`、`Keyboard.jack`、`Sys.jack`。
- 設計文件 `12/README.md`（約 485 行）：說明 OS 在軟體堆疊的位置、記憶體映射、開機流程（bootstrap：`SP=256; call Sys.init`）、各類別該怎麼設計。
- **重要註記**：本目錄的 `.jack` 目前多為官方骨架（方法內容空白），`README.md` 描述的是「應如何設計」的完整原理。

**關鍵原理**：
- **OS 也是 Jack 程式**：它一樣被 Jack 編譯器 → VM 翻譯器 → 組譯器一路翻到硬體，沒有特權指令。
- **記憶體映射**：`0–4` VM 暫存器、`256–2047` 堆疊、`2048–16383` heap、`16384–24575` 螢幕、`24576` 鍵盤（`12/README.md:37-53`）。
- **`Math` 補足硬體缺口**：硬體沒有乘除，`Math.multiply` 用位移+加法、`Math.divide` 用長除法；編譯器看到 `*`、`/` 會自動改呼叫它們（`12/Math.jack:20-32`）。
- **`Memory` 是堆積管理器**：`alloc/deAlloc` 管理 heap，讓 `new` 能取得物件空間。
- **`Screen/Output/Keyboard` 是 I/O 抽象**：把「寫像素位元」與「讀鍵盤碼」包成人看得懂的 API。

---

### 專案 13：延伸（Epilogue）

`13/more fun to go.txt` 是課程作者的結語：往後可以自己擴充（新的 OS 功能、新的硬體、最佳化編譯器等）。這門課把「整台電腦」交到你手上，剩下的就是你的選擇。

---

### week8：EDA 與真實晶片設計

`week8/README.md` 把課堂學的 HDL 對應到真實 IC 產業：
- **前端 + 邏輯合成**：HDL（Verilog/VHDL）→ 合成成邏輯閘的 **netlist**（就像我們用 `.hdl` 組 ALU/CPU）。
- **後端實體設計**：**Placement & Routing（佈局與走線）**，決定閘在晶片上的位置與連線。
- **驗證**：時序模擬、DRC、LVS，確保能製造且正確。
- **三大 EDA 公司**：Synopsys、Cadence、Siemens EDA；以及輕量化的 **veryl2chip Web IDE**（雲端編譯/模擬）。
- **重點體會**：我們在 HardwareSimulator 裡做的「HDL → 邏輯閘」，正是真實晶片設計「合成」那一步的縮小版。

---

## 4. 貫穿全局的關鍵觀念（這門課真正想教的）

1. **抽象化 = 隱藏複雜度**：上層只看介面。`Pong` 不必懂 ALU，`ALU` 不必懂 Pong。能分層，才能管理「幾十億電晶體」的複雜度。
2. **編譯不是魔法，是翻譯**：Jack→VM→asm→machine 每一層都只是「格式轉換」，沒有任何一步憑空產生。
3. **資料表示決定一切**：16-bit、二補數，讓「減法 = 取補數相加」、「負數看 sign bit」、「比較看 zr/ng」全部成立。
4. **時序與時脈**：`DFF` + clock 是記憶的來源；暫存器、RAM、PC 都建立在「邊緣觸發」之上。
5. **Mux 是控制流的本體**：CPU 裡每個「選擇」都是 Mux；硬體的 if/else 就是 Mux + 控制位元。
6. **函式呼叫是被「做出來」的**：call/return 就是搬移指標與堆疊框架，沒有魔法。
7. **分層驗證**：每層都有模擬器與 `.cmp` 比對，錯誤被鎖在單層，這是工程習慣。
8. **軟硬體是連續的**：同一件事（例如乘法）可以在硬體做、可以在 OS 用迴圈做、也可以在編譯器展開——「在哪一層實作」是設計取捨。

---

## 5. 工具鏈與驗證策略

| 工具 | 用途 | 對應層 |
|------|------|--------|
| `HardwareSimulator` | 載入 `.hdl` + `.tst`，跑時序/組合模擬，對 `.cmp` | 專案 1–5 |
| `CPUEmulator` | 載入 `.hack` 執行程式，看 RAM/ROM/暫存器 | 專案 4–6 |
| `VMEmulator` | 載入 `.vm` 執行，看堆疊與記憶體區段 | 專案 7–8 |
| `Assembler` | `.asm` → `.hack` | 專案 6 |
| `JackCompiler` | `.jack` → `.vm`（或 `.xml`） | 專案 10–11 |
| `TextComparer` | 比對輸出與 `.cmp` 是否完全相同 | 全部 |

**驗證心法**：先讓「最小例子」通過（例如 `SimpleAdd`），再往複雜的（`NestedCall`、`Pong`）推進；出錯時先判斷「是哪一層的錯」，再回到那一層的模擬器看訊號/記憶體。

---

## 6. 從 Hack 到真實晶片：一張對照表

| 本課（Hack / nand2tetris） | 真實 IC 設計（EDA） |
|----------------------------|----------------------|
| `.hdl` 寫 ALU / CPU | Verilog / VHDL / SystemVerilog 寫 RTL |
| HardwareSimulator 模擬 | RTL 模擬（functional simulation） |
| 用 NAND 組閘 | 標準元件庫（standard cell library） |
| 手動把閘接起來 | **邏輯合成（synthesis）→ netlist** |
| RAM/CPU 的方塊圖 | **Placement & Routing（佈局走線）** |
| `.tst` + `.cmp` 驗證 | 時序分析、DRC、LVS、形式驗證 |
| 在模擬器上跑 Pong | 送到晶圓廠（如台積電）**tape-out** |

**結論**：這門課就是「一人版、教學版」的 IC 設計流程；真實世界只是把每一層自動化、規模放大千億倍。

---

## 7. 自我檢核與可延伸方向

**已完成 / 扎實的部分**
- 專案 1–2：邏輯閘與 ALU 完整實作（含多 bit / 多路、漣波加法器）。
- 專案 3：`Bit / Register / RAM8~RAM16K` 完成（階層式記憶體）。
- 專案 4：`Mult.asm`、`Fill.asm` 以組合語言實作（迴圈、記憶體映射 I/O）。
- 專案 5：`CPU / Memory / Computer` 完整實作（fetch-decode-execute、位址分派）。
- 專案 9：Jack 應用（Pong、Square…）。
- 專案 10–11：tokenizer/parser 的 XML 與編譯輸出。
- week8：EDA 報告；專案 12：OS 設計文件。

**可再加強 / 待完成**
- `03/a/PC.hdl` 目前是骨架（CPU 測試靠內建 PC）；可自己補上以完整理解 PC 的 reset/load/inc 優先權。
- 專案 6、7–8、10–11 的**工具原始碼**（assembler / VM translator / compiler 程式本體）未收在本目錄，目前以設計文件與輸出為主；補上程式碼可讓「自己寫翻譯器」更完整。
- 專案 12 的 OS 方法多為骨架；可逐一補實作（`Math.multiply/divide/sqrt`、`Memory.alloc/deAlloc`、`Screen` 繪圖、`Output` 字型）並用 `*Test` 測資驗證。
- 延伸：最佳化編譯器、加入新指令、把 Hack 擴充成更完整的 ISA、或用 veryl2chip 之類工具嘗試合成到 FPGA。

---

## 8. 結語

修完這門課，我最大的改變是**看東西的「層次感」**：看到 `x = a * b`，腦中會自動往下展開——編譯器把它變成 `call Math.multiply`、VM 翻譯器把它變成堆疊與跳躍、組譯器把它變成 16-bit 指令、CPU 用 ALU 的加法與旗標執行、ALU 用漣波加法器、最後全部化為 NAND 閘的 0 與 1。

> **這門課不是教我「使用」電腦，而是教我「電腦是怎麼被一層一層做出來的」。**
> 從 compiler 到 gate，我走完整條路；而這條路，正是真實晶片從 HDL 到矽晶片的縮影。

---

# 附錄 A：各個東西到底「在做什麼」？

> 每個元件都寫清楚三件事：**介面（輸入→輸出）／它做什麼／上層誰在用它**。

## A-1 邏輯閘（專案 1）— 位元層的積木

| 晶片 | 介面（輸入 → 輸出） | 做什麼 | 用在哪 |
|------|----------------------|--------|--------|
| `Nand` | `a,b → out` | 唯一原語：只有 a、b 都為 1 時輸出 0，否則 1 | 所有閘的根源 |
| `Not` | `in → out` | 反相：0→1、1→0 | Xor、Mux、ALU 的取補數 |
| `And` | `a,b → out` | 兩者都 1 才輸出 1 | Xor、Mux、跳躍條件 |
| `Or` | `a,b → out` | 任一為 1 就輸出 1 | Xor、Mux、旗標 |
| `Xor` | `a,b → out` | 兩者**不同**才輸出 1（`a&!b \| !a&b`） | 半加器的 sum |
| `Mux` | `a,b,sel → out` | `sel=0` 輸出 a，`sel=1` 輸出 b（選擇器） | CPU 所有「二選一」 |
| `DMux` | `in,sel → a,b` | 把 1 條訊號分到 2 條：sel 決定給 a 或 b | 記憶體寫入解碼 |
| `Not16` | `in[16] → out[16]` | 16 條 Not 並排（每位元獨立反相） | ALU 的取補數 |
| `And16` / `Or16` | `a[16],b[16] → out[16]` | 16 條 And / Or 並排 | ALU 的邏輯運算 |
| `Mux16` | `a[16],b[16],sel → out[16]` | 16-bit 版 Mux，一次選一個「字」 | ALU、CPU 選運算元 |
| `Or8Way` | `in[8] → out` | 把 8 個位元 OR 成 1 位（判斷「有沒有 1」） | ALU 判斷是否為 0 |
| `Mux4Way16` | `a,b,c,d,sel[2] → out` | 4 選 1（16-bit） | 多路選擇 |
| `Mux8Way16` | `a..h,sel[3] → out` | 8 選 1（16-bit） | RAM 選 bank |
| `DMux4Way` | `in,sel[2] → a,b,c,d` | 1 分 4 | 記憶體寫入解碼 |
| `DMux8Way` | `in,sel[3] → a..h` | 1 分 8 | RAM8 分派 load |

**一句話**：這些閘全是「組合邏輯」——輸出**立刻**反映輸入，沒有記憶、沒有時脈。

---

## A-2 算術晶片（專案 2）— 讓電路會算

| 晶片 | 介面 | 做什麼 |
|------|------|--------|
| `HalfAdder` | `a,b → sum,carry` | 兩個 1-bit 相加：`sum=a⊕b`、`carry=a·b` |
| `FullAdder` | `a,b,c → sum,carry` | 三個 1-bit（含進位 c）相加，可串接 |
| `Add16` | `a[16],b[16] → out[16]` | 16 個 FullAdder 串成**漣波進位**；最低位 `c=0`，最高進位丟棄（mod 2¹⁶） |
| `Inc16` | `in[16] → out[16]` | 加 1（就是 `Add16(in, 1)`） |
| `ALU` | `x[16],y[16],zx,nx,zy,ny,f,no → out[16],zr,ng` | 可程式的算術/邏輯單元，6 個控制位元決定運算 |

**ALU 六個控制位元各自在做什麼：**

| 位元 | 名稱 | 作用 |
|------|------|------|
| `zx` | zero x | 1 時把 x 歸零 |
| `nx` | negate x | 1 時把 x 取補數（`Not16`） |
| `zy` | zero y | 1 時把 y 歸零 |
| `ny` | negate y | 1 時把 y 取補數 |
| `f` | function | 1 時算 `x+y`，0 時算 `x&y` |
| `no` | negate out | 1 時把結果取補數 |

**安全範例（可自行對照 `02/ALU.hdl`）**：
- `x + y`：`zx=0,nx=0,zy=0,ny=0,f=1,no=0`
- `x & y`：`zx=0,nx=0,zy=0,ny=0,f=0,no=0`

**兩個輸出旗標**：
- `zr`（zero）：結果全為 0 時為 1（用兩個 `Or8Way` + `Or` + `Not`，`02/ALU.hdl:97-104`）。
- `ng`（negative）：結果為負時為 1（直接取 `out[15]` 符號位，`02/ALU.hdl:91`）。

**一句話**：ALU 就是「用 6 個開關，把 x、y 先歸零/取補數，再選擇相加或 AND，最後可再取補數」——加、減、比較、邏輯全從這裡出來。

---

## A-3 時序晶片（專案 3）— 讓電路有記憶

| 晶片 | 介面 | 做什麼 |
|------|------|--------|
| `DFF` | `in → out` | 內建 D 正反器：**時脈邊緣**把 in 鎖進 out，其餘時間保持（1-bit 記憶） |
| `Bit` | `in,load → out` | 1-bit 可控暫存器：`load=1` 下個時刻 `out=in`，否則保持（Mux 回饋 + DFF，`03/a/Bit.hdl`） |
| `Register` | `in[16],load → out[16]` | 16 個 `Bit` 並排，共用 `load`（存一個 16-bit 字） |
| `RAM8` | `in[16],load,address[3] → out[16]` | 8 個 Register：`DMux8Way` 決定寫哪格、`Mux8Way16` 決定讀哪格 |
| `RAM64/512/4K/16K` | `...,address[6/9/12/14] → out` | 同樣模式往上疊：低位址選格子、高位址選 bank |
| `PC` | `in[16],load,inc,reset → out[16]` | 程式計數器：`reset→0` 優先；否則 `load→in`；否則 `inc→out+1`；否則保持 |

**Bit 為什麼能「記住」**：`Mux(舊值, 新值, load)` 的輸出接回 `DFF`，DFF 把值鎖住；`load=0` 時 Mux 選舊值，等於自我保持。

**PC 的優先權（很重要）**：`reset` > `load` > `inc` > 保持；CPU 的跳躍就是設 `load=1, in=A`，平常 `inc=1`。

---

## A-4 機器指令（專案 4、6）— CPU 看得懂的兩種話

Hack 只有兩種 16-bit 指令：

### A-指令：`0 vvvvvvvvvvvvvvv`
- 最高位 `0` 代表 A-指令；後 15 位是數值（0–32767）。
- **做什麼**：把這個數值放進 **A 暫存器**。
- **用途**：`@value` 當常數，或 `@address` 當記憶體位址（之後 `M` 就是指 `RAM[A]`）。

### C-指令：`111 a cccc cc ddd jjj`
| 欄位 | 位元 | 做什麼 |
|------|------|--------|
| `111` | 15–13 | C-指令標頭 |
| `a` | 12 | ALU 第二運算元：`0=A`、`1=M`（`M=RAM[A]`） |
| `cccccc` | 11–6 | ALU 控制（就是 `zx,nx,zy,ny,f,no` 的編碼） |
| `ddd` | 5–3 | 寫回目的地：`A`=100、`D`=010、`M`=001（可組合，如 `AMD`=111） |
| `jjj` | 2–0 | 跳躍條件：`JGT`=001、`JEQ`=010、`JGE`=011、`JLT`=100、`JNE`=101、`JLE`=110、`JMP`=111 |

**例子**：`D=D+A` → `1110 0000 1001 0000`；`0;JMP` → `1110 1010 1000 0111`。

### 符號（給人看的名字）
| 類別 | 例子 | 對應 |
|------|------|------|
| 暫存器 | `R0..R15` | `RAM[0..15]` |
| VM 指標 | `SP,LCL,ARG,THIS,THAT` | `RAM[0..4]` |
| I/O | `SCREEN`, `KBD` | `16384`, `24576` |
| 標籤 | `(LOOP)` | 下一行在 ROM 的位址 |
| 變數 | `@i`, `@sum` | 從 `RAM[16]` 起自動配 |

---

## A-5 CPU 與記憶體（專案 5）— 各部件的角色

| 部件 | 做什麼 |
|------|--------|
| `ROM32K` | 程式記憶體：依 `pc` 輸出當前指令 `instruction`（`05/Computer.hdl:23`） |
| `A` 暫存器 | 存「位址或常數」；它的值同時輸出成 `addressM`（`05/CPU.hdl:64`） |
| `D` 暫存器 | 存「資料/運算的中間值」 |
| `ALU` | 算 `D` 與（`A` 或 `M`）的結果；順便產生 `zr/ng`（`05/CPU.hdl:83`） |
| `PC` | 下一條指令位址；跳躍時 `load=A`，否則 `inc`（`05/CPU.hdl:122`） |
| `writeM` | 這條指令要不要寫記憶體（C-指令且 dest 含 M）（`05/CPU.hdl:96`） |
| `inM` / `outM` | 讀/寫 `Memory[A]` 的資料線 |
| `Memory` | 依位址把 RAM / Screen / Keyboard 分派出去（`05/Memory.hdl:34-59`） |

**一個時脈週期（fetch-decode-execute）**：
1. **Fetch**：`instruction = ROM[pc]`。
2. **Decode**：看 `instruction[15]` 分 A/C 指令、拆 `a/comp/dest/jump`。
3. **Execute**：ALU 依控制位元算結果；決定寫回 A/D/M；決定 `pc` 跳躍或 +1。

**Memory 的位址分派**：用 `address[14]`、`address[13]` 兩層：
- `0x0000–0x3FFF`（0–16383）→ `RAM16K`
- `0x4000–0x5FFF`（16384–24575）→ `Screen`
- `0x6000`（24576）→ `Keyboard`（唯讀）

---

## A-6 組譯器的三個模組（專案 6）— 名字 → 0/1

| 模組 | 做什麼 |
|------|--------|
| `Parser` | 讀 `.asm`；去掉空白與 `//` 註解；判斷是 A / C / L(標籤) 指令；把 `symbol/comp/dest/jump` 拆出來 |
| `Code` | 查表：`comp` → 7 bits（`a`+6 控制位）、`dest` → 3 bits、`jump` → 3 bits |
| `SymbolTable` | `名稱 → 位址` 的字典；先塞入 23 個預定義符號；新變數從 `RAM[16]` 開始配 |

**兩階段（Two-Pass）**：
- **Pass 1**：只找 `(LABEL)`，記下「它在 ROM 的第幾行」，且標籤行**不佔**行號。
- **Pass 2**：逐行翻譯；`@label` 若已在表就用其位址，`@newvar` 才配新位址並寫入表。

**為什麼一定要兩階段**：程式可以「先用標籤、後定義」，Pass 1 就是為了先把所有標籤位址收集齊。

---

## A-7 VM 指令（專案 7、8）— 堆疊機在被翻成什麼

### 1. 算術/邏輯（9 條）
`add, sub, neg, eq, gt, lt, and, or, not`
- 前 7 條：從堆疊 pop 兩個、運算、把結果 push 回堆疊。
- `neg/not`：pop 一個、運算、push 回。
- 翻譯後就是「調整 `SP`、讀 `RAM[SP-1]`、`RAM[SP-2]`，ALU 算完寫回」。

### 2. 記憶體存取（8 個區段）
| 區段 | 位址怎麼算 | 用途 |
|------|------------|------|
| `constant n` | 直接推 n | 常數 |
| `local i` | `RAM[LCL+i]` | 函式的區域變數 |
| `argument i` | `RAM[ARG+i]` | 函式參數 |
| `this i` | `RAM[THIS+i]` | 物件欄位 |
| `that i` | `RAM[THAT+i]` | 另一個指標（常用於陣列） |
| `pointer 0/1` | `THIS` / `THAT` 本身 | 切換 this/that |
| `temp i` | `RAM[5+i]` | 暫存區（5–12） |
| `static i` | 該檔案專屬的 static 區 | 靜態變數 |

`push seg i` = 把 `seg[i]` 的值放上堆疊；`pop seg i` = 把堆疊頂端存進 `seg[i]`。

### 3. 流程控制
`label L` / `goto L` / `if-goto L`
- 翻成組譯的 `(L)`、`0;JMP`、以及「pop 條件；`D;JNE`」。

### 4. 函式
`call f n` / `function f k` / `return`——**最關鍵的一層**，因為它要自己實作呼叫堆疊：
- `call f n` 在 `.asm` 裡展開成（見 `08/FunctionCalls/NestedCall/NestedCall.asm:33-80`）：
  1. 推回傳位址 `f$ret.i`；
  2. 推 caller 的 `LCL/ARG/THIS/THAT`；
  3. `ARG = SP - 5 - n`；`LCL = SP`；
  4. `goto f`。
- `function f k`：在 `f` 開頭把 k 個 local 清成 0。
- `return`：把回傳值放到 `ARG` 指的位置、`SP = ARG+1`、還原 caller 的 `LCL/ARG/THIS/THAT`、跳回回傳位址。
- **bootstrap**：翻譯器在檔頭自動產生 `SP=256; call Sys.init`，所以 `Sys.init` 一定比 `Main.main` 先跑。

**一句話**：VM 翻譯器把「抽象的堆疊 + 函式」硬生生對應到「RAM 上的 `SP/LCL/ARG/THIS/THAT` 指標」，這就是高階語言能呼叫函式的真相。

---

## A-8 編譯器的四個模組（專案 10、11）— Jack → VM

| 模組 | 做什麼 |
|------|--------|
| `JackTokenizer`（詞法） | 把原始碼切成 token：keyword / symbol / identifier / intConst / stringConst；丟掉空白與註解 |
| `Parser`（語法） | 遞迴下降，把 token 串成語法樹（`class → classVarDec → subroutineDec → statements → expression`），輸出 XML |
| `SymbolTable`（符號） | 兩層作用域：class 層（`static`、`field`）與 subroutine 層（`argument`、`local`）；查變數屬於哪個區段、第幾個 |
| `VMWriter` / CodeGen（生成） | 走訪語法樹，把每個結構翻成 VM 指令 |

**語法結構 → VM 的對應**：
| Jack 語法 | 翻成什麼 |
|-----------|----------|
| `let x = e;` | 算 e 放堆疊，再 `pop` 到 x 的位置 |
| `a + b` | `push a; push b; add` |
| `if (c) … else …` | `if-goto` + `goto` + label |
| `while (c) …` | 迴圈開頭 label、條件 `if-goto`、結尾 `goto` 回開頭 |
| `do obj.m(args)` | `push obj; push args; call Class.m n; pop temp 0` |
| `constructor` | `call Memory.alloc 1` + `pop pointer 0`（`11/Square/Square.vm:1-4`） |
| `method` | 隱藏參數 `this`（`pop pointer 0`） |
| `field i` | 存取 `this i` |
| `static i` | 存取 `static i` |

**一句話**：編譯器 = 「詞法切 token → 語法建樹 → 符號表查變數 → 走樹產 VM」。

---

## A-9 作業系統（專案 12）— 每個類別、每個方法在做什麼

### `Math`（補足硬體不會的算術）
| 方法 | 做什麼 |
|------|--------|
| `multiply(x,y)` | 用「移位 + 加法」做乘法（O(n)） |
| `divide(x,y)` | 用「長除法/重複減」做整數除法 |
| `sqrt(x)` | 求平方根整數部分 |
| `max / min / abs` | 取大、取小、取絕對值 |

> 編譯器看到 `*`、`/` 會自動改呼叫 `Math.multiply`、`Math.divide`（`12/Math.jack:20-32`）。

### `Array`
| 方法 | 做什麼 |
|------|--------|
| `new(size)` | 向 `Memory.alloc` 要空間，回傳陣列基底 |
| `dispose()` | 還給 `Memory.deAlloc` |

### `Memory`（RAM 直接存取 + 堆積管理）
| 方法 | 做什麼 |
|------|--------|
| `peek(address)` | 回傳 `RAM[address]` |
| `poke(address,value)` | 寫 `RAM[address]=value` |
| `alloc(size)` | 在 heap 找一塊可用空間，回傳基底位址 |
| `deAlloc(o)` | 回收物件，讓之後可再配置 |

### `String`
| 方法 | 做什麼 |
|------|--------|
| `new(maxLength)` | 配置字串（含最大長度、目前長度、字元陣列） |
| `length()` | 回傳目前長度 |
| `charAt(j)` / `setCharAt(j,c)` | 讀/寫第 j 個字元 |
| `appendChar(c)` / `eraseLastChar()` | 尾端加字 / 刪最後一字 |
| `intValue()` | 把字串轉整數（遇到非數字停） |
| `setInt(val)` | 把整數轉成字串 |
| `newLine()/backSpace()/doubleQuote()` | 回傳 128 / 129 / 34 等特殊字元 |

### `Screen`（記憶體映射繪圖）
| 方法 | 做什麼 |
|------|--------|
| `clearScreen()` | 全部填白（0） |
| `setColor(b)` | 設定之後繪圖的顏色（黑=true、白=false） |
| `drawPixel(x,y)` | 算 `word = 16384 + y*32 + x/16`、`bit = x%16`，改那一位元 |
| `drawLine(x1,y1,x2,y2)` | 兩點連線（Bresenham） |
| `drawRectangle(x1,y1,x2,y2)` | 填滿矩形 |
| `drawCircle(x,y,r)` | 畫圓（掃描/對稱） |

> 螢幕 512 列 × 256 行；每個 word 16 個像素，共 8K words（16384–24575）。

### `Output`（文字）
| 方法 | 做什麼 |
|------|--------|
| `init()` / `initMap()` | 建立字型表（`charMaps`，每字 11×8 點陣） |
| `create(...)` | 定義某個字元的點陣圖 |
| `moveCursor(row,col)` | 移動游標（23 列 × 64 行） |
| `printChar(c)` | 印一個字元 |
| `printString(s)` | 印字串 |
| `printInt(i)` / `println()` | 印整數 / 換行 |

### `Keyboard`
| 方法 | 做什麼 |
|------|--------|
| `keyPressed()` | 讀 `RAM[24576]`：目前按鍵碼，沒按為 0 |
| `readChar()` | 等到按鍵按下又放開，回傳該字元 |
| `readLine(msg)` / `readInt(msg)` | 顯示提示並讀一整行文字 / 整數（含 backspace 處理） |

### `Sys`
| 方法 | 做什麼 |
|------|--------|
| `init()` | 依序呼叫各 OS 類別的 `init`（OS 開機） |
| `halt()` | 停機（進入無限迴圈） |
| `wait(ms)` | 大約等待 ms 毫秒 |
| `error(code)` | 顯示 `ERR<code>` 並停機 |

---

## A-10 工具（`nand2tetris/tools`）— 每支程式在做什麼

| 工具 | 做什麼 |
|------|--------|
| `HardwareSimulator` | 載入 `.hdl` 與 `.tst`，模擬組合/時序電路，跑 `eval`/`tick` 並比對 `.cmp` |
| `CPUEmulator` | 載入 `.hack`，模擬整台 Hack 電腦執行（看 ROM、RAM、暫存器） |
| `VMEmulator` | 載入 `.vm`，模擬 VM 執行（看堆疊、各記憶體區段） |
| `Assembler` | 把 `.asm` 翻譯成 `.hack` |
| `JackCompiler` | 把 `.jack` 編譯成 `.vm`（也能輸出 token/parse 的 XML） |
| `TextComparer` | 逐字比對「你的輸出」與 `.cmp` 是否完全相同 |

**驗證策略**：每一層都有專屬模擬器與 `.cmp`；出錯時先定位「是哪一層」，再回該層看訊號或記憶體，不要跳層猜。
