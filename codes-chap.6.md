### Code 6-1
```jsx
class Hello extends Component {
  render() {
    return(
      <Text>こんにちは {this.props.name}!</Text>
    );
  }
}
```

### Code 6-2
```jsx
export default class LotsOfHellos extends Component {
  render() {
    return (
      <View style={{marginTop:20}}>
        <Hello name='Tanaka' />　
        <Hello name='Hatakeyama' />
        <Hello name='Sato' />
      </View>
    );
  }
}
```

### Code 6-3
```jsx
<コンポーネント名  Prop名={this.props.Prop名} …>
```

### Code 6-4
```jsx
import React, { Component } from 'react';
import { Text, View } from 'react-native';

class Hello extends Component {
  render() {
    return (
      <Text>こんにちは {this.props.name}さん!。</Text>
    );
  }
}

class LongHello extends Component {
  render() {
    return (
      <View>
        <Hello name={this.props.name} />
        <Text>今日は{this.props.weather}ですね。</Text>
      </View>
    );
  }
}

export default class LotsOfLongHellos extends Component {
    render() {
        return (
            <View style={{marginTop: 20}}>
                <LongHello name='Tanaka' weather='晴れ' />
                <LongHello name='Hatakeyama' weather='曇り'/>
                <LongHello name='Sato' weather='雨'/>
            </View>
        );
    }
}
```

### Code 6-5
```jsx
class Rectangle extends Component {
  render() {
    return (
      <View style={{borderWidth: 1, padding: 10}}>
        {this.props.children}
      </View>
    );
  }
}
```

### Code6-6
```jsx
export default class App extends Component {
  render() {
    return (
      <View style={styles.container} >
        <Rectangle>
          <Text></Text>
          <Text>こんにちは、</Text>
          <Text>四角形！</Text>
          <Text></Text>
        </Rectangle>
      </View>
    );
  }
}
```

### Code 6-7
```jsx
class HeaderedRectangle extends Component {
  render() {
    // childrenが空要素もしくは単一要素の場合、
    // childrenは配列とはならないため、isArrayを用いて判定し、
    // そのままRectangleを出力
    if (!Array.isArray(this.props.children)){
      return (
        <Rectangle>
        {this.props.children}
        </Rectangle>
      );
    }
    let header = this.props.children[0];
    // slice関数を用いて2番目の要素以降を取得
    let contents = this.props.children.slice(1);
    return (
      <View>
        <Rectangle>
          <View style={{backgroundColor: 'yellow', padding: 10, margin: 1}}>
            {header}
          </View>
          {contents}
        </Rectangle>
      </View>
    );
  }
}

export default class App extends Component {
  render() {
    return (
      <View style={styles.container} >
        <HeaderedRectangle>
          <Text>HeaderedRectangleとは</Text>
          <Text />
          <Text>見出し付きのRectangle。</Text>
          <Text></Text>
          <Text>このように複数の要素を含む場合は最初の行だけを加工することもできます。</Text>
        </HeaderedRectangle>
        <HeaderedRectangle>
          <Text>単一の要素の時はRectangleがそのまま出力されます。</Text>
        </HeaderedRectangle>
      </View>
    );
  }
}
```

### Code 6-8
```jsx
export default class App extends Component {
  render() {
    return (
      <View style={styles.container} >
        <Hello />
      </View>
    );
  }
}
```

### Code 6-9
```jsx
Hello.defaultProps = {
  name: '名無し'
};
```

### Code 6-10
```jsx
class Hello extends Component {
  render() {
    return (
      <Text>こんにちは this.prop.name さん!</Text>
    );
  }
}
```

### Code 6-11
```jsx
class LongHello extends Component {
  render() {
    return (
      <Text>今日は{this.props.weather}ですね。</Text>
    );
  }
}
```

### Code 6-12
```jsx
export default class LotsOfLongHellos extends Component {
  render() {
    return (
      <View style={styles.container}>
        <LongHello name='Tanaka' weather='晴れ' />　
        <LongHello name='Hatakeyama' weather='曇り'/>
        <LongHello name='Chikashi' weather='雨'/>
        <LongHello />
      </View>
    );
  }
}
```

### Code 6-13
```jsx
import React, { Component } from 'react';
import { View } from 'react-native';
import { AppHeader, Article } from './Components';
 
export default class App extends Component {
  render() {
    return (
      <AppContainer appName="岩手 旅日記">
        <Article
          title="岩手県 大船渡市"
          description={`エメラルドグリーンの海を望む\n岩手県大船渡市の海岸`}
          uri="https://user-images.githubusercontent.com/8556774/45915338-23cbea80-be8e-11e8-8a4a-0f2cf2e59ae9.jpg"
        />
        <Article
          title="岩手県 遠野市"
          description={`岩手県遠野市の名物グルメ\nジンギスカンを求めて`}
          uri="https://user-images.githubusercontent.com/8556774/45916904-54208280-bea8-11e8-897b-f975f574d707.jpg"
        />
      </AppContainer>
    );
  }
}
```

### Code 6-14
```jsx
import React from 'react';
import { View, Image } from 'react-native';
import {
  Header,
  Body,
  Title,
  Text,
  Card,
  CardItem,
} from 'native-base';

export const AppHeader = ({ title }) => (
  <Header>
    <Body>
      <Title>{title}</Title>
    </Body>
  </Header>
);
 
export const Article = ({ title, description, uri }) => (
  <View style={{ justifyContent: 'center', alignItems: 'center' }}>
    <Card style={{ width: '95%' }}>
      <CardItem>
        <Body>
          <Image
            source={{ uri }}
            style={{ height: 200, width: '100%', marginBottom: 10 }}
          />
          <Text note style={{ marginBottom: 5 }}>
            {title}
          </Text>
          <Text>{description}</Text>
        </Body>
      </CardItem>
    </Card>
  </View>
);
```

### Code 6-15
```jsx
constructor(props) {
  super(props);
  this.state = {number: 1};
}
```

### Code 6-16
```jsx
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class Counter extends Component {
  constructor(props) {
  　super(props);
  　this.state = {number: 1};
  }
  render() {
    return (
      <View style={{'paddingTop': 30,'paddingLeft': 30}}>
        <Text>{this.state.number}</Text>
      </View>
    );
  }
}
```

### Code 6-17
```jsx
this.setState((prevState, props) => {
  return {number: prevState.number +1};
});
```

### Code 6-18
```jsx
this.setState((prevState, props) => {
  return {number: prevState.number + props.step};
});
```


### Code 6-19
```jsx
this.setState(prevState => {
  return {number: prevState.number + 1};
});
```

### Code 6-20
```jsx
this.setState(() => {
  return {date: Date()};
});
```

### Code 6-21
```jsx
this.setState({date: Date()});
```

### Code 6-22
```jsx
var number = 1;
var id = setInterval( () => {
  number += 1;
  console.log(number);
}, 1000);
```

### Code 6-23
```jsx
var id = setInterval( () => {
  // 目的の動作
}, 1000);
```

### Code 6-24
```jsx
import React, { Component } from 'react';
import { Text, View } from 'react-native';

export default class Counter extends Component {
  constructor(props) {
  　super(props);
  　this.state = {number: 1};  　
  　setInterval(() => {
      this.setState(prevState => {
        return { number: prevState.number + 1 };
      });
    }, 1000);
  }
  render() {
    return (
      <View style={{'paddingTop': 30,'paddingLeft': 30}}>
        <Text>{this.state.number}</Text>
      </View>
    );
  }
}
```

### Code 6-25
```jsx
constructor(props) {
  // ここにコードを追加　
}
```

### Code 6-26
```jsx
constructor(props) {
  super(props);
  this.state = {number: 1};  　
  setInterval(() => {
    this.state.number = this.state.number + 1;
  }, 1000);
}
```

### Code 6-27
```jsx
import React, { Component } from 'react';
import { Text, View, TextInput, StyleSheet } from 'react-native';
 
export default class Calc extends Component {
  constructor(props) {
    super(props);
    this.onChangeText1 = this.onChangeText1.bind(this);
    this.onChangeText2 = this.onChangeText2.bind(this); 
    // Stateの宣言
    this.state = { text1: '0', text2: '0' };
  } 

  // 1番目のTextInputにテキストが入力された際に呼ばれる関数
  onChangeText1(text) {
    // text変数には、入力された文字が格納されている
  }
 
  // 2番目のTextInputにテキストが入力された際に呼ばれる関数
  onChangeText2(text) {}
 
  render() {
    return (
      <View style={styles.container}>
        <TextInput
          style={styles.textInput}
          onChangeText={this.onChangeText1}
          value={this.state.text1}
        />

        <Text style={styles.op}> + </Text>
        <TextInput
          style={styles.textInput}
          onChangeText={this.onChangeText2}
          value={this.state.text2}
        />
        <Text style={styles.op}> = </Text>
        <Text style={styles.op}>{/* ここに足し算の結果を表示 */}</Text>
      </View>
    );
  }
}
 
const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
    flexDirection: 'row',
  },
  textInput: {
    height: 35,
    width: 100,
    borderColor: 'gray',
    borderWidth: 1,
  },
  op: {
    fontSize: 28,
  },
});
```
