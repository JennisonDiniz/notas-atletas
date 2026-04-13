# 🤸 Notas Atletas

Aplicação em JavaScript que calcula a média válida das notas de atletas em uma competição de ginástica artística, desconsiderando a maior e a menor nota atribuídas pelos jurados.

---

## 📋 Sobre o Projeto

Em competições de ginástica artística, cinco jurados avaliam cada atleta nos seguintes critérios:

- ⏱️ Tempo de duração da apresentação
- 🎨 Originalidade da coreografia
- 🧍 Postura do atleta
- 🤸 Dificuldade das acrobacias
- 🎵 Sincronismo

### Regras da competição

1. Cada jurado atribui uma nota de **1 a 10**
2. A média final é calculada com base nas **três notas do meio**, eliminando a maior e a menor

---

## 🚀 Como Executar

### Pré-requisitos

- Ter o [Node.js](https://nodejs.org) instalado **ou**
- Usar o console do navegador

### Opção 1 — Node.js (terminal)

```bash
# Clone o repositório
git clone https://github.com/seuusuario/notas-atletas

# Entre na pasta
cd notas-atletas

# Execute o arquivo
node notas-atletas.js
```

### Opção 2 — Navegador

1. Abra o navegador (Chrome, Firefox, Edge…)
2. Pressione `F12` para abrir o DevTools
3. Clique na aba **Console**
4. Cole o código e pressione `Enter`

---

## 📂 Estrutura do Projeto

```
notas-atletas/
│
├── notas-atletas.js   → código principal
└── README.md          → documentação do projeto
```

---

## 🧠 Explicação do Código — Passo a Passo

### 1. Matriz de atletas

```js
let atletas = [
  {
    nome: "Cesar Abascal",
    notas: [10, 9.34, 8.42, 10, 7.88]
  },
  // ... outros atletas
];
```

Cada atleta é um **objeto** com duas propriedades:
- `nome` → string com o nome do atleta
- `notas` → array com as 5 notas dos jurados

---

### 2. Função principal

```js
function calcularResultados(objAtletas) { ... }
```

Recebe a matriz de atletas como argumento e processa cada um.

---

### 3. Laço `for` — percorre cada atleta

```js
for (let i = 0; i < objAtletas.length; i++) {
  let atleta = objAtletas[i];
  // ...
}
```

- `i` começa em `0` (primeiro atleta)
- Avança até o último (`length - 1`)
- A cada volta, `atleta` representa o atleta atual

---

### 4. Ordenar as notas

```js
let notasOrdenadas = atleta.notas.slice().sort((a, b) => a - b);
```

- `.slice()` cria uma **cópia** do array original (para não alterar os dados)
- `.sort((a, b) => a - b)` ordena do **menor para o maior** numericamente

> ⚠️ Sem `(a, b) => a - b`, o `.sort()` padrão trata números como texto e ordena errado. Por exemplo, `10` viria antes de `7` por causa do caractere "1".

Resultado para Cesar Abascal:
```
[7.88, 8.42, 9.34, 10, 10]
```

---

### 5. Eliminar a maior e a menor nota

```js
let notasComputadas = notasOrdenadas.slice(1, 4);
```

- `slice(1, 4)` pega os índices 1, 2 e 3 — as **três notas do meio**
- O índice `0` (menor nota) é descartado
- O índice `4` (maior nota) é descartado

Resultado para Cesar Abascal:
```
[8.42, 9.34, 10]
```

---

### 6. Somar as notas válidas

```js
let soma = 0;
notasComputadas.forEach(nota => soma += nota);
```

- `forEach` percorre cada nota do meio
- Acumula a soma em `soma`

---

### 7. Calcular a média

```js
let media = soma / notasComputadas.length;
```

- Divide a soma pelo número de notas (sempre 3)

---

### 8. Exibir o resultado

```js
console.log(`Atleta: ${atleta.nome}`);
console.log(`Notas Obtidas: ${notasOrdenadas.reverse().join(",")}`);
console.log(`Média Válida: ${media}`);
console.log("");
```

- `.reverse()` inverte a ordem (maior para menor) antes de exibir
- `.join(",")` transforma o array em string separada por vírgulas
- A linha vazia `console.log("")` separa visualmente cada atleta

---

## 📊 Saída Esperada

```
Atleta: Cesar Abascal
Notas Obtidas: 10,10,7.88,8.42,9.34
Média Válida: 9.253333333333334

Atleta: Fernando Puntel
Notas Obtidas: 10,10,7,8,9.33
Média Válida: 9.11

Atleta: Daiane Jelinsky
Notas Obtidas: 10,7,8,9.5,9.5
Média Válida: 9

Atleta: Bruno Castro
Notas Obtidas: 10,10,10,9,9.5
Média Válida: 9.833333333333334
```

---

## 🛠️ Tecnologias Utilizadas

- **JavaScript** (ES6+)
- Métodos de array: `.sort()`, `.slice()`, `.forEach()`, `.reverse()`, `.join()`
- Template literals (`` ` ` ``)

---

## 👨‍💻 Autor

Feito como projeto de certificação do curso DEVstart.
