# カードバトル

**作業を始める前に必ず `git pull` して、GitHub の最新に合わせる（スマホやクラウドから直接 push されることがあるため）。**

「キャラクター図鑑」に登録したキャラクターで対戦するカードゲーム（スマホ・PC向けWebアプリ）。

**ルール・画面・定数の詳しい仕様は [`仕様.md`](仕様.md) にある。作業の前に必ず読み、仕様を変えたら `仕様.md` と「最終更新」の日付も直す。**

## ファイル
- `index.html` … 本体（HTML・CSS・JS がすべてこの1ファイル。ビルドなし）
- `CB_title@2x.png` … 左上のタイトルロゴ
- `icon_thum.png` … ホーム画面のアイコン兼 Favicon
- `kira_bg.webp` `kira_bg2.webp` `kira_bg3.webp` … キラカードの背景
- `仕様.md` … 仕様書

## 公開
- サイト：https://ske80225-lab.github.io/card-battle/
- リポジトリ：https://github.com/ske80225-lab/card-battle （public、`main` のルートを GitHub Pages で配信）
- `main` に push すると、そのまま公開される。
- Mac では `~/deploy-gh-pages.sh card-battle` でもデプロイできる（フォルダ内の変更を全部コミットして push する）。クラウドにはこのスクリプトがないので、ふつうにコミットして push する。

## データ
- キャラクターは図鑑と同じ Firebase Firestore（プロジェクト `riku-zukan`、コレクション `characters`）から読む。
- **こちらは読み取り専用。** 書き込む処理を足さない。キャラの追加・修正は図鑑のほうで行う。
- 図鑑（リポジトリ `ske80225-lab/riku-zukan`）で `maxHp`・`moves`・`heal`・`imageUrl` の形を変えると、こちらにも影響する。

## 注意
- スマホ用の CSS は `<style>` の最後にまとめてある。途中に置くと基本のスタイルに上書きされる。
- 見た目は図鑑とそろえている。
- リポジトリは公開なので、パスワードや秘密のキーを書かない。
- ユーザーへのメッセージは日本語で書く。
