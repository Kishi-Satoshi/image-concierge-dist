# image-concierge-dist（配布用）

画像や動画づくりをまとめて任せられる Claude プラグインです。要望を聞き、合う生成AI（OpenAI、muse.ai、meta.ai など）に頼み、必要なら並べて比べ、手直しまで進めます。AI感の出ない、実際に撮ったような仕上がりを目指します。

以前の名前は `image-muse` です。前から使っている方は、下の「image-muse から移るとき」を見てください。

> 個人が作ったプラグインで、Meta 社や、meta.ai・muse.ai の運営元、OpenAI とは関係がありません。「Muse Image」「Muse Video」は Meta の生成AIの名前です。muse.ai の運営元と、使われているモデルは確認できていません。依頼文と参照画像は、使うサービス（標準では、画像は OpenAI。動画、見比べを選んだときの画像、OpenAI が使えないときの画像は muse.ai）に送られます。

## 入れ方
Claude アプリ：「カスタマイズ」の「プラグイン」で「追加」の「マーケットプレイスを追加」を選び、`Kishi-Satoshi/image-concierge-dist` を入れて、`image-concierge` を追加します。

Claude Code：
```
/plugin marketplace add Kishi-Satoshi/image-concierge-dist
/plugin install image-concierge@image-concierge-dist
```

## image-muse から移るとき
名前が変わったので、古い `image-muse` を入れたままだと、更新が正しく届かないことがあります。一度だけ、古いほうを外してから新しいほうを入れてください。これまでの履歴フォルダ `image-muse-history/` は、そのまま使えます。

Claude アプリ：「カスタマイズ」の「プラグイン」で `image-muse` を開いて削除し、「追加」の「マーケットプレイスを追加」から `Kishi-Satoshi/image-concierge-dist` を入れて、`image-concierge` を追加します。

Claude Code：
```
/plugin uninstall image-muse@image-muse-dist
/plugin marketplace remove image-muse-dist
/plugin marketplace add Kishi-Satoshi/image-concierge-dist
/plugin install image-concierge@image-concierge-dist
```

## 更新のしかた（Claude Code）
```
/plugin marketplace update image-concierge-dist
/plugin update image-concierge@image-concierge-dist
```

0.7.0 から、画像の標準は「meta.ai と OpenAI で1枚ずつ」から「OpenAI で1枚（選べば muse.ai と見比べ）」に変わりました。meta.ai は、名前を挙げて頼めば使えます。

## できること
- 「実際に撮った写真に見える」ことを目標にした依頼文づくり（Muse Image 用テンプレート付き）
- 自然な画像を動かす動画、文章からの動画の依頼文づくり（Muse Video 2 用テンプレート付き）
- 新しく作る画像は、題材ごとに OpenAI で1枚作る。最初の質問で選べば、muse.ai でも1枚作り、並べて選べる。meta.ai など、サービスを指定すれば、そちらを優先。どれで作ったかを伏せて並べることもできる
- OpenAI が残高不足や不調で使えないときは、その分を muse.ai で作り、切り替えたことを結果と一緒に伝える（課金やプランの変更はしない）
- 動画は muse.ai で作る（muse.ai での動画作りは、まだ試していません）
- OpenAI だけは有料で、ChatGPT の契約とは別の、API（platform.openai.com）の前払い残高を使う。1枚およそ0.05ドル（2026年12月の実績）。初めて使うときに確認し、使わない場合や残高がない場合は muse.ai で作る
- 使うサービスの標準を変えるときは、作業フォルダの `image-concierge-history/service-choice.md` に書く
- 写真風の仕上がりは、プロのカメラマンが撮ったような「プロ撮影風」が標準。「スナップ風」やほかの雰囲気を指定すれば、そちらを優先。標準そのものを変えるときは、作業フォルダの `image-concierge-history/photo-styles.md` に書く
- 人物の指定がないときに使う、登場人物の標準設定（20代後半〜30代前半の、清潔感のある女性・男性）。依頼のときに人物を指定すれば、そちらを優先。標準そのものを変えるときは、作業フォルダの `image-concierge-history/people-defaults.md` に自分用の設定を書く
- 呼び名で呼べる登場人物4名（「黒髪の女性」「茶髪の女性」「やさしい男性」「誠実な男性」）。「登録の黒髪の女性を受付の場面で」のように頼むと、その人の画像と説明を渡して、同じ人物で別の場面を作るよう依頼する（顔がどこまで同じに保てるかは、まだ確かめていません）。**4名とも生成AIで作った架空の人物で、実在の人物ではありません**。以前の呼び名（A・E・G・J）でも頼めます。新しい別の人かどうかがはっきりしないときは、作る前に選択肢でお聞きします
- AIっぽさを強める禁止語・禁止要素のチェック
- 依頼・レビュー・結果の履歴を `image-concierge-history/` に残す

## 決まりごと
- 外部サービスに依頼文を出す前に、必ず Fable でレビューします。Fable が使えないときは Opus の別モデルを新しい順に使います。どのモデルでもレビューできないときは、依頼を出しません。
- 生成サービスに思考モードがあれば、生成のたびに必ずONにします。ONにできないときは、進める前に確認します。muse.ai の動画と、OpenAI の代わりに muse.ai で作る画像だけは、設定の表示が見つからなければそのまま作り、結果と一緒にお伝えします。OpenAI では、近い設定の「複雑度（complexity）」を High にして、思考モードに当たるものとして扱います。
- 実在の人物（Muse の @ による Instagram アカウント指定を含む）、他社のロゴ・商標、既存のキャラクターは使いません。
- 動画は長さに応じて料金がかかることがあります。料金がかかる操作の前に確認します。OpenAI の画像だけは、初めに了承をもらった範囲（題材ごとに1枚）なら、枚数と見込み額をお伝えしたうえで、毎回は確認せずに作ります。
- 残高の購入、支払い設定の変更、APIキーの作成はしません。APIキーはチャットに貼らないでください。
