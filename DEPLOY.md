# BOくんアバター作成アプリ — 公開手順（GitHub → ブラウザで使えるアプリ）

このリポジトリ（README.md の仕様書＋ bo-kun-base.png）を、
誰でもブラウザで開いて使えるWebアプリとして公開するための手順です。

## 全体の流れ

1. Muse でこのリポジトリを clone する
2. Muse に「README.md の仕様でWebアプリを実装して」と指示する
3. 画像生成・動画生成のAPIキーを用意する
4. Vercel（無料枠あり）にデプロイして公開URLを発行する

## 推奨構成（Muse への指示の参考）

- フレームワーク: Next.js（App Router）+ TypeScript
- 画像生成: 参照画像を複数渡せる画像生成API
  （基本画像 bo-kun-base.png ＋ ユーザーのアップロード写真を参照に渡す）
- 動画生成: 画像から動画を生成できるAPI（3D回転動画用）
- ストレージ: アップロード写真と生成結果の保存先
  （例: Vercel Blob / S3互換ストレージ）
- DB: 生成履歴の保存（例: Neon / Supabase の無料枠）
- ホスティング: Vercel（GitHubリポジトリと連携すると push のたびに自動デプロイ）

## APIキーの扱い（重要）

- APIキーはコードに直接書かない。Vercel の Environment Variables に登録する
- `.env.local` は `.gitignore` に入れて、GitHubに上げない
- 公開アプリでは、誰でも生成できる＝API利用料がかかる点に注意。
  必要なら生成回数の制限（レートリミット）やログインを付ける

## デプロイ手順（Vercel）

1. https://vercel.com にGitHubアカウントでログイン
2. 「Add New… → Project」で BO-MAKER リポジトリを Import
3. Environment Variables に画像生成・動画生成・ストレージ・DBのキーを登録
4. Deploy を押すと公開URL（https://bo-maker-xxxx.vercel.app）が発行される
5. 以後は GitHub に push するたびに自動で再デプロイされる

## Muse に最初に投げる指示の例

> README.md と DEPLOY.md を読んで、BOくんアバター作成アプリを
> Next.js で実装してください。基本画像は bo-kun-base.png です。
> 写真アップロード→色付き4面図生成（色付けモード4種＋お願いメモ）、
> 履歴保存、3Dアバター生成（3D画像＋回転動画）まで含めてください。
> APIキーは環境変数から読む形にして、.env.example も作ってください。
