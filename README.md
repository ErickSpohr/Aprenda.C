<div align="center">

# Aprenda<span>.</span>C

**Plataforma gratuita para aprender linguagem C do zero, com teoria, quizzes e desafios compilados de verdade no navegador.**

[![Acessar o site](https://img.shields.io/badge/Acessar-o%20site-982424?style=for-the-badge&logo=googlechrome&logoColor=white)](https://erickspohr.github.io/Aprenda.C/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Judge0](https://img.shields.io/badge/Judge0-compilador%20online-2E3A59)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?logo=githubpages&logoColor=white)

<img src="docs/screenshots/inicio.png" alt="Página inicial do Aprenda.C" width="820">

</div>

---

## Sobre

Quem começa a programar em C costuma esbarrar em dois obstáculos: material espalhado e a necessidade de instalar e configurar um compilador antes de escrever a primeira linha. O **Aprenda.C** junta tudo em um só lugar: teoria em linguagem simples, quizzes para fixar o conteúdo e desafios de código que são **compilados e executados de verdade**, direto no navegador, sem instalar nada.

Projeto Integrador desenvolvido por estudantes de Ciência da Computação da **URI Santo Ângelo**.

## Funcionalidades

| | |
| --- | --- |
| 📖 **Teoria clara** | Explicações curtas com exemplos de código comentados |
| 🎯 **Quizzes** | 66 questões de múltipla escolha com correção imediata |
| ⌨️ **Desafios de código** | 25 exercícios com editor no navegador e compilação real via Judge0 |
| ✅ **Correção em duas etapas** | A saída precisa ser idêntica à esperada **e** o código precisa usar a abordagem pedida (ex.: `while`, recursão, ponteiros) |
| 📊 **Progresso salvo** | Avanço por módulo guardado no navegador (localStorage), sem cadastro |
| 💸 **Gratuito** | Nenhum login, instalação ou custo |

## Telas

<p align="center">
  <img src="docs/screenshots/teoria.png" width="820" alt="Teoria do módulo de funções">
</p>
<p align="center">
  <img src="docs/screenshots/quiz.png" width="405" alt="Quiz do módulo">
  <img src="docs/screenshots/desafio.png" width="405" alt="Desafio de código resolvido">
</p>

## Trilha de aprendizado

| Módulo | Conteúdo | Quiz | Desafios |
| --- | --- | :---: | :---: |
| 🏁 **1. Introdução ao C** | História, estrutura de um programa, `printf`, `\n` e `\t` | 12 | 5 |
| 📦 **2. Variáveis e tipos** | `int`, `float`, `double`, `char`, `scanf`, operadores, `#define` | 9 | 5 |
| 🔀 **3. Estruturas de controle** | `if/else`, `switch`, `for`, `while`, `do-while`, `break`, `continue` | 15 | 5 |
| ⚙️ **4. Funções** | Declaração, parâmetros, retorno, escopo e recursão | 15 | 5 |
| 📌 **5. Ponteiros** | Endereços, `&` e `*`, passagem por referência, aritmética de ponteiros | 15 | 5 |

Cada módulo vale 100%: o quiz e os desafios concluídos somam para a barra de progresso, que aparece também na página inicial.

## Como funciona a correção

```
 Editor (navegador) ──► Judge0 (ce.judge0.com) ──► compila com GCC e executa
                                                        │
          ┌─────────────────────────────────────────────┘
          ▼
 1. Erro de compilação / execução / tempo esgotado? ──► mostra a mensagem
 2. Saída igual à esperada?                         ──► senão: "Quase!"
 3. Código usa a abordagem pedida?                  ──► análise de tokens (ignora espaços e comentários)
          ▼
 ✓ Exercício concluído e salvo no progresso
```

A verificação da abordagem impede, por exemplo, imprimir `Soma: 55` direto em vez de somar com um laço.

## Estrutura

```
Aprenda.C/
├── index.html          # Página inicial, trilha e progresso geral
├── script.js           # Navegação e progresso da página inicial
├── style.css
├── verificador.js      # Integração com o Judge0 e regras de cada desafio
└── modulos/
    ├── introducao/     # index.html (teoria + desafios), script.js (quiz e progresso), style.css
    ├── variaveis/
    ├── controle/
    ├── funcoes/
    └── ponteiros/
```

Feito só com HTML, CSS e JavaScript puro, sem frameworks e sem backend próprio.

## Rodando localmente

Não há build. Basta servir a pasta com qualquer servidor estático:

```bash
git clone https://github.com/ErickSpohr/Aprenda.C.git
cd Aprenda.C
python -m http.server 8000
```

E abrir `http://localhost:8000`. A execução dos desafios precisa de internet, pois usa a instância pública do Judge0.

---

<div align="center">

Aprenda<b>.</b>C · Projeto Integrador · Ciência da Computação · URI Santo Ângelo

</div>
