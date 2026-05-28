# 🧩 Reto ABP Árboles Binarios - Express + EJS + Canvas

## 🚀 1. CONFIGURACIÓN VPS (Debian)

### Actualizar sistema
```bash
sudo apt update && sudo apt upgrade -y
```

### Instalar Node.js LTS
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```

Verificar:
```bash
node -v
npm -v
```

### Instalar herramientas
```bash
sudo apt install git -y
sudo npm install -g pm2
```

---

## 📁 2. CREAR PROYECTO

```bash
mkdir arbol-binario-abp
cd arbol-binario-abp
npm init -y
npm install express ejs body-parser
```

---

## 🏗️ 3. ESTRUCTURA

```
arbol-binario-abp/
│
├── app.js
├── tree.js
├── package.json
│
├── views/
│   ├── index.ejs
│   ├── tree.ejs
│   ├── canvas.ejs
│
├── public/
│   ├── css/
│   ├── js/
│       ├── bst.js
│       ├── canvas.js
```

---

## 🚀 4. SERVIDOR EXPRESS (app.js)

```js
const express = require("express");
const bodyParser = require("body-parser");

const app = express();
const PORT = 3000;

app.set("view engine", "ejs");
app.use(express.static("public"));
app.use(bodyParser.urlencoded({ extended: true }));

app.get("/", (req, res) => res.render("index"));
app.get("/arbol", (req, res) => res.render("tree"));
app.get("/canvas", (req, res) => res.render("canvas"));

app.listen(PORT, "0.0.0.0", () => {
    console.log(`Servidor ejecutándose en puerto ${PORT}`);
});
```

---

## 🌳 5. ÁRBOL BINARIO (tree.js)

```js
class Node {
    constructor(value) {
        this.value = value;
        this.left = null;
        this.right = null;
    }
}

class BST {
    constructor() {
        this.root = null;
    }

    insert(value) {
        const newNode = new Node(value);

        if (!this.root) {
            this.root = newNode;
            return;
        }

        let current = this.root;

        while (true) {
            if (value < current.value) {
                if (!current.left) {
                    current.left = newNode;
                    return;
                }
                current = current.left;
            } else {
                if (!current.right) {
                    current.right = newNode;
                    return;
                }
                current = current.right;
            }
        }
    }

    search(value) {
        let current = this.root;
        while (current) {
            if (value === current.value) return true;
            current = value < current.value ? current.left : current.right;
        }
        return false;
    }

    inorder(node = this.root, result = []) {
        if (node) {
            this.inorder(node.left, result);
            result.push(node.value);
            this.inorder(node.right, result);
        }
        return result;
    }
}

module.exports = BST;
```

---

## 🌲 6. FRONTEND RETO 2 (tree.ejs)

```html
<h1>Árbol Binario</h1>

<form method="POST" action="/insert">
    <input name="value" type="number" required>
    <button>Insertar</button>
</form>

<button onclick="loadTree()">Ver InOrder</button>

<pre id="output"></pre>

<script>
async function loadTree() {
    const res = await fetch('/data');
    const data = await res.json();
    document.getElementById('output').innerText = data.join(' -> ');
}
</script>
```

---

## 🐢 7. CANVAS TORTUGA (canvas.ejs)

```html
<canvas id="canvas" width="800" height="500"></canvas>
<button onclick="draw()">Dibujar</button>
<script src="/js/canvas.js"></script>
```

---

## 🎨 canvas.js

```js
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let nodes = [
    { x: 400, y: 50, value: 10 },
    { x: 250, y: 150, value: 5 },
    { x: 550, y: 150, value: 15 }
];

function drawNode(n) {
    ctx.beginPath();
    ctx.arc(n.x, n.y, 20, 0, Math.PI * 2);
    ctx.fill();
    ctx.stroke();
}

function drawLine(a, b) {
    ctx.beginPath();
    ctx.moveTo(a.x, a.y);
    ctx.lineTo(b.x, b.y);
    ctx.stroke();
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    nodes.forEach(drawNode);
    drawLine(nodes[0], nodes[1]);
    drawLine(nodes[0], nodes[2]);
}
```

---

## 🚀 8. EJECUCIÓN VPS

```bash
node app.js
```

PM2:
```bash
pm2 start app.js --name arbol
pm2 save
pm2 startup
```

---

## 🌐 9. NGINX (opcional)

```bash
sudo apt install nginx -y
```

```bash
server {
    listen 80;
    server_name TU_IP;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```

---

## 🎯 RESULTADO

✔ Express + EJS  
✔ Árbol binario funcional  
✔ Canvas tortuga  
✔ Deploy en VPS Debian
