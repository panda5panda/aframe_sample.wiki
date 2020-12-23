## タグ
タグ一覧？についての簡易説明
https://c-geru.com/as_blind_side/2016/07/a-frame02.html

ちょっと細かい説明してるやつ
https://qiita.com/rootx/items/cba61f1f725bd0090307

### scene
グローバルルートオブジェクト
canvasもここに

### assets
プリロード要素を定義する。

## entity
汎用オブジェクト
複数のコンポーネントを持つことができる。

オブジェクトの位置、回転、スケールなどを定義するタグ
タグ自体にコンポーネントを挿入するイメージ。

<a-entity>これ自体に動きや形などはなく、なにもない

<a-entity geometry="primitive: box" material="color: red">
形状を変えるgeommetryとmaterialコンポーネントをつけるとこんな感じ
https://taigayonemoto.hateblo.jp/entry/entity-property


### sky
シーンの背景

### mixin
<a-mixin>で定義し、<a-assets>で配置する。
コンポーネント的な感じ。

idを定義した<a-mixin>を<a-assets>に記述するとそのidを使ってオブジェクトを定義できる。

それを利用する場合は、要素にｉｄをふってmixin属性に上記で定義したidを付与するだけ。
重複した場合は後に指定したものが優先される。

```html
<a-assets>
  <a-mixin id="hoge"></a-mixin>
</a-assets>

<a-scene>
  <a-entity mixin="hoge"></a-entity>
</a-scene>
```

## 属性
### background
背景色

## コンポーネント
### cursor
どこがクリックされたかを検知する。
カーソルの近くにあるentityのdomクリックイベントを発火させたりする。
https://aframe.io/docs/1.1.0/components/cursor.html

rayOrigin: mouse;
はポインタを表示するか

fuse: true
指定時間entityを注視するとカーソルがentityのクリックイベントを発火する。
https://riptutorial.com/ja/aframe/example/31210/%E3%83%92%E3%83%A5%E3%83%BC%E3%82%BA%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E3%82%AB%E3%83%BC%E3%82%BD%E3%83%AB

### raycaster
一定間隔での交差テストを行う。
交差時はentityのイベントを発火する。

交差検知対象はobjects: xxxでセレクタを指定する。
https://aframe.io/docs/1.1.0/components/raycaster.html#example

### geometry
形状を指定する

primitive -> 形状  
translate -> 形状に対する変換
https://aframe.io/docs/0.2.0/components/geometry.html

### material
外見を定義する
色とか

### scale
エンティティの拡大縮小を行う。



## パーティクルコンポーネント
これで何かを降らせることができる
https://www.npmjs.com/package/aframe-particle-system-component

パーティクルコンポーネントをまとめてる記事
https://qiita.com/matsukatsu/items/adec590eddad5510c196



## tag
### a-video
ビデオの挿入

chromeでmp4再生しようとしたらエラーでた。
WebGL: INVALID_VALUE: tex(Sub)Image2D: video visible size is empty