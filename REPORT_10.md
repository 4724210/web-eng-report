# 第10回 Webエンジニアリング演習 レポート
## 学籍番号
4724210
## URLとファイルの対応
転送URLの/todosを直接開くと、TODOの見出しが出る
トップのLinkをクリックすると/todosへ移動する
3つのナビゲーションで往復すると外枠は共通で、中身が変わる
フォルダだけ作成しpage.tsxを作らなかった場合は404エラーが表示される

export default function todosPage() {
    return (
        <main>
            <h1>TODO</h1>
            <p>今後TODO一覧を作る</p>
        </main>
    );
}
## layoutとchildrenの役割
layoutは複数のページで共通のレイアウトを使えるようにするファイルで、childrenはアクセスしたページの内容を受けとる役割を持つ。

import type { ReactNode } from "react";
import Link from "next/link";
import "./globals.css";

type LayoutProps = { children: ReactNode };

export default function RootLayout({ children }: LayoutProps) {
  return (
    <html lang="ja">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/todos">TODO</Link> 
          </nav>
        </header>
        {children}
      </body>
    </html>
  );
}

## 3ページの動作確認
Homeのリンクを開くと、Web Engineering TODOの見出しと、Next.jsでTODOアプリを少しずつ作る。の本文が表示され、
Aboutのリンクを開くと、このアプリについての見出しと、TypeScriptとNext.jsの基本を学ぶためのTODOアプリである。の本文が表示、
TODOのリンクを開くと、TODOの見出しと、今後TODO一覧を作るの本文が表示される。

