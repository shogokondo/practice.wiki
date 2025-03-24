# react開発のメモ

## reactプロジェクト環境構築
[crea-react-appを使用してreactプロジェクトを構築](https://zenn.dev/web_tips/articles/abad1a544f3643)

[viteを使用してreactプロジェクトを構築](https://qiita.com/futaro0405/items/d8042854e6ab201845cc)

## storybookの環境構築

**storybookの機能説明**
* コンポーネントをカタログ化し、隔離された環境で表示確認、異なる引数でのテストなどが行えるライブラリ


[初めての Storybook ~ 環境構築からプロジェクトで呼び出すまで ~](https://qiita.com/takengineer1216/items/130b48f2b056a058f2ba)

## CSS-in-JSの使用方法

* 下記を実行してプロジェクトにCSS-in-JSをインストールする
`npm install @emotion/react @emotion/styled`

* 使い方
```js
/** @jsxImportSource @emotion/react */
import styled from '@emotion/styled';

const Button = styled.button`
  background-color: blue;
  color: white;
  padding: 10px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
;

function App() {
  return <Button>Click Me</Button>;
}
```



