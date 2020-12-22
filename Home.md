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


## パーティクルコンポーネント
これで何かを降らせることができる
https://www.npmjs.com/package/aframe-particle-system-component

パーティクルコンポーネントをまとめてる記事
https://qiita.com/matsukatsu/items/adec590eddad5510c196