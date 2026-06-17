# JavaScript Lecture: Scope, Hoisting, Recursion & Closure

In fail hammai konsepti mavzuhoyi muhimi JavaScript-ro ki dar dars omûxta shudaand, bo misolhoyash dar bar megirad.

---

## 1. Scope (Doirai amal)
[cite_start]**Scope** in konteksti joriyi ijroi kod ast, ki dar on qiymatho va ifodaho "namoyon" yane dastyas meboshand[cite: 51]. [cite_start]Agar taƣyiryobanda dar scope-i jorӣ naboshad, onro istifoda burdan nametavonad[cite: 52].

### Nav'hoyi Scope:
* [cite_start]**Global Scope:** Default baroi hammai kodho, ki az har jo dastyas ast[cite: 55, 61].
* [cite_start]**Function Scope:** Taƣyiryobandahoe, ki dar daxili funksiya e'lon shudaand va faqat dar daxili on kor mekunand[cite: 56, 72].
* [cite_start]**Block Scope (ES6):** Faqat dar daxili `if`, `for` va ƣayra (bo `let` va `const`) dastyas ast[cite: 56, 64, 70].

### Misolho baroi Scope:
```javascript
// 1. Global Scope
const globalVar = "Man global hastam";

function testScope() {
    // 2. Function Scope
    const functionVar = "Man dar daxili funksiya hastam";
    console.log(globalVar); // Dastyas ast

    if (true) {
        // 3. Block Scope
        const blockVar = "Man dar daxili block hastam";
        var functionScopedVar = "Man bo var hastam"; 
        console.log(blockVar); // Dastyas ast
    }
    
    // console.log(blockVar); // Error: ReferenceError (bo let/const block scope ast)
    console.log(functionScopedVar); // Dastyas ast (chunki 'var' funksionali ast)
}

testScope();
// console.log(functionVar); // Error: ReferenceError





// 1. Function Hoisting
sayHello(); // Kor mekunad! Chunki funksiya hoist shudaast.

function sayHello() {
    console.log("Salom!");
}

// 2. Var Hoisting
console.log(a); // Undefined nishon midihad (error namegûyad)
var a = 5;

// 3. Let/Const Hoisting (TDZ)
// console.log(b); // Error: ReferenceError (Chunki dar TDZ ast)
let b = 10;



// Misoli 1: Yoftani Faktorial
function factorial(n) {
    // Base condition
    if (n === 1) return 1;
    // Recursive call
    return n * factorial(n - 1);
}
console.log(factorial(5)); // Javoʙ: 120

// Misoli 2: Countdown (Az n to 1 hisob kardan)
function countdown(number) {
    console.log(number);
    // Base condition
    if (number <= 1) {
        return;
    }
    // Recursive call
    countdown(number - 1);
}
countdown(3); // Nishon midihad: 3, 2, 1




// Misoli 1: Counter-i maxfӣ
function createCounter() {
    let count = 0; // In taƣyiryobanda maxfӣ memonad
    return function() {
        count++;
        return count;
    };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2

// Misoli 2: Generator-i salomale'k
function greet(greeting) {
    return function(name) {
        console.log(`${greeting}, ${name}!`);
    };
}

const sayWelcome = greet("Xush omaded");
sayWelcome("Ali"); // Javoʙ: Xush omaded, Ali!
