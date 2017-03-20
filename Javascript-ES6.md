### Contents

- list.includes()
- for each
- list.push()
- list.map(..)

### list.includes()
* code

```js
const mfunc = () => {
  	const mlist=['1','b','c3',4];
  	console.log(mlist.includes('1'));
};
```
* output
```
true
```

### for each
* code
```js
const mfunc = () => {
  	const mlist=['1','b','c3',4];
  	console.log(mlist.includes('1'));
};
```
* output
```
1
2
3
4
5
```

### list.push()

* code
```js
const mfunc = () => {
  const mlist = ["1","2asdf","3asdf","fff4","c5"]
  mlist.push("Oh!");
  console.log(mlist);
};
```
* output
```
["1","2asdf","3asdf","fff4","c5","1"]
```

### list.map(...)

* example
```html
render() {
    return (
      <div className={s.root}>
        <div className={s.container}>
          <h2>문제목록!</h2>
          <ul>
            {this.state.problemList.map(function(listValue) {
              return <li>{listValue.title}</li>;
            })}
          </ul>
        </div>
      </div>
    );
  }
```
