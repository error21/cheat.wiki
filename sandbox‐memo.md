
A と B の2入力で出せる16通りのブール関数を、NAND（↑）だけで実装する等価式まとめるね。順序は真理値ベクトルを f(00),f(01),f(10),f(11)f(00), f(01), f(10), f(11)f(00),f(01),f(10),f(11) の2進列で並べてる。最小ゲート数の目安も付けとく（NAND素子数、自己NANDによるNOTも1個としてカウント）。

**基本変換（定義）**

- ¬A = A↑A（NOT）
    
- ¬B = B↑B
    
- A∧B = (A↑B)↑(A↑B)
    
- A∨B = (A↑A)↑(B↑B)
    
- XOR = ((A↑B)↑(A↑A))↑((A↑B)↑(B↑B))
    
- XNOR = (XOR)↑(XOR)
    

| 真理値ベクトル | 関数名       | NANDだけの式                        | 目安ゲート数 |
| ------- | --------- | ------------------------------- | ------ |
| 0000    | 0（常に偽）    | ((A↑(A↑A))↑(A↑(A↑A))) ※A∧¬AのAND | 3      |
| 0001    | AND       | (A↑B)↑(A↑B)                     | 2      |
| 0010    | A∧¬B      | (A↑(B↑B))↑(A↑(B↑B))             | 3      |
| 0011    | A         | (A↑A)↑(A↑A)                     | 2      |
| 0100    | ¬A∧B      | ((A↑A)↑B)↑((A↑A)↑B)             | 3      |
| 0101    | B         | (B↑B)↑(B↑B)                     | 2      |
| 0110    | XOR       | ((A↑B)↑(A↑A))↑((A↑B)↑(B↑B))     | 5      |
| 0111    | OR        | (A↑A)↑(B↑B)                     | 3      |
| 1000    | NOR       | ((A↑A)↑(B↑B))↑((A↑A)↑(B↑B))     | 4      |
| 1001    | XNOR      | (XOR)↑(XOR)                     | 6      |
| 1010    | ¬B        | B↑B                             | 1      |
| 1011    | B→A（¬B∨A） | B↑(A↑A)                         | 2      |
| 1100    | ¬A        | A↑A                             | 1      |
| 1101    | A→B（¬A∨B） | A↑(B↑B)                         | 2      |
| 1110    | NAND      | A↑B                             | 1      |
| 1111    | 1（常に真）    | A↑(A↑A) ※A NAND ¬A              | 2      |

必要なら、この式をそのままゲート図に落とし込むための最小ブロックも置いとくわ：

- **インバータ**（NOT X）：X→NAND→両入力にX
    
- **2入力AND**：NAND→出力を自己NANDでバッファ
    
- **2入力OR**：両入力をそれぞれインバータ→NAND
    
- **XOR**：上表の式をそのまま展開（5素子）
    
- **定数0**：Aと¬AをAND（上表の式）
    
- **定数1**：Aと¬AをNAND


---
## AND
```mermaid
flowchart LR
%% 入力
A["入力 A"] -->|A| N1
B["入力 B"] -->|B| N1

%% 第1段：A↑B
subgraph NAND1["NAND1（A↑B）"]
  N1["N1 = A↑B"]
end

%% 第2段：(A↑B)↑(A↑B)
N1 --> N2
N1 --> N2
subgraph NAND2["NAND2（(A↑B)↑(A↑B)＝AND出力）"]
  N2["A∧B"]
end

%% 出力
N2 --> OUT["出力：AND(A,B)"]
```

## OR
```mermaid
flowchart LR
%% 入力
A["入力 A"] -->|A| N1
A2["入力 A"] -->|A| N1
B["入力 B"] -->|B| N2
B2["入力 B"] -->|B| N2

%% 第1段：A の否定
subgraph NAND1["NAND1（A↑A＝¬A）"]
  N1["¬A"]
end

%% 第2段：B の否定
subgraph NAND2["NAND2（B↑B＝¬B）"]
  N2["¬B"]
end

%% 第3段：(¬A↑¬B)
N1 --> N3
N2 --> N3
subgraph NAND3["NAND3（(A↑A)↑(B↑B)＝OR出力）"]
  N3["A∨B"]
end

%% 出力
N3 --> OUT["出力：OR(A,B)"]
```


## NOR 

```mermaid

flowchart LR

subgraph NAND1["NAND1（A↑A）"]
  A1["入力A"] -->|A| N1["A"]
  A2["入力A"] -->|A| N1
end

subgraph NAND2["NAND2（B↑B）"]
  B1["入力B"] -->|B| N2["B"]
  B2["入力B"] -->|B| N2
end

subgraph NAND3["NAND3（nA↑nB）"]
  N1 --> N3["(A↑A)↑(B↑B)"]
  N2 --> N3
end

subgraph NAND4["NAND4（NOR出力）"]
  N3 --> N4["((A↑A)↑(B↑B))↑((A↑A)↑(B↑B))"]
  N3 --> N4
end

N4 --> OUT["出力：NOR(A,B)"]
```


## XOR


```mermaid
flowchart LR

%% 入力
A["入力 A"] -->|A| N1
B["入力 B"] -->|B| N1

%% 第1段：A↑B
subgraph NAND1["NAND1（A↑B）"]
  N1["A↑B"]
end

%% 第2段：A の否定
A2["入力 A"] -->|A| N2
A2b["入力 A"] -->|A| N2
subgraph NAND2["NAND2（A↑A＝¬A）"]
  N2["¬A"]
end

%% 第3段：B の否定
B2["入力 B"] -->|B| N3
B2b["入力 B"] -->|B| N3
subgraph NAND3["NAND3（B↑B＝¬B）"]
  N3["¬B"]
end

%% 第4段：左側 (A↑B)↑(A↑A)
N1 --> N4
N2 --> N4
subgraph NAND4["NAND4（(A↑B)↑¬A）"]
  N4["L=(A↑B)↑¬A"]
end

%% 第5段：右側 (A↑B)↑(B↑B)
N1 --> N5
N3 --> N5
subgraph NAND5["NAND5（(A↑B)↑¬B）"]
  N5["R=(A↑B)↑¬B"]
end

%% 最終段：XOR 出力
N4 --> N6
N5 --> N6
subgraph NAND6["NAND6（L↑R＝XOR出力）"]
  N6["A⊕B"]
end

%% 出力
N6 --> OUT["出力：XOR(A,B)"]

```


## SRラッチ（NAND×2, 入力は S̄, R̄）

```mermaid
flowchart TD
  classDef io fill:#fff,stroke:#999,stroke-width:1px;
  classDef nand fill:#f9f9f9,stroke:#666,stroke-width:1px;

  subgraph "【1】SRラッチ（NAND×2／相互帰還）"
    direction LR

    Sbar["入力「S'」（アクティブLow）"]:::io --> N1
    Qbar --> N1

    Rbar["入力「R'」（アクティブLow）"]:::io --> N2
    Q --> N2

    subgraph NAND1["NAND1（Q = S' ↑ Q̄）"]
      direction TB
      N1["NAND"]:::nand --> Q["出力「Q」"]:::io
    end

    subgraph NAND2["NAND2（Q̄ = R' ↑ Q）"]
      direction TB
      N2["NAND"]:::nand --> Qbar["出力「Q̄」"]:::io
    end
  end

  %% 参考：帰還ループ（視覚化用）
  Q -. 帰還 .- N2
  Qbar -. 帰還 .- N1
```


## ゲート付き D ラッチ（NANDだけ／レベル感知）

```mermaid
flowchart TD
  classDef io fill:#fff,stroke:#999,stroke-width:1px;
  classDef nand fill:#f9f9f9,stroke:#666,stroke-width:1px;

  %% 入力
  D["入力「D」"]:::io
  E["入力「E（Enable）」"]:::io

  %% ¬D を作成（NANDで自己反転）
  D --> Ninv
  D --> Ninv
  subgraph INV["【1】NAND_INV（¬D = D ↑ D）"]
    Ninv["NAND"]:::nand --> nD["¬D"]:::io
  end

  %% S' = NAND(D, E)
  D --> Ns
  E --> Ns
  subgraph MAKE_S["【2】S' 生成（S' = D ↑ E）"]
    Ns["NAND"]:::nand --> Sbar["S'"]:::io
  end

  %% R' = NAND(¬D, E)
  nD --> Nr
  E  --> Nr
  subgraph MAKE_R["【3】R' 生成（R' = ¬D ↑ E）"]
    Nr["NAND"]:::nand --> Rbar["R'"]:::io
  end

  %% SRラッチ本体（NAND×2）
  Sbar --> N1
  Qbar --> N1
  subgraph LATCH1["【4】NAND1（Q = S' ↑ Q̄）"]
    N1["NAND"]:::nand --> Q["出力「Q」"]:::io
  end

  Rbar --> N2
  Q --> N2
  subgraph LATCH2["【5】NAND2（Q̄ = R' ↑ Q）"]
    N2["NAND"]:::nand --> Qbar["出力「Q̄」"]:::io
  end

  %% 参考：帰還表示
  Qbar -. 帰還 .- N1
  Q -. 帰還 .- N2
```