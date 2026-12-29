# image-muse-dist（配布用）

AI感を出さない画像・動画の生成を、外部の生成サービス（Meta の Muse Image・Muse Video、Pixelcut、Picsart、Morphic など）に依頼する Claude プラグインです。

> Meta 社とは関係のない個人のプラグインです。「Muse」は Meta の生成AIの名前で、このプラグインはその画像・動画生成への依頼文づくりを手伝います。

## 入れ方（Claude Code）
```
/plugin marketplace add Kishi-Satoshi/image-muse-dist
/plugin install image-muse@image-muse-dist
```

## 更新のしかた（Claude Code）
```
/plugin marketplace update image-muse-dist
/plugin update image-muse@image-muse-dist
```

## できること
- 「実際に撮った写真に見える」ことを目標にした依頼文づくり（Muse Image 用テンプレート付き）
- 自然な画像を動かす動画、文章からの動画の依頼文づくり（Muse Video 2 用テンプレート付き）
- 写真風の仕上がりは、プロのカメラマンが撮ったような「プロ撮影風」が標準。「スナップ風」やほかの雰囲気を指定すれば、そちらを優先。標準そのものを変えるときは、作業フォルダの `image-muse-history/photo-styles.md` に書く
- 人物の指定がないときに使う、登場人物の標準設定（20代後半〜30代前半の、清潔感のある女性・男性）。依頼のときに人物を指定すれば、そちらを優先。標準そのものを変えるときは、作業フォルダの `image-muse-history/people-defaults.md` に自分用の設定を書く
- AIっぽさを強める禁止語・禁止要素のチェック
- 依頼・レビュー・結果の履歴を `image-muse-history/` に残す

## 決まりごと
- 外部サービスに依頼文を出す前に、必ず Fable でレビューします。Fable が使えないときは Opus の別モデルを新しい順に使います。どのモデルでもレビューできないときは、依頼を出しません。
- 生成サービスに思考モードがあれば、生成のたびに必ずONにします。ONにできないときは、進める前に確認します。
- 実在の人物（Muse の @ による Instagram アカウント指定を含む）、他社のロゴ・商標、既存のキャラクターは使いません。
- 動画は長さに応じて料金がかかることがあります。料金がかかる操作の前に確認します。
