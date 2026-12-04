---
title: "p5.soundでサウンドプログラミング"
date: 2026-11-30T16:03:00+09:00
url: "/sfc-design26/09_sfc-design-web.html"
categories: ["sfc-design26"]
summary: "今回は、p5.js で音を扱ってみます。p5.js で音を扱うためのライブラリー「p5.sound」を使用して、サウンドファイルの再生から、音量のビジュアライズまでを順番に試していきます。 まず始めに、最終課題について紹介します。最終課題では、これまで扱ったプログラミング技術を総動員して、オリジナルの Patatap (のようなもの) を作ります。そのためには、p5.js でサ…"
image: "https://i0.wp.com/raw.githubusercontent.com/tado/sfc-design/main/img/09_slide41.jpg"
---

![周波数に反応する同心円](https://i0.wp.com/raw.githubusercontent.com/tado/sfc-design/main/img/09_slide41.jpg?ssl=1)

今回は、p5.js で音を扱ってみます。p5.js で音を扱うためのライブラリー「p5.sound」を使用して、サウンドファイルの再生から、音量のビジュアライズまでを順番に試していきます。

まず始めに、最終課題について紹介します。最終課題では、これまで扱ったプログラミング技術を総動員して、オリジナルの Patatap (のようなもの) を作ります。そのためには、p5.js でサウンドファイルを再生する必要があります。

次に、ライブラリーとは何かを解説した後、サウンドファイルを読み込んで、マウスのクリックで再生してみます。そして、マウスの位置で再生スピードを変えたり、ローパスフィルターをかけたりして、音をインタラクティブに操作してみましょう。最後に、再生している音の大きさや周波数を解析して、音に反応する図形を描いてみます。

## 本日の課題

テーマ: 「p5.soundを用いて、音を使用した表現をする」

今回学んだ p5.sound を使って、音を使った作品を制作してみましょう! 再生の状態による変化、再生スピードの変化、フィルター、音量の視覚化など、本日の内容を参考にしてください。音と映像がどのように結びつくかを工夫すると、最終課題にもつながる表現になります。次回の授業の冒頭で簡単に作品をいくつか紹介します。

提出方法は以下の通りです。

- 完成した作品には、(かっこいい) タイトルをつける
- 完成した作品はOpenProcessingに投稿してURLを提出
- 必ず TAGS: [sfc261204](https://openprocessing.org/browse?q=sfc261204&time=anytime&type=tags&offset=0) を入れてください
- 前回の[提出作品](https://openprocessing.org/browse?q=sfc261127&time=anytime&type=tags&offset=0)で良いと思った作品を1つ選んでください
- 提出期限 12/10/2026

<!-- 提出フォームのURLを追加 -->
[課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLSeASEYAbYXbdRwEQJOmmHVifxJPcRRbKb2WxiAURuZzXigfdg/viewform?usp=publish-editor)

## スライド資料

<!-- スライド資料へのリンクを追加 -->
[スライド資料: p5.soundでサウンドプログラミング](https://drive.google.com/file/d/17WhSQWjwE69j7A5cIHsbCkutKcGgTo7S/view?usp=sharing)

## 今日の内容

- 最終課題について
- ライブラリー (Library) とは?
- p5.soundライブラリー
- サウンドファイルの追加と再生
- 再生スピードの操作
- フィルターをかける
- 音量を視覚化
- 周波数を視覚化 (FFT)
- 実習

## 最終課題について

最終課題は、これまで扱ったプログラミング技術を総動員して、オリジナルの Patatap (のようなもの) を作ってみます! Patatap は、キーボードを押すと、音と一緒にアニメーションが現れる Web 作品です。

- [Patatap](https://www.patatap.com/)

![Patatap](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide04.jpg)

最終課題を制作するには、p5.js でサウンドファイルを再生する必要があります。今回は、p5.js でのサウンドの扱い方について学んでいきます!

## ライブラリー (Library) とは?

ライブラリー (Library) とは、汎用性の高い複数のプログラムを、再利用可能な形でひとまとまりにしたものです。p5.js では、本体の機能にない様々な追加機能を、ライブラリーとして追加することができます。

- [p5.js Libraries](https://p5js.org/libraries/)

![p5.jsのライブラリー](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide07.jpg)

## p5.soundライブラリー

### サウンドファイルのダウンロード

まずは、今回使用するサウンドファイルを以下からダウンロードしてください。

- [サウンドファイル](https://drive.google.com/file/d/1WQxc3FEkgbchQawPFWKQWqaxLs4Q9Zhz/view?usp=sharing)

### p5.sound

p5.sound ライブラリーは、p5.js で音を扱うためのライブラリーです。サウンドファイルの再生や加工、エフェクト、音の解析などができます。

- [p5.js リファレンス: p5.sound](https://p5js.org/reference/p5.sound/)

![p5.soundのリファレンス](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide10.jpg)

p5.js Web Editor には、最初から p5.sound ライブラリーが含まれているので、そのまま利用できます。

## サウンドファイルの追加と再生

### p5.js Web Editor にサウンドファイルを追加

まず始めに、サウンドファイルを読み込んで再生する簡単なサンプルを作成します。再生するためのサウンドファイルを用意して、p5.js Web Editor の Sketch Files メニューから Upload file を選択します。

![Sketch FilesメニューからUpload fileを選択](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide13.jpg)

Add File ボタンを押してファイルを選択するか、サウンドファイルをドラッグ&ドロップします。

![Add Fileでサウンドファイルを追加](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide14.jpg)

### OpenProcessing にサウンドファイルを追加

OpenProcessing でもサウンドファイルを追加できます。まず、スケッチの設定で p5.sound を有効にします。

![OpenProcessingでp5.soundを有効化](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide15.jpg)

次に、スケッチを一度セーブしてから、Files タブを選択してサウンドファイルをドラッグ&ドロップします。

![OpenProcessingのFilesタブにサウンドファイルを追加](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide16.jpg)

### サウンドファイルを読み込む (async と await)

サウンドファイルの読み込みには、loadSound() を使います。画像の読み込みと同様に、p5.js 2.0 以降では async と await を使って読み込みます。

- setup() の前に *async* をつけると、処理の完了を「待つ」ことができる関数になります
- loadSound() の前に *await* をつけると、サウンドファイルの読み込みが終わるまで待ってから、次の行に進みます

### サウンドファイルを再生する

まずはシンプルに、サウンドファイルをループ再生してみましょう。loop(true) でくりかえし再生するように設定してから、play() で再生を始めます。

- [サウンドファイルを再生する](https://openprocessing.org/@tadokoro/3077060)

```javascript
let mySound;

async function setup() {
    createCanvas(windowWidth, windowHeight);
    mySound = await loadSound('./beat.wav');
    mySound.loop(true);
    mySound.play();
}

function draw() {
    background(220);
}
```

ブラウザーの制限で、画面をクリックするまで音が鳴らないことがあります。その場合は、画面を一度クリックしてみてください。

### クリックで再生

少しだけインタラクションを付加してみます。マウスをクリックするたびに再生と停止を切り替えて、再生している間は背景の色も変化させてみましょう。mousePressed() は、マウスがクリックされたときに呼び出される関数です。ブラウザーは、ユーザーがクリックなどの操作をするまで音を鳴らさないしくみになっているので、mousePressed() の最初で userStartAudio() を実行して、ブラウザーの音声を開始します。userStartAudio() の前に await をつけて、音声の開始が終わるのを待ってから次の行に進みます。await を使うため、mousePressed() の前にも async をつけています。そして、isPlaying() でサウンドが再生中かどうかを調べて、再生中でなければ play() で再生し、再生中なら stop() で停止します。!mySound.isPlaying() の ! は「〜でない」という意味で、「再生中でない」ことを表します。setup() で loop(true) を設定しているので、再生中はサウンドがくりかえし鳴り続けます。

- [クリックで再生](https://openprocessing.org/sketch/1402821)

```javascript
let mySound;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  // サウンドを読み込み、ループ再生を設定する
  mySound = await loadSound('./beat.wav');
  mySound.loop(true);
}

function draw() {
  // 再生中は赤、それ以外は青を表示する
  if (mySound.isPlaying()) {
    background(255, 0, 0);
  } else {
    background(0, 0, 255);
  }
}

async function mousePressed() {
  await userStartAudio();
  // クリックで再生と停止を切り替える
  if (!mySound.isPlaying()) {
    mySound.play();
  } else {
    mySound.stop();
  }
}
```

## 再生スピードの操作

### サウンドの再生に関する関数

p5.SoundFile クラスには、サウンドの再生に関する以下のような関数があります。

- play() : サウンドファイルを一度だけ再生
- loop() : サウンドファイルをループ再生
- jump() : サウンドファイルの指定した場所 (秒) に移動して再生
- rate() : 再生スピードを変更
- amp() : 再生する音量を変更
- stop() : 再生の停止

### マウスの位置で再生スピードを変更

これらの関数を活用してみましょう。例えば、マウスの X 座標で再生スピードを変更してみます。map() で、マウスの X 座標 (0 〜 width) を、再生スピード (0.1 〜 2) に変換して、rate() で適用しています。変数の宣言、setup()、mousePressed() は「クリックで再生」と同じです。

- [マウスでスピードを変更](https://openprocessing.org/sketch/1402824)

```javascript
let mySound;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  // サウンドを読み込み、ループ再生を設定する
  mySound = await loadSound('./beat.wav');
  mySound.loop(true);
}

function draw() {
  // 再生中は赤、それ以外は青を表示する
  if (mySound.isPlaying()) {
    background(255, 0, 0);
  } else {
    background(0, 0, 255);
  }
  //マウスのX座標から再生速度を設定
  let speed = map(mouseX, 0, width, 0.1, 2);
  //サウンドの再生速度を適用
  mySound.rate(speed);
}

async function mousePressed() {
  await userStartAudio();
  // クリックで再生と停止を切り替える
  if (!mySound.isPlaying()) {
    mySound.play();
  } else {
    mySound.stop();
  }
}
```

## フィルターをかける

### フィルター

フィルターは、音の周波数成分を操作して、特定の周波数帯のみを通過させる仕組みです。

- ローパスフィルター : 低音成分のみを通過 (高音をカット)
- ハイパスフィルター : 高音成分のみを通過 (低音をカット)
- バンドパスフィルター : 特定の帯域のみを通過

![フィルターの種類](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide25.jpg)

### ローパスフィルター

マウスの位置でローパスフィルターをかけてみましょう。マウスの X 座標でフィルターの周波数 (カットオフ周波数) を、Y 座標でレゾナンスを変化させます。レゾナンスを上げると、カットオフ周波数のあたりが強調されて、クセのある音になります。

- x座標 : フィルター周波数
- y座標 : レゾナンス

![レゾナンスのあるローパスフィルター](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide26.jpg)

new p5.LowPass() でローパスフィルターを作成します。サウンドファイルの直接の出力を disconnect() で止めて、connect() でフィルターにつなぎ替えることで、フィルターを通った音が聞こえるようになります。フィルターの周波数は freq()、レゾナンスは res() で設定します。

- [ローパスフィルター](https://openprocessing.org/sketch/1402825)

```javascript
let mySound;
let filter;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  // サウンドを読み込み、ループ再生を設定する
  mySound = await loadSound('./beat.wav');
  mySound.loop(true);
  //ローパスフィルターを新規に作成
  filter = new p5.LowPass();
  //サウンドファイルの直接出力を停止
  mySound.disconnect();
  //サウンドをフィルターに接続
  mySound.connect(filter);
}

function draw() {
  // 再生中は赤、それ以外は青を表示する
  if (mySound.isPlaying()) {
    background(255, 0, 0);
  } else {
    background(0, 0, 255);
  }
  //マウスのX座標でフィルターの周波数を設定
  filter.freq(map(mouseX, 0, width, 10, 20000));
  //マウスのY座標でフィルターのレゾナンスを設定
  filter.res(map(mouseY, 0, height, 40, 1));
}

async function mousePressed() {
  await userStartAudio();
  // クリックで再生と停止を切り替える
  if (!mySound.isPlaying()) {
    mySound.play();
  } else {
    mySound.stop();
  }
}
```

## 音量を視覚化

### p5.Amplitude

p5.sound ライブラリーの p5.Amplitude クラスを使うと、再生している音の音量 (ボリューム) をリアルタイムに解析することができます。この機能を利用することで、再生している音の大きさに反応する簡単な視覚化が可能になります。

音量は、そのままの値ではなく RMS ([二乗平均平方根](https://ja.wikipedia.org/wiki/%E4%BA%8C%E4%B9%97%E5%B9%B3%E5%9D%87%E5%B9%B3%E6%96%B9%E6%A0%B9)) をとったほうが、人間の感覚と一致します。getLevel() で、この RMS の値 (0 〜 1) を取得することができます。

### 音量を円の直径に反映

例えば、音量を円の直径に反映させて円を描いてみましょう。setup() で p5.Amplitude を作成して、connect() でサウンドファイルを音量解析に接続します。draw() では、getLevel() で取得した音量を map() で円の直径に変換しています。

- [音量を円の直径に反映](https://openprocessing.org/sketch/1402828)

```javascript
let mySound;
let amp;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  // サウンドを読み込み、ループ再生を設定する
  mySound = await loadSound('./beat.wav');
  mySound.loop(true);
  //新規に音量解析を作成
  amp = new p5.Amplitude();
  // サウンドを音量解析に接続する
  mySound.connect(amp);
}

function draw() {
  background(0);
  // 再生中は音量に応じた円を表示する
  if (mySound.isPlaying()) {
    //サウンドが再生状態だったら
    //音量の二乗平均平方根を求める
    let rms = amp.getLevel();
    //取得した音量を直径にして円を描画
    fill(31, 127, 255);
    noStroke();
    let diameter = map(rms, 0, 1, 10, width);
    circle(width / 2, height / 2, diameter);
  }
}

async function mousePressed() {
  await userStartAudio();
  // クリックで再生と停止を切り替える
  if (!mySound.isPlaying()) {
    mySound.play();
  } else {
    mySound.stop();
  }
}
```

音の大きさに反応する円が描かれます!

![音の大きさに反応する円](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide31.jpg)

## 周波数を視覚化 (FFT)

### p5.FFT

p5.Amplitude では、再生している音全体の大きさを1つの値として取り出しました。p5.sound ライブラリーの p5.FFT クラスを使うと、音を低音から高音までの周波数ごとに分けて、それぞれの強さを調べることができます。

FFT (高速フーリエ変換 : Fast Fourier Transform) は、音の波形を、どの高さ (周波数) の成分がどれくらい含まれているかに分解する計算方法です。音楽プレーヤーのスペクトラムアナライザーのような表示も、この仕組みを使っています。

- new p5.FFT(2048) : 解析の細かさを指定する。512、1024、2048 のような2の累乗で指定し、大きいほど周波数を細かく分けて解析できる
- analyze() : 各帯域の強さを 0 〜 1 の値の配列で返す。配列の最初 (spectrum[0]) がいちばん低い音、最後がいちばん高い音の帯域

### 周波数を同心円で表示する

周波数ごとの強さを、低音を内側、高音を外側にした同心円の輪で表示してみましょう。setup() で p5.FFT を作成して、connect() で再生中のサウンドを解析に入力します。mousePressed() では、サウンドの読み込みが終わる前にクリックしても何もしないように、mySound があるかを確認してから再生と停止を切り替えています。

- [周波数を同心円で表示](https://openprocessing.org/@tadokoro/3077399)

```javascript
let mySound;
let fft;
const bandCount = 96;
const minFrequency = 35;

async function setup() {
  createCanvas(windowWidth, windowHeight);
  // サウンドを読み込み、ループ再生を設定する
  mySound = await loadSound('./beat.wav');
  mySound.loop(true);
  // 高域の細かな変化も拾える解像度で解析する
  fft = new p5.FFT(2048);
  // 再生中の音声をFFT解析へ入力する
  mySound.connect(fft);
}

function draw() {
  background(0);
  if (mySound && fft) {
    // FFTの解析結果から、描画に使う周波数範囲と円の最大サイズを決める
    let spectrum = fft.analyze();
    let nyquist = getAudioContext().sampleRate / 2;
    let upperFrequency = nyquist;
    let maxRadius = min(width, height) * 0.45;

    noFill();
    for (let i = 0; i < bandCount; i++) {
      // 周波数を対数分割し、高域にも均等な描画スペースを割り当てる
      let lowFrequency = minFrequency * pow(upperFrequency / minFrequency, i / bandCount);
      let highFrequency = minFrequency * pow(upperFrequency / minFrequency, (i + 1) / bandCount);
      // 周波数帯に対応するFFT配列の範囲を求め、帯域内で最も強い値を使う
      let firstBin = min(floor(lowFrequency / nyquist * spectrum.length), spectrum.length - 1);
      let lastBin = min(ceil(highFrequency / nyquist * spectrum.length), spectrum.length);
      let energy = 0;
      for (let bin = firstBin; bin < lastBin; bin++) {
        energy = max(energy, spectrum[bin]);
      }
      // 各帯域を中心から外側へ並べ、音の強さを円の見た目に反映する
      let innerRadius = maxRadius * i / bandCount;
      let outerRadius = maxRadius * (i + 1) / bandCount;
      let position = i / (bandCount - 1);
      // FFT出力は0〜1の振幅値なので、高域を補正して表示強度に変換する
      let level = sqrt(min(energy * (1 + 15 * position * position) / 0.1, 1));
      let contrast = min(pow(level * 2, 1.6), 1);

      // 周波数帯が高くなるほど赤系から青系へ色を変え、強さを透明度に反映する
      stroke(min(lerp(255, 31, position) * 2, 255), min(lerp(40, 200, position) * 2, 255), min(lerp(40, 255, position) * 2, 255), map(contrast, 0, 1, 20, 255));
      strokeWeight(max(1, min(2, (outerRadius - innerRadius) * 0.55)));
      // 隣り合う帯域の中間半径に円を描き、同心円状のビジュアライザーにする
      circle(width / 2, height / 2, innerRadius + outerRadius);
    }
  }
}

async function mousePressed() {
  // ブラウザーの音声再生制限を解除してから操作する
  await userStartAudio();
  // クリックで再生と停止を切り替える
  if (!mySound) {
    return;
  }
  if (!mySound.isPlaying()) {
    mySound.play();
  } else {
    mySound.stop();
  }
}
```

draw() では、周波数を96の帯域 (bandCount) に分けて、中心から外側へ輪を1つずつ描いています。

- 帯域の分けかた : 35Hz (minFrequency) から、扱える周波数の上限 (サンプリングレートの半分。ナイキスト周波数 nyquist) までを、pow() を使って対数で96に分けています。対数で分けると、低音から高音まで、人が感じる音の高さに近い間隔で分けられます。どの帯域にも同じ幅の輪 (innerRadius 〜 outerRadius) を割り当てるので、高音の輪も細くなりすぎません
- 帯域の強さ : analyze() の結果 (spectrum) の配列のうち、その帯域の周波数にあたる範囲 (firstBin 〜 lastBin) を求め、その中でいちばん大きい値を帯域の強さ (energy) にしています
- 輪の明るさ : 高音ほど値が小さくなりやすいので、外側の帯域ほど値を大きく補正してから、線の不透明度 (20 〜 255) に変換しています
- 輪の色 : position は帯域の番号を 0 〜 1 の値にしたものです。lerp() で、低音の赤から高音の青へ少しずつ色を変えています
- 輪の描きかた : noFill() で塗りをなくし、内側と外側の半径のまん中を通る円を circle() で描いています。circle() の直径 (innerRadius + outerRadius) は、内側と外側の半径の平均の2倍です

音に合わせて、低音から高音まで、帯域ごとの輪が明るくなったり暗くなったりします。

![周波数に反応する同心円](https://raw.githubusercontent.com/tado/sfc-design/main/img/09_slide41.jpg)

## 関連リンク

- [p5.js Web Editor](https://editor.p5js.org/)
- [p5.js リファレンス](https://p5js.org/reference/)
- [p5.js リファレンス: p5.sound](https://p5js.org/reference/p5.sound/)
- [p5.js リファレンス: map()](https://p5js.org/reference/p5/map/)
- [p5.js リファレンス: mousePressed()](https://p5js.org/reference/p5/mousePressed/)
- [p5.js リファレンス: userStartAudio()](https://p5js.org/reference/p5/userStartAudio/)
- [p5.js リファレンス: p5.FFT](https://p5js.org/reference/p5.sound/p5.FFT/)
- [p5.sound.js (GitHub)](https://github.com/processing/p5.sound.js)
- [Patatap](https://www.patatap.com/)
- [OpenProcessing](https://www.openprocessing.org/)

## 本日の課題

テーマ: 「p5.soundを用いて、音を使用した表現をする」

今回学んだ p5.sound を使って、音を使った作品を制作してみましょう! 再生の状態による変化、再生スピードの変化、フィルター、音量の視覚化など、本日の内容を参考にしてください。音と映像がどのように結びつくかを工夫すると、最終課題にもつながる表現になります。次回の授業の冒頭で簡単に作品をいくつか紹介します。

提出方法は以下の通りです。

- 完成した作品には、(かっこいい) タイトルをつける
- 完成した作品はOpenProcessingに投稿してURLを提出
- 必ず TAGS: [sfc261204](https://openprocessing.org/browse?q=sfc261204&time=anytime&type=tags&offset=0) を入れてください
- 前回の[提出作品](https://openprocessing.org/browse?q=sfc261127&time=anytime&type=tags&offset=0)で良いと思った作品を1つ選んでください
- 提出期限 12/10/2026

<!-- 提出フォームのURLを追加 -->
[課題提出フォーム](https://docs.google.com/forms/d/e/1FAIpQLSeASEYAbYXbdRwEQJOmmHVifxJPcRRbKb2WxiAURuZzXigfdg/viewform?usp=publish-editor)
