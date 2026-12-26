# adhd-human.com 入稿キュー(自動運用)

adhd-human.com の予約記事の受け渡し用リポジトリ。クラウドの執筆タスクが `queue/<slug>.json` を置き、WordPress側のプラグイン(gh-queue-importer)が定期的に取り込んで予約投稿を作成する。

- ここに置かれる記事はすべて近日中にブログで公開されるものです
- 形式: `{"slug","title","category_id","publish_at"(ISO8601 +09:00),"content"(Gutenbergブロック)}`
- 取り込みの記録はWordPress側が保持(ファイルは消さない)
