# Demo app

The demo app can be found [here](https://github.com/mkloubert/nativescript-enumerable/tree/master/demo).

## Script editor

In the editor you can write own code and test it!

Choose an example from the start page

<img src="https://raw.githubusercontent.com/mkloubert/nativescript-enumerable/master/images/codeeditor1.png" width="384">

and change the example code in the editor and press `Execute`.

<img src="https://raw.githubusercontent.com/mkloubert/nativescript-enumerable/master/images/codeeditor2.png" width="384">

### Functions

The editor provides the following custom functions:

#### items

```javascript
function items(seq) : sequence;
```

Gets or sets the values for the `Items` section.

```javascript
var seq = Enumerable.create(1, 2, 3, 4, 5);

items(seq);
```

<img src="https://raw.githubusercontent.com/mkloubert/nativescript-enumerable/master/images/codeeditor6.png" width="384">

#### print

```javascript
function print(msg);
```

Writes a string to `Output`.

```javascript
print('Hello!');
```

<img src="https://raw.githubusercontent.com/mkloubert/nativescript-enumerable/master/images/codeeditor4.png" width="384">

#### printline

```javascript
function printline(msg);
```

Does the same as `print` and adds a new line.

#### toStringList

```javascript
function tostringlist(seq [, separator = '; ']);
```

Returns a sequence / array as joined string.

```javascript
var seq = Enumerable.create(1, 2, 3);

// "1; 2; 3"
var str = toStringList(seq);
```

#### value

```javascript
function value(valueOrObject) : any;
```

Gets or sets the value for `Value` section.

```javascript
value('Marcel Kloubert');
```

<img src="https://raw.githubusercontent.com/mkloubert/nativescript-enumerable/master/images/codeeditor5.png" width="384">

### Modules

The following modules are currently embedded:

* Enumerable (`nativescript-enumerable`)
* Observable (`data/observable`)
* ObservableArray (`data/observable-array`)
