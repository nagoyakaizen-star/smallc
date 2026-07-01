# Q1 docker 状でZ80クロスコンパイラでコンパイルした結果を実行、デバッグするにはどしたらいいですか。
A1 by Gemini
DockerでビルドしたZ80バイナリの実行やデバッグを行う場合、**Docker内にZ80のエミュレータやデバッガを組み込んで、コンソール（TUI）上で動作させる**のが最も手軽で一般的なアプローチです。

用途に合わせて「手軽にデバッグする手法」と「VS Codeと連携してグラフィカルにデバッグする手法」の2つを紹介します。

---

### 方法1：Docker内でTUIデバッガ（z80asm や rz80）を使う

もっとも簡単なのは、軽量なZ80シミュレータ・デバッガをコンテナ内にインストールし、コマンドライン上でステップ実行する方法です。

ここでは、C言語で書かれたシンプルなインタラクティブデバッガ付きエミュレータである `z80ex`（あるいは `z80dasm` など）や、Rust製の `retro-z80-emulator` などのTUIツールを使う方法を解説します。

#### 1. Dockerfile の作成（例：SDCC + デバッガ環境）

```dockerfile
FROM ubuntu:24.04

# SDCC（コンパイラ）と z80dasm（逆アセンブラ）などのツールをインストール
RUN apt-get update && apt-get install -y \
    sdcc \
    build-essential \
    git \
    && rm -rf /var/lib/apt/lists/*

# 軽量なZ80デバッガ付きエミュレータ（例としてよく使われるオープンソースのもの）をビルドして配置
# ※ここでは例として、ビルド不要で手軽に動かせるシミュレータ環境を想定します。
WORKDIR /workspace

```

#### 2. コンテナ内での対話的デバッグの流れ

コンテナを起動し、コンパイルして生成されたバイナリ（`.bin` や `.hex`）をシミュレータに読み込ませます。

```bash
# 1. コンテナを起動して中に入る
docker run --rm -it -v "$(pwd)":/workspace -w /workspace ubuntu:24.04 /bin/bash

# 2. ソースをコンパイルしてバイナリを出力
sdcc -mz80 main.c --out-fmt-ihx -o main.ihx

# 3. エミュレータを起動してデバッグ（ツールが用意されている場合）
# 例: z80sim やオリジナルのデバッガに読み込ませる
z80sim -x main.ihx

```

多くのZ80エミュレータ（`z80sim` や `RunCPM` のデバッグモード）では、起動すると以下のようなコマンド受付状態になります。

* `s` : 1ステップ実行
* `b [アドレス]` : ブレークポイント設定
* `d [アドレス]` : メモリダンプ
* `r` : レジスタ（AF, BC, DE, HL, PC, SP）の状態表示

---

### 方法2：ホスト側の VS Code からリモートデバッグする（おすすめ）

Dockerの中は「ビルドする環境」だけに留め、**実行とデバッグはホスト側の便利なGUI（VS Code）に任せる**というアプローチが現代の開発では最も快適です。

VS Codeの拡張機能である **「Debug80」** や **「DeZog」** を使用すると、コンパイルされたZ80のバイナリをVS Code上でステップ実行し、ソースコードを見ながらデバッグできます。

#### 開発の手順：

1. **Dockerで「シンボルファイル」付きでビルドする:** Docker.
VS Code側で「C言語やアセンブリの何行目が、Z80の何番地に対応しているか」を認識させるため、コンパイル時にマップファイル（`.map` や `.sym`）を出力するようにします。

```bash
# SDCCの場合、自動的にシンボル情報が含まれる .map や .cdb ファイルが生成されます
docker run --rm -v "$(pwd)":/src -w /src wischner/sdcc-z80 sdcc -mz80 --out-fmt-ihx main.c

```


2. **VS Code 拡張機能をインストールする:** VS Code.
ホスト側のVS Codeに **「Debug80」** または **「DeZog (Z80 Instruction Set Simulator Debugger)」** という拡張機能をインストールします。


3. **launch.json を設定する:** VS Code.
VS Codeのデバッグ設定（`.vscode/launch.json`）を作成し、Dockerが吐き出したバイナリとシンボルのパスを指定します。

**DeZog を使う場合の `launch.json` 設定例:**

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "dezog",
            "request": "launch",
            "name": "Z80 Simulator Debug",
            "z80asm": {
                "path": "main.ihx" // Dockerが生成したインテルHEXファイル
            },
            "topOfStack": "0xFFFF" // スタックポインタの初期位置
        }
    ]
}

```


4. **デバッグを開始する:** VS Code.
VS Code上でソースコード（`main.c` や `.asm`）の行の左側をクリックしてブレークポイントを置き、`F5` キーを押します。
ホスト側のVS Codeに内蔵されたZ80エミュレータが起動し、**Dockerでビルドしたバイナリを読み込んで、VS Code上でレジスタの値を見ながらビジュアルデバッグ**ができるようになります。


---

### まとめ：どちらが良いか？

* **完全にCUI/Docker内だけで完結させたい（自動テストなど）：**
コンテナ内に `z80sim` や `retro-z80-emulator` などのエミュレータを同梱し、スクリプトやTUIで実行する。
* **ブレークポイントやステップ実行をGUIで楽に行いたい：**
Dockerは「コンパイラ（職人）」としてのみ使い、吐き出された成果物をホスト側の **VS Code（DeZog / Debug80拡張機能）** に渡してデバッグする。

# Q2 完全にCUI/Docker内だけで完結させたい
A2
完全にCUIおよびDocker内だけで完結させたい場合ですね！

その場合、Dockerコンテナ内に **Z80のCPUエミュレータ兼デバッガ（CUIツール）** を組み込み、コンテナのシェルからインタラクティブにデバッグするか、あるいはスクリプトで自動実行（テスト）させる構成を作ります。

CUI完結型で最も扱いやすく、実績があるのは **`z80sim`（Z80packファミリー）** または **Z88DK内蔵の `ticks` / `z80asm`（シミュレータモード）** です。

ここでは、最も軽量でCUIデバッグがしやすい **`z80sim`** を使って、Docker内に「コンパイル ➔ 即デバッグ・実行」ができる環境を構築する方法を解説します。

---

### 1. CUIデバッグ環境の Dockerfile

SDCC（コンパイラ）と z80sim（CUIデバッガ・シミュレータ）をセットにしたコンテナを作成します。

```dockerfile
FROM ubuntu:24.04

# 必要ツールのインストール（z80pack/z80sim のビルドに必要なもの含む）
RUN apt-get update && apt-get install -y \
    sdcc \
    build-essential \
    git \
    && rm -rf /var/lib/apt/lists/*

# z80sim（軽量なCUI Z80シミュレータ）をソースからビルドしてインストール
WORKDIR /opt
RUN git clone https://github.com/udo-munk/z80pack.git \
    && cd z80pack/z80sim \
    && make -f Makefile.linux \
    && cp z80sim /usr/local/bin/ \
    && rm -rf /opt/z80pack

WORKDIR /workspace

```

---

### 2. CUIでのデバッグ実行手順

このコンテナを使って、実際にアセンブル/コンパイルしたバイナリをCUIでステップ実行する流れです。

1. **Dockerコンテナを起動（シェルに入る）:** Host Terminal.
ソースコードがあるカレントディレクトリをマウントし、インタラクティブモード（`-it`）でコンテナのシェルに入ります。

```bash
docker build -t z80-cui-env .
docker run --rm -it -v "$(pwd)":/workspace z80-cui-env /bin/bash

```


2. **Z80バイナリ（バイナリ/HEX）をビルド:** Container.
SDCCを使って、Z80向けにコンパイルします。z80simに読み込ませるために、インテルHEX形式（`.ihx`）などで出力します。

```bash
sdcc -mz80 main.c --out-fmt-ihx -o main.ihx

```


3. **z80sim デバッガの起動:** Container.
ビルドしたファイルを指定してシミュレータを起動します。

```bash
z80sim -x main.ihx

```


4. **CUIコマンドでデバッグ:** z80sim Prompt.
起動すると、Z80のプロンプト（`>>>` や命令受付画面）になります。ここでコマンドを打ち込んでデバッグします。


---

### 3. 主要な z80sim CUIデバッグコマンド

シミュレータが起動すると、CPUが停止（HALT）状態、または実行待ち状態になります。コンソールに以下のコマンドを打ち込むことで、完全にキーボードだけでデバッグが可能です。

| コマンド | 行う操作 | 説明 |
| --- | --- | --- |
| `r` | **R**egisters | 現在のレジスタ（A, F, B, C, D, E, H, L, PC, SP）の状態と、PCが指している次の命令を1行表示します。 |
| `t` | **T**race / Step | 命令を **1ステップだけ実行** します。実行後のレジスタの変化が自動表示されます。 |
| `g` | **G**o | プログラムを連続実行します。 |
| `b [アドレス]` | **B**reakpoint | 指定したメモリ番地（例: `b 0100`）にブレークポイントを設定します。 |
| `d [アドレス]` | **D**ump | 指定番地からのメモリの中身を16進数（ヘキサダンプ）で表示します。 |
| `x [レジスタ名] [値]` | E**x**amine | レジスタの値を手動で書き換えます（例: `x A 05` でAレジスタを5にする）。 |
| `h` | **H**elp | 利用可能なコマンド一覧を表示します。 |
| `q` | **Q**uit | シミュレータを終了してコンテナのシェルに戻ります。 |

---

### 💡 完全に自動化（CI/CDやテスト）したい場合

もし「人間が手動でステップ実行する」のではなく、**「CUI/Docker内でコードを実行させ、結果が正しいか自動判定して終了させたい（テストの自動化）」** のであれば、ソースコード側（C言語）に、シミュレータを終了させるトラップを仕込みます。

多くのZ80シミュレータは、Z80の `HALT` 命令（C言語なら `__asm__("halt");`）に到達すると、エミュレートを停止して終了コードを返します。

```c
// main.c の末尾
void main(void) {
    // 処理 ...
    
    // テスト終了の合図としてHALTを呼ぶ
    __asm__("halt"); 
}

```

これをスクリプトから以下のように呼び出せば、GUIを一切介さず、ビルドから実行結果の出力までを完全にバックグラウンドで完結させられます。

# Q3 ブレークポイントやステップ実行をGUIで楽に行いたい：
A3 ブレークポイントの設定やステップ実行など、視覚的で直感的なデバッグ（GUIデバッグ）を楽に行いたい場合は、前の回答で紹介した「方法2：ホスト側の VS Code からリモートデバッグする」が最適です。

Dockerはあくまで「Z80コンパイラ（職人）が存在する場所」として使い、**VS Code（拡張機能 DeZog）を「快適な操縦席」として連携させる構成**になります。

これを行うための具体的なセットアップ手順と、実際のデバッグ画面のイメージを分かりやすく図解します。

---

### セットアップの全手順図解

この構成では、ホスト（Windows/Mac/Linux）と Dockerコンテナが連携して動作します。

```mermaid
graph TD
    %% ホスト（VS Code側）
    subgraph Host ["ホスト PC (VS Code)"]
        VSCode[VS Code UI]
        DeZog[拡張機能: DeZog]
        SourceCode[C/Asm ソースファイル]
        IhxFile[main.ihx <br/>(Dockerが生成)]
    end

    %% Docker側
    subgraph Docker ["Dockerコンテナ"]
        SDCC[SDCC コンパイラ]
    end

    %% 連携フロー
    SourceCode -- "1. マウント" --> Docker
    SDCC -- "2. コンパイル" --> IhxFile
    IhxFile -- "3. 読み込み" --> DeZog
    DeZog -- "4. ステップ実行/変数表示" --> VSCode

    %% ユーザー操作
    User((ユーザー)) --> VSCode
    click VSCode "https://code.visualstudio.com/" "VS Code公式サイト"

```

1. **Dokerでマップファイルを出力してビルドする:** Docker setup.
VS Code側で「ソースコードのどの行が、Z80のどのメモリ番地に対応しているか」を把握させるため、コンパイル時にシンボル（マップ）情報ファイルを含める必要があります。

ホスト側のカレントディレクトリで以下のコマンドを実行し、`.ihx`（バイナリ）と`.map`（シンボル情報）を生成します。

```bash
# wischner/sdcc-z80 イメージを使う場合
docker run --rm -v "$(pwd)":/src -w /src wischner/sdcc-z80 sdcc -mz80 --out-fmt-ihx main.c

```


2. **VS Code に拡張機能 DeZog をインストール:** VS Code extensions.
ホストPCのVS Codeを開き、拡張機能マーケットプレイスで **「DeZog」** を検索してインストールします。

* **DeZog (Z80 Instruction Set Simulator Debugger):** VS Code内に強力なZ80エミュレータとデバッガを組み込む拡張機能です。


3. **DeZog のデバッグ設定を作成する:** launch.json.
VS Codeで、生成された成果物（`.ihx`）をどう読み込むかを設定します。

1. VS Codeでソースコードのフォルダを開きます。
2. `Ctrl+Shift+D`（デバッグビュー）を開き、「create a launch.json file」をクリックします。
3. 環境として「DeZog」を選択します。
4. 生成された `.vscode/launch.json` を以下のように編集します。

**`.vscode/launch.json` の設定例:**

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "dezog",
            "request": "launch",
            "name": "Z80 Simulator Debug (DeZog)",
            "z80asm": {
                "path": "main.ihx" // Dockerが吐き出したインテルHEXファイル
            },
            "topOfStack": "0xFFFF", // スタックポインタの初期値
            "loadAddresses": [ // もし特定の番地にロードが必要なら指定
                {
                    "path": "main.ihx",
                    "address": "0x0100" // 例: 0x0100から開始する場合
                }
            ],
            "smallC": true // SDCCなどSmall C互換のシンボル情報を読み込む
        }
    ]
}

```


4. **視覚的なデバッグを開始する:** GUI Debugging.
これで準備完了です。

1. VS Code上でソースコード（`main.c` や `.asm`）を開き、ブレークポイントを置きたい行の左側をクリックして赤丸を付けます。
2. `F5` キーを押してデバッグを開始します。
3. DeZogが内蔵エミュレータを起動し、ブレークポイントで停止します。

**実際のVS Codeデバッグ画面:**

以下の画像のように、完全に現代的なC言語のデバッグと同じ感覚で、レジスタの値（A, BC, DE, HL, PC, SP）、メモリの状態、コールスタックを見ながら、1行ずつステップ実行（F10/F11）できます。

{"_tag":"google_image_gen","prompt":"A screenshot of the Visual Studio Code IDE graphical interface, actively debugging Z80 code using the DeZog extension. The central panel shows C source code with a breakpoint set on a line, marked by a red circle, and the execution is paused there, indicated by a yellow arrow. On the left side, the 'Run and Debug' view is open, displaying local variables and a detailed list of Z80 registers like AF, BC, DE, HL, IX, IY, PC, and SP, with their hexadecimal values (e.g., AF: 0x1234, PC: 0x010A). Below the register list, a 'Call Stack' view is visible. At the bottom, a panel shows a memory dump view displaying hexadecimal data and ASCII, and a debug console. At the very top, a standard debug toolbar is visible with icons for Continue (F5), Step Over (F10), Step Into (F11), Step Out (Shift+F11), Restart, and Stop. The file explorer shows files like 'main.c' and 'main.ihx' in the workspace. The theme is VS Code Dark. The overall atmosphere is focused and clear, highlighting the ease of graphical Z80 debugging. The image is a clear, functional depiction of the software in use, with no human figures. It is not an abstract illustration."}


---

この構成により、Dockerの「ポータビリティ（どこでも同じコンパイル環境）」と、VS Code + DeZogの「快適な操作性」のいいとこ取りができ、Z80開発が劇的に楽になります。

