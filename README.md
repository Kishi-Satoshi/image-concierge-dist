# image-muse-dist（配布用）

AI感を出さない画像生成を、外部の画像生成サービス（Meta の Muse Image、Pixelcut、Picsart、Morphic など）に依頼する Claude プラグインです。

> Meta 社とは関係のない個人のプラグインです。「Muse」は Meta の画像生成サービスの名前で、このプラグインはその依頼文づくりを手伝います。

## 入れ方（Claude Code）
```
/plugin marketplace add Kishi-Satoshi/image-muse-dist
/plugin install image-muse@image-muse-dist
```

## できること
- 「実際に撮った写真に見える」ことを目標にした依頼文づくり（Muse Image 用テンプレート付き）
- AIっぽさを強める禁止語・禁止要素のチェック
- 依頼・レビュー・結果の履歴を `image-muse-history/` に残す

## 決まりごと
- 外部サービスに依頼文を出す前に、必ず Fable でレビューします。Fable が使えないときは Opus の別モデルを新しい順に使います。どのモデルでもレビューできないときは、依頼を出しません。
- 実在の人物（Muse の @ による Instagram アカウント指定を含む）、他社のロゴ・商標、既存のキャラクターは使いません。
