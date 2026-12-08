TypeScript 是 JavaScript 的一个超集，支持 ECMAScript 6 标准。

# 数据结构
| 类型          | 描述                     | 示例                                                      |
| ----------- | ---------------------- | ------------------------------------------------------- |
| `string`    | 表示文本数据                 | `let name: string = "Alice";`                           |
| `number`    | 表示数字，包括整数和浮点数          | `let age: number = 30;`                                 |
| `boolean`   | 表示布尔值 `true` 或 `false` | `let isDone: boolean = true;`                           |
| `array`     | 表示相同类型的元素数组            | `let list: number[] = [1, 2, 3];`                       |
| `tuple`     | 表示已知类型和长度的数组           | `let person: [string, number] = ["Alice", 30];`         |
| `enum`      | 定义一组命名常量               | `enum Color { Red, Green, Blue };`                      |
| `any`       | 任意类型，不进行类型检查           | `let value: any = 42;`                                  |
| `void`      | 无返回值（常用于函数）            | `function log(): void {}`                               |
| `null`      | 表示空值                   | `let empty: null = null;`                               |
| `undefined` | 表示未定义                  | `let undef: undefined = undefined;`                     |
| `never`     | 表示不会有返回值               | `function error(): never { throw new Error("error"); }` |
| `object`    | 表示非原始类型                | `let obj: object = { name: "Alice" };`                  |
| `union`     | 联合类型，表示可以是多种类型之一       | `let id: string \| number`                              |
| `unknown`   | 不确定类型，需类型检查后再使用        | `let value: unknown = "Hello";`                         |
**类型断言**
类型断言可以让开发者明确告诉编译器变量的类型，常用于无法推断的情况。可以使用 `as` 或尖括号语法。
```ts
let someValue: any = "this is a string";
let strLength: number = (someValue as string).length;
```

**字面量类型**
字面量类型可以让变量只能拥有特定的值，用于结合联合类型定义变量的特定状态。
```ts
let direction: "up" | "down" | "left" | "right";
direction = "up";
```

# 运算符
**类型运算符 `typeof`**
```ts
var num = 12 
console.log(typeof num);   //输出结果: number
```

# 条件语句
```ts
var num:number = 12; 
if (num % 2==0) { 
    console.log("偶数"); 
} else {
    console.log("奇数"); 
}
```

```ts
switch(expression){
    case constant-expression  :
       statement(s);
       break; /* 可选的 */
    case constant-expression  :
       statement(s);
       break; /* 可选的 */
  
    /* 您可以有任意数量的 case 语句 */
    default : /* 可选的 */
       statement(s);
}
```

# 循环语句
**for**
```ts
var num:number = 5; 
var i:number; 
var factorial = 1; 
 
for(i = num;i>=1;i--) {
   factorial *= i;
}
console.log(factorial)
```

**for in**
```ts
var j:any; 
var n:any = "a b c" 
 
for(j in n) {
    console.log(n[j])  
}
```

**while**
```ts
var num:number = 5; 
var factorial:number = 1; 
 
while(num >=1) { 
    factorial = factorial * num; 
    num--; 
} 
console.log("5 的阶乘为："+factorial);
```

**do while**
```ts
var n:number = 10;
do { 
    console.log(n); 
    n--; 
} while(n>=0);
```

# 函数
**可选参数**
```ts
function buildName(firstName: string, lastName?: string) {
    if (lastName)
        return firstName + " " + lastName;
    else
        return firstName;
}
 
let result1 = buildName("Bob");  // 正确
let result2 = buildName("Bob", "Adams", "Sr.");  // 错误，参数太多了
let result3 = buildName("Bob", "Adams");  // 正确
```

**默认参数**
```ts
function calculate_discount(price:number,rate:number = 0.50) { 
    var discount = price * rate; 
    console.log("计算结果: ",discount); 
} 
calculate_discount(1000) 
calculate_discount(1000,0.30)
```

**变长参数**
```ts
function addNumbers(...nums:number[]) {  
    var i;   
    var sum:number = 0; 
    
    for(i = 0;i<nums.length;i++) { 
       sum = sum + nums[i]; 
    } 
    console.log("和为：",sum) 
 } 
 addNumbers(1,2,3) 
 addNumbers(10,10,10,10,10)
```

**匿名函数**
```ts
var msg = function() { 
    return "hello world";  
} 
console.log(msg())
```

**构造函数**
```ts
var myFunction = new Function("a", "b", "return a * b"); 
var x = myFunction(4, 3); 
console.log(x);
```

**lambda 表达式**
```ts
var foo = (x:number)=>10 + x 
console.log(foo(100))      //输出结果为 110
```

**函数重载**
重载是方法名字相同，而参数不同，返回类型可以相同也可以不同。
```ts
function disp(string):void; 
function disp(number):void;
```

**箭头函数**
```ts
// 传统函数定义
var add1 = function(a: number, b: number): number {
    return a + b;
};

// 箭头函数：单行函数可以省略大括号和 return
var add2 = (a: number, b: number): number => a + b;

// 单参数可以省略括号
var double = (n: number): number => n * 2;

// 无参数函数
var getRandom = (): number => Math.random();

console.log("add1: " + add1(1, 2));
console.log("add2: " + add2(3, 4));
console.log("double: " + double(5));
console.log("random: " + getRandom().toFixed(2));
```


