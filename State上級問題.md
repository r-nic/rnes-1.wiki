# State上級問題
## 1. 足し算を行うコンポーネントの作成
Stateを利用して、 入力された２つの数字を足し合わせた結果をリアルタイムにテキストとして出力するコンポーネントを作成してみましょう。

雛形ソースコード:
https://snack.expo.io/@rnic-books/state_high_level_1_q

解答ソースコード:
https://snack.expo.io/@rnic-books/state_high_level_1_ans

## 解答解説
雛形ソースコードと比べて解答ソースコードは、

1. 18行目: `this.setState({text1: text});`,
2. 23行目: `this.setState({text2: text});`, 
3. 33行目: `<Text style={styles.op}>{ parseInt(this.state.text1) + parseInt(this.state.text2) }</Text>`

の3点が追記されています。

今回の課題である, `入力された２つの数字を足し合わせた結果をリアルタイムにテキストとして出力する` ためには, 入力された文字(数字)を一度Stateに保存し, レンダリング時に `render`関数内で `state`　に保存されている数字を利用して足し算を行い, 結果を表示させる必要があります. 

雛形ソースコードでは, 文字(数字)の入力インターフェースとして, ReactNativeの標準コンポーネントである `TextInput` コンポーネントを利用しています。 `TextInput` コンポーネントは、　`onChangeText`プロパティにコールバック関数*1を渡すことによって、 文字が変更されるたびに渡した関数が実行される仕組みになっています。 また, `onChangeText`のコールバック関数は, 引数として変更後のテキストを受け取ります.

今回の場合は,１つ目の`TexgInput`コンポーネントには,`onChangeText`のコールバック関数として`this.onChangeText1`を指定しています。 よって, `onChangeText1`関数内では,引数として受け取った変更後の文字を`state`にセットしてやる必要があります.

ReactのComponentにおいて,`state`を変更するためには`setState`関数を利用しました. `constructor`内で, `this.state = {text1: "0", text2: "0"};` のような形でstateの宣言が行われているため, `onChangeText1`関数内では, state内の`text1`か`text2`というキーでテキストを保存すればいいことがわかります. また,`TextInput`コンポーネントの宣言部分を見てみると, `<TextInput style={styles.textInput} onChangeText={this.onChangeText1} value={this.state.text1}/>` のように `value`プロパティとして`this.state.text1`が利用されていることがわかります. よって, `onChangeText1`関数内では, `text1`という名前でstateに数値を保存すればいいので, 解答のように`this.setState({text1: text});`というコードを書けばいいことがわかります. 

