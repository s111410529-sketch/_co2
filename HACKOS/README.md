# Nand2Tetris Jack Operating System (Chapter 12) 設計與運作原理

## 1. 系統定位與架構概觀

在 *The Elements of Computing Systems*（Nand2Tetris）架構中，第 12 章的作業系統（Jack OS）並非傳統具備多行程排程、檔案系統或硬體保護環（Ring 0 / Ring 3）的通用作業系統，而是一組**以 Jack 語言撰寫的標準執行階段函式庫（Standard Library / Language Runtime）**。

它的核心職責在於彌補高階語言抽象與底層硬體／VM 能力之間的缺口：

- **硬體與 VM 限制**：Hack 硬體 ALU 僅直接支援 16 位元整數的加減與位元邏輯運算，缺乏乘、除與平方根指令；記憶體以 16-bit 字組定址（RAM 區段包含 `heap` 與記憶體映射的 `Screen`、`Keyboard`）；Jack 語言本身也缺少動態記憶體管理、字串處理與字元／圖形輸出內建支援。
- **編譯與執行銜接**：當 Jack 程式呼叫 `Math.multiply(...)`、`Memory.alloc(...)` 或 `Screen.drawLine(...)` 時，Jack 編譯器會產生對應的 VM `call` 指令；OS 各模組在 VM 執行期間提供實際實作，並透過 `Memory.peek` / `Memory.poke` 直接存取硬體記憶體映射位址。

---

## 2. 八大核心模組設計與運作原理

Jack OS 由 **8 個 Jack 類別**組成，各模組可獨立編譯成 `.vm` 並進行單元測試，最後與應用程式（如 Pong 遊戲）共同運作：

### 2.1 `Sys`：系統啟動、延遲與錯誤終止控制
- **啟動流程（`Sys.init`）**：VM 啟動後的第一個進入點。負責依序呼叫各子系統初始化函式（如 `Memory.init()`、`Math.init()`、`Screen.init()`、`Output.init()`、`Keyboard.init()`），隨後呼叫應用程式的 `Main.main()`。
- **時間延遲（`Sys.wait(duration)`）**：在缺乏硬體中斷計時器的 Hack 平台上，通常透過校準後的忙等待（busy-wait）迴圈消耗對應毫秒數的指令週期，達成近似延遲。
- **例外／錯誤處理（`Sys.error(code)`、`Sys.halt()`）**：印出錯誤碼並進入無窮迴圈停止執行，避免程式在非法狀態下繼續改寫記憶體。

### 2.2 `Memory`：位址讀寫與 Heap 動態配置
- **底層記憶體存取（`peek` / `poke`）**：透過指標操作直接讀寫指定 RAM 位址（`RAM[address]`），是存取 Heap、螢幕緩衝區（`16384`–`24575`）與鍵盤暫存器（`24576`）的基礎。
- **Heap 配置與回收（`alloc` / `deAlloc`）**：管理 Heap 區段（一般為位址 `2048` 至 `16383`）。常見設計是以**空閒串列（Free List）**維護可用記憶體區塊（紀錄區塊大小與下一個空閒區塊指標）：
  - `alloc(size)`：搜尋滿足 `size` 的空閒區塊（如 First-Fit 或 Best-Fit），切分所需空間並回傳可用起始位址（通常略過標頭欄位）。
  - `deAlloc(object)`：將釋放的物件區塊歸還至空閒串列，進階實作會合併相鄰的空閒區塊以減少外部碎裂（External Fragmentation）。

### 2.3 `Array`：陣列物件封裝
- 陣列在 Jack 語言中屬於物件參考。`Array.new(size)` 內部委派 `Memory.alloc(size)` 配置連續空間並回傳參考位址；`arr.dispose()` 則委派 `Memory.deAlloc(this)` 回收空間。

### 2.4 `Math`：16 位元算術演算法
Hack ALU 不直接支援乘法、除法與開根號，因此 `Math` 模組以位元運算與迴圈／遞迴建構：
- **初始化（`Math.init`）**：建立 16 個元素的位元遮罩陣列（`powersOfTwo[0..15]`，分別代表 $2^0$ 到 $2^{15}$），方便快速測試 16 位元整數的特定 bit。
- **乘法（`Math.multiply(x, y)`）**：採用**移位相加演算法（Shift-and-Add）**。掃描 `y` 的每一個 bit（共 16 次）：若第 $j$ 個 bit 為 `1`，便將 `shiftedX`（即 $x \times 2^j$）累加至結果，同時左移更新 `shiftedX`。時間複雜度與位元數成正比（$O(n)$），而非與數值大小成正比。
- **除法（`Math.divide(x, y)`）**：利用倍增除數的遞迴／迭代策略（每次將除數倍增，若超過被除數則停止並組合商數），最後依 `x` 與 `y` 的正負號調整結果符號。
- **平方根（`Math.sqrt(x)`）**：針對非負整數 $x$，從最高有效位元的一半開始由高到低逐位猜測：令候選值為 $y + 2^j$，若 $(y + 2^j)^2 \le x$（需注意 16-bit 溢位防護），則保留該位元，最終求得 $\lfloor \sqrt{x} \rfloor$。
- **其他工具**：`abs`、`min`、`max`。

### 2.5 `String`：字元序列與數值字串轉換
- **內部表示**：以字元陣列儲存字元、記錄目前長度 `length` 與容量上限 `maxLength`。
- **操作與轉換**：提供字元讀寫（`charAt`、`setCharAt`）、增刪尾端字元（`appendChar`、`eraseLastChar`）、整數與字串互轉（`intValue`、`setInt`），以及換行、退格、雙引號等特殊字元常數。

### 2.6 `Output`：文字游標與點陣字型繪製
- **字型點陣表**：內建每個 ASCII 字元的點陣圖形定義（例如寬度與高度固定的像素樣板）。
- **游標與排版**：維護文字游標列與欄位置（`moveCursor`、`printChar`、`printString`、`printInt`、`println`、`backSpace`），將字元對應的點陣資料轉換為螢幕像素呼叫 `Screen.drawPixel` 繪出，並在行尾或換行時自動推進游標。

### 2.7 `Screen`：記憶體映射像素與幾何圖形繪製
- **記憶體映射（Memory-Mapped I/O）**：Hack 螢幕為 `256` 列 × `512` 欄的黑白點陣，對應 RAM 位址 `16384`（`0x4000`）至 `24575`（`0x5FFF`），每個 16-bit 字組控制同一列連續 16 個像素（`1` 為黑、`0` 為白）。
- **繪圖原語**：
  - `drawPixel(x, y)`：計算目標字組位址 `16384 + 32 * y + (x / 16)` 與位元偏移 `x % 16`，透過位元遮罩設定或清除該 bit，避免影響相鄰像素。
  - `drawLine(x1, y1, x2, y2)`：使用 **Bresenham 直線演算法**以整數加減運算決定步進方向，避免浮點運算。
  - `drawRectangle` / `drawCircle`：矩形可最佳化為整字組填滿搭配左右邊界遮罩；圓形則運用對稱性或中點圓演算法繪製。

### 2.8 `Keyboard`：鍵盤暫存器輪詢與輸入讀取
- **硬體映射**：透過 `Memory.peek(24576)` 讀取鍵盤記憶體映射位址。無按鍵時回傳 `0`，有按鍵時回傳對應的字元碼或特殊鍵碼（如 Enter、Backspace）。
- **互動輸入函式**：
  - `keyPressed()`：即時回傳目前按下的鍵碼。
  - `readChar()`：等待按鍵按下並放開後回傳字元碼。
  - `readLine(message)` / `readInt(message)`：顯示提示訊息並持續讀取字元，支援 `Backspace` 退格編輯與 `Enter` 結束輸入，最後回傳組成的 `String` 或解析後的整數。

---

## 3. 驗證與測試方式

1. **單一模組測試**：將目標 `Xxx.jack` 與官方測試目錄中的 `Main.jack` 及測試腳本放在同一資料夾，使用 Jack 編譯器編譯出 `.vm` 檔案，再於 VM Emulator 中執行並比對輸出（如 `MemoryTest`）或互動驗證（如 `Keyboard`、`Sys.wait`）。
2. **整合成效測試**：將所有完成的 OS `.jack` 檔案放入 `projects/11/Pong`（或對應應用程式目錄），重新編譯並在 VM Emulator 執行 Pong，驗證記憶體配置、算術、畫面更新與鍵盤控制的整體協作是否正常。
