# Webサイト公開手順マニュアル

作成した「木漏れ日旅館」のWebサイトをインターネット上に公開する簡単な手順を解説します。
すでにGitHubにコードがあるため、以下の3つの方法がおすすめです。

## 方法1: GitHub Pages (最も簡単)
GitHubの機能を使って、無料でWebサイトを公開できます。

1.  GitHubのリポジトリページ (https://github.com/kazuhirotaga/hotelwebDemo) を開きます。
2.  上部のタブから **「Settings」** (設定) をクリックします。
3.  左側のサイドバーから **「Pages」** をクリックします。
4.  **「Build and deployment」** セクションの **「Source」** で **「Deploy from a branch」** を選択します。
5.  **「Branch」** の項目で **「main」** を選択し、フォルダは **「/(root)」** のままにして **「Save」** をクリックします。
    *   *注意: Viteプロジェクトの場合、ビルド設定が必要になることがあります。もし画面が真っ白になる場合は、方法2のVercelをおすすめします。GitHub PagesでViteを動かすには追加の設定（`vite.config.js`の`base`設定など）が必要になる場合があります。*

## 方法2: Vercel (推奨・高機能)
VercelはViteなどのフロントエンドツールと相性が良く、設定なしで自動的にビルド・公開してくれます。

1.  [Vercel](https://vercel.com/) にアクセスし、アカウントを作成（GitHubアカウントでログイン）します。
2.  ダッシュボードの **「Add New...」** -> **「Project」** をクリックします。
3.  **「Import Git Repository」** で、あなたのGitHubアカウントの `hotelwebDemo` リポジトリの横にある **「Import」** ボタンを押します。
4.  **「Configure Project」** 画面が表示されます。
    *   Framework Preset: `Vite` が自動で選ばれているはずです。
    *   そのままで大丈夫です。
5.  **「Deploy」** ボタンをクリックします。
6.  1分ほど待つとデプロイが完了し、公開URLが発行されます。

## 方法3: Netlify (こちらも簡単)
NetlifyもVercelと同様に、GitHubと連携して簡単に公開できます。

1.  [Netlify](https://www.netlify.com/) にアクセスし、アカウントを作成（GitHubアカウントでログイン）します。
2.  ダッシュボードの **「Add new site」** -> **「Import from an existing project」** をクリックします。
3.  **「GitHub」** を選択し、`hotelwebDemo` リポジトリを選びます。
4.  設定画面で以下を確認します（通常は自動検出されます）。
    *   Build command: `npm run build`
    *   Publish directory: `dist`
5.  **「Deploy site」** をクリックします。

---

### おすすめ
一番手軽でトラブルが少ないのは **方法2の Vercel** です。GitHub Pagesは設定が少し複雑になる場合があるため、まずはVercelかNetlifyを試してみることをお勧めします。
