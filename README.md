# Node-JS-Learning-
**To run This code, you need to write npm hello.js or npm hello in your terminal**

## day 1: 

### How you can create your own run script###
1. go to .json 
2. Go to scripts 
3. nwo add "start": "node hello.js"
    now you can run by simply using **"npm start"** 

# Day 2: Node.js Modules

## 1. What are Modules?

Modules allow us to divide a large program into smaller files, where each file handles a specific task.

**Advantages:**
- Code reusability.
- Better organization.
- Easier debugging and maintenance.

### Project Structure

```text
Hello-Node/
│
├── hello.js
├── math.js
└── package.json
```

## 2. Exporting and Importing Modules

Suppose we want to perform mathematical operations in a separate file.

**math.js**

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

Here, `module.exports` makes the function available to other files.

**hello.js**

```javascript
const math = require('./math');

console.log("Math value:", math(5, 6));
```

**Output:**
```text
Math value: 11
```

- `require()` imports a module.
- `./` refers to the current directory.
- `module.exports` exports functionality.

## 3. Exporting Multiple Functions

What if we want to export multiple functions?

We can create an object containing all the functions.

**math.js**

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}

module.exports = {
    add,
    subtract,
    multiply
};
```

**hello.js**

```javascript
const math = require('./math');

console.log(math.add(5, 6));
console.log(math.subtract(10, 5));
console.log(math.multiply(5, 6));
```

## 4. Types of Modules in Node.js

1. **Built-in Modules:** Provided by Node.js.
   - `fs` – File system
   - `http` – HTTP server
   - `os` – Operating system
   - `path` – File paths

2. **Local Modules:** Modules created by us.
   - Example: `require('./math')`

3. **Third-party Modules:** Modules installed using npm.
   - Example: Express (`npm install express`)

## 5. CommonJS vs ES Modules

Node.js supports two module systems.

| CommonJS | ES Modules |
|---|---|
| `require()` | `import` |
| `module.exports` | `export` |

For now, we are focusing on CommonJS.

## 6. Important Points

- Every JavaScript file can act as a module.
- `require()` imports modules.
- `module.exports` exports functions, objects or values.
- We can export multiple functions using an object.
- Node.js caches modules after loading them.

## Practice Tasks

1. Create a `math.js` file with addition, subtraction and multiplication.
2. Create a `string.js` file with reverse and string-length functions.
3. Import both files into `hello.js` and use their functions.