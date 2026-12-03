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

# デザインとプログラミング 2026<br>p5.soundでサウンドプログラミング

慶應義塾大学環境情報学部
田所 淳

---

## 今日の内容

- 最終課題について
- p5.jsで音を扱ってみる
  - p5.soundライブラリーを使用
  - サウンドファイルの再生から、音量のビジュアライズまで
- 最終課題の内容にも関連してきます!!

---

<!-- _class: bigtxt -->

# 最終課題について

---

## 最終課題について

- 最終課題は、これまで扱ったプログラミング技術を総動員
- オリジナルのPatatap (のようなもの) を作ってみる!
- [https://www.patatap.com/](https://www.patatap.com/)

![height:380](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide04.jpg)

---

## 最終課題について

- 最終課題を制作するには、p5.jsでサウンドファイルを再生する必要あり
- 今回はp5.jsでのサウンドの扱い方について学んでいきます!

---

<!-- _class: bigtxt -->

# ライブラリー (Library) とは?

---

## ライブラリー (Library) とは?

- 汎用性の高い複数のプログラムを再利用可能な形でひとまとまりにしたもの
- p5.jsでは本体の機能にない様々な追加機能を、ライブラリーとして追加可能
- [https://p5js.org/libraries/](https://p5js.org/libraries/)

![height:340](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide07.jpg)

---

<!-- _class: bigtxt -->

# p5.soundライブラリー

---

## p5.soundライブラリー

- とりあえず、サウンドファイルをダウンロード
- サウンドファイル → [Link](https://drive.google.com/file/d/1WQxc3FEkgbchQawPFWKQWqaxLs4Q9Zhz/view?usp=sharing)

---

## p5.soundライブラリー

- p5.soundライブラリーは、p5.jsで音を扱うためのライブラリー
- [https://p5js.org/reference/p5.sound/](https://p5js.org/reference/p5.sound/)

![height:380](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide10.jpg)

---

## p5.soundライブラリー

- p5.js Web Editorには最初からp5.soundライブラリーが含まれている!
- そのまま利用可能

---

<!-- _class: bigtxt -->

# サウンドファイルの追加と再生

---

## サウンドファイルの追加と再生

- まず始めにサウンドファイルを読み込んで再生する簡単なサンプルを作成
- 再生するためのサウンドファイルを用意
- p5.js Web EditorのSketch FilesメニューからUpload fileを選択

![height:340](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide13.jpg)

---

## サウンドファイルの追加と再生

- Add Fileボタンを押してファイルを選択
- または、サウンドファイルをドラッグ&ドロップ

![height:380](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide14.jpg)

---

## サウンドファイルの追加と再生

- OpenProcessingでもサウンドは追加可能
- まずスケッチの設定でp5.soundを有効化する

![height:400](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide15.jpg)

---

## サウンドファイルの追加と再生

- まずスケッチをセーブする
- Filesタブを選択してサウンドファイルをドラッグ&ドロップ

![height:380](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide16.jpg)

---

## サウンドファイルの追加と再生

- まずはシンプルにサウンドファイルを再生してみる
- ループ再生するように
- p5.js 2.0 以降では、画像と同様に async と await を使って読み込む
  - setup() の前に async をつける
  - loadSound() の前に await をつける → 読み込みが終わるまで待ってから、次の行に進む

---

## サウンドファイルの追加と再生

- サウンドファイルの再生

```javascript
let sound;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  background(0);
  //サウンドファイルの読み込みを待つ
  sound = await loadSound('./beat.wav');
  //サウンドをループ再生
  sound.loop();
}
```

> ブラウザーの制限で、画面をクリックするまで音が鳴らないことがある

---

## サウンドファイルの追加と再生

- 少しだけインタラクションを付加してみる
  - マウスをクリックしたら再生
  - 再生している間は、背景の色も変化させてみる

---

## サウンドファイルの追加と再生

- クリックで再生 → [Link](https://openprocessing.org/sketch/1402821)

```javascript
let sound;
let bgcolor;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  bgcolor = color(0, 0, 255);
  //サウンドファイルの読み込みを待つ
  sound = await loadSound('./beat.wav');
}
```

---

## サウンドファイルの追加と再生

- クリックで再生 - draw(), mousePressed()

```javascript
function draw() {
  background(bgcolor);
  //サウンドの再生状態で背景色を変更
  if (sound.isPlaying()) {
    bgcolor = color(255, 0, 0);
  } else {
    bgcolor = color(0, 0, 255);
  }
}

//マウスがクリックされたら再生開始
function mousePressed() {
  sound.play();
}
```

---

<!-- _class: bigtxt -->

# 再生スピードの操作

---

## 再生スピードの操作

- p5.SoundFileクラスのサウンドの再生に関する関数
  - play() : サウンドファイルを一度だけ再生
  - loop() : サウンドファイルをループ再生
  - jump() : サウンドファイルの指定した場所 (秒) に移動して再生
  - rate() : 再生スピードを変更
  - amp() : 再生する音量を変更
  - stop() : 再生の停止
- これらを活用してみる
  - 例えば、マウスの位置で再生スピードを変更

---

## 再生スピードの操作

- マウスでスピードを変更 → [Link](https://openprocessing.org/sketch/1402824)

```javascript
function draw() {
  background(bgcolor);
  //サウンドの再生状態で背景色を変更
  if (sound.isPlaying()) {
    bgcolor = color(255, 0, 0);
  } else {
    bgcolor = color(0, 0, 255);
  }
  //マウスのX座標から再生速度を設定
  let speed = map(mouseX, 0, width, 0.1, 2);
  //サウンドの再生速度を適用
  sound.rate(speed);
}
```

> 変数の宣言、setup()、mousePressed() は「クリックで再生」と同じ

---

<!-- _class: bigtxt -->

# フィルターをかける

---

## フィルターをかける

- フィルター : 音の周波数成分を操作して特定の周波数帯のみを通過させる
  - ローパスフィルター : 低音成分のみを通過 (高音をカット)
  - ハイパスフィルター : 高音成分のみを通過 (低音をカット)
  - バンドパスフィルター : 特定の帯域のみを通過

![height:300](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide25.jpg)

---

## フィルターをかける

- マウスの位置でローパスフィルターをかけてみる
  - x座標 : フィルター周波数
  - y座標 : レゾナンス

![height:330](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide26.jpg)

---

## フィルターをかける

- ローパスフィルター (setup()) → [Link](https://openprocessing.org/sketch/1402825)

```javascript
let sound;
let bgcolor;
let filter;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  bgcolor = color(0, 0, 255);
  //サウンドファイルの読み込みを待つ
  sound = await loadSound('./beat.wav');
  //ローパスフィルターを新規に作成
  filter = new p5.LowPass();
  //サウンドファイルの直接出力を停止
  sound.disconnect();
  //サウンドをフィルターに接続
  sound.connect(filter);
}
```

---

## フィルターをかける

- ローパスフィルター (draw(), mousePressed())

```javascript
function draw() {
  background(bgcolor);
  //サウンドの再生状態で背景色を変更
  if (sound.isPlaying()) {
    bgcolor = color(255, 0, 0);
  } else {
    bgcolor = color(0, 0, 255);
  }
  //マウスのX座標でフィルターの周波数を設定
  filter.freq(map(mouseX, 0, width, 10, 20000));
  //マウスのY座標でフィルターのレゾナンスを設定
  filter.res(map(mouseY, 0, height, 40, 1));
}

//マウスがクリックされたら再生開始
function mousePressed() {
  sound.play();
}
```

---

<!-- _class: bigtxt -->

# 音量を視覚化

---

## 音量を視覚化

- p5.soundライブラリーのp5.Amplitudeクラス
  - 再生している音の音量 (ボリューム) をリアルタイムに解析することができる
  - この機能を利用することで、再生している音の大きさに反応する簡単な視覚化が可能
  - 音量はそのままの値ではなくRMS ([二乗平均平方根](https://ja.wikipedia.org/wiki/%E4%BA%8C%E4%B9%97%E5%B9%B3%E5%9D%87%E5%B9%B3%E6%96%B9%E6%A0%B9)) をとったほうが感覚と一致する
- 例えば、音量を円の直径に反映させて円を描いてみる

---

## 音量を視覚化

- 音量を円の直径に反映 (setup()) → [Link](https://openprocessing.org/sketch/1402828)

```javascript
let sound;
let amp;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  //サウンドファイルの読み込みを待つ
  sound = await loadSound('./beat.wav');
  //新規に音量解析を作成
  amp = new p5.Amplitude();
  //音量解析の入力をファイルからのサウンドに
  amp.setInput(sound);
}
```

---

## 音量を視覚化

- 音量を円の直径に反映 (draw(), mousePressed())

```javascript
function draw() {
  background(0);
  //サウンドが再生状態だったら
  if (sound.isPlaying()) {
    //音量の二乗平均平方根を求める
    let rms = amp.getLevel();
    //取得した音量を直径にして円を描画
    fill(31, 127, 255);
    noStroke();
    let diameter = map(rms, 0, 1, 10, width);
    circle(width / 2, height / 2, diameter);
  }
}

//マウスがクリックされたら再生開始
function mousePressed() {
  sound.play();
}
```

---

## 音量を視覚化

- 音の大きさに反応する円

![height:420](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide31.jpg)

---

<!-- _class: bigtxt -->

# 本日の課題

---

## 本日の課題

- テーマ: 「p5.soundを用いて、音を使用した表現をする」
- 本日の内容を参考に、音を使った作品を制作してください
  - 再生の状態による変化、再生スピードの変化、フィルター、音量の視覚化 など
- OpenProcessingにタイトルをつけて投稿してください!
  - 作品の(かっこいい)タイトルをつけてください!!
  - 投稿したURLをアンケートから提出
  - TAGS: sfc261204 を必ずつけること
  - 前回の[提出作品](https://openprocessing.org/browse?q=sfc261127&time=anytime&type=tags&offset=0)で良いと思った作品を1つ選んでください
