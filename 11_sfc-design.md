---
marp: true
theme: tadokoro
paginate: true
---

<style>
/* 図は左下詰め */
section:has(> p > img) {
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
}
section p:has(> img) {
  margin-top: auto;
  margin-bottom: 0;
}
</style>

# デザインとプログラミング 2026<br>Processingの歴史と未来<br>processing-pyでPatatapを作る

慶應義塾大学環境情報学部
田所 淳

---

## 今日の内容

- Processingの歴史
  - p5.jsとProcessing
  - Design by NumbersからProcessing、p5.jsへ
- Processingの未来
  - Processingの新しいコア「libprocessing」
- processing-pyを使ってみる
  - 前回のPatatapを、Pythonで作り直してみる!
- 今後の展望

---

<!-- _class: bigtxt -->

# p5.jsとProcessing

---

## p5.jsとProcessing

- この講義では、p5.jsを使ってプログラミングを学んできた
- p5.jsは、ゼロから生まれたものではない
- 「Processing」というプログラミング環境のJavaScript版
  - Processingの考え方を、Webのために新しく解釈し直したもの

---

## p5.jsとProcessing

- Processing (Java) : マウスの位置に円を描く

```java
void setup() {
  size(400, 400);
}

void draw() {
  background(220);
  circle(mouseX, mouseY, 50);
}
```

---

## p5.jsとProcessing

- p5.js (JavaScript) : マウスの位置に円を描く

```javascript
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  circle(mouseX, mouseY, 50);
}
```

- ほとんど同じ!

---

## p5.jsとProcessing

- 共通する考え方
  - setup() で準備をして、draw() をくりかえす
  - circle() やrect() のような、短くてわかりやすい命令で図形を描く
  - 書いたらすぐに実行して、目で見て確かめる
- Processingでは、プログラムのことを「スケッチ」と呼ぶ
  - スケッチブックに絵を描くように、気軽にコードを書いて試す

---

<!-- _class: bigtxt -->

# Processingの歴史

---

## Processingの歴史

- Design by Numbers (DBN) からlibprocessingまで

![height:460](https://raw.githubusercontent.com/tado/sfc-design/main/img/11_history.svg)

---

## Design by Numbers (1999)

- Processingの直接の源流
  - [https://dbn.media.mit.edu/](https://dbn.media.mit.edu/)
- MITメディアラボのジョン・前田 (John Maeda) の研究グループが発表
  - Aesthetics and Computation Group (ACG)
- デザイナーやアーティストのための、とても小さなプログラミング言語
  - 画面は100×100ピクセル、色は0から100までのグレースケールだけ
  - 機能を絞り込むことで、数と形の関係に集中できる

---

## Design by Numbers (1999)

- DBNのプログラム : 斜めの線を描く

```text
Paper 0
Pen 100
Line 0 0 100 100
```

- Paper : 紙 (背景) の濃さ、Pen : ペンの濃さ、Line : 線
- プログラミングを、紙とペンで絵を描くことにたとえている

---

## Processing (2001)

- ベン・フライ (Ben Fry) とケイシー・リース (Casey Reas) が開発を開始
  - 2人とも、ジョン・前田の研究グループの大学院生だった
- DBNの考え方を引き継いで、本格的な作品制作ができるように拡張
  - カラー、アニメーション、インタラクション、3D ...etc
- はじめから無料のオープンソースソフトウェア
  - 世界中の人々が、ライブラリーや作品、教材を共有

---

## Processing (2001)

- 2001年 : 開発開始
- 2008年 : Processing 1.0
- 2012年 : Processing Foundation設立
- 2013年 : Processing 2.0
- 2015年 : Processing 3.0
- 2022年 : Processing 4.0
- 2026年 : 25周年!

---

## Processing.jsからp5.jsへ

- ProcessingはJavaが土台 → Webで動かすには別の方法が必要になった
- Processing.js (2008) : ジョン・レシグ (John Resig)
  - Java版のコードを、そのままブラウザーで動かす (現在は開発終了)
- p5.js (2013) : ローレン・リー・マッカーシー (Lauren Lee McCarthy)
  - 「もしProcessingが今、Webのために作られるとしたら?」
  - JavaScriptのライブラリーとして設計し直した

---

## Processing.jsからp5.jsへ

- 2013年 : p5.jsの開発開始
- 2020年 : p5.js 1.0
- 2025年 : p5.js 2.0 (この講義では、この2.x系を使用)

> 誰もが参加できること (アクセシビリティーと多様性) を大切にしているのも、p5.jsの大きな特徴

---

## 他のフレームワークへの影響

- openFrameworks (2005年〜、C++) [https://openframeworks.cc/](https://openframeworks.cc/)
  - ザック・リーバーマン、テオ・ワトソン、アルトゥーロ・カストロ
  - DBNと同じMITのグループのライブラリー「ACU」に代わるものとして誕生
  - setup()、update()、draw() → Processingの兄弟のような存在
- Cinder (2010年〜、C++) [https://libcinder.org/](https://libcinder.org/)
  - アンドリュー・ベルが中心となって、The Barbarian Groupで開発
  - Processingで作った音楽のビジュアライザーを、C++に移植する過程で誕生

---

## 他のフレームワークへの影響

- Arduino (2005年〜) [https://www.arduino.cc/](https://www.arduino.cc/)
  - 電子工作のためのマイコンボードと開発環境
  - Processingの開発環境をもとにした「Wiring」から発展
  - Arduinoのプログラムも「スケッチ」と呼ばれる
- 言語や得意分野は違っても、考え方は共通している
  - プログラミングを表現の道具にする
  - 1つの環境で学んだことは、他の環境でも役に立つ!

---

<!-- _class: bigtxt -->

# libprocessing<br>Processingの新しいコア

---

## なぜ新しいコアが必要なのか?

- 誕生から25年、コンピューターの環境は大きく変わった
- 現在のProcessing (Java版) の課題
  - 描画に使用しているOpenGLが古くなり、macOSでは非推奨に
  - 現在のGPUの性能や機能を、十分に活かすことができない
  - 描画の仕組みがJavaと強く結びついていて、再利用できない
- Processing Foundationが、2025年に「libprocessing」の開発を開始
  - [https://libprocessing.processingfoundation.org/](https://libprocessing.processingfoundation.org/)

---

## 何が変化するのか

- Processingの描画機能を、言語に依存しない「共通のコア」に

![height:460](https://raw.githubusercontent.com/tado/sfc-design/main/img/11_libprocessing.svg)

---

## 何が変化するのか

- 言語 : コアはRustで書かれている
  - スケッチは、JavaやPythonなど好きな言語で書ける
- 描画 : OpenGLではなく、新しい世代の標準「WebGPU」を使用
- 土台 : オープンソースのゲームエンジン「Bevy」の機能を活用

> circle() やfill() といったProcessingの書き方は変わらない!
> 見た目は同じまま、その下で動くエンジンを入れ替える

---

## 新しい機能と改善点

- バージョン0.4.0 (2026年11月) の主な機能
  - GPUによる大量のパーティクル
  - コンピュートシェーダー (GPUを、描画だけではなく計算にも使う)
  - 物理ベースの質感 (PBRマテリアル) とライティング
  - ブルームなどの、画面全体にかけるエフェクト
  - glTF形式の3Dモデルの読み込み
  - MIDIによる、外部の音源の演奏

---

## 新しい機能と改善点

- どのくらい性能が変わるのか?
  - 「群れ」のシミュレーション : 2Dで数千個 → GPU上の3Dで数万個
  - 100万個の立方体を描画する例も
- 参考 : [Built with Rust: Processing Foundation](https://rustfoundation.org/media/built-with-rust-processing-foundation/)

---

## 様々な派生プロジェクト

- 1つのコアを共有して、様々なプロジェクトが同時に進行中
- libprocessing (Rust) : 全ての土台になる共通のコア
- processing-py (Python) : Pythonでスケッチを書く
- Processing 5.0 (Java) : Processingの次期バージョン
  - 従来のOpenGLに加えて、WebGPUの描画を選べるようになる
- WebAssembly版 (JavaScript) : ブラウザーで動かす

---

## 様々な派生プロジェクト

- Processing 5.0 : size() にWEBGPUを指定する

```java
void setup() {
  size(400, 400, WEBGPU);
}
```

- まだ正式には公開されていない
  - 試すには、自分でソースコードからビルドする必要がある

---

## 現在は実験段階

- libprocessingは、まだ研究開発中のプロジェクト
  - 予告なくAPIが変更される
  - 「次のProcessing」になると保証されているわけではない
- 作品の本番で使うのは慎重に
- でも、新しい道具が作られていく過程に立ち会える、面白い時期!

---

<!-- _class: bigtxt -->

# processing-pyを使ってみる

---

## processing-pyとは

- libprocessingをPythonから使うためのライブラリー
- Python : AIやデータ分析の分野で広く使われている言語
  - Pythonの豊富なライブラリー + Processingの視覚表現
- 動作環境 (バージョン0.4.0)
  - macOS : Apple Silicon (M1以降) ※IntelのMacには非対応
  - Windows : 64bit (x64)
  - Linux : x86_64

---

## uvのインストール

- uv : Pythonの環境構築ツール [https://docs.astral.sh/uv/](https://docs.astral.sh/uv/)
  - Python本体のインストール、ライブラリーの管理、実行までをまとめて
- macOS / Linux : ターミナルで実行

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

- Windows : PowerShellで実行

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## uvのインストール

- ターミナルを開き直して、バージョンが表示されるか確認

```bash
uv --version
```

---

## 方法1 : uvのコマンドで作る

- my-sketchというプロジェクトを作って、processing-pyを追加

```bash
# プロジェクトを作成
uv init --no-package my-sketch
# プロジェクトのフォルダーに移動
cd my-sketch
# processing-pyを追加
uv add processing-py
```

---

## 方法1 : uvのコマンドで作る

- my-sketchフォルダーの中に、sketch.pyを作成

```python
from processing_py import *

def setup():
    size(400, 400)

def draw():
    background(220)
    circle(mouse_x, mouse_y, 50)

run()
```

---

## 方法1 : uvのコマンドで作る

- sketch.pyを実行

```bash
uv run sketch.py
```

- ウィンドウが開いて、マウスの位置に円が描かれたら成功!

---

## 方法2 : VS Codeの拡張機能で作る

- VS Codeからプロジェクトを作成、実行できる拡張機能を作りました
  - [processing-py Project Generator](https://marketplace.visualstudio.com/items?itemName=tadokoro.processing-py-project-generator)
- 先にuvをインストールしておく

1. VS Codeの左側のメニューから「拡張機能」を開く
2. 「processing-py Project Generator」を検索して「インストール」
3. uvをインストールした直後の場合は、VS Codeを再起動

---

## 方法2 : VS Codeの拡張機能で作る

- 新規プロジェクトの作成

1. コマンドパレットを開く
   macOS : Cmd + Shift + P、Windows : Ctrl + Shift + P
2. 「processing-py: Create a new processing-py Project」を選択
3. プロジェクトの名前を入力 (例 : my-sketch)
4. プロジェクトを保存するフォルダーを選択
5. Pythonとprocessing-pyのインストールを待つ (自動)
6. 「Open Project」を選択

---

## 方法2 : VS Codeの拡張機能で作る

- エディター右上の▶ボタンで実行
  - macOS : Cmd + R、Windows : Ctrl + R
- 作成されるプロジェクトの中身

```text
my-sketch/
├── sketch.py       # スケッチ本体
├── assets/         # 画像やサウンドなどの素材
├── pyproject.toml  # 使用するライブラリーの設定
└── .python-version # Pythonのバージョン
```

---

<!-- _class: bigtxt -->

# Patatapをprocessing-pyで実装する

---

## p5.jsとprocessing-pyの違い

- 関数の名前や役割はほとんど同じ、文法が異なる

| | p5.js (JavaScript) | processing-py (Python) |
| --- | --- | --- |
| ブロック | { } で囲む | : とインデント (字下げ) |
| 名前のつけ方 | noStroke()、mouseX | no_stroke()、mouse_x |
| 画面を作る | createCanvas(800, 600) | size(800, 600) |
| 変数 | let x = 0; | x = 0 |
| コメント | // コメント | # コメント |
| 条件分岐 | else if | elif |
| くりかえし | for (let i = 0; i < 6; i++) | for i in range(6): |

---

## p5.jsとprocessing-pyの違い

| | p5.js (JavaScript) | processing-py (Python) |
| --- | --- | --- |
| クラスの初期化 | constructor() | \_\_init\_\_(self) |
| 自分自身 | this.x | self.x |
| オブジェクトの生成 | new Anim_a() | AnimA() |
| 配列の最後に追加 | animation.push(...) | animation.append(...) |
| 配列の先頭を削除 | animation.splice(0, 1) | animation.pop(0) |
| ベクトル | createVector(x, y) | vec2(x, y) |
| 乱数 | random(width) | random.uniform(0, width) |
| 最後の行 | 不要 | run() |

---

## p5.jsとprocessing-pyの違い

- 色の指定に注意! 整数と小数で意味が変わる
  - fill(255) : 整数の場合は、0から255の範囲 (p5.jsと同じ)
  - fill(1.0) : 小数の場合は、0.0から1.0の範囲
- fill(255) もfill(1.0) も白になる

> Pythonでは、インデントがずれるとエラーになるので注意!

---

## 準備

- my-patatapという名前のプロジェクトを作る (方法1か方法2で)
- processing-py 0.4.0には、まだサウンドの機能がない
  - ゲーム制作用ライブラリー「pygame-ce」の、サウンド再生の機能を借りる
- プロジェクトのフォルダーで、以下のコマンドを実行

```bash
uv add pygame-ce
```

---

## 準備

- 前回のサウンドファイルを、assetsフォルダーに入れる
  - [https://x.gd/dfgRV](https://x.gd/dfgRV)
  - 方法1で作成した場合は、assetsフォルダーを自分で作る

```text
my-patatap/
├── sketch.py
└── assets/
    ├── se01.wav
    ├── se02.wav
    ├── se03.wav
    ├── se04.wav
    ├── se05.wav
    └── se06.wav
```

---

<!-- _class: bigtxt -->

# キーボードに音を対応させる

---

## キーボードに音を対応させる

- キーに対応する音を再生 (setup()、draw())

```python
from processing_py import *
import pygame

sample = []  # サウンドを格納するリスト

def setup():
    size(800, 600)
    # サウンドファイルを読み込む
    pygame.mixer.init()
    for i in range(6):
        sample.append(pygame.mixer.Sound(f"assets/se0{i + 1}.wav"))

def draw():
    background(220)
```

---

## キーボードに音を対応させる

- キーに対応する音を再生 (key_pressed() 1/2)

```python
# キーを押した時
def key_pressed():
    # 押されたキーに対応するサウンドを再生
    if key_just_pressed(KEY_A):
        sample[0].play()
    elif key_just_pressed(KEY_S):
        sample[1].play()
    elif key_just_pressed(KEY_D):
        sample[2].play()
```

---

## キーボードに音を対応させる

- キーに対応する音を再生 (key_pressed() 2/2)

```python
    elif key_just_pressed(KEY_F):
        sample[3].play()
    elif key_just_pressed(KEY_G):
        sample[4].play()
    elif key_just_pressed(KEY_H):
        sample[5].play()

run()
```

---

## キーボードに音を対応させる

- p5.js版との違い
  - 配列は、Pythonでは「リスト」と呼ぶ
  - loadSound() → pygame.mixer.Sound()
  - 読み込みが終わるまで次の行に進まない → asyncやawaitは不要
  - ブラウザーではないので、userStartAudio() も不要
- f"assets/se0{i + 1}.wav" : 文字列の中に変数の値を埋め込む
  - se01.wavからse06.wavまでを、くりかえしで読み込む

---

## キーボードに音を対応させる

- キーの判定は、書き方が変わる
  - p5.js : keyTyped() の中で、if (key === 'a')
  - processing-py : key_pressed() の中で、if key_just_pressed(KEY_A):

> processing-pyにも変数keyがあるが、バージョン0.4.0では、key_pressed() の後で値が更新される
> → key_pressed() の中でkeyを使うと、1つ前に押したキーで判定されてしまう!

---

<!-- _class: bigtxt -->

# アニメーションを重ねる

---

## アニメーションを重ねる

- 前回の最後に作ったプログラムを、processing-pyに変換 (setup())

```python
from processing_py import *
import random
import pygame

sample = []  # サウンドを格納するリスト
animation = []  # アニメーションのリスト
MAX_ANIM = 6  # 重ねるアニメーションの最大数

def setup():
    size(800, 600)
    # サウンドファイルを読み込む
    pygame.mixer.init()
    for i in range(6):
        sample.append(pygame.mixer.Sound(f"assets/se0{i + 1}.wav"))
```

---

## アニメーションを重ねる

- アニメーションを重ねる (draw())

```python
def draw():
    background(0)
    # アニメーションのリストの中身を全て描画
    for anim in animation:
        anim.draw()
```

- for anim in animation: → リストの中身を1つずつ取り出す
  - 添字のiは必要ない

---

## アニメーションを重ねる

- アニメーションを重ねる (key_pressed() 1/2)

```python
# キーを押した時
def key_pressed():
    if key_just_pressed(KEY_A):
        sample[0].play()
        animation.append(AnimA())
    elif key_just_pressed(KEY_S):
        sample[1].play()
        animation.append(AnimS())
    elif key_just_pressed(KEY_D):
        sample[2].play()
        animation.append(AnimD())
    elif key_just_pressed(KEY_F):
        sample[3].play()
        animation.append(AnimF())
```

---

## アニメーションを重ねる

- アニメーションを重ねる (key_pressed() 2/2)

```python
    elif key_just_pressed(KEY_G):
        sample[4].play()
        animation.append(AnimG())
    elif key_just_pressed(KEY_H):
        sample[5].play()
        animation.append(AnimH())
    # アニメーションの最大数を超えていたら
    if len(animation) > MAX_ANIM:
        # 一番古いアニメーションを消す
        animation.pop(0)
```

---

## アニメーションを重ねる

- Animation A : 画面の中心から円が広がる

```python
# Animation A : 画面の中心から円が広がる
class AnimA:
    def __init__(self):
        self.x = width / 2
        self.y = height / 2
        self.diameter = 0
        self.speed = 10

    def draw(self):
        no_stroke()
        fill(0, 127, 255)
        circle(self.x, self.y, self.diameter)
        self.diameter += self.speed
```

---

## p5.js版と比べてみる

- Animation A : p5.js版 (前回)

```javascript
class Anim_a {
  constructor() {
    this.x = width / 2;
    this.y = height / 2;
    this.diameter = 0;
    this.speed = 10;
  }
  draw() {
    noStroke();
    fill(0, 127, 255);
    circle(this.x, this.y, this.diameter);
    this.diameter += this.speed;
  }
}
```

---

## p5.js版と比べてみる

- 構造は全く同じ!
  - this → self
  - constructor() → \_\_init\_\_()
- メソッド (クラスの中の関数) の最初の引数に、必ずselfを書く
- 残りのアニメーションも、同じように変換していく

---

## アニメーションを重ねる

- Animation S : 画面の左から長方形が伸びる

```python
# Animation S : 画面の左から長方形が伸びる
class AnimS:
    def __init__(self):
        self.width = 0
        self.speed = 80

    def draw(self):
        no_stroke()
        fill(255, 0, 0)
        rect(0, 0, self.width, height)
        self.width += self.speed
```

---

## アニメーションを重ねる

- Animation D : 正方形が回転しながら大きくなる (\_\_init\_\_())

```python
# Animation D : 正方形が回転しながら大きくなる
class AnimD:
    def __init__(self):
        self.rotate = 0
        self.size = 0
        self.speed = 50
```

---

## アニメーションを重ねる

- Animation D : 正方形が回転しながら大きくなる (draw())

```python
    def draw(self):
        push()
        fill(255, 255, 0)
        no_stroke()
        translate(width / 2, height / 2)
        rotate(radians(self.rotate))
        rect_mode(CENTER)
        rect(0, 0, self.size, self.size)
        pop()
        self.rotate += self.speed
        self.size += self.speed
```

---

## アニメーションを重ねる

- Animation F : 画面全体が白く光って、だんだん暗くなる

```python
# Animation F : 画面全体が白く光って、だんだん暗くなる
class AnimF:
    def __init__(self):
        self.bg_color = 255
        self.speed = -2

    def draw(self):
        no_stroke()
        fill(self.bg_color)
        rect(0, 0, width, height)
        self.bg_color += self.speed
```

---

## アニメーションを重ねる

- Animation G : 12個の円が、中心から放射状に広がる (\_\_init\_\_())

```python
# Animation G : 12個の円が、中心から放射状に広がる
class AnimG:
    def __init__(self):
        self.num = 12  # 円の数
        self.distance = 0  # 中心からの距離
        self.speed = 15
```

---

## アニメーションを重ねる

- Animation G : 12個の円が、中心から放射状に広がる (draw())

```python
    def draw(self):
        push()
        no_stroke()
        fill(0, 255, 127)
        translate(width / 2, height / 2)
        # 円を放射状に並べる
        for i in range(self.num):
            rotate(TWO_PI / self.num)
            circle(self.distance, 0, 100)
        pop()
        self.distance += self.speed
```

---

## アニメーションを重ねる

- Animation H : 20個の円が小さくなって消える (\_\_init\_\_())

```python
# Animation H : ランダムな場所に20個の円が現れて、小さくなって消える
class AnimH:
    def __init__(self):
        self.position = []  # 円の位置のリスト
        for i in range(20):
            self.position.append(vec2(random.uniform(0, width), random.uniform(0, height)))
        self.diameter = 200
        self.speed = -4
```

---

## アニメーションを重ねる

- Animation H : 20個の円が小さくなって消える (draw())

```python
    def draw(self):
        # 直径が0になるまで描画
        if self.diameter > 0:
            no_stroke()
            fill(255)
            for p in self.position:
                circle(p.x, p.y, self.diameter)
            self.diameter += self.speed

run()
```

> 最後のrun() を忘れずに!

---

## アニメーションを重ねる

- 完成!! p5.js版と同じように、アニメーションが折り重なって再生される!

![height:440](https://raw.githubusercontent.com/tado/sfc-design/main/img/11_patatap-py.jpg)

---

## アニメーションを重ねる

- アニメーションをクラスにして配列に入れるという考え方は、言語が変わっても同じ
  - 基礎を身につけていれば、新しい言語や環境にもすぐに対応できる!
- 発展
  - 前回の課題で作ったアニメーションを、processing-pyに変換する
  - キーと音とアニメーションを増やす
  - [サンプル集](https://libprocessing.processingfoundation.org/examples/)を参考に、libprocessingならではの表現を取り入れる
- 実際にコーディングしながら解説

---

<!-- _class: bigtxt -->

# 今後の展望

---

## 今後の展望

- libprocessingの[ロードマップ](https://libprocessing.processingfoundation.org/roadmap/)から
  - 基礎 : 安定版の公開、ドキュメントの整備、ライブコーディング
  - 機能の統合 : サウンド、ビデオ、OSC、物理演算、コンピュータービジョン
  - インスタレーション : プロジェクションマッピング、照明、深度カメラ、XR
  - 高度な描画 : レイトレーシング、ボリューム、Gaussian Splatting
  - 動作環境の拡大 : デスクトップだけでなく、Web、マイコン、XRへ
- p5.jsから、共通のコアとしてlibprocessingを利用する構想も

> これらは計画であり、全てが実現すると決まっているわけではない

---

## 今後の展望

- 言語や技術は大きく変わっても、目標は変わらない
  - 誰もがスケッチを描くようにプログラミングできるようにする
- AIがコードを書いてくれる時代だからこそ、スケッチの感覚が大切
  - 何を作りたいのかを考える
  - 書いて、動かして、目で見て、また考える
- この講義で学んだのは、コードで考えて表現する方法
  - これからどんな道具が登場しても、きっと役に立つはず!

---

<!-- _class: bigtxt -->

# 本日の課題

---

## 本日の課題

- テーマ: 「p5.jsとprocessing-pyを比較して考察」
- 今回紹介したprocessing-pyとp5.jsを比較して考察してください
  - 現在のp5.jsと、次期バージョンとして開発が進んでいるprocessing-pyのどちらがより適しているか
  - それぞれの利点や欠点
- 考察した内容は、以下の方法で提出してください
  - 課題提出フォームに、考察した内容を記入
  - [課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLSfnsbXv94FjMEXf1cJSZHdfCbKwiAzrCSO-XisqHuNexApYEA/viewform?usp=publish-editor)
  - 提出期限: 2027年1月7日 (木)

---

<!-- _class: bigtxt -->

# 最終課題

---

## 最終課題

- テーマ: 「Patatapを作る」
- キーボードからのタイピングで、音と映像が同期する作品を制作してください
  - processing-pyではなく、p5.jsで制作してください
- OpenProcessingにタイトルをつけて投稿してください!
  - 作品の(かっこいい)タイトルをつけてください!!
  - TAGS: sfc26final を必ずつけること
  - 提出期限: 2027年1月14日 (木)

---

## 最終課題 : 提出方法

- 投稿したURLを、最終課題提出フォームから提出
  - [最終課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLScvtW_9vj-aofaeqpqY1oIOOaFViUqw6ZrbtPLONJR432shmA/viewform)
- フォームで、1月15日 (金) の講義内で課題のプレゼンテーションを希望するかどうかも回答してください
