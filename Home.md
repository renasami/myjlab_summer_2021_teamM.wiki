# Welcome to the myjlab_summer_2021_teamM wiki!
## プロジェクト情報
* 2021夏合宿@オンライン　チームM

## プロダクト情報
- 本番環境: url
- ステージング環境: url <- this is optional

## ドキュメント・資料

## ブランチングポリシー
- ```main```:本番環境にデプロイされるブランチ。 developからのPR(pull request)のみmerge。
- ```develop```:開発用のメインブランチ。ここの上では編集しない。PR(pull request)を作成してください。
mergeはPRのreviewerにassignされた人がコードレビューの後してしまっておk。わかんないことがあれば阿左見まで。
- ブランチは作業毎に変えてね。
- PRは原則15分以内には確認作業に移ってください。
- コンフリクトが発生した時(この人数なので稀だと思うけど)はPRを出した人がコンフリクトの解消をお願いします。
- ブランチの名前は原則frontend/[作業内容] backend/[作業内容]とか。gitflow的には違いますが直感的にはこれがいいかな.
   - ex) frontend/add-new-script ｜  backend/fix-transaction　

### Source treeがおすすめ

### コードレビューに関して
今回PR出された人は確認レベルのコードレビューでOKです。
命名がわかりにくかったり、パフォーマンス上明らかに問題が出そうであれば修正の旨のコメントでいいかと思います。
(for文のネストが深いとか)
わからない記法とかがあれば質問するのは勉強になるしじゃんじゃんやっていこう。

### 本番リリース手順
1. 阿左見: developをmainにmerge
2. 溝口: mainをサーバにdeploy
できればこれを数時間に1回はやりたい。

## アーキテクチャ
- フロントエンド: vue.js javascript
- バックエンド: aws php lalavel

