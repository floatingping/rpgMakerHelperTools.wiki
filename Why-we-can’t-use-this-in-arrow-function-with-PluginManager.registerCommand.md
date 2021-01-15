### Why the second would fail?
```javascript
PluginManager.registerCommand("プラグイン名", "コマンド名", function(args) {
  console.log(this.character(0));
});
```
```javascript
//fail
PluginManager.registerCommand("プラグイン名", "コマンド名", (args) => {
  console.log(this.character(0));
});
```
To answer the question, we need to realize the followings:
* `function`
* `callback`
* `function` execute
* `Game_Interpreter`
* `arrow function`

it is recommended to read them in that order.

> The code in this article are written in `ECMAScript 3th Edition`, except `arrow function`.
That is: i would use **`non-strict mode`**, and you would not see following code:
>
```javascript
const
let
`the val is ${aVal}.` //template literals
```

#### **`ECMAScript 2015`**(`ES2015`, initially known as `ES6`)
> Tip: a brief history: before `ES6`(`ECMAScript 6th Edition`) was published, `Ecma International` decided to release one editon every year, so `ECMAScript 6th Edition` was published as **`ECMAScript 2015`**(`ECMA-262 6th edition`) in June 2015.
>  
#### For convenience, you can know `runtime` in this article as the `console` of RPGMaker MZ.
#### when you see `//debugger` in following code, it is recommended to execute code step by step to see what happened. just uncomment the `//debugger` line.
> Tip: we can use debugger to execute code step by step. (in chrome or RPG Maker MZ. use F10 to step over function; F11 to step into function)
>

# `function`
## there are 4 kinds of `function`
### 1. no parameter, no return
```javascript
function functionKind1() {
    console.log("Hello!");
}
functionKind1();
```  
  
  
### 2. with parameter(s), no return
```javascript
function functionKind2(name, money) {
    console.log("Hello, i am " + name + ". i have " + money + " doller(s).");
}
functionKind2("player", 100);
```

### 3. no parameter, with return
```javascript
function functionKind3() {
    var player = {
        name: null,
        money: 0
    };
    return player;
}
var playerKind3 = functionKind3();
console.log(playerKind3);
```

### 4. with parameter(s), with return
```javascript
function functionKind4(name, money) {
    var player = {
        name: name,
        money: money
    };
    return player;
}
var playerKind4 = functionKind4("playerKind4", 400);
console.log(playerKind4);
```
> Tip: if you are confused with `name: name`, `money: money`, you can write as following:
>  
```javascript
function functionKind5(strName, numMoney) {
    var player = {
        name: strName,
        money: numMoney
    };
    return player;
}
var playerKind5 = functionKind5("playerKind5", 500);
console.log(playerKind5);
```

## there are three main kinds of function declaration
1. directly declaration
```javascript
function functionDeclared1() {
    console.log("hello!");
}
functionDeclared1();
```

2. **`anonymous function`** declaration
> `function (name, money)` would be declared first, and then assigned to the `functionDeclared2`, this kind of function which doesn’t have name is called **`anonymous function`**
>
```javascript
var functionDeclared2 = function (name, money) {
    var player = {
        name: name,
        money: money
    };
    return player;
};
var playerDeclared2 = functionDeclared2("playerDeclared2", 200);
console.log(playerDeclared2);
```
> we can also use `()` to execute `anonymous function` enclosed by `( )` after declaration:  
```javascript
(function () {
    console.log("running an anonymous function.");
})();

(function (name, money) {
    console.log("Hello, i am " + name + ". i have " + money + " doller(s).");
})("anonymousFunction", 999);

````
>

3. `anonymous function` declaration as method of an object
```javascript
var objectOfFunctionDeclared1 = {
    val1: 1,
    str1: "123",
    isAlive: true,
    functionDeclared3: function (name, money) {
        var player = {
            name: name,
            money: money
        };
        return player;
    }
};
objectOfFunctionDeclared1.functionDeclared4 = function (name, money) {
    var player = {
        name: name,
        money: money
    };
    return player;
};
var objectOfFunctionDeclared2 = objectOfFunctionDeclared1.functionDeclared3("player2", 200);
console.log(objectOfFunctionDeclared2);

var objectOfFunctionDeclared3 = objectOfFunctionDeclared1.functionDeclared4("player3", 300);
console.log(objectOfFunctionDeclared3);
```
>Tips: actually `objectOfFunctionDeclared1.functionDeclared3` and `objectOfFunctionDeclared1.functionDeclared4` are different, thought them seems similar.  
If the function would be repeatedly used for different objects, we often use the same function for different objects.  
Consider the following code where `objectOfFunctionDeclared4.functionDeclared5` equals to `objectOfFunctionDeclared4.functionDeclared6`.
>
```javascript
var functionDeclared2_ = function (name, money) {
    var player = {
        name: name,
        money: money
    };
    return player;
};
var objectOfFunctionDeclared4 = {
    val1: 1,
    str1: "123",
    isAlive: true,
    functionDeclared5: functionDeclared2_
};
objectOfFunctionDeclared4.functionDeclared6 = functionDeclared2_;

var objectOfFunctionDeclared5 = objectOfFunctionDeclared4.functionDeclared5("player5", 500);
console.log(objectOfFunctionDeclared5);

var objectOfFunctionDeclared6 = objectOfFunctionDeclared4.functionDeclared6 ("player6", 600);
console.log(objectOfFunctionDeclared6);

console.log(objectOfFunctionDeclared4.functionDeclared5 === objectOfFunctionDeclared4.functionDeclared6); //true
```

# `callback`
Consider the following code, we want to execute many functions which exectue `console.log("hi!");` first, and `console.log("good bye!");` in the end.
```javascript
function functionCallback1() {
    console.log("hi!");
    console.log("i am a player.");
    console.log("good bye!");
}

function functionCallback2() {
    console.log("hi!");
    console.log("i like RPG.");
    console.log("good bye!");
}
functionCallback1();
functionCallback2();
```
## first `callback`
we can simplify code with `callback`
```javascript
function functionCallback3() {
    console.log("i am a player.");
}

function functionCallback4() {
    console.log("i like RPG.");
}

function functionCallback5(callback) {
    console.log("hi!");
    callback();
    console.log("good bye!");
}
//debugger
functionCallback5(functionCallback3);
functionCallback5(functionCallback4);
```
is it confusing? we can execute following code one by one:
```javascript
functionCallback3 // we can find runtime would say functionCallback3 is a function
```
```javascript
functionCallback4 // so does functionCallback4.
```
and then
```javascript
functionCallback3();
```
```javascript
functionCallback4();
```
we can find when a function uses with `( )`, it would execute, or runtime would say that is a `function`.

further:
```javascript
function functionCallback6(count) {
    for (var i = 1; i <= count; i++) {
        console.log(i);
    }
}
function functionCallback7(callback) {
    console.log("hi!");
    var count = 5;
    callback(count);
    console.log("good bye!");
}
//debugger
functionCallback7(functionCallback6);

function functionCallback8(isEnd) {
    if (isEnd) {
        console.log("it's end.");
    } else {
        console.log("it's not end.");
    }
}
function functionCallback9(callback) {
    console.log("hi!");
    var isEnd = true;
    callback(isEnd);
    console.log("good bye!");
}
//debugger
functionCallback9(functionCallback8);

//we can combine them all
function functionCallback10(para, callback) {
    console.log("hi!");
    callback(para);
    console.log("good bye!");
}
//debugger
functionCallback10(5, functionCallback6);
functionCallback10(true, functionCallback8);
```
> Tips: JS can use a `function` as parameter for `function` declaration, and we generally call the parameter `callback`.  
It is recommended to execute code step by step to see what happened.
>

##  use `anonymous function` as `callback`
sometimes, we would not care about the name of `callback`.  
we only focus on executing of function, and the function would be used only there.
```javascript
//debugger
functionCallback5(function () {
    console.log("i am a player.");
});

//debugger
functionCallback10(5, function (count) {
    for (var i = 1; i <= count; i++) {
        console.log(i);
    }
});

//debugger
functionCallback10(true, function (isEnd) {
    if (isEnd) {
        console.log("it's end.");
    } else {
        console.log("it's not end.");
    }
});
```
> Tip: the kind of function which doesn’t have name is called anonymous function.
>

## `callback` with parameter(s) which is `Object` type.
finally, we can use an object as callback's parameter to pass.
```javascript
var objectOfFunctionCallback = {
    count: 5,
    isEnd: true
};

//debugger
functionCallback10(objectOfFunctionCallback, function (arg) {
    for (var i = 1; i <= arg.count; i++) {
        console.log(i);
    }
});

//debugger
functionCallback10(objectOfFunctionCallback, function (arg) {
    if (arg.isEnd) {
        console.log("it's end.");
    } else {
        console.log("it's not end.");
    }
});
```


### Why we need `this`?
Consider there are **many** functions, objects. Which one is convenient to manage?
```javascript
function functionWhyThis(name, money) {
    console.log("Hello, i am " + name + ". i have " + money + " doller(s).");
}
var objectOfWhyThis1 = {
    name: "player1",
    money: 100
};
functionWhyThis(objectOfWhyThis1.name, objectOfWhyThis1.money);
```

```javascript
var objectOfWhyThis2 = {
    name: "player2",
    money: 200,
    hi: function () {
        console.log("Hello, i am " + this.name + ". i have " + this.money + " doller(s).");
    }
};
objectOfWhyThis2.hi();
```
by using `this`, we can efficiently manage a object with his method rather than that we need to manage specification of the inputs of many functions and which type object the function use.  
When there are many functions and types of obejct, it would become a disaster.

> also we can repeatedly use function:
>
```javascript
var objectOfWhyThis3 = {
    name: "player3",
    money: 300,
    hi: function () {
        functionWhyThis(this.name, this.money);
    }
};
objectOfWhyThis3.hi();
```

# `function` execute
there are 4 kinds of main using ways of function
1. directly using
```javascript
var functionUsing1 = function (name, money) {
    console.log("Hello, i am " + name + ". i have " + money + " doller(s).");
};
functionUsing1("player1", 100);
```

2. object's using
```javascript
var objectOfFunctionUsing1 = {
    name: "player1",
    money: 100,
    hi: function (count, isEnd) {
        console.log("Hello, i am " + this.name + ". i have " + this.money + " doller(s).");
        for (var i = 1; i <= count; i++) {
            console.log(i);
        }
        if (isEnd) {
            console.log("it's end.");
        } else {
            console.log("it's not end.");
        }
    }
};
objectOfFunctionUsing1.hi(5, true);
```

3. function would be used by **caller** (i would explain later)
> there are three kinds way functions used by caller in: `call`, `apply`, `bind`
>
```javascript
function functionUsing2(count, isEnd) {
    console.log("Hello, i am " + this.name + ". i have " + this.money + " doller(s).");
    for (var i = 1; i <= count; i++) {
        console.log(i);
    }
    if (isEnd) {
        console.log("it's end.");
    } else {
        console.log("it's not end.");
    }
}
var objectOfFunctionUsing2 = {
    name: "player2",
    money: 200
};
functionUsing2.call(objectOfFunctionUsing2, 5, true);
functionUsing2.apply(objectOfFunctionUsing2, [5, true]);
functionUsing2.bind(objectOfFunctionUsing2)(5, true);
```

4. to make a template object (**you can ignore it. it is not relevant to this article.**)
```javascript
function functionUsing4(name, money) {
    this.name = name;
    this.money = money;
    this.hi = functionUsing2;
}
var objectOfFunctionUsing3 = new functionUsing4("player3", 300);
var objectOfFunctionUsing4 = new functionUsing4("player4", 400);
console.log(objectOfFunctionUsing3);
console.log(objectOfFunctionUsing4);
objectOfFunctionUsing3.hi(5, true);
objectOfFunctionUsing4.hi(5, true);
```

## `this` is a pronoun
if a girl is in a book shop, she says "**there are many books**." **there** would represent the book shop.  
if a boy is in a toy shop, he says "**there are many toys**." **there** would represent the toy shop.  
But if the boy says _that girl says:"there are many books."_ **there** would represent the book shop.  
therefore, **there** would change definition according to **who says**, **how to say** and **the one's location**.  
so is `this`.  
the following introduction is just about **who to use**, and **how to use**.
> Tip: `this` would be **meaningless** until **its function** executing. **its function** means the function includes the `this`.  
i would talk more detail later.
>

## `call`
```javascript
var objectOfCall1 = {
    name: "player1",
    hi: function (para1, para2) {
        console.log(this);
        console.log(this.name);
        console.log(para1);
        console.log(para2);
    }
}
// the followings are same.
objectOfCall1.hi.call(objectOfCall1 , "obj call", 101);
objectOfCall1.hi("obj call", 101);
```

```javascript
function functionCall1(para1, para2) {
    console.log(this);
    console.log(para1);
    console.log(para2);
}
// the followings are same.
functionCall1.call(window, "func call", 202);
functionCall1.call(undefined, "func call", 202);
functionCall1("func call", 202);
```
as you see, every `this` in executed function with `call` would respenst the first parameter of `call` function.

And when we directly execute function: **`parent.function();`**, JS would use the parent of `function` as first parameter to execute `call` function.

For example, `objectOfCall1.hi("obj call", 101);` the parent of `hi` is `objectOfCall1`. `functionCall1("func call", 202);` the parent of `functionCall1` is `undefined`.

> Tip: In **non-strict mode**, when the function executing, if **the `this` of the `function`** is `null` or `undefined`, then `this` will be replaced with `window`.
>

further example:
```javascript
var objectOfCall2 = {
    nameCall: "player2",
    moneyCall: 200,
    hi: function (para) {
        console.log("Hello, i am " + this.nameCall + ". i have " + this.moneyCall + " doller(s).");
        console.log("==========");
        console.log(para);
        console.log("==========");
    }
};
var objectOfCall3 = {
    nameCall: "player3",
    moneyCall: 300
};
//debugger
objectOfCall2.hi("good bye!");
objectOfCall2.hi.call(objectOfCall3, "good bye!");

objectOfCall2.hi();
objectOfCall2.hi.call(objectOfCall3);

var nameCall = "golbalPlayer";
var moneyCall = 999;
objectOfCall2.hi.call();
```

## `apply`
`apply` is similar to `call`. just use parameters in `Array`.

When using`apply`, `apply` only use two parameters. the first is used to replace `this` when executing, the sceond is a `Array` to use parameters one by one.

```javascript
var objectOfApply1 = {
    name: "player1",
    hi: function (para1, para2) {
        console.log(this);
        console.log(this.name);
        console.log(para1);
        console.log(para2);
    },
    hello: function () {
        console.log(this.name);
    }
}
// the followings are same.
objectOfApply1.hi.call(objectOfApply1, "executing", 777);
objectOfApply1.hi.apply(objectOfApply1, ["executing", 777]);
objectOfApply1.hi("executing", 777);

// the followings are same.
objectOfApply1.hello.call(objectOfApply1);
objectOfApply1.hello.apply(objectOfApply1, []);
objectOfApply1.hello();

function functionApply1(para1, para2) {
    console.log(this);
    console.log(para1);
    console.log(para2);
}
// the followings are same.
//debugger
functionApply1.call(window, "executing", 777);
functionApply1.call(undefined, "executing", 777);

functionApply1.apply(window, ["executing", 777]);
functionApply1.apply(undefined, ["executing", 777]);
functionApply1("executing", 777);
```

## `bind`
when a **`function`** use `bind`, it would **`return`** a `function` where `this` inside would be replaced with what you `bind`.
```javascript
var objectOfBind1 = {
    name: "bind1",
    hi: function (para1, para2) {
        console.log(this);
        console.log(this.name);
        console.log(para1);
        console.log(para2);
    }
};
var objectOfBind2 = {
    name: "bind2"
};
var objectOfBind3 = {
    name: "bind3"
};
var functionBind1 = objectOfBind1.hi.bind(objectOfBind2);
// the followings are same. notice functionBind1 is a function returned by bind.
functionBind1("bindFunc", 777);
objectOfBind1.hi.bind(objectOfBind2)("bindFunc", 777);
(objectOfBind1.hi.bind(objectOfBind2))("bindFunc", 777);

//a function returned from bind, even if you try to use call or apply to execute:
functionBind1.call(objectOfBind3, "bindFunc", 777); //fail to use objectOfBind3 to replace this in objectOfBind1.hi
functionBind1.apply(objectOfBind3, ["bindFunc", 777]); //fail to use objectOfBind3 to replace this in objectOfBind1.hi

//but bind would not effect the original function
objectOfBind1.hi.call(objectOfBind3, "bindFunc", 777);
objectOfBind1.hi.apply(objectOfBind3, ["bindFunc", 777]);
```

```javascript
function functionBind2(para1, para2) {
    console.log(this);
    console.log(para1);
    console.log(para2);
}
var objectOfBind4 = {
    name: "bind4"
};
var objectOfBind5 = {
    name: "bind5"
};
var functionBind3 = functionBind2.bind(objectOfBind4);
// the followings are same. notice functionBind1 is a function returned by bind.
functionBind3("bindFunc", 777);
functionBind2.bind(objectOfBind4)("bindFunc", 777);
(functionBind2.bind(objectOfBind4))("bindFunc", 777);

//a function returned from bind, even if you try to use call or apply to execute:
functionBind3.call(objectOfBind5, "bindFunc", 777); //fail to use objectOfBind5 to replace this in functionBind2
functionBind3.apply(objectOfBind5, ["bindFunc", 777]); //fail to use objectOfBind5 to replace this in functionBind2

//but bind would not effect original function
functionBind2.call(objectOfBind5, "bindFunc", 777);
functionBind2.apply(objectOfBind5, ["bindFunc", 777]);
```
> Tip: remember the using of `callback`? it would be vary helpful to use function returned by `bind` as `callback`.
>


## Scope
> JS is a dynamic programming language. when `function` executes its statements, it would use related **variables** or **function** in its `scope`.
>
### Scope for `variable`
try to execute the following code:
```javascript
//debugger
var valOfScope1 = 5;
function functionScope() {
    var valOfScope1 = 6;
    var valOfScope2 = 10;
    console.log(valOfScope1);
    console.log(valOfScope2);
    innerFunction();
    hiOfScope();
    console.log(valOfScope1);
    console.log(valOfScope2);

    function innerFunction() {
        var valOfScope1 = 7;
        var valOfScope2 = 20;
        console.log(valOfScope1);
        console.log(valOfScope2);
    }
    function hiOfScope() {
        console.log("hi!!!");
    }
}

function hiOfScope() {
    console.log("hi!");
}

//start to run...
console.log(valOfScope1);
hiOfScope();
functionScope();
console.log(valOfScope1);
hiOfScope();
```

> you would find **variables** or **function** would represent different meaning when executing in different scope.
> 
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/scopeOfVariables.png)  
when every statements in `function { ... }` executing, runtime would find nearest **variable** or **function** to use.  
for example,
1. when line16: `console.log(valOfScope1);` executing, runtime would find **valOfScope1** in order: red-> green -> blue.  
therefore, `valOfScope1` would use 7 rather than 6 or 5.
2. when line9: `hiOfScope();` executing, runtime would find **hiOfScope** in order: green -> blue.  
therefore, it would use `console.log("hi!!!");` rather than `console.log("hi!");`  

> Tip: isn't it confusing? in general, we would use **variables** or **functions** of an **object** to avoid using what we don't want to use, something like:
>
```javascript
var objectOfScope1 = {
    valOfScope1: 6,
    valOfScope2: 10,
    hi: function () {
        console.log("hi!!!");
    }
};
console.log(objectOfScope1.valOfScope1);
console.log(objectOfScope1.valOfScope2);
objectOfScope1.hi();
```

### Scope for `this`
unlike the variable in `function` scope, **`this` would be meaningful only when its function executing**. consider the following code:
```javascript
var objectOfScope2 = {
    val: 11,
    hi: function () {
        console.log(this.val);
        var obj = {
            val: 12,
            hi: function () {
                console.log(this.val);
            }
        };
        obj.hi();
        (obj.hi.bind(objectOfScope4))();
    }
};
var objectOfScope3 = {
    val: 13
};
var objectOfScope4 = {
    val: 14
};
//debugger
objectOfScope2.hi();
objectOfScope2.hi.call(objectOfScope3);
```
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/scopeOfFunctionOfObject.png)  
* line 4: `console.log(this.val);` here, function of `this` is `objectOfScope2.hi`, and the scope of the function is the green area.
* line 8: `console.log(this.val);` here, function of `this` is `obj.hi`, and the scope of the function is the red area.  
and you would find:
1. when line 22: `objectOfScope2.hi()` executing, `this` in the green area would represent `objectOfScope2`. 
2. when line 23: `objectOfScope2.hi.call(objectOfScope3);` executing, `this` in the green area would represent `objectOfScope3`.
3. when line11: `obj.hi();` executing, `this` in the red area would represent `obj`.
4. when line12: `(obj.hi.bind(objectOfScope4))();` executing, `this` in the red area would represent `objectOfScope4`.
> Tip: again, `this` would be **meaningless** until **its function** executing, and would change its definition according to **who uses** and **how to use**.
>

# `Game_Interpreter`
## What is `Game_Interpreter`
as the following images. in the red box (**i would call it `event contents` later**), they are all controlled by`Game_Interpreter`. something like: `show text`, `add money`, `run script`, `run plugin`...etc.
#### `event contents` in `map`
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/eventContentsForMap.png)  
#### `event contents` in `troop`
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/eventContentsForTroop.png)  
#### `event contents` in `comment event`
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/eventContentsForCommonEvent.png)  




# `arrow function`
`arrow function` is similiar with `anonymous function`  
consider the following code:
```javascript
functionForArrow1 = function () {
    console.log("hello!");
}
functionArrow1 = () => {
    console.log("hello!");
};


functionForArrow2 = function (name, money) {
    console.log("Hello, i am " + name + ". i have " + money + " doller(s).");
}
functionArrow2 = (name, money) => {
    console.log("Hello, i am " + name + ". i have " + money + " doller(s).");
};


functionForArrow3 = function () {
    return 33;
}
functionArrow3 = () => {
    return 33;
};


functionForArrow4 = function (a, b) {
    return a + b;
}
functionArrow4 = (a, b) => {
    return a + b;
};
```

we can execute `arrow function` and `anonymous function` just after declaration.
```javascript
(function () {
    console.log("[executing anonymous function]");
})();

(() => {
    console.log("[executing arrow function]");
})();

(function (para1, para2) {
    console.log("[executing anonymous function] para1:" + para1 + ", para2:" + para2 + ".");
})(5, "anonymous");

((para1, para2) => {
    console.log("[executing arrow function] para1:" + para1 + ", para2:" + para2 + ".");
})(6, "arrow");
```
## `this` of `arrow function`
but `arrow function` **would not have its own `this`**. when an `arrow function` is **declared**, its `this` would be same as `this` in the excuting `function` where `arrow function` is declared. consider the following code:
```javascript
var objectOfArrow1 = {
    name: "arrow1",
    hi: function () {
        var run = () => {
            console.log(this.name);
        };
        var objectOfArrow2 = { name: "arrow2" };
        run.call(objectOfArrow2);
    }
};
var objectOfArrow3 = { name: "arrow3" };

objectOfArrow1.hi();
objectOfArrow1.hi.call(objectOfArrow3);
```
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/thisScopeForArrowFunctionInfunctionOfObject.png)  
* When `objectOfArrow1.hi();` executing until line8: `run.call(objectOfArrow2);`, line 5:`this` in red scope would be same as in green scope **because of `arrow function`**, so `this` would represent `objectOfArrow1`.
* When `objectOfArrow1.hi.call(objectOfArrow3);` executing, `this` would represent `objectOfArrow3`.

> Tip: same as `this` in `function`, `this` in `arrow function` would have meaning only when its `function` is executing.
>
How about something like:
```javascript
var objectOfArrow4 = {
    name: "arrow4",
    hi: () => {
        console.log(this);
    }
};
var objectOfArrow5 = { name: "arrow5" };
objectOfArrow4.hi(); //you would see: window
objectOfArrow4.hi.call(objectOfArrow5); //you would see: window
```
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/thisScopeInArrowFunctionOfObject.png)
* When `objectOfArrow4.hi();` executing, line 4:`this` in green scope would be same as in blue scope **because of `arrow function`**.  
  and we can just know the blue scope as `window`'s running function like `window.currentExecutingFunction();`, so `this` would represent `window`.
* When `objectOfArrow4.hi.call(objectOfArrow5);` executing, `this` would represent `window`, too.


# In the end
come back to how we make plugin: (use it for map's event)
```javascript
/*:
 * @target MZ
 * @plugindesc demo
 * @author demo
 * @help pluginDemo.js
 * this is a demo plugin.
 
 * @command set
 * @text set
 * @desc set
 *
 * @arg text
 * @type string
 * @text text
 * @desc text
*/
(() => {
    PluginManager.registerCommand("pluginDemo", "set", function (args) {
        console.log(args.text); //console the plugin parameter you use in event contents.
        console.log(this); //console triggered Game_Interpreter.
        console.log(this.character(0)); //console event triggered in current map.
    });
})();
```
we would find:
1. we execute arrow function just after declaration.
2. `PluginManager.registerCommand` **executed** with parameters in order: "pluginDemo", "set", `callback` with a parameter: `args`.
   i would call the `callback` _**plugin's `callback`**_ later.

when the plugin executing, the following code would executes:
```javascript
// rmmz_managers.js v1.1.1
// near line 3105
func.bind(self)(args);
```
```javascript
// `func` here is plugin's callback.
// self here represents Game_Interpreter which you use, like map's Game_Interpreter or troop's Game_Interpreter.
// args is same as args of plugin's callback, would defined from how you use the plugin in event contents.
```
Why we can’t use `this` in `arrow function` with `PluginManager.registerCommand`?
1. because RPGMaker MZ uses `bind` to execute, RPGMaker MZ would expect `this` would be replace with `Game_Interpreter` in **plugin's `callback`**.
2. when you use `this` in the `arrow function` when making plugin, `this` would represent `window`.
![](https://raw.githubusercontent.com/floatingping/rpgMakerHelperTools/master/images/thisForArrowFunction.png)  
> Tip: When **plugin's `callback`** is **declared** (the yellow box), its `this` is as same as its function(the green scope).  
and when the `arrow function` (the pink box) is **declared**, its `this` is as same as its function(the blue scope).  
that is: `this` in line4: `console.log(this);` is same as the `this` in blue scope.  
finally, the blue scope is just like executing `window.currentExecutingFunction();`, so `this` in blue scope would represent `window`, and therefore `this` in line4 represents `window`.

Finally, you can test the following plugin, and change `isEnd` in console to see what happened:
```javascript
(() => {
    PluginManager.registerCommand("pluginDemo", "set", (args) => {
        console.log(args.text); //console the plugin parameter you use in event contents.
        console.log(this); //console triggered Game_Interpreter.
        console.log(this.isEnd);
    });
})();

var isEnd = true;
```


