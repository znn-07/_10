# nand2tetris 作業系統（Hack OS）設計與運作原理

本文件說明 nand2tetris 專案 12「作業系統」的設計與運作原理。內容對應本目錄下的八個 Jack 類別：`Math`、`Array`、`Memory`、`String`、`Screen`、`Output`、`Keyboard`、`Sys`，並說明它們如何在上層 Jack 應用與下層 Hack 硬體之間，提供算術、記憶體、字串、圖形、文字與輸入輸出等服務。

> 專案現況：本目錄中的 `.jack` 檔目前是官方提供的類別與方法骨架（方法內容多為空白），本文件描述的是這些類別「應該如何設計、如何運作」的完整原理，可作為實作與驗收的依據。

---

## 1. 作業系統在整台電腦中的位置

Hack 電腦的軟體堆疊可分為四層：

```
+--------------------------------------------------+
| Jack 應用程式（Main、Pong、Seven、...）           |
+--------------------------------------------------+
| Jack 作業系統（本專案：Math/Array/Memory/...）    |  <- 以 Jack 撰寫
+--------------------------------------------------+
| VM 程式碼  <-- VM 翻譯器 <-- Jack 編譯器          |
+--------------------------------------------------+
| Hack 硬體（CPU、RAM、Screen、Keyboard）           |
+--------------------------------------------------+
```

幾個關鍵觀念：

- **作業系統本身也是 Jack 程式。** 它先被 Jack 編譯器編譯成 VM 程式碼，再由 VM 翻譯器翻譯成 Hack 組合語言，最後在 Hack 平台上執行。它不是核心模式（kernel mode）程式，也沒有任何硬體特權指令。
- **OS 靠「約定」取得硬體能力。** Hack 平台以記憶體映射（memory-mapped I/O）方式提供螢幕與鍵盤，OS 只要讀寫特定記憶體位址，就等於操作硬體。
- **OS 是應用程式與硬體之間的抽象層。** 應用程式不需要知道螢幕位元如何排列、鍵盤碼放在哪裡，只要呼叫 `Screen`、`Keyboard`、`Output`、`Math` 等類別即可。

---

## 2. Hack 平台的記憶體映射

Hack 是 16 位元機器，每個字（word）為 16 bits，採二補數（two's complement）表示有號整數，可表示的範圍是 `-32768 ~ 32767`。整體位址空間為 15 位元（0 ~ 32767），其中只有前 24577 個位址有實際用途：

| 位址（十進位） | 位址（十六進位） | 大小（word） | 用途 |
|---|---|---|---|
| 0 ~ 4 | 0x0000 ~ 0x0004 | 5 | VM 暫存器：SP、LCL、ARG、THIS、THAT |
| 5 ~ 12 | 0x0005 ~ 0x000C | 8 | VM 的 temp 區段 |
| 13 ~ 15 | 0x000D ~ 0x000F | 3 | 一般暫存 R13 ~ R15 |
| 16 ~ 255 | 0x0010 ~ 0x00FF | 240 | static 變數區段 |
| 256 ~ 2047 | 0x0100 ~ 0x07FF | 1792 | VM 呼叫堆疊（stack） |
| 2048 ~ 16383 | 0x0800 ~ 0x3FFF | 14336 | **堆積（heap）**，由 `Memory` 管理 |
| 16384 ~ 24575 | 0x4000 ~ 0x5FFF | 8192 | **螢幕記憶體**（memory-mapped） |
| 24576 | 0x6000 | 1 | **鍵盤記憶體**（memory-mapped） |
| 24577 ~ 32767 | 0x6001 ~ 0x7FFF | 8191 | 未使用 |

其中與 OS 直接相關的三塊區域是：

1. **Heap（2048 ~ 16383）**：`Memory.alloc` / `Memory.deAlloc` 管理的動態記憶體，所有 `Array`、`String` 物件都配置在這裡。
2. **Screen（16384 ~ 24575）**：8K 個 word，對應 512 × 256 像素的黑白螢幕。
3. **Keyboard（24576）**：讀取後得到「目前按下的按鍵碼」，沒按鍵時為 0。

---

## 3. 開機與初始化流程

VM 翻譯器會在程式最前面產生一段 bootstrap 程式碼，設定堆疊指標 `SP = 256`，然後呼叫 `Sys.init`。因此 OS 一定比使用者程式 `Main.main` 先啟動。

`Sys.init` 的職責是依相依順序初始化各子系統，最後才進入應用程式：

```
Sys.init()
  ├─ Memory.init()     // 初始化堆積與可用空間串列
  ├─ Math.init()       // 建立 powersOfTwo 表（2^0, 2^1, ...）
  ├─ Screen.init()     // 設定螢幕初始狀態（白色）
  ├─ Output.init()     // 建立字型點陣表、游標歸零
  ├─ Keyboard.init()   // 初始化鍵盤（通常無需特別動作）
  ├─ Main.main()       // 執行使用者程式
  └─ Sys.halt()        // 程式結束，進入無窮迴圈
```

初始化順序很重要，因為後面的模組會使用前面的模組：

- `Array` 依賴 `Memory`。
- `Math` 使用 `Array` 建立 `powersOfTwo`。
- `Output` 依賴 `Screen`、`Array`、`String`。
- `Keyboard` 依賴 `Output`、`String`。
- `Sys` 負責串起全部。

---

## 4. 類別總覽

| 類別 | 主要職責 | 依賴 |
|---|---|---|
| `Math` | 整數乘、除、平方根、絕對值、最大/最小值 | `Array`、`Sys` |
| `Array` | 動態陣列的建立與釋放 | `Memory`、`Sys` |
| `Memory` | RAM 讀寫（peek/poke）、堆積配置與回收 | `Sys` |
| `String` | 字串物件：長度、字元存取、整數轉換 | `Array`、`Memory`、`Math` |
| `Screen` | 像素、線、矩形、圓形的低階繪圖 | `Math`、`Sys` |
| `Output` | 以固定字型在螢幕上輸出文字與數字 | `Screen`、`Array`、`String`、`Math` |
| `Keyboard` | 按鍵偵測、讀字元、讀一行、讀整數 | `Memory`、`Output`、`String` |
| `Sys` | 開機初始化、停止、延遲、錯誤處理 | 全部 |

---

## 5. 各模組的設計與運作原理

### 5.1 Math：以位元運算實作乘除

Hack CPU 的 ALU 只提供加法、減法、位元 AND/OR/NOT 等運算，**沒有乘法與除法指令**。Jack 編譯器遇到 `x * y`、`x / y` 時，會自動改為呼叫 `Math.multiply`、`Math.divide`。因此 OS 必須用加減與位元運算自行實作乘除。

`Math` 有兩個 static 欄位：

- `n = 16`：整數位元數。
- `powersOfTwo`：長度 16 的陣列，存放 `2^0, 2^1, ..., 2^15`。在 16 位元二補數中 `2^15` 會溢位成 `-32768`，但它的位元模式仍是「只有 bit 15 為 1」，可用於位元測試。

#### 乘法：移位相加（shift-and-add）

```text
sum = 0
shiftedX = x
for j = 0 to 15:
    if (y & 2^j) != 0:
        sum = sum + shiftedX
    shiftedX = shiftedX + shiftedX   // 等同左移一位
return sum
```

- 逐一檢查 `y` 的每個位元，若為 1 就把 `x` 的左移版本累加起來。
- 加法在 16 位元下自然取模 `2^16`，因此對負數（二補數）也正確。
- 時間複雜度 O(n)，n = 16。

#### 除法：逐步長除法（restoring division）

```text
if y == 0: Sys.error(除法錯誤)
absX = |x|, absY = |y|
quotient = 0, remainder = 0
for j = 15 downto 0:
    remainder = remainder * 2 + (absX 的第 j 個位元)
    if remainder >= absY:
        remainder = remainder - absY
        quotient = quotient + 2^j
// 依 x、y 的正負號調整商，結果向零截斷
return sign(x) * sign(y) * quotient
```

- 由高位到低位逐位決定商，是國小直式除法的二進位版本。
- 先取絕對值運算，最後再補上正負號，可簡化邏輯。
- 除以 0 必須透過 `Sys.error` 報錯並停止。

#### 平方根：逐位數位法（digit-by-digit）

```text
root = 0
remainder = 0
for i = 7 downto 0:                 // 16 bits 每次取 2 bits，共 8 次
    remainder = remainder * 4 + x 的第 (2i, 2i+1) 兩個位元
    root = root * 2
    trial = root * 2 + 1
    if remainder >= trial:
        remainder = remainder - trial
        root = root + 1
return root
```

- 每次處理被開方數的兩個位元，逐步求出平方根的每一個位元。
- 全程只用到加、減、乘 2/4（可用 `powersOfTwo` 或加法表示），不需要真的做平方，因而避免 `r^2` 溢位。
- 平方根結果最大為 `floor(sqrt(32767)) = 181`。

#### 其他函式

- `abs(x)`：`x < 0` 時回傳 `-x`，否則回傳 `x`。注意 `abs(-32768)` 會溢位（數學上無法以 16 位元有號數表示）。
- `max(a,b)` / `min(a,b)`：以比較結果選值。
- `init()`：初始化 `n` 與 `powersOfTwo`。

### 5.2 Array：堆積上的連續區塊

Jack 的陣列在執行期只是「一塊連續的 RAM」。`Array` 類別本身非常薄：

- `Array.new(size)`：
  - 若 `size < 0` 報錯。
  - 呼叫 `Memory.alloc(size)` 取得 `size` 個 word 的區塊，回傳其起始位址。
  - 回傳值被視為 `Array` 參考；之後 `a[i]` 由 Jack 編譯器翻成「基底位址 + i」的記憶體存取。
- `dispose()`：
  - 呼叫 `Memory.deAlloc(this)` 把整塊空間還給堆積。
  - Jack 沒有垃圾回收，物件用完必須手動 `dispose`，否則會記憶體洩漏。

值得注意：`Array` 物件本身不儲存長度，長度資訊由配置器（`Memory`）的區塊標頭保存；這也是 `deAlloc` 能知道要回收多少空間的原因。

### 5.3 Memory：直接記憶體存取與堆積管理

`Memory` 同時提供兩種服務：低階 RAM 存取，以及動態記憶體配置。

#### peek / poke：把整數當成位址

Jack 語言沒有直接的指標語法，但陣列索引 `a[i]` 在 VM 層就是「讀寫位址 `a + i`」。因此可以把整數位址「轉型」成 `Array` 參考：

```jack
function int peek(int address) {
    var Array a;
    let a = address;      // 整數位址 -> 陣列參考
    return a[0];          // 讀取 RAM[address]
}

function void poke(int address, int value) {
    var Array a;
    let a = address;
    let a[0] = value;     // 寫入 RAM[address]
    return;
}
```

這是 OS 能控制記憶體映射 I/O（螢幕、鍵盤）的基礎技巧。

#### alloc / deAlloc：堆積配置器

Heap 範圍是 `2048 ~ 16383`，共 14336 個 word。典型設計採用**空閒串列（free list）+ 區塊標頭（block header）**：

- 每個區塊開頭保留兩個 metadata word：
  - `size`：此區塊的總長度（含標頭）。
  - `next`：空閒時指向下一個空閒區塊；配置後此欄可挪作他用或保留。
- `init()`：把整個 heap 初始化成「一個很大的空閒區塊」，並讓 free list 指向它。
- `alloc(size)`：
  1. 從 free list 第一個區塊開始找，找到 `size` 足夠大的區塊（first-fit）。
  2. 若區塊遠大於需求，就**分割（split）**：前面給使用者，後面留下繼續當空閒區塊。
  3. 從 free list 移除（或縮短）該區塊，回傳「標頭之後」的位址給使用者。
  4. 若找不到足夠空間，呼叫 `Sys.error`（記憶體不足）。
- `deAlloc(o)`：
  1. 由物件位址反推標頭，得知區塊大小。
  2. 依位址順序把區塊插回 free list。
  3. **合併（coalesce）**相鄰的空閒區塊，避免堆積碎裂（fragmentation）。

設計取捨：

- first-fit 實作簡單，但可能留下許多小碎片；合併可大幅改善。
- 配置/回收為 O(k)，k 為空閒區塊數；最壞情況需掃描整個 free list。
- 由於配置器會保留標頭，`MemoryDiag` 測試會檢查配置位址是否落在 heap 內、區塊是否重疊、釋放後能否重複使用。

### 5.4 String：字串物件

`String` 是物件，典型欄位為：

```jack
field int maxLength;   // 最大容量
field int length;      // 目前長度
field Array chars;     // 存放字元的陣列（長度 maxLength）
```

- `new(maxLength)`：
  - 建構子由編譯器自動 `Memory.alloc` 出物件本身（三個欄位）。
  - 若 `maxLength < 0` 報錯；`maxLength = 0` 是合法的（允許空字串）。
  - 以 `Array.new(maxLength)` 配置字元區，`length = 0`。
- `dispose()`：先 `chars.dispose()`，再釋放字串物件本身。
- `length()`：回傳 `length`。
- `charAt(j)`：檢查 `0 <= j < length`，否則報錯；回傳 `chars[j]`。
- `setCharAt(j, c)`：邊界檢查後寫入。
- `appendChar(c)`：若已滿（`length = maxLength`）報錯；寫入 `chars[length]` 後 `length++`，回傳自己。
- `eraseLastChar()`：若已空報錯；否則 `length--`。
- `intValue()`：
  - 從第一個字元開始，先處理可選的負號 `-`。
  - 逐一讀取數字字元，累積 `value = value * 10 + (c - 48)`。
  - 遇到非數字字元即停止（符合規格「until a non-digit character is detected」）。
- `setInt(val)`：
  - 處理 0、負數與正數。
  - 以反覆除法（`Math.divide`）與餘數取出十進位每一位，再反序寫入字串。
- `newLine()`、`backSpace()`、`doubleQuote()`：分別回傳 128、129、34。

字串的關鍵在於「容量 + 長度 + 字元陣列」的分離，使得 append/erase 只需調整 `length`，不需要搬移資料。

### 5.5 Screen：以位元操作記憶體映射螢幕

Hack 螢幕解析度為 **512 × 256** 像素，座標原點 `(0,0)` 在左上角，`x` 向右增加（0 ~ 511），`y` 向下增加（0 ~ 255）。整個螢幕佔 8192 個 word：

```
8192 words = 131072 pixels = 512 × 256
每個 word 存放 16 個像素
每一列 512 pixels = 32 words
```

像素 `(x, y)` 對應的記憶體位址與位元：

```
wordAddress = 16384 + y * 32 + (x / 16)
bitIndex    = 15 - (x % 16)      // 最左邊的像素是 MSB
```

顏色約定：

- `setColor(true)`：黑色（位元設為 1）。
- `setColor(false)`：白色（位元清除為 0）。

函式設計：

- `init()`：清空螢幕，預設顏色設為黑色或白色（依實作）。
- `clearScreen()`：把 8192 個 word 全部寫 0。
- `drawPixel(x, y)`：
  - 先檢查座標範圍，越界呼叫 `Sys.error`。
  - 依上式算出 word 位址與遮罩，用 OR（黑）或 AND NOT（白）更新該位元。
- `drawLine(x1, y1, x2, y2)`：
  - 檢查兩端點皆在範圍內。
  - 使用 Bresenham 直線演算法：依 `|dx|`、`|dy|` 決定以 x 或 y 為主軸，逐格推進並以整數誤差累加決定另一軸是否進位。
  - 全程整數運算，不需要浮點數或除法。
- `drawRectangle(x1, y1, x2, y2)`：
  - 檢查座標並確保 `x1 <= x2`、`y1 <= y2`（或自動交換）。
  - 對每一列，把 `x1 ~ x2` 的像素填滿。較有效率的做法是以「word 為單位」整段設定/清除，只處理頭尾不完整的 word。
- `drawCircle(x, y, r)`：
  - 規格限制 `r <= 181`。原因是 `r^2` 必須能以 16 位元有號整數表示：`181^2 = 32761 <= 32767`，可避免溢位。
  - 使用中點圓法或對稱法：對每個 `dy`（-r ~ r）計算水平半寬 `dx = floor(sqrt(r^2 - dy^2))`（可呼叫 `Math.sqrt`），再畫出 `(x-dx, y+dy)` 到 `(x+dx, y+dy)` 的水平線，即為實心圓。
  - 利用八方位對稱可減少計算量。

### 5.6 Output：固定字型文字輸出

`Output` 在像素層之上提供「字元格子」抽象：

- 每個字元框為 **8 像素寬 × 11 像素高**（含字元間距與行距）。
- 螢幕可容納 **64 欄 × 23 列**：
  - `64 × 8 = 512` 像素寬。
  - `23 × 11 = 253` 像素高（<= 256）。
- 游標（cursor）記錄目前要輸出到哪一格 `(row, col)`。

字型點陣：

- `static Array charMaps`：長度 127 的陣列，索引即 ASCII 碼。
- 每個元素是一個長度 11 的 `Array`，代表該字元 11 列、每列 8 bits 的點陣。
- `initMap()` 以 `Output.create(index, a, b, ..., k)` 一列一列建立所有可列印字元（ASCII 32 ~ 126）。
- 索引 0 存放「黑色方塊」，用於顯示不可列印或非法字元；`getMap(c)` 在 `c < 32` 或 `c > 126` 時回傳此黑方塊。

主要函式：

- `init()`：呼叫 `initMap()`，游標歸零。
- `moveCursor(i, j)`：把游標移到第 `i` 列第 `j` 欄，並清除該格（以空白字元覆蓋）。
- `printChar(c)`：
  - 取得 `c` 的 11 × 8 點陣。
  - 對每一列、每一行，依點陣位元用 `Screen.setColor` + `Screen.drawPixel` 畫出前景/背景（黑的畫黑、白的畫白），確保覆蓋舊字。
  - 游標前進一格；若超過第 63 欄，換到下一列。
- `printString(s)`：對 `s` 的每個字元呼叫 `printChar`。
- `printInt(i)`：可用 `String.setInt` 把整數轉成字串後 `printString`。
- `println()`：游標移到下一列開頭；若超過第 22 列，通常回到第 0 列（Hack OS 不做畫面捲動）。
- `backSpace()`：游標左移一格（必要時退到上一列第 63 欄），並清除該格。

### 5.7 Keyboard：輪詢式輸入

Hack 沒有中斷（interrupt），OS 只能「輪詢（polling）」鍵盤記憶體：

- `Memory.peek(24576)` 回傳目前按下的鍵；沒按鍵時為 0。
- 一般 ASCII 字元直接回傳其 ASCII 碼。
- 特殊鍵使用 128 以上的碼：

| 按鍵 | 碼 | 按鍵 | 碼 |
|---|---|---|---|
| new line | 128 | home | 134 |
| backspace | 129 | end | 135 |
| left arrow | 130 | page up | 136 |
| up arrow | 131 | page down | 137 |
| right arrow | 132 | insert | 138 |
| down arrow | 133 | delete | 139 |
| | | ESC | 140 |
| | | F1 ~ F12 | 141 ~ 152 |

主要函式：

- `keyPressed()`：直接回傳 `Memory.peek(24576)`。
- `readChar()`：
  1. 等待按鍵按下（值由 0 變非 0）。
  2. 記下鍵值。
  3. 等待按鍵放開（值變回 0），避免長按連續觸發。
  4. 把字元回顯（echo）到螢幕，回傳該字元。
- `readLine(message)`：
  1. 先 `Output.printString(message)`。
  2. 反覆 `readChar()`，把字元 `appendChar` 到一個工作字串。
  3. 遇到 new line（128）結束；遇到 backspace（129）則 `eraseLastChar` 並在螢幕上倒退清除。
  4. 回傳組好的 `String`。
- `readInt(message)`：以 `readLine` 讀入字串，再呼叫 `String.intValue()` 轉成整數。

因為是輪詢，程式必須主動在迴圈中等待按鍵，期間 CPU 會忙碌等待（busy-wait）。

### 5.8 Sys：開機、停止、延遲與錯誤

- `init()`：依序初始化各子系統，呼叫 `Main.main()`，最後 `Sys.halt()`。
- `halt()`：進入無窮迴圈，停止程式執行。
- `wait(duration)`：
  - Hack 沒有計時器中斷，只能用校準過的巢狀迴圈做忙碌等待。
  - 迴圈次數需依 CPU 執行速度調整，因此是「大約 duration 毫秒」，並非精確計時。
  - `duration` 為負數時通常視為錯誤。
- `error(errorCode)`：
  - 在螢幕輸出 `ERR<errorCode>`，例如 `ERR6`，然後停止。
  - `ERR6` 常見於堆積記憶體不足或配置失敗（`MemoryDiag` 測試即以此回報）。
  - 其他常見錯誤情境包括：除以零、陣列大小為負、螢幕座標越界、字串索引越界、字串已滿/已空、等待時間為負等。

---

## 6. 關鍵設計手法整理

1. **指標即陣列**：把整數位址指定給 `Array` 變數，再用 `a[0]` 存取該位址，實現 `peek`/`poke` 與記憶體映射 I/O。
2. **位元層級繪圖**：螢幕每個 word 裝 16 個像素，利用遮罩（mask）與位元 OR/AND 一次更新一個像素，必要時以 word 為單位加速矩形填色。
3. **點陣字型**：把每個字元存成 11 個 8-bit 列，透過查表快速繪製；非法字元以黑方塊代替。
4. **無乘除指令的算術**：以移位相加實作乘法、以長除法實作除法、以逐位法實作平方根，全部在 O(n) 時間內完成（n = 16）。
5. **手動記憶體管理**：沒有垃圾回收，`Array`/`String` 必須明確 `dispose`；配置器以 free list + 標頭 + 合併來降低碎片。
6. **輪詢式 I/O**：沒有中斷與 DMA；鍵盤靠反覆讀取記憶體，等待按鍵按下與放開。
7. **以約定取代特權**：OS 與硬體之間只有記憶體映射約定，沒有保護環（protection ring）、沒有系統呼叫（system call）機制。

---

## 7. OS 與 Jack 編譯器之間的約定

OS 能運作，靠的是編譯器與 VM 的一組約定：

| Jack 語法 | 編譯器產生的行為 |
|---|---|
| `x * y` | 呼叫 `Math.multiply(x, y)` |
| `x / y` | 呼叫 `Math.divide(x, y)` |
| `Array.new(n)` | 呼叫 `Memory.alloc(n)`（透過 `Array` 建構子） |
| `a[i]` | 以 `a + i` 計算位址後存取記憶體 |
| `"abc"` 字串常值 | `String.new` + 多次 `appendChar` |
| 建構子 `constructor` | 自動 `Memory.alloc` 物件欄位所需空間，並回傳 `this` |
| 方法 `method` | 呼叫時把 `this` 當第 0 個參數傳入 |
| `dispose()` | 需自行呼叫 `Memory.deAlloc`，語言不自動回收 |
| `static` 欄位 | 配置在 RAM[16..255] 的 static 區段 |
| `field` 欄位 | 配置在物件內部（由建構子配置） |
| `var` 區域變數 | 配置在 VM 堆疊上 |

因此 OS 不只是「函式庫」，它也補足了硬體與語言缺少的能力（乘除、記憶體管理、I/O）。

---

## 8. 測試與驗證

本目錄包含八組測試程式，對應八個 OS 類別。多數 `.tst` 腳本會載入程式、執行約一百萬個 VM 步驟，然後把結果寫到 `RAM[8000]` 之後並與 `.cmp` 比對：

| 測試 | 驗證重點 |
|---|---|
| `ArrayTest` | `Array.new` 配置、索引存取、`dispose` 後空間可重用 |
| `MathTest` | 乘、除（含負數）、平方根、min/max/abs |
| `MemoryTest` | `peek`/`poke`、多次 `alloc` 不重疊、`deAlloc` 後可再配置 |
| `MemoryDiag` | 區塊落在 heap 內、不重疊、釋放後可重用；結果寫到 `RAM[17000]` 之後（位於螢幕記憶體，因此測試結束會看到一些像素），堆積不足會得到 `ERR6` |
| `StringTest` | `new`、`appendChar`、`setInt`、`intValue`、`length`、`charAt`、`setCharAt`、`eraseLastChar`、特殊字元碼 |
| `ScreenTest` | 線、矩形、圓形與顏色切換（比對畫面） |
| `OutputTest` | 整個字元集、`moveCursor`、`println`、`printInt`、`backSpace`（比對畫面） |
| `KeyboardTest` | `keyPressed`、`readChar`、`readLine`（含 backspace）、`readInt`（互動測試） |
| `SysTest` | `Sys.wait` 的延遲行為（互動測試） |

使用官方 nand2tetris 工具時，典型流程為：

1. 以 **JackCompiler** 把 OS 的 `.jack` 與測試的 `Main.jack` 一起編譯成 `.vm`。
2. 以 **VMEmulator** 載入 `.tst` 執行，或用 **CPUEmulator** 載入翻譯後的機器碼。
3. `.tst` 會產生 `.out`，與 `.cmp` 比對；圖形與鍵盤測試則比對截圖或人工操作確認。

`MemoryTest/README.txt` 也提示了常見錯誤對應的數值，例如 `RAM[8003] = 123` 代表 `b = a`（配置器回傳了重複位址）、`RAM[8005] = 11` 代表新的 `b` 與 `c` 重疊等，可用來診斷配置器錯誤。

---

## 9. 檔案結構

```
12/
├── Array.jack        # 動態陣列
├── Math.jack         # 整數乘、除、平方根等
├── Memory.jack       # peek/poke 與堆積配置器
├── String.jack       # 字串物件
├── Screen.jack       # 低階像素繪圖
├── Output.jack       # 字型與文字輸出（含字型點陣表）
├── Keyboard.jack     # 鍵盤輸入
├── Sys.jack          # 開機、停止、等待、錯誤
├── ArrayTest/        # 陣列測試
├── MathTest/         # 數學測試
├── MemoryTest/       # 記憶體測試（含 MemoryDiag 診斷）
├── StringTest/       # 字串測試
├── ScreenTest/       # 繪圖測試
├── OutputTest/       # 文字輸出測試
├── KeyboardTest/     # 鍵盤互動測試
└── SysTest/          # 等待功能測試
```

---

## 10. 設計限制與取捨

- **16 位元有號整數**：數值範圍僅 `-32768 ~ 32767`，乘法、平方、加法都可能溢位；平方根半徑上限 181 正是為了避免 `r^2` 溢位。
- **乘除較慢**：以 O(n) 的軟體演算法實作，相較硬體指令昂貴；`Math` 註解也明確說明所有函式皆為 O(n)。
- **無垃圾回收**：物件生命週期由程式設計師負責，忘記 `dispose` 會造成洩漏，重複 `dispose` 會破壞 free list。
- **first-fit 可能碎片化**：需靠 `deAlloc` 的相鄰合併來維持可用大區塊；否則可能明明總空間足夠卻配置失敗（`ERR6`）。
- **無中斷、無多工**：所有 I/O 都是輪詢；`Sys.wait` 是忙碌等待而非精確定時；程式一次只執行一件事。
- **無記憶體保護**：OS 與應用程式在同一特權層級，任何程式都能直接 `poke` 任意位址，沒有隔離或權限檢查。
- **輸出無捲動**：文字畫面固定 23 列，到底部通常回到頂端覆寫，而非捲動。
- **鍵盤無緩衝**：`keyPressed` 只反映「當下」按鍵狀態，連續輸入需由 `readChar`/`readLine` 自行處理按下與放開。

---

## 11. 總結

nand2tetris 的作業系統是一套「以軟體補足硬體」的極簡 OS：它用 Jack 寫成、編譯成 VM 程式執行，透過記憶體映射控制螢幕與鍵盤，並以位元運算自行實作乘除與繪圖。它的八個類別分別負責算術、記憶體、陣列、字串、繪圖、文字、輸入與系統啟動，彼此以清楚的相依順序初始化。整體設計展現了作業系統最核心的概念——**抽象化、資源管理與硬體控制**——卻不需要中斷、特權模式或虛擬記憶體，是理解作業系統原理的極佳起點。
