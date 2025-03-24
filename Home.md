# reactプロジェクト環境構築
[crea-react-appを使用してreactプロジェクトを構築](https://zenn.dev/web_tips/articles/abad1a544f3643)

[viteを使用してreactプロジェクトを構築](https://qiita.com/futaro0405/items/d8042854e6ab201845cc)

# storybookの環境構築

##storybookの機能説明
* コンポーネントをカタログ化し、隔離された環境で表示確認、異なる引数でのテストなどが行えるライブラリ

[初めての Storybook ~ 環境構築からプロジェクトで呼び出すまで ~](https://qiita.com/takengineer1216/items/130b48f2b056a058f2ba)

# CSS-in-JSの使用方法

# 下記を実行してプロジェクトにCSS-in-JSをインストールする
```bash
npm install @emotion/react @emotion/styled
```

* 使い方
```js
import { css } from '@emotion/react';
import styled from '@emotion/styled';

// CSS-in-JS の例
const textStyle = css`
  color: blue;
  font-size: 20px;
`;

// styled-components のような使い方
const Button = styled.button`
  background-color: red;
  color: white;
  padding: 10px;
  border-radius: 5px;
`;

function App() {
  return (
    <div>
      <p css={textStyle}>これは Emotion の CSS-in-JS の例</p>
      <Button>ボタン</Button>
    </div>
  );
}

export default App;
```



