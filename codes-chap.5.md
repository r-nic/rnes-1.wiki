### Code5-1
```jsx
export default class App extends Component {
  render() {
    return (
      <View style={styles.container}>
        <Text>Hello</Text>
      </View>
    );
  }
}
```
### Code5-2
```jsx
let element = <タグ名 属性名1=値1 属性名2=値2 ...>...子要素...</タグ名>;
```

### Code5-3
```jsx
let emptyElement = <タグ名  属性名1=値1 属性名2=値2 .../>;
```

### Code5-4
```jsx
let helloElement = (
  <View>
    <Text>Hello, React Native and JSX!</Text>
  </View>
);
```

### Code5-5
```jsx
import { View, Text } from 'react-native';
```

### Code5-6
```jsx
let name = '岩手 太郎';
let greetingMessage = (
  <View>
    <Text>こんにちは、{name}さん</Text>
  </View>
);
```

### Code5-7
```jsx
function fullName(firstName, lastName) {
  // 姓名の前後の空白を除去した上で文字列を連結
  return lastName.trim() + ' ' + firstName.trim();
}

let lastName = ' 岩手 ';
let firstName = ' 太郎 ';
let greetingMessage = (
  <View>
    <Text>こんにちは、{fullName(firstName, lastName)} さん！</Text>
  </View>
);
```

### Code5-8
```jsx
let boxColor = 'blue';
let colorfulBox = <View style={{ backgroundColor: boxColor, width: 100, height: 100 }} ></View>
```

### Code5-9
```jsx
const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center'
  }
});
```

### Code5-10
```jsx
<Text ellipsizeMode=mode>長い文字列はellipsizeModeで調整できます。</Text>
```

### Code5-11
```jsx
<Text ellipsizeMode={mode}>長い文字列はellipsizeModeで調整できます。</Text>
```

### Code5-12
```jsx
<Text ellipsizeMode={{mode}}>長い文字列はellipsizeModeで調整できます。</Text>
```

### Code5-13
```jsx
<Text ellipsizeMode="mode">長い文字列はellipsizeModeで調整できます。</Text>
```

### Code5-14
```jsx
render() {
  return (
    <View style={styles.container} >
      <Text></Text>
    </View>
  );
}
```

### Code5-15
```jsx
// 引数の文字列の前に"メッセージ: "を追加するだけの関数
function generateMessage(message) {
  return `メッセージ: ${message}`;
}

export default class App extends Component {
  render() {
    // 以下のコードを修正して、generateMessage('こんにちは')
    // を実行した結果を出力してください
    return (
      <View style={styles.container}>
        <Text></Text>
      </View>
    );
  }
}
```

### Code5-16
```jsx
const ColorBox = ( props ) => (
  return <View style={{ backgroundColor: props.color, width: 100, height: 100 }}></View>
);
```

### Code5-17
```jsx
var ColorBox = function (props) {
  return (
    <View style={{ backgroundColor: props.color, width:100, height:100 }}></View>
  );
}
```

### Code5-18
```jsx
<ColorBox color="red" />
<ColorBox color="green" />
<ColorBox color="blue" />
```

### Code5-19
```jsx
class ColorBox extends Component {
  render() {
    return (
      <View style={{ backgroundColor: this.props.color, width: 100, height: 100 }}></View>
    );
  }
}
```

### Code5-20
```jsx
// 修正対象
const ColorBox = (props) => {
  return <View style={{ backgroundColor: props.color, width: 100, height: 100 }}></View>;
};

// 利用例
export default class App extends Component {
  render() {
    return (
      <View style={styles.container}>
        <ColorBox color="red" width="100" height="200" />
        <ColorBox color="green" width="200" height="100" />
        <ColorBox color="blue" width="200" height="200" />
      </View>
    );
  }
}
```
### Code5-21
```jsx
class ColorBox extends Component {
  // 既定の描画用メソッドを定義
}
```

### Code5-22
```jsx
export default class App extends Component {
…
}
```

### Code5-23
```jsx
AppRegistry.registerComponent('SomeProject', () => YourDefaultComponent);
```

"### Code5-24
```jsx
```"
"### Code5-25
```jsx
```"