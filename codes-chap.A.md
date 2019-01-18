### Code A-1
```jsx
{'abc' + 'def'}
````


### Code A-2
```jsx
export default class App extends Component {
  render() {
    let message = 'Hello Render';
    return (
      <View style={styles.container} >
        <Text>{message}</Text>
      </View>
    );
  }
}
```

### Code A-3
```jsx
let message = 'Hello Render';
```

### Code A-4
```jsx
<Text>{message}</Text>
```

### Code A-5
```jsx
export default class App extends Component {
  render() {
    // 以下のコードを修正して、generateMessage('こんにちは")を実行した結果を
    // 出力してください
    return (
      <View style={styles.container}>
        <Text>{generateMessage('こんにちは！')}</Text>
      </View>
    );
  }
}```

### Code A-6
```jsx
<Text>{generateMessage('こんにちは！')}</Text>
```

### Code A-7
```jsx
const ColorBox = (props) => {

  return <View style={{ backgroundColor: props.color, width: Number(props.width), height: Number(props.height) }}></View>;

};
```

### Code A-8
```jsx
class ColorBox extends Component {
  render() {
    return (
      <View style={{ 
        backgroundColor: this.props.color, 
        width: Number(this.props.width), 
        height: Number(this.props.height) }}>
      </View>
    );
  }
}
```

### Code A-9
```jsx
    return 
        <View>....</View>;
```
### Code A-10
```jsx
    return (
      <View>
      ....
      </View>
    );
```

### Code A-11
```jsx
class Hello extends Component {
  render() {
    return (
      <Text>こんにちは {this.props.name} さん!</Text>
    );
  }
}
```

### Code A-12
```jsx
class LongHello extends Component {

  render(){

    return (

      <Text>

        <Text>こんにちは{this.props.name}さん! </Text>

        <Text>今日は{this.props.weather}ですね。</Text>

      </Text>

    );

  }

}
```

### Code A-13
```jsx
class LongHello extends Component {
  render(){
    return (
      <Text>こんにちは　{this.props.name}さん! </Text>
      <Text>今日は{this.props.weather}ですね。</Text>
    );
  }
} 
```


### Code A-14
```jsx
class LongHello extends Component {
  render(){
    return (
      <View>
        <Text>こんにちは　{this.props.name}さん! </Text>
        <Text>今日は{this.props.weather}ですね。</Text>
      </View>
    );
  }
}
```

### Code A-15
```jsx
LongHello.defaultProps = {
  name: '誰か',
  weather: '天候が不明'
};
```

### Code A-16
```jsx
class AppContainer extends Component {
  render() {
    return (
      <View>
        <AppHeader title={this.props.appName} />
        {this.props.children}
      </View>
    );
  }
}
```

### Code A-17
```jsx
constructor(props) {
  　  super(props);
  　  this.state = {number: 1};
  }
```

### Code A-18
```jsx
constructor(props) {
  super(props);
  this.state = { number: 1 };
  setInterval(() => {
    this.setState(prevState => {
      return { number: prevState.number + 1 };
    });
  }, 1000);
}
```

### Code A-19
```jsx
import React, { Component } from 'react';
import { Text, View, TextInput, StyleSheet } from 'react-native';

export default class Calc extends Component {
  
  constructor(props) {
    super(props);
    this.onChangeText1 = this.onChangeText1.bind(this);
    this.onChangeText2 = this.onChangeText2.bind(this);
    
    // Stateの宣言
    this.state = {text1: "0", text2: "0"};
  }
  
  // 1番目のTextInputにテキストが入力された際に呼ばれる関数
  onChangeText1(text) {
    // text変数には、入力された文字が格納されている
    this.setState({text1: text});
  }
  
  // 2番目のTextInputにテキストが入力された際に呼ばれる関数
  onChangeText2(text) {
    this.setState({text2: text});
  }
  
  render() {
    return (
      <View style={styles.container}>
        <TextInput style={styles.textInput} onChangeText={this.onChangeText1} value={this.state.text1}/>
        <Text style={styles.op}> + </Text>
        <TextInput style={styles.textInput} onChangeText={this.onChangeText2} value={this.state.text2} />
        <Text style={styles.op}> = </Text>
        <Text style={styles.op}>{ parseInt(this.state.text1) + parseInt(this.state.text2) }</Text>
      </View>
    );
  }
}
```
### Code A-20
```jsx

```
### Code A-21
```jsx

```
