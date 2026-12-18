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

# デザインとプログラミング 2026<br>最終課題へ向けて! - Patatapを作る!

慶應義塾大学環境情報学部
田所 淳

---

## 今日の内容

- 今まで学んできた内容を総括して、最終課題を制作
  - 形と色
  - アニメーション
  - くりかえし、配列
  - インタラクション
  - サウンド
  - クラス、オブジェクト

---

<!-- _class: bigtxt -->

# 最終課題 : Patatapをつくる!

---

## Patatapをつくる!

- Patatap - Webブラウザーで、音と映像をインタラクティブに操作する作品
- [https://www.patatap.com/](https://www.patatap.com/)

![height:400](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide04.jpg)

---

## Patatapをつくる!

- キーボードのそれぞれのキーに、短い音とシンプルなアニメーション
- 仕組みは単純だが、リズミカルに叩いていると楽器を演奏しているよう
- このPatatapを、p5.jsで再現してみようと思います!

---

<!-- _class: bigtxt -->

# 環境設定・サウンドファイルのアップロード

---

## 環境設定・サウンドファイルのアップロード

- OpenProcessingで制作する場合
- 前回と同じように、スケッチの設定でp5.soundをONにする

![height:400](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide15.jpg)

---

## 環境設定・サウンドファイルのアップロード

- 今日はあらかじめサウンドファイルをアップロードしたテンプレートを用意しました
  - se01.wav 〜 se06.wav の6つのサウンドファイル
- OpenProcessingで制作する場合: 下記のスケッチをForkして使用
  - [https://openprocessing.org/sketch/932615](https://openprocessing.org/sketch/932615)
- VS Codeで制作する場合: 下記のファイル一式をダウンロード
  - [テンプレート一式 (SoundTemplate.zip)](https://drive.google.com/file/d/1ceqksVtkJq0ugEsfgvjfy_3_GJ2Fl68N/view?usp=sharing)
- サウンドファイルのみダウンロード
  - [https://x.gd/dfgRV](https://x.gd/dfgRV)

---

<!-- _class: bigtxt -->

# サウンドの再生

---

## サウンドの再生

- テンプレートの中身: キータイプでサウンド再生
  - 6つのサウンドファイルを、1つの配列 sample にまとめて読み込む
  - キーを押すたびに、その中の1つをランダムに選んで再生する
- keyTyped() : 文字のキーが押されるたびに呼び出される関数

---

## サウンドの再生

- キータイプでサウンド再生 (setup()) → [Link](https://openprocessing.org/sketch/932615)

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
```

---

## サウンドの再生

- キータイプでサウンド再生 (draw()、keyTyped())

```javascript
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

---

## サウンドの再生

- サウンドの読み込みは、前回と同じく async と await を使う
  - p5.js 1.x の preload() は、p5.js 2.0 以降では使えない
  - 古いサンプルに preload() があったら、async と await を使った書き方に直す
- userStartAudio() : ブラウザーの音声を開始する
  - 前回と違い、今回は await をつけない
  - p5.js 2.x では、キーを離すと、押されたキーを記録している変数 key が空になる
  - await で待っている間にキーを離すと、どのキーが押されたのかわからなくなる

---

## インタラクティブにサウンドを再生

- 画面を一度クリックしてから、キータイプしてみる
  - ランダムに音が選択されて鳴るはず
  - 連射しても大丈夫 (音が途切れない)

> 音が鳴らないときは、日本語入力がオンになっていないか確認

---

<!-- _class: bigtxt -->

# キーボードに音を対応させる

---

## キーボードに音を対応させる

- ランダムではなく、キーボードと音を一対一で対応させる
- 音が6つあるので、a、s、d、f、g、h の6つのキーで
- 変数 key に、最後に押されたキーの文字が入っている
  - if文で key の値を調べて、再生するサウンドを切り替える

---

## キーボードに音を対応させる

- キーに対応する音を再生 (keyTyped() 1/2)

```javascript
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
```

> 変数の宣言、setup()、draw() は「キータイプでサウンド再生」と同じ

---

## キーボードに音を対応させる

- キーに対応する音を再生 (keyTyped() 2/2)

```javascript
  } else if (key === 'f') {
    sample[3].play();
  } else if (key === 'g') {
    sample[4].play();
  } else if (key === 'h') {
    sample[5].play();
  }
}
```

---

## キーボードに音を対応させる

- a、s、d、f、g、h それぞれのキーに音が対応したはず
- もちろん音を増やせば、もっとキーを増やせる

---

<!-- _class: bigtxt -->

# キーとビジュアルを対応させる

---

## キーとビジュアルを対応させる

- 音だけでなく視覚的にもキーで変化するようにしてみる
- まずは単純に背景色を変えてみる
  - 背景色を記録する変数 bgColor を用意する
  - キーが押されたら、音の再生と一緒に bgColor の色を変更する
  - colorMode() で HSB に → 色相を60ずつずらして6つの色にする

---

## キーとビジュアルを対応させる

- キーで背景色を変える (setup())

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
```

---

## キーとビジュアルを対応させる

- キーで背景色を変える (draw())

```javascript
function draw() {
  background(bgColor);
}
```

---

## キーとビジュアルを対応させる

- キーで背景色を変える (keyTyped() 1/2)

```javascript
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
```

---

## キーとビジュアルを対応させる

- キーで背景色を変える (keyTyped() 2/2)

```javascript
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

---

## キーとビジュアルを対応させる

- キーを押すと変化する背景色

![height:420](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide19.jpg)

---

<!-- _class: bigtxt -->

# アニメーションを対応させる

---

## アニメーションを対応させる

- いよいよ、Patatapのようにキーにアニメーションを対応させてみます
- 背景色の時のように、keyTyped() の中にアニメーションを入れていく?
  - どんどんコードが複雑になってしまいそう…
- もっと良い方法は無いか?

---

## アニメーションを対応させる

- それぞれのアニメーションを、オブジェクトとして作る (classで実装)
- キーを押すたびに、オブジェクトを入れ替えるようにしてみる!

![height:380](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide22.svg)

---

## アニメーションを対応させる

- プログラムの大枠 (setup()) → [Link](https://openprocessing.org/sketch/2130478)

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
```

---

## アニメーションを対応させる

- プログラムの大枠 (draw())

```javascript
function draw() {
  background(0);
  // アニメーションがあれば描画する
  if (animation) {
    animation.draw();
  }
}
```

---

## アニメーションを対応させる

- プログラムの大枠 (keyTyped() 1/2)

```javascript
function keyTyped() {
  userStartAudio();
  // 音を再生して、アニメーションを入れ替える
  if (key === 'a') {
    sample[0].play();
    animation = new Anim_a();
  } else if (key === 's') {
    sample[1].play();
    animation = new Anim_s();
```

---

## アニメーションを対応させる

- プログラムの大枠 (keyTyped() 2/2)

```javascript
  } else if (key === 'd') {
    sample[2].play();
    animation = new Anim_d();
  } else if (key === 'f') {
    sample[3].play();
    animation = new Anim_f();
  }
}
```

---

## アニメーションを対応させる

- プログラムの大枠 (クラスの骨組み)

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
```

> Anim_s、Anim_d、Anim_f も、同じ形で作る

---

## アニメーションを対応させる

- キーを押すと、new でオブジェクトを生成して animation に入れる
  - 同じキーをもう一度押すと、アニメーションが最初から始まる
- どのクラスも同じ形
  - constructor() でアニメーションを初期化
  - draw() でアニメーションを描画
- 本体の draw() では、どのクラスのオブジェクトでも animation.draw() を実行するだけ

---

## アニメーションを対応させる

- それぞれのキーごとに簡単なアニメーションを作ってみる!
- あまり複雑でなくても面白い (はず)
  - Animation A : 画面の中心から円が広がる
  - Animation S : 画面の左から長方形が伸びる
  - Animation D : 正方形が回転しながら大きくなる
  - Animation F : 画面全体が白く光って、だんだん暗くなる

---

## アニメーションを対応させる

- Animation A : 画面の中心から円が広がる → [Link](https://openprocessing.org/sketch/932628)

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
```

---

## アニメーションを対応させる

- Animation S : 画面の左から長方形が伸びる

```javascript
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
```

---

## アニメーションを対応させる

- Animation D : 正方形が回転しながら大きくなる (constructor())

```javascript
// Animation D
class Anim_d {
  constructor() {
    this.rotate = 0;
    this.size = 0;
    this.speed = 50;
  }
```

---

## アニメーションを対応させる

- Animation D : 正方形が回転しながら大きくなる (draw())

```javascript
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
```

---

## アニメーションを対応させる

- Animation F : 画面全体が白く光って、だんだん暗くなる

```javascript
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

---

## アニメーションを対応させる

- 完成!! それぞれのキーに対応したアニメーションが再生されるはず
- さらにアニメーションを追加して、別のキーに割り振っていきましょう!

![height:400](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide28.jpg)

---

<!-- _class: bigtxt -->

# 複数のアニメーションを重ねる

---

## 複数のアニメーションを重ねる

- Patatapをよく観察してみる
  - 単体のアニメーションが再生されるのではなく、複数が折り重なっている
  - 新たに追加されたアニメーションが上のレイヤーへ
- この仕組みを実装してみる!

---

## 複数のアニメーションを重ねる

- ポイント!
  - アニメーションのオブジェクトを配列として表現する
  - キーが押されたら、push() で配列の最後に追加する
  - 配列の先頭から順番に描画する → 新しいアニメーションほど上に重なる
  - 指定した数よりレイヤーが増えたら、先頭の (いちばん古い) アニメーションを消去

---

## 複数のアニメーションを重ねる

- アニメーションを重ねる (setup()) → [Link](https://openprocessing.org/sketch/932636)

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
```

---

## 複数のアニメーションを重ねる

- アニメーションを重ねる (draw())

```javascript
function draw() {
  background(0);
  //アニメーションの配列の中身を全て描画
  for (let i = 0; i < animation.length; i++) {
    animation[i].draw();
  }
}
```

---

## 複数のアニメーションを重ねる

- アニメーションを重ねる (keyTyped() 1/2)

```javascript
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
```

---

## 複数のアニメーションを重ねる

- アニメーションを重ねる (keyTyped() 2/2)

```javascript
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

---

## 複数のアニメーションを重ねる

- g と h のキーのために、アニメーションを2つ追加
  - Animation G : 12個の円が、中心から放射状に広がる
  - Animation H : ランダムな場所に20個の円が現れて、小さくなって消える
- これまで学んだ、くりかえし、配列、ベクトル、乱数を使う
- Animation A、S、D、F のクラスの下に書き加える

---

## 複数のアニメーションを重ねる

- Animation G : 12個の円が、中心から放射状に広がる (constructor())

```javascript
// Animation G
class Anim_g {
  constructor() {
    this.num = 12; //円の数
    this.distance = 0; //中心からの距離
    this.speed = 15;
  }
```

---

## 複数のアニメーションを重ねる

- Animation G : 12個の円が、中心から放射状に広がる (draw())

```javascript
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
```

---

## 複数のアニメーションを重ねる

- Animation H : 20個の円が小さくなって消える (constructor())

```javascript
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
```

---

## 複数のアニメーションを重ねる

- Animation H : 20個の円が小さくなって消える (draw())

```javascript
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

---

## 複数のアニメーションを重ねる

- 完成!!
- Patatapのようにアニメーションが折り重なって再生されるはず!

![height:400](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide33.jpg)

---

<!-- _class: bigtxt -->

# 課題制作のヒント

---

## 課題制作のヒント

- 制作用のテンプレートを作成しました
- 下記のスケッチをForkして使用してください
- [https://openprocessing.org/sketch/932636](https://openprocessing.org/sketch/932636)

---

## 課題制作のヒント

- 音ファイルの入手先 1
  - Freesound [https://freesound.org/](https://freesound.org/)
  - 様々な音が投稿されている音素材の共有サイト
  - 音ごとにライセンスが異なるので、使用する前に確認すること

---

## 課題制作のヒント

- 音ファイルの入手先 2
  - Dirt Samples - TidalCycles用のサウンドサンプル集
  - [https://github.com/tidalcycles/Dirt-Samples](https://github.com/tidalcycles/Dirt-Samples)
  - ダウンロードは緑色の Code → Download ZIP を選択

![height:300](https://raw.githubusercontent.com/tado/sfc-design/main/img/10_slide37.png)

---

## 課題制作のヒント

- アニメーションを切り替える部分は、テンプレートをそのまま使用
  - setup()、draw()、keyTyped() の部分
- 必ずしも、凝ったアニメーションを作る必要はない
  - シンプルなアニメーションもインタラクティブに変化することで面白くなる
- 何か1つの要素が変化するだけでも
  - 色が変化、大きさが変化、角度が変化、位置が変化 ...etc
- 実際にコーディングしながら解説

---

<!-- _class: bigtxt -->

# 最終課題

---

## 最終課題

- テーマ: 「Patatapを作る」
- キーボードからのタイピングで、音と映像が同期する作品を制作してください
  - 音を入れ替える、アニメーションを作りかえる、キーを増やす など
- OpenProcessingにタイトルをつけて投稿してください!
  - 作品の(かっこいい)タイトルをつけてください!!
  - TAGS: sfc26final を必ずつけること
  - 提出期限: 2027年1月14日 (木)

---

## 最終課題 : 提出方法

- 投稿したURLを、最終課題提出フォームから提出
  - [最終課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLScvtW_9vj-aofaeqpqY1oIOOaFViUqw6ZrbtPLONJR432shmA/viewform)
- フォームで、1月15日 (金) の講義内で課題のプレゼンテーションを希望するかどうかも回答してください
