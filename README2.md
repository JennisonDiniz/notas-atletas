# 🤸 Atleta — Sistema de Avaliação de Ginástica Artística

Aplicação em JavaScript que recebe informações de um atleta, calcula sua categoria por idade, IMC e média válida das notas, e exibe tudo de forma organizada.

---

## 📋 Sobre o Projeto

Evolução do projeto **notas-atletas**, agora utilizando **Programação Orientada a Objetos (POO)** com uma classe `Atleta` que concentra todos os dados e cálculos de cada competidor.

Os organizadores da competição de ginástica artística solicitaram um software capaz de:

- Receber nome, idade, peso, altura e notas do atleta
- Calcular automaticamente a **categoria por faixa etária**
- Calcular o **IMC** (Índice de Massa Corporal)
- Calcular a **média válida** (descartando a maior e menor nota)

---

## 🚀 Como Executar

### Pré-requisitos

- Ter o [Node.js](https://nodejs.org) instalado **ou**
- Usar o console do navegador

### Opção 1 — Node.js (terminal)

```bash
# Clone o repositório
git clone https://github.com/seuusuario/atleta-avaliacao

# Entre na pasta
cd atleta-avaliacao

# Execute o arquivo
node atleta.js
```

### Opção 2 — Navegador

1. Abra o navegador (Chrome, Firefox, Edge…)
2. Pressione `F12` para abrir o DevTools
3. Clique na aba **Console**
4. Cole o código e pressione `Enter`

---

## 📂 Estrutura do Projeto

```
atleta-avaliacao/
│
├── atleta.js    → código principal com a classe Atleta
└── README.md    → documentação do projeto
```

---

## 🧠 Explicação do Código — Passo a Passo

### 1. O que é uma Classe?

Uma **classe** é um molde para criar objetos. Em vez de repetir código para cada atleta, criamos a classe `Atleta` uma única vez e podemos instanciar quantos atletas quisermos a partir dela.

```js
// Criando um atleta a partir da classe
const atleta = new Atleta("Cesar Abascal", 30, 80, 1.70, [10, 9.34, 8.42, 10, 7.88]);
```

---

### 2. O Construtor

```js
constructor(nome, idade, peso, altura, notas) {
  this.nome   = nome;
  this.idade  = idade;
  this.peso   = peso;
  this.altura = altura;
  this.notas  = notas;

  this.categoria   = this.calculaCategoria();
  this.imc         = this.calculaIMC();
  this.mediaValida = this.calculaMediaValida();
}
```

- O `constructor` é chamado automaticamente quando usamos `new Atleta(...)`
- `this` representa o objeto que está sendo criado
- Os cálculos já são feitos **na criação do objeto**, então os `obtem...()` apenas retornam valores prontos, sem recalcular toda vez

---

### 3. `calculaCategoria()`

```js
calculaCategoria() {
  if (this.idade >= 9  && this.idade <= 11) return "Infantil";
  if (this.idade >= 12 && this.idade <= 13) return "Juvenil";
  if (this.idade >= 14 && this.idade <= 15) return "Intermediário";
  if (this.idade >= 16 && this.idade <= 30) return "Adulto";
  return "Sem categoria";
}
```

Tabela de categorias:

| Faixa etária  | Categoria      |
|:---:|:---:|
| 9 a 11 anos   | Infantil       |
| 12 e 13 anos  | Juvenil        |
| 14 e 15 anos  | Intermediário  |
| 16 a 30 anos  | Adulto         |
| Demais idades | Sem categoria  |

---

### 4. `calculaIMC()`

```js
calculaIMC() {
  return this.peso / (this.altura * this.altura);
}
```

- Fórmula: `IMC = peso ÷ (altura × altura)`
- Para Cesar Abascal (80kg, 1.70m): `80 ÷ (1.70 × 1.70) = 27.68`

Tabela de referência do IMC:

| IMC            | Classificação  |
|:---:|:---:|
| Abaixo de 18.5 | Abaixo do peso |
| 18.5 a 24.9    | Peso normal    |
| 25.0 a 29.9    | Sobrepeso      |
| Acima de 30    | Obesidade      |

---

### 5. `calculaMediaValida()`

```js
calculaMediaValida() {
  let notasOrdenadas  = this.notas.slice().sort((a, b) => a - b);
  let notasComputadas = notasOrdenadas.slice(1, 4);

  let soma = 0;
  notasComputadas.forEach(nota => soma += nota);

  return soma / notasComputadas.length;
}
```

Passo a passo para `[10, 9.34, 8.42, 10, 7.88]`:

1. `.slice()` → copia o array sem alterar o original
2. `.sort((a, b) => a - b)` → ordena: `[7.88, 8.42, 9.34, 10, 10]`
3. `.slice(1, 4)` → pega as 3 do meio: `[8.42, 9.34, 10]`
4. `forEach` → soma: `8.42 + 9.34 + 10 = 27.76`
5. Divide por 3 → média: `9.253...`

---

### 6. Métodos de Acesso (Getters)

```js
obtemNomeAtleta()  { return this.nome; }
obtemIdadeAtleta() { return this.idade; }
obtemPesoAtleta()  { return this.peso; }
obtemNotasAtleta() { return this.notas; }
obtemCategoria()   { return this.categoria; }
obtemIMC()         { return this.imc; }
obtemMediaValida() { return this.mediaValida; }
```

Cada método simplesmente **retorna** o valor já armazenado no objeto. Isso é uma boa prática de POO chamada de **encapsulamento** — proteger os dados internos e expô-los de forma controlada.

---

### 7. Exibindo os Resultados

```js
console.log(`Nome: ${atleta.obtemNomeAtleta()}`);
console.log(`Idade: ${atleta.obtemIdadeAtleta()}`);
console.log(`Peso: ${atleta.obtemPesoAtleta()}`);
console.log(`Altura: ${atleta.altura}`);
console.log(`Notas: ${atleta.obtemNotasAtleta().join(",")}`);
console.log(`Categoria: ${atleta.obtemCategoria()}`);
console.log(`IMC: ${atleta.obtemIMC()}`);
console.log(`Média válida: ${atleta.obtemMediaValida()}`);
```

- Template literals (`` ` ` ``) permitem inserir variáveis diretamente na string com `${}`
- `.join(",")` transforma o array de notas em uma string separada por vírgulas

---

## 📊 Saída Esperada

```
Nome: Cesar Abascal
Idade: 30
Peso: 80
Altura: 1.7
Notas: 10,9.34,8.42,10,7.88
Categoria: Adulto
IMC: 27.68166089965398
Média válida: 9.253333333333334
```

---

## 🛠️ Tecnologias Utilizadas

- **JavaScript** (ES6+)
- **Programação Orientada a Objetos** — classe, construtor, métodos de instância
- Métodos de array: `.sort()`, `.slice()`, `.forEach()`, `.join()`
- Template literals

---

## 🔗 Projetos Relacionados

- [notas-atletas](https://github.com/seuusuario/notas-atletas) — Projeto anterior, versão sem classes

---

## 👨‍💻 Autor

Feito como projeto de certificação do curso DEVstart.
