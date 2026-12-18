---
title: "最終課題へ向けて! - Patatapを作る!"
date: 2026-12-08T15:50:00+09:00
url: "/sfc-design26/10_sfc-design-web.html"
categories: ["sfc-design26"]
summary: "今回は、これまでに学んだ内容を総括して、最終課題の制作を始めます。最終課題では、キーボードを押すと音と一緒にアニメーションが現れる Web 作品「Patatap」のような作品を、p5.js で作ります。 まず始めに、複数のサウンドファイルを読み込んで、キーを押すと音が鳴るようにします。次に、キーと音を一対一で対応させて、さらに背景の色も変化させてみます。 そして、キーごとのア…"
image: "https://i0.wp.com/raw.githubusercontent.com/tado/sfc-design/main/img/10_slide33.jpg"
---

![折り重なるアニメーション](https://i0.wp.com/raw.githubusercontent.com/tado/sfc-design/main/img/10_slide33.jpg?ssl=1)

今回は、これまでに学んだ内容を総括して、最終課題の制作を始めます。最終課題では、キーボードを押すと音と一緒にアニメーションが現れる Web 作品「Patatap」のような作品を、p5.js で作ります。

まず始めに、複数のサウンドファイルを読み込んで、キーを押すと音が鳴るようにします。次に、キーと音を一対一で対応させて、さらに背景の色も変化させてみます。

そして、キーごとのアニメーションをクラスとして作り、キーを押すたびにオブジェクトを入れ替えて、音と動きを対応させます。最後に、オブジェクトを配列に入れて、複数のアニメーションが折り重なるように発展させます。

## 最終課題

テーマ: 「Patatapを作る」

これまで学んだプログラミング技術を総動員して、[Patatap](https://www.patatap.com/) のように、キーボードからのタイピングで音と映像が同期する作品を制作してください! 今回のサンプルをテンプレートとして使って構いません。音を入れ替えたり、アニメーションを作りかえたり、キーを増やしたりして、自分だけの Patatap にしてください。

提出方法は以下の通りです。

- 完成した作品には、(かっこいい) タイトルをつける
- 完成した作品は OpenProcessing に投稿して URL を提出
- 必ず TAGS: [sfc26final](https://openprocessing.org/browse?q=sfc26final&time=anytime&type=tags&offset=0) を入れてください
- 提出フォームで、1月15日 (金) の講義内で課題のプレゼンテーションを希望するかどうかも回答してください
- 提出期限 01/14/2027

[最終課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLScvtW_9vj-aofaeqpqY1oIOOaFViUqw6ZrbtPLONJR432shmA/viewform)

## スライド資料

<!-- スライド資料へのリンクを追加 -->
[スライド資料: 最終課題へ向けて! - Patatapを作る!](https://drive.google.com/file/d/1CR3_2p7Je3eLqf1tVpD5JlmyPI4J68yP/view?usp=sharing)

## 今日の内容

今まで学んできた内容を総括して、最終課題を制作します。

- 形と色
- アニメーション
- くりかえし、配列
- インタラクション
- サウンド
- クラス、オブジェクト

これらを使って、以下の順番で Patatap を作っていきます。

- 最終課題 : Patatapをつくる!
- 環境設定・サウンドファイルのアップロード
- サウンドの再生
- キーボードに音を対応させる
- キーとビジュアルを対応させる
- アニメーションを対応させる
- 複数のアニメーションを重ねる
- 課題制作のヒント
- 実習

## 最終課題 : Patatapをつくる!

Patatap は、Web ブラウザーで、音と映像をインタラクティブに操作する作品です。キーボードのそれぞれのキーに、短い音とシンプルなアニメーションが割り振られています。仕組みは単純ですが、キーをリズミカルに叩いていると、楽器を演奏しているような気分になります。まずは実際に触ってみましょう。

- [Patatap](https://www.patatap.com/)

![Patatap](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide04.jpg)

この Patatap を、p5.js で再現してみようと思います!

## 環境設定・サウンドファイルのアップロード

### p5.sound を有効にする

OpenProcessing で制作する場合は、前回と同じように、スケッチの設定で p5.sound を ON にします。

![OpenProcessingでp5.soundを有効化](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide15.jpg)

### テンプレート

今日は、あらかじめ6つのサウンドファイル (se01.wav 〜 se06.wav) をアップロードしたテンプレートを用意しました。

- OpenProcessingで制作する場合 : 下記のスケッチをForkして使用
  - [サウンド再生テンプレート](https://openprocessing.org/sketch/932615)
- VS Codeで制作する場合 : 下記のファイル一式をダウンロード
  - [テンプレート一式](https://drive.google.com/file/d/1ceqksVtkJq0ugEsfgvjfy_3_GJ2Fl68N/view?usp=sharing)
- サウンドファイルのみダウンロード
  - [サウンドファイル](https://x.gd/dfgRV)

## サウンドの再生

### キータイプでサウンドを再生

テンプレートの中身を見ていきましょう。6つのサウンドファイルを読み込んで、キーを押すたびに、その中の1つをランダムに選んで再生しています。

- [キータイプでサウンド再生](https://openprocessing.org/sketch/932615)

```javascript
// サウンドファイルを格納する配列
let sample = [];

async function setup() {
  createCanvas(windowWidth, windowHeight);
  // サウンドファイルを読み込む
  sample[0] = await loadSound('./se01.wav');
  sample[1] = await loadSound('./se02.wav');
  sample[2] = await loadSound('./se03.wav');
  sample[3] = await loadSound('./se04.wav');
  sample[4] = await loadSound('./se05.wav');
  sample[5] = await loadSound('./se06.wav');
}

function draw() {
  background(220);
}

// キーボードが押された時の処理
function keyTyped() {
  // ブラウザーの音声を開始する
  userStartAudio();
  // 0から5のランダムな整数を生成
  let num = int(random(6));
  // ランダムに選ばれたサウンドを再生
  sample[num].play();
}
```

前回の p5.sound の内容を、複数のサウンドファイルとキーボードに応用しています。

- サウンドの配列 : 6つのサウンドを、sample という1つの配列にまとめています。sample[0] から sample[5] まで、番号 (添字) を指定して再生できます
- サウンドの読み込み : 前回と同じく、setup() の前に async、loadSound() の前に await をつけます。全ての読み込みが終わってから draw() が始まります
- keyTyped() : 文字のキーが押されるたびに呼び出される関数です。キーを押し続けている間は、くりかえし呼び出されません
- userStartAudio() : 前回の mousePressed() と同じように、keyTyped() の最初で実行して、ブラウザーの音声を開始します。ただし、今回は await をつけません。p5.js 2.x では、キーを離すと、押されたキーを記録している変数 key が空になります。await で待っている間にキーを離すと、どのキーが押されたのかわからなくなってしまうからです。最初のキーを押したときに、コンソールに AudioContext についての警告が1回表示されますが、音は鳴るので気にしなくて大丈夫です

なお、p5.js 1.x では preload() という関数でサウンドを読み込んでいましたが、p5.js 2.0 以降では preload() は使えなくなりました。Web で見つけた古いサンプルに preload() があったら、上のように async と await を使った書き方に直してください。

### インタラクティブにサウンドを再生

実行したら、画面を一度クリックしてから、キーボードをタイプしてみましょう。ランダムに音が選択されて鳴るはずです。play() を実行するたびに新しく音が重なって再生されるので、キーを連射しても音が途切れません。

音が鳴らないときは、日本語入力がオンになっていないか確認してください。日本語入力がオンのままだと、keyTyped() が呼び出されないことがあります。

## キーボードに音を対応させる

次は、ランダムではなく、キーボードと音を一対一で対応させてみましょう。音が6つあるので、a、s、d、f、g、h の6つのキーに割り振ります。

p5.js では、最後に押されたキーの文字が key という変数に入っています。keyTyped() の中で、if文を使って key の値を調べて、再生するサウンドを切り替えます。

```javascript
// サウンドファイルを格納する配列
let sample = [];

async function setup() {
  createCanvas(windowWidth, windowHeight);
  // サウンドファイルを読み込む
  sample[0] = await loadSound('./se01.wav');
  sample[1] = await loadSound('./se02.wav');
  sample[2] = await loadSound('./se03.wav');
  sample[3] = await loadSound('./se04.wav');
  sample[4] = await loadSound('./se05.wav');
  sample[5] = await loadSound('./se06.wav');
}

function draw() {
  background(220);
}

// キーボードが押された時の処理
function keyTyped() {
  userStartAudio();
  // 押されたキーに対応するサウンドを再生
  if (key === 'a') {
    sample[0].play();
  } else if (key === 's') {
    sample[1].play();
  } else if (key === 'd') {
    sample[2].play();
  } else if (key === 'f') {
    sample[3].play();
  } else if (key === 'g') {
    sample[4].play();
  } else if (key === 'h') {
    sample[5].play();
  }
}
```

a、s、d、f、g、h それぞれのキーに音が対応しました! もちろん、サウンドファイルを増やせば、もっとキーを増やすことができます。

## キーとビジュアルを対応させる

音だけでなく、視覚的にもキーで変化するようにしてみましょう。まずは単純に背景色を変えてみます。

背景色を記録する変数 bgColor を用意して、キーが押されたときに、音の再生と一緒に bgColor の色を変更します。draw() では、background(bgColor) で背景を塗りつぶすだけです。colorMode() で色の指定方法を HSB に変えているので、色相 (0 〜 360) を 60 ずつずらすだけで、6つの異なる色になります。

```javascript
let sample = [];
let bgColor; // 背景色

async function setup() {
  createCanvas(windowWidth, windowHeight);
  colorMode(HSB, 360, 100, 100, 100);
  bgColor = color(0, 0, 0);
  sample[0] = await loadSound('./se01.wav');
  sample[1] = await loadSound('./se02.wav');
  sample[2] = await loadSound('./se03.wav');
  sample[3] = await loadSound('./se04.wav');
  sample[4] = await loadSound('./se05.wav');
  sample[5] = await loadSound('./se06.wav');
}

function draw() {
  background(bgColor);
}

// キーを押した時
function keyTyped() {
  userStartAudio();
  // キーに対応した音を再生、背景色を変更
  if (key === 'a') {
    sample[0].play();
    bgColor = color(0, 100, 100);
  } else if (key === 's') {
    sample[1].play();
    bgColor = color(60, 100, 100);
  } else if (key === 'd') {
    sample[2].play();
    bgColor = color(120, 100, 100);
  } else if (key === 'f') {
    sample[3].play();
    bgColor = color(180, 100, 100);
  } else if (key === 'g') {
    sample[4].play();
    bgColor = color(240, 100, 100);
  } else if (key === 'h') {
    sample[5].play();
    bgColor = color(300, 100, 100);
  }
}
```

キーを押すと、音と一緒に背景色が変化します。

![キーを押すと変化する背景色](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide19.jpg)

## アニメーションを対応させる

### アニメーションをオブジェクトにする

いよいよ、Patatap のように、キーにアニメーションを対応させてみます。背景色のときのように、keyTyped() の中にアニメーションの処理を書いていくと、どんどんコードが複雑になってしまいそうです… もっと良い方法は無いでしょうか?

ここで、オブジェクト指向プログラミング (OOP) の出番です! それぞれのアニメーションを、クラス (class) として作ります。そして、キーを押すたびに、animation という変数に入れるオブジェクトを入れ替えるようにしてみましょう。

![キーを押すたびにanimationのオブジェクトを入れ替える](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide22.svg)

### プログラムの大枠

まず、プログラムの大枠を作ります。ここでは、a、s、d、f の4つのキーに、Anim_a、Anim_s、Anim_d、Anim_f の4つのクラスを対応させます。

- [プログラムの大枠](https://openprocessing.org/sketch/2130478)

```javascript
let sample = [];
let animation; // 現在のアニメーション

async function setup() {
  createCanvas(windowWidth, windowHeight);
  sample[0] = await loadSound('./se01.wav');
  sample[1] = await loadSound('./se02.wav');
  sample[2] = await loadSound('./se03.wav');
  sample[3] = await loadSound('./se04.wav');
}

function draw() {
  background(0);
  // アニメーションがあれば描画する
  if (animation) {
    animation.draw();
  }
}

function keyTyped() {
  userStartAudio();
  // 音を再生して、アニメーションを入れ替える
  if (key === 'a') {
    sample[0].play();
    animation = new Anim_a();
  } else if (key === 's') {
    sample[1].play();
    animation = new Anim_s();
  } else if (key === 'd') {
    sample[2].play();
    animation = new Anim_d();
  } else if (key === 'f') {
    sample[3].play();
    animation = new Anim_f();
  }
}
```

キーを押すと、new でアニメーションのオブジェクトを生成して、animation に入れています。同じキーをもう一度押したときも、新しいオブジェクトが生成されるので、アニメーションが最初から始まります。draw() では、animation の中身がどのクラスのオブジェクトでも、animation.draw() を実行するだけです。プログラムを開始した直後は animation がまだ空なので、if (animation) で、中身があるかどうかを確認しています。

続けて、4つのクラスの骨組みを書きます。どのクラスも、constructor() でアニメーションを初期化して、draw() でアニメーションを描画する、という同じ形をしています。

```javascript
// Animation A
class Anim_a {
  constructor() {
    //アニメーションAの初期化
  }
  draw() {
    //アニメーションAの描画
  }
}

// Animation S
class Anim_s {
  constructor() {
    //アニメーションSの初期化
  }
  draw() {
    //アニメーションSの描画
  }
}

// Animation D
class Anim_d {
  constructor() {
    //アニメーションDの初期化
  }
  draw() {
    //アニメーションDの描画
  }
}

// Animation F
class Anim_f {
  constructor() {
    //アニメーションFの初期化
  }
  draw() {
    //アニメーションFの描画
  }
}
```

### アニメーションを作る

この骨組みの中に、キーごとの簡単なアニメーションを作ってみましょう! あまり複雑でなくても面白い (はず) です。

- Animation A : 画面の中心から円が広がる
- Animation S : 画面の左から長方形が伸びる
- Animation D : 正方形が回転しながら大きくなる
- Animation F : 画面全体が白く光って、だんだん暗くなる

4つのクラスを、以下のように書き換えます。プログラムの大枠 (setup()、draw()、keyTyped()) はそのままです。

- [アニメーションを対応させる](https://openprocessing.org/sketch/932628)

```javascript
// Animation A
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

// Animation S
class Anim_s {
  constructor() {
    this.width = 0;
    this.speed = 80;
  }
  draw() {
    noStroke();
    fill(255, 0, 0);
    rect(0, 0, this.width, height);
    this.width += this.speed;
  }
}

// Animation D
class Anim_d {
  constructor() {
    this.rotate = 0;
    this.size = 0;
    this.speed = 50;
  }
  draw() {
    push();
    fill(255, 255, 0);
    noStroke();
    translate(width / 2, height / 2);
    rotate(radians(this.rotate));
    rectMode(CENTER);
    rect(0, 0, this.size, this.size);
    pop();
    this.rotate += this.speed;
    this.size += this.speed;
  }
}

// Animation F
class Anim_f {
  constructor() {
    this.bgColor = 255;
    this.speed = -2;
  }
  draw() {
    noStroke();
    fill(this.bgColor);
    rect(0, 0, width, height);
    this.bgColor += this.speed;
  }
}
```

どのアニメーションも、draw() の最後で、プロパティーの値に this.speed を足しているだけです。このように値を少しずつ変化させることで、動きが生まれます。Animation D では、translate() と rotate() で座標を変化させているので、push() と pop() で囲んで、他の描画に影響しないようにしています。

完成!! それぞれのキーに対応したアニメーションが再生されます。

![キーに対応したアニメーション](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide28.jpg)

さらにアニメーションを追加して、別のキーに割り振っていきましょう!

## 複数のアニメーションを重ねる

### Patatapをよく観察してみる

もう一度、Patatap をよく観察してみましょう。1つのアニメーションだけが再生されるのではなく、複数のアニメーションが折り重なっています。そして、新たに追加されたアニメーションが、上のレイヤーに表示されます。この仕組みを実装してみましょう!

ポイントは以下の2つです。

- アニメーションのオブジェクトを配列として表現する
- 指定した数よりレイヤーが増えたら、配列の先頭の (いちばん古い) アニメーションを消去する

### アニメーションを重ねる

animation を配列にして、キーが押されるたびに、push() で配列の最後に新しいオブジェクトを追加します。draw() では、配列の先頭から順番に、全てのアニメーションを描画します。後から描いたものが上に重なるので、新しいアニメーションほど上のレイヤーになります。

- [アニメーションを重ねる](https://openprocessing.org/sketch/932636)

```javascript
let sample = [];
let animation = []; //アニメーションの配列
const maxAnim = 6; //重ねるアニメーションの最大数

async function setup() {
  createCanvas(windowWidth, windowHeight);
  sample[0] = await loadSound('./se01.wav');
  sample[1] = await loadSound('./se02.wav');
  sample[2] = await loadSound('./se03.wav');
  sample[3] = await loadSound('./se04.wav');
  sample[4] = await loadSound('./se05.wav');
  sample[5] = await loadSound('./se06.wav');
}

function draw() {
  background(0);
  //アニメーションの配列の中身を全て描画
  for (let i = 0; i < animation.length; i++) {
    animation[i].draw();
  }
}

function keyTyped() {
  userStartAudio();
  if (key === 'a') {
    sample[0].play();
    animation.push(new Anim_a());
  } else if (key === 's') {
    sample[1].play();
    animation.push(new Anim_s());
  } else if (key === 'd') {
    sample[2].play();
    animation.push(new Anim_d());
  } else if (key === 'f') {
    sample[3].play();
    animation.push(new Anim_f());
  } else if (key === 'g') {
    sample[4].play();
    animation.push(new Anim_g());
  } else if (key === 'h') {
    sample[5].play();
    animation.push(new Anim_h());
  }
  //アニメーションの最大数を超えていたら
  if (animation.length > maxAnim) {
    //一番古いアニメーションを消す
    animation.splice(0, 1);
  }
}
```

キーを押し続けると、配列の中のオブジェクトがどんどん増えていきます。そこで、maxAnim (6個) を超えたら、splice(0, 1) で、配列の0番目から1個、つまり一番古いアニメーションを取り除いています。

### アニメーションを追加する

g と h のキーのために、アニメーションを2つ追加します。先ほどの4つのクラス (Anim_a、Anim_s、Anim_d、Anim_f) の下に、以下のクラスを書き加えてください。

- Animation G : 12個の円が、中心から放射状に広がる
- Animation H : ランダムな場所に20個の円が現れて、小さくなって消える

```javascript
// Animation G
class Anim_g {
  constructor() {
    this.num = 12; //円の数
    this.distance = 0; //中心からの距離
    this.speed = 15;
  }
  draw() {
    push();
    noStroke();
    fill(0, 255, 127);
    translate(width / 2, height / 2);
    //円を放射状に並べる
    for (let i = 0; i < this.num; i++) {
      rotate(TWO_PI / this.num);
      circle(this.distance, 0, 100);
    }
    pop();
    this.distance += this.speed;
  }
}

// Animation H
class Anim_h {
  constructor() {
    this.position = []; //円の位置の配列
    for (let i = 0; i < 20; i++) {
      this.position.push(createVector(random(width), random(height)));
    }
    this.diameter = 200;
    this.speed = -4;
  }
  draw() {
    //直径が0になるまで描画
    if (this.diameter > 0) {
      noStroke();
      fill(255);
      for (let i = 0; i < this.position.length; i++) {
        let p = this.position[i];
        circle(p.x, p.y, this.diameter);
      }
      this.diameter += this.speed;
    }
  }
}
```

これまで学んだ for文によるくりかえしや、配列、ベクトル、乱数を使うと、複数の図形が動くアニメーションも作れます。

完成!! Patatap のように、アニメーションが折り重なって再生されます!

![折り重なるアニメーション](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide33.jpg)

## 課題制作のヒント

### 制作用のテンプレート

最終課題の制作用のテンプレートとして、アニメーションを重ねるサンプルを使ってください。下記のスケッチを Fork して使用します。

- [制作テンプレート](https://openprocessing.org/sketch/932636)

### 音ファイルの入手先

自分で録音した音や、作成した音を使うこともできます。また、以下のようなサイトから音ファイルを入手することもできます。

- [Freesound](https://freesound.org/) : 様々な音が投稿されている音素材の共有サイト。音ごとにライセンスが異なるので、使用する前に確認してください
- [Dirt Samples](https://github.com/tidalcycles/Dirt-Samples) : TidalCycles用のサウンドサンプル集。ダウンロードするには、緑色の Code ボタンから Download ZIP を選択します

![Dirt Samplesのダウンロード](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide37.png)

### アニメーション制作の考え方

アニメーションを切り替える部分 (setup()、draw()、keyTyped()) は、テンプレートをそのまま使用して構いません。アニメーションのクラスを作ることに集中しましょう。

必ずしも、凝ったアニメーションを作る必要はありません。シンプルなアニメーションも、音と一緒にインタラクティブに変化することで面白くなります。何か1つの要素が変化するだけでも、アニメーションになります。

- 色が変化
- 大きさが変化
- 角度が変化
- 位置が変化
- ...etc

## 関連リンク

- [Patatap](https://www.patatap.com/)
- [p5.js Web Editor](https://editor.p5js.org/)
- [p5.js リファレンス](https://p5js.org/reference/)
- [p5.js リファレンス: p5.sound](https://p5js.org/reference/p5.sound/)
- [p5.js リファレンス: keyTyped()](https://p5js.org/reference/p5/keyTyped/)
- [p5.js リファレンス: key](https://p5js.org/reference/p5/key/)
- [p5.js リファレンス: userStartAudio()](https://p5js.org/reference/p5/userStartAudio/)
- [p5.js リファレンス: colorMode()](https://p5js.org/reference/p5/colorMode/)
- [p5.js リファレンス: class](https://p5js.org/reference/p5/class/)
- [p5.js リファレンス: rotate()](https://p5js.org/reference/p5/rotate/)
- [MDN: Array.prototype.splice()](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/splice)
- [Freesound](https://freesound.org/)
- [Dirt Samples](https://github.com/tidalcycles/Dirt-Samples)
- [OpenProcessing](https://www.openprocessing.org/)

## 最終課題

テーマ: 「Patatapを作る」

これまで学んだプログラミング技術を総動員して、[Patatap](https://www.patatap.com/) のように、キーボードからのタイピングで音と映像が同期する作品を制作してください! 今回のサンプルをテンプレートとして使って構いません。音を入れ替えたり、アニメーションを作りかえたり、キーを増やしたりして、自分だけの Patatap にしてください。

提出方法は以下の通りです。

- 完成した作品には、(かっこいい) タイトルをつける
- 完成した作品は OpenProcessing に投稿して URL を提出
- 必ず TAGS: [sfc26final](https://openprocessing.org/browse?q=sfc26final&time=anytime&type=tags&offset=0) を入れてください
- 提出フォームで、1月15日 (金) の講義内で課題のプレゼンテーションを希望するかどうかも回答してください
- 提出期限 01/14/2027

[最終課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLScvtW_9vj-aofaeqpqY1oIOOaFViUqw6ZrbtPLONJR432shmA/viewform)
