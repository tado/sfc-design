---
title: "Processingの歴史と未来 - processing-pyでPatatapを作る"
date: 2026-12-23T14:00:00+09:00
url: "/sfc-design26/11_sfc-design-web.html"
categories: ["sfc-design26"]
summary: "今回は、この講義で使ってきたp5.jsの源流である「Processing」の歴史をたどり、その未来を考えます。Design by NumbersからProcessing、p5.jsへの進化と、次世代の共通コア「libprocessing」を紹介します。後半では、libprocessingをPythonから使える「processing-py」で、前回のPatatapを作り直してみます。"
image: "https://i0.wp.com/raw.githubusercontent.com/tado/sfc-design/main/img/11_patatap-py.jpg"
---

![processing-pyで作ったPatatap](https://i0.wp.com/raw.githubusercontent.com/tado/sfc-design/main/img/11_patatap-py.jpg?ssl=1)

今回のテーマは「Processingの歴史と未来」です。この講義で使ってきたp5.jsは、「Processing」というプログラミング環境のJavaScript版です。まず、Processingがどのように生まれて、p5.jsへと発展してきたのかをたどります。

次に、現在Processing Foundationが開発を進めている、新しい共通コア「libprocessing」を紹介します。後半では、libprocessingをPythonから使える「processing-py」を導入して、前回p5.jsで作ったPatatapをPythonに変換してみます。

## 本日の課題

テーマ: 「p5.jsとprocessing-pyを比較して考察」

今回紹介したprocessing-pyとp5.jsを比較して考察してください。あなたは、現在のp5.jsと、次期バージョンとして開発が進んでいるprocessing-pyのどちらがより適していると考えますか? それぞれの利点や欠点についても考察してください。

提出方法は以下の通りです。

- 課題提出フォームに考察した内容を記入
- 提出期限1/7/2027

[課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLSfnsbXv94FjMEXf1cJSZHdfCbKwiAzrCSO-XisqHuNexApYEA/viewform?usp=publish-editor)

## スライド資料

[スライド資料: Processingの歴史と未来 - processing-pyでPatatapを作る](https://github.com/tado/sfc-design/blob/main/11_sfc-design.pdf)

## 今日の内容

- p5.jsとProcessing
- Processingの歴史
- libprocessing : Processingの新しいコア
- processing-pyを使ってみる
- Patatapをprocessing-pyで実装する
- 今後の展望

## p5.jsとProcessing

この講義では、p5.jsを使ってプログラミングを学んできました。p5.jsは、ゼロから生まれたものではありません。「Processing」というプログラミング環境の考え方を、Webのために新しく解釈し直した、ProcessingのJavaScript版です。

2つのプログラムを比べてみましょう。どちらも、マウスの位置に円を描くプログラムです。

Processing (Java)

```java
void setup() {
  size(400, 400);
}

void draw() {
  background(220);
  circle(mouseX, mouseY, 50);
}
```

p5.js (JavaScript)

```javascript
function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(220);
  circle(mouseX, mouseY, 50);
}
```

ほとんど同じです! 言語の違いから、関数の書き方 (voidとfunction) や、画面を作る関数の名前 (size() とcreateCanvas()) は異なりますが、以下の考え方は共通しています。

- setup() で準備をして、draw() をくりかえす
- circle() やrect() のような、短くてわかりやすい命令で図形を描く
- 書いたらすぐに実行して、目で見て確かめる

Processingでは、プログラムのことを「スケッチ」と呼びます。スケッチブックに絵を描くように、気軽にコードを書いて試すという意味が込められています。みなさんがこの講義で書いてきたコードも、この考え方を受け継いでいます。

## Processingの歴史

![Processingの歴史](https://raw.githubusercontent.com/tado/sfc-design/main/img/11_history.svg)

### Design by Numbers (1999)

Processingの直接の源流は、「[Design by Numbers](https://dbn.media.mit.edu/) (DBN)」です。MITメディアラボで、ジョン・前田 (John Maeda) が率いた「Aesthetics and Computation Group (ACG)」という研究グループから、1999年に発表されました。

DBNは、デザイナーやアーティストなど、プログラマーではない人のための、とても小さなプログラミング言語でした。描ける画面は100×100ピクセルで、色は0から100までのグレースケールだけです。機能を絞り込むことで、数と形の関係に集中できるように設計されています。

```text
Paper 0
Pen 100
Line 0 0 100 100
```

Paperは紙 (背景) の濃さ、Penはペンの濃さ、Lineは線です。プログラミングを、紙とペンで絵を描くことにたとえています。

### Processing (2001)

DBNの開発にも関わっていたベン・フライ (Ben Fry) と、同じグループの大学院生だったケイシー・リース (Casey Reas) が、2001年の春に始めたプロジェクトがProcessingです。DBNの「視覚的な表現を通してプログラミングを学ぶ」という考え方を引き継ぎながら、カラー、アニメーション、インタラクション、3Dなど、本格的な作品制作ができるように拡張しました。

- 2001年 : 開発開始
- 2008年 : Processing 1.0
- 2012年 : Processing Foundation設立
- 2013年 : Processing 2.0
- 2015年 : Processing 3.0
- 2022年 : Processing 4.0
- 2026年 : 25周年

Processingは、はじめから無料のオープンソースソフトウェアとして公開されました。世界中の人々がライブラリーや作品、教材を共有することで、大きなコミュニティーに育っています。

### Processing.jsからp5.js (2013) へ

Processingは、プログラミング言語Javaを土台にしています。初期の頃は、作ったスケッチをJavaアプレットという形でWebページに掲載できました。しかし、Javaアプレットは次第にブラウザーで使われなくなり、Webで動かすための別の方法が必要になりました。

2008年に、ジョン・レシグ (John Resig) が「Processing.js」を公開します。これは、Java版のProcessingのコードを、そのままブラウザーで動かすための仕組みでした (現在は開発を終了しています)。

これに対して、2013年にローレン・リー・マッカーシー (Lauren Lee McCarthy) が始めたp5.jsは、異なる方針をとりました。Javaのコードを動かすのではなく、「もしProcessingが今、Webのために作られるとしたら?」という視点から、JavaScriptのライブラリーとして設計し直したのです。HTMLやカメラ、サウンドなど、Webの機能と自然に組み合わせることができます。

- 2013年 : p5.jsの開発開始
- 2020年 : p5.js 1.0
- 2025年 : p5.js 2.0 (この講義では、この2.x系を使用)

p5.jsは、誰もが参加できること (アクセシビリティーと多様性) を大切にして開発されているのも、大きな特徴です。

### 他のフレームワークへの影響

Processingが広めた「setup() とdraw() で、スケッチのようにコードを書く」というスタイルは、他のクリエイティブ・コーディングの環境にも影響を与えました。

- [openFrameworks](https://openframeworks.cc/) (2005年〜、C++) : ザック・リーバーマン (Zach Lieberman) が始め、テオ・ワトソン (Theo Watson)、アルトゥーロ・カストロ (Arturo Castro) と共に発展させたツールキット。DBNと同じMITのグループで使われていたC++のライブラリー「ACU」に代わるものとして生まれた、Processingの兄弟のような存在。setup()、update()、draw() という構成や関数の名前に、Processingとの共通点が多い
- [Cinder](https://libcinder.org/) (2010年〜、C++) : アンドリュー・ベル (Andrew Bell) が中心となって、The Barbarian Groupの社内ツールとして開発。ロバート・ホジン (Robert Hodgin) がProcessingで作った音楽のビジュアライザーを、C++に移植する過程で生まれた
- [Arduino](https://www.arduino.cc/) (2005年〜) : 電子工作のためのマイコンボードと開発環境。Processingの開発環境をもとにした「Wiring」から発展した。Arduinoのプログラムも「スケッチ」と呼ばれる

Processing、openFrameworks、Cinder、p5.js、それぞれ言語や得意分野は違いますが、「プログラミングを表現の道具にする」という考え方は共通しています。1つの環境で学んだことは、他の環境でも役に立ちます。

## libprocessing : Processingの新しいコア

### なぜ新しいコアが必要なのか?

Processingが誕生してから25年が経ち、コンピューターの環境は大きく変わりました。現在のProcessing (Java版) には、以下のような課題があります。

- 描画に使用しているOpenGLが古くなり、macOSでは非推奨になっている
- 現在のGPUの性能や機能を、十分に活かすことができない
- 描画の仕組みがJavaと強く結びついていて、他の言語やWebで再利用できない

この課題を解決するために、Processing Foundationが2025年に開発を始めたのが「[libprocessing](https://libprocessing.processingfoundation.org/)」です。

### 何が変化するのか

これまでは、Java版のProcessingとJavaScript版のp5.jsが、それぞれ独立して描画の仕組みを開発してきました。libprocessingは、Processingの描画機能を、言語に依存しない1つの「共通のコア」として作り直します。

![libprocessingの構成](https://raw.githubusercontent.com/tado/sfc-design/main/img/11_libprocessing.svg)

- 言語 : コアは「Rust」で書かれている。ただし、スケッチをRustで書く必要はなく、JavaやPythonなど、好きな言語から利用できる
- 描画 : OpenGLではなく、新しい世代のグラフィックスの標準である「WebGPU」を使用
- 土台 : オープンソースのゲームエンジン「[Bevy](https://bevy.org/)」の機能を活用

大切なのは、circle() やfill() といったProcessingの書き方は変わらないということです。見た目は同じまま、その下で動くエンジンを入れ替えようとしています。

### 新しい機能と改善点

新しいコアによって、これまでは難しかった表現が、Processingの書き方のまま使えるようになります。2026年11月に公開されたバージョン0.4.0には、以下のような機能があります。

- GPUによる大量のパーティクル
- コンピュートシェーダー (GPUを、描画だけではなく計算にも使う)
- 物理ベースの質感 (PBRマテリアル) とライティング
- ブルームなどの、画面全体にかけるエフェクト
- glTF形式の3Dモデルの読み込み
- MIDIによる、シンセサイザーなど外部の音源の演奏

どのくらい性能が変わるのでしょうか? Rust Foundationの[記事](https://rustfoundation.org/media/built-with-rust-processing-foundation/)では、これまで2Dで数千個だった「群れ」のシミュレーションが、GPU上の3Dで数万個まで動かせるようになったことや、100万個の立方体を描画する例が紹介されています。

### 様々な派生プロジェクト

1つのコアを共有して、様々なプロジェクトが同時に進んでいます。

| プロジェクト | 言語 | 内容 |
| --- | --- | --- |
| [libprocessing](https://github.com/processing/libprocessing) | Rust | 全ての土台になる共通のコア |
| [processing-py](https://libprocessing.processingfoundation.org/getting-started/processing-py/) | Python | Pythonでスケッチを書くためのライブラリー。以前の名前は「mewnala」 |
| [Processing 5.0](https://libprocessing.processingfoundation.org/getting-started/processing-5/) | Java | Processingの次期バージョン。従来のOpenGLに加えて、WebGPUの描画を選べるようになる |
| [WebAssembly版](https://libprocessing.processingfoundation.org/getting-started/web/) | JavaScript | libprocessingをWebAssemblyに変換して、ブラウザーで動かす |

Processing 5.0は、まだ正式には公開されていません。試すには、自分でソースコードからビルドする必要があります。WebGPUを使うときは、以下のようにsize() にWEBGPUを指定します。

```java
void setup() {
  size(400, 400, WEBGPU);
}
```

### 現在は実験段階

libprocessingは、まだ研究開発中のプロジェクトです。公式サイトにも、予告なくAPIが変更されること、これが「次のProcessing」になると保証されているわけではないことが明記されています。作品の本番で使うのは慎重に考える必要がありますが、新しい道具が作られていく過程に立ち会える、面白い時期でもあります。

## processing-pyを使ってみる

### processing-pyとは

processing-pyは、libprocessingをPythonから使うためのライブラリーです。Pythonは、AIやデータ分析の分野で広く使われている言語です。processing-pyを使うと、Pythonの豊富なライブラリーと、Processingの視覚表現を組み合わせることができます。

動作環境は以下の通りです (バージョン0.4.0)。

- macOS : Apple Silicon (M1以降)。IntelのMacには非対応
- Windows : 64bit (x64)
- Linux : x86_64

なお、PythonでProcessingのスケッチを書く試みは、これまでにもありました。Java版のProcessingで動く「Processing.py」や、「[py5](https://py5coding.org/)」などです。Webで検索すると、同じprocessing-pyという名前の、2021年以前の別のライブラリーの情報が見つかることもあるので、注意してください。

### uvのインストール

Pythonの環境構築には、「[uv](https://docs.astral.sh/uv/)」というツールを使います。uvは、Python本体のインストール、ライブラリーの管理、プログラムの実行までを、まとめて行ってくれます。あらかじめPythonをインストールしておく必要はありません。

macOS / Linuxの場合は、ターミナルで以下のコマンドを実行します。

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windowsの場合は、PowerShellで以下のコマンドを実行します。

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

インストールが終わったら、ターミナルを開き直して、バージョンが表示されるか確認しましょう。

```bash
uv --version
```

### 方法1 : uvのコマンドでプロジェクトを作る

まずは、コマンドだけで環境を作ってみます。my-sketchというプロジェクトを作って、processing-pyを追加します。

```bash
# プロジェクトを作成
uv init --no-package my-sketch
# プロジェクトのフォルダーに移動
cd my-sketch
# processing-pyを追加
uv add processing-py
```

my-sketchフォルダーの中に、sketch.pyというファイルを作成して、以下のプログラムを書きます。

```python
from processing_py import *

def setup():
    size(400, 400)

def draw():
    background(220)
    circle(mouse_x, mouse_y, 50)

run()
```

最初に比べた、Processingとp5.jsのプログラムのPython版です。以下のコマンドで実行します。

```bash
uv run sketch.py
```

ウィンドウが開いて、マウスの位置に円が描かれたら成功です!

### 方法2 : VS Codeの拡張機能でプロジェクトを作る

毎回コマンドを入力するのは大変なので、VS Codeからプロジェクトを作成して、実行できる拡張機能「[processing-py Project Generator](https://marketplace.visualstudio.com/items?itemName=tadokoro.processing-py-project-generator)」を作りました。この拡張機能もuvを使うので、先にuvをインストールしておいてください。

拡張機能のインストール

1. VS Codeの左側のメニューから「拡張機能」を開く
2. 「processing-py Project Generator」を検索して「インストール」
3. uvをインストールした直後の場合は、VS Codeを再起動する

新規プロジェクトの作成

1. コマンドパレットを開く (macOS : Cmd + Shift + P、Windows : Ctrl + Shift + P)
2. 「processing-py: Create a new processing-py Project」を選択
3. プロジェクトの名前を入力 (例 : my-sketch)
4. プロジェクトを保存するフォルダーを選択
5. Pythonとprocessing-pyが自動的にインストールされるのを待つ
6. 「Open Project」を選択してプロジェクトを開く

sketch.pyが開いたら、エディター右上の▶ボタン (macOS : Cmd + R、Windows : Ctrl + R) で実行します。もう一度実行すると、スケッチが再起動します。

作成されるプロジェクトの中身は、以下のようになっています。

```text
my-sketch/
├── sketch.py       # スケッチ本体
├── assets/         # 画像やサウンドなどの素材
├── pyproject.toml  # 使用するライブラリーの設定
└── .python-version # Pythonのバージョン
```

## Patatapをprocessing-pyで実装する

それでは、[前回](/sfc-design26/10_sfc-design-web.html)p5.jsで作ったPatatapを、processing-pyに変換してみましょう!

### p5.jsとprocessing-pyの違い

関数の名前や役割はほとんど同じですが、JavaScriptとPythonでは文法が異なります。Patatapの変換に必要な違いをまとめました。

| | p5.js (JavaScript) | processing-py (Python) |
| --- | --- | --- |
| ブロック | { } で囲む | : とインデント (字下げ) |
| 名前のつけ方 | noStroke()、mouseX | no_stroke()、mouse_x |
| 画面を作る | createCanvas(800, 600) | size(800, 600) |
| 変数 | let x = 0; | x = 0 |
| コメント | // コメント | # コメント |
| 条件分岐 | else if | elif |
| くりかえし | for (let i = 0; i < 6; i++) | for i in range(6): |
| クラスの初期化 | constructor() | \_\_init\_\_(self) |
| 自分自身 | this.x | self.x |
| オブジェクトの生成 | new Anim_a() | AnimA() |
| 配列の最後に追加 | animation.push(...) | animation.append(...) |
| 配列の先頭を削除 | animation.splice(0, 1) | animation.pop(0) |
| ベクトル | createVector(x, y) | vec2(x, y) |
| 乱数 | random(width) | random.uniform(0, width) |
| 最後の行 | 不要 | run() |

Pythonでは、{ } の代わりに、インデントでプログラムのまとまりを表します。インデントがずれるとエラーになるので、注意してください。

もう1つ、色の指定にも注意が必要です。processing-pyでは、整数と小数で意味が変わります。

- fill(255) : 整数の場合は、0から255の範囲 (p5.jsと同じ)
- fill(1.0) : 小数の場合は、0.0から1.0の範囲

fill(255) もfill(1.0) も白になります。拡張機能のひな形にあるbackground(0.9) は、明るいグレーという意味です。

### 準備

まず、方法1か方法2で、my-patatapという名前のプロジェクトを作ります。

p5.jsでは、p5.soundを使って音を鳴らしました。しかし、processing-py 0.4.0には、まだサウンドの機能がありません。そこで、Pythonのゲーム制作用ライブラリー「[pygame-ce](https://pyga.me/)」の、サウンド再生の機能だけを借りることにします。このように、Pythonの豊富なライブラリーを組み合わせられるのも、processing-pyの魅力です。

プロジェクトのフォルダーで、以下のコマンドを実行します。VS Codeの場合は、メニューの「ターミナル」から「新しいターミナル」を開いて実行してください。

```bash
uv add pygame-ce
```

次に、前回使用した6つの[サウンドファイル](https://x.gd/dfgRV) (se01.wav 〜 se06.wav) を、プロジェクトのassetsフォルダーに入れます。方法1で作成した場合は、assetsフォルダーを自分で作ってください。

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

### キーボードに音を対応させる

前回と同じように、少しずつ作っていきましょう。まずは、a、s、d、f、g、hの6つのキーに音を割り振ります。sketch.pyを以下のように書き換えます。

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


# キーを押した時
def key_pressed():
    # 押されたキーに対応するサウンドを再生
    if key_just_pressed(KEY_A):
        sample[0].play()
    elif key_just_pressed(KEY_S):
        sample[1].play()
    elif key_just_pressed(KEY_D):
        sample[2].play()
    elif key_just_pressed(KEY_F):
        sample[3].play()
    elif key_just_pressed(KEY_G):
        sample[4].play()
    elif key_just_pressed(KEY_H):
        sample[5].play()


run()
```

p5.js版と比べてみましょう。

- 配列は、Pythonでは「リスト」と呼びます。使い方はほとんど同じです
- サウンドの読み込み : loadSound() の代わりに、pygame.mixer.Sound() を使います。その前に、pygame.mixer.init() でサウンドの機能を準備します。読み込みが終わるまで次の行に進まないので、asyncやawaitは必要ありません
- f"assets/se0{i + 1}.wav" : 文字列の中に変数の値を埋め込む書き方です。くりかえしを使って、se01.wavからse06.wavまでを順番に読み込んでいます
- ブラウザーではないので、userStartAudio() も必要ありません

キーの判定は、少し書き方が変わりました。p5.jsでは、keyTyped() の中でif (key === 'a') と書きました。processing-pyでは、キーが押されるとkey_pressed() が呼び出されるので、その中でkey_just_pressed(KEY_A) を使って、どのキーが押されたのかを調べます。

processing-pyにも、最後に押されたキーを記録するkeyという変数があります。しかし、バージョン0.4.0では、key_pressed() が呼び出された後で、keyの値が更新されます。そのため、key_pressed() の中でif key == "a": と書くと、1つ前に押したキーで判定されてしまいます。

### アニメーションを重ねる

次に、アニメーションのクラスを加えて、Patatapを完成させます。前回の最後に作った「アニメーションを重ねる」プログラムを、processing-pyに変換しました。sketch.pyを、以下のように書き換えます。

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


def draw():
    background(0)
    # アニメーションのリストの中身を全て描画
    for anim in animation:
        anim.draw()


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


# Animation D : 正方形が回転しながら大きくなる
class AnimD:
    def __init__(self):
        self.rotate = 0
        self.size = 0
        self.speed = 50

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


# Animation G : 12個の円が、中心から放射状に広がる
class AnimG:
    def __init__(self):
        self.num = 12  # 円の数
        self.distance = 0  # 中心からの距離
        self.speed = 15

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


# Animation H : ランダムな場所に20個の円が現れて、小さくなって消える
class AnimH:
    def __init__(self):
        self.position = []  # 円の位置のリスト
        for i in range(20):
            self.position.append(vec2(random.uniform(0, width), random.uniform(0, height)))
        self.diameter = 200
        self.speed = -4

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

完成!! p5.js版と同じように、キーを押すと、音と一緒にアニメーションが折り重なって再生されます!

![processing-pyで作ったPatatap](https://raw.githubusercontent.com/tado/sfc-design/main/img/11_patatap-py.jpg)

### 変換のポイント

クラスの中身を、p5.js版と並べて比べてみましょう。

p5.js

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

processing-py

```python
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

thisがselfに、constructor() が \_\_init\_\_() に変わっただけで、構造は全く同じです。Pythonでは、クラスの中の関数 (メソッド) の最初の引数に、必ずselfを書きます。

- リストのくりかえし : for anim in animation: と書くと、リストの中身を1つずつ取り出せます。添字のiは必要ありません
- 乱数 : processing-py 0.4.0にはrandom() がないので、Pythonの標準ライブラリーのrandomを使います。from processing_py import * の後にimportしてください
- 画面のサイズ : 前回はウィンドウ全体に表示していましたが、今回は800×600の固定サイズにしています。size() の数値を変えて、好きな大きさに調整してください

前回学んだ、アニメーションをクラスにして配列に入れるという考え方は、言語が変わってもそのまま使えます。プログラミングの基礎を身につけていれば、新しい言語や環境にもすぐに対応できるのです。

### 発展

余裕があれば、以下のような改造にも挑戦してみましょう。

- 前回の課題で作ったアニメーションのクラスを、processing-pyに変換する
- キーと音とアニメーションを増やす
- [サンプル集](https://libprocessing.processingfoundation.org/examples/)を参考にして、大量のパーティクルなど、libprocessingならではの表現を取り入れる

## 今後の展望

libprocessingの[ロードマップ](https://libprocessing.processingfoundation.org/roadmap/)には、これから取り組む内容が公開されています。その一部を紹介します。

- 基礎 : 安定版の公開、ドキュメントの整備、スケッチを実行したまま書き換えられるライブコーディング
- 機能の統合 : サウンド、ビデオ、OSC、物理演算、コンピュータービジョンなど、これまで外部のライブラリーが担ってきた機能をコアに取り込む
- インスタレーション向けの機能 : プロジェクションマッピング、照明やLEDの制御、深度カメラ、XR
- 高度な描画 : レイトレーシング、ボリューム、Gaussian Splatting
- 動作環境の拡大 : デスクトップだけでなく、Web、マイコン、XRへ

p5.jsから、共通のコアとしてlibprocessingを利用することも、構想に含まれています。実現すれば、同じエンジンの上で、Java、Python、JavaScriptのスケッチが動くことになります。ただし、これらは計画であり、全てが実現すると決まっているわけではありません。

Design by Numbersから四半世紀以上、言語や技術は大きく変わりました。しかし、「誰もがスケッチを描くようにプログラミングできるようにする」という目標は変わっていません。

最近では、AIがコードを書いてくれるようになりました。だからこそ、何を作りたいのかを考えること、そして、書いて、動かして、目で見て、また考えるという、スケッチの感覚が、より大切になるのではないでしょうか。みなさんがこの講義で学んだことは、p5.jsの使い方だけではありません。コードで考えて表現する方法です。これからどんな道具が登場しても、その経験はきっと役に立つはずです。

## 関連リンク

歴史

- [Processing](https://processing.org/)
- [Processing : Overview](https://processing.org/overview)
- [p5.js](https://p5js.org/)
- [Design by Numbers](https://dbn.media.mit.edu/)
- [openFrameworks](https://openframeworks.cc/)
- [ofBook : Foreword](https://openframeworks.cc/ofBook/chapters/foreword.html) (openFrameworksが生まれた経緯)
- [Cinder](https://libcinder.org/)

libprocessing

- [libprocessing](https://libprocessing.processingfoundation.org/)
- [libprocessing : Roadmap](https://libprocessing.processingfoundation.org/roadmap/)
- [libprocessing : FAQ](https://libprocessing.processingfoundation.org/faq/)
- [GitHub : processing/libprocessing](https://github.com/processing/libprocessing)
- [Built with Rust: Processing Foundation](https://rustfoundation.org/media/built-with-rust-processing-foundation/)
- [Expanding Processing's Future With a Rust Rendering Engine](https://media.ccc.de/v/lgm-2026-110668-expanding-processing-s-future-with-a-rust-rendering-engine) (Libre Graphics Meeting 2026での講演)

processing-py

- [processing-py : Getting Started](https://libprocessing.processingfoundation.org/getting-started/processing-py/)
- [processing-py : APIリファレンス](https://processing.github.io/libprocessing/)
- [processing-py Project Generator](https://marketplace.visualstudio.com/items?itemName=tadokoro.processing-py-project-generator)
- [uv](https://docs.astral.sh/uv/)
- [pygame-ce](https://pyga.me/)

## 本日の課題

テーマ: 「p5.jsとprocessing-pyを比較して考察」

今回紹介したprocessing-pyとp5.jsを比較して考察してください。あなたは、現在のp5.jsと、次期バージョンとして開発が進んでいるprocessing-pyのどちらがより適していると考えますか? それぞれの利点や欠点についても考察してください。

提出方法は以下の通りです。

- 課題提出フォームに考察した内容を記入
- 提出期限1/7/2027

[課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLSfnsbXv94FjMEXf1cJSZHdfCbKwiAzrCSO-XisqHuNexApYEA/viewform?usp=publish-editor)

## 最終課題

テーマ: 「Patatapを作る」

これまで学んだプログラミング技術を総動員して、[Patatap](https://www.patatap.com/)のように、キーボードからのタイピングで音と映像が同期する作品を制作してください! 第10回「[最終課題へ向けて! - Patatapを作る!](/sfc-design26/10_sfc-design-web.html)」のサンプルをテンプレートとして使って構いません。

提出方法は以下の通りです。最終課題はOpenProcessingに投稿するので、今回のprocessing-pyではなく、p5.jsで制作してください。

- 完成した作品には、(かっこいい) タイトルをつける
- 完成した作品はOpenProcessingに投稿してURLを提出
- 必ずTAGS: [sfc26final](https://openprocessing.org/browse?q=sfc26final&time=anytime&type=tags&offset=0)を入れてください
- 提出フォームで、1月15日 (金) の講義内で課題のプレゼンテーションを希望するかどうかも回答してください
- 提出期限01/14/2027

[最終課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLScvtW_9vj-aofaeqpqY1oIOOaFViUqw6ZrbtPLONJR432shmA/viewform)
