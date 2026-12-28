<div align="center">

<img src="numerico/assets/icon.png" alt="Ícone do aplicativo NumCalc" width="150">

# NumCalc

**Métodos numéricos no celular, com o passo a passo dos métodos iterativos.**

Encontre raízes de funções, resolva sistemas lineares e ajuste curvas em um só aplicativo.

![React Native](https://img.shields.io/badge/React%20Native-0.81-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-SDK%2054-000020?style=for-the-badge&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-1D9E75?style=for-the-badge)

[Sobre](#sobre) •
[Funcionalidades](#funcionalidades) •
[Como usar](#como-usar) •
[Como executar](#como-executar) •
[Estrutura](#estrutura-do-projeto) •
[Equipe](#equipe)

</div>

<br>

<table align="center">
  <tr>
    <td align="center"><img src="docs/screenshots/inicio.png" alt="Tela inicial com os módulos do aplicativo" width="200"><br><sub><b>Início</b></sub></td>
    <td align="center"><img src="docs/screenshots/raizes.png" alt="Raiz calculada pelo método de Newton-Raphson" width="200"><br><sub><b>Raízes de Funções</b></sub></td>
    <td align="center"><img src="docs/screenshots/sistemas.png" alt="Sistema 3x3 resolvido por Gauss-Seidel" width="200"><br><sub><b>Sistemas Lineares</b></sub></td>
    <td align="center"><img src="docs/screenshots/curvas.png" alt="Regressão linear com cinco pontos" width="200"><br><sub><b>Ajuste de Curvas</b></sub></td>
  </tr>
</table>

## Sobre

O **NumCalc** reúne, em uma interface simples, os principais métodos estudados na disciplina de **Computação Numérica** do curso de Ciência da Computação do **UNISAGRADO**. Basta escolher um método, informar os dados e tocar em **Calcular**.

Cada tela já abre com um exemplo preenchido, e os cálculos são feitos no próprio celular.

## Funcionalidades

### 📈 Raízes de Funções

| Método | O que você informa |
| :--- | :--- |
| Bisseção | Função, intervalo $[a, b]$ e tolerância |
| Ponto Fixo | Função de iteração $g(x)$, chute inicial e tolerância |
| Newton-Raphson | Função, chute inicial e tolerância (a derivada é calculada numericamente) |
| Secantes | Função, dois chutes iniciais e tolerância |

### 🧮 Sistemas Lineares

Resolve sistemas **2x2, 3x3 e 4x4** a partir da matriz aumentada $[A|b]$.

| Método | Tipo |
| :--- | :--- |
| Eliminação de Gauss, com pivoteamento parcial | Direto |
| Fatoração LU | Direto |
| Jacobi | Iterativo |
| Gauss-Seidel | Iterativo |

### 📊 Ajuste de Curvas

| Método | Resultado |
| :--- | :--- |
| Regressão Linear | Equação da reta, coeficientes e $R^2$ |
| Mínimos Quadrados | Polinômio de grau 2, 3 ou 4, coeficientes e $R^2$ |

Os métodos iterativos mostram o valor obtido em **cada iteração**, até um limite de 100, e avisam quando não há convergência.

## Como usar

As funções são escritas com a sintaxe do [math.js](https://mathjs.org/docs/expressions/syntax.html), usando `x` como variável e ponto como separador decimal:

| Expressão | No aplicativo |
| :--- | :--- |
| $x^3 - x - 2$ | `x^3 - x - 2` |
| $e^x - 3x$ | `exp(x) - 3x` |
| $\ln(x)$ | `log(x)` |
| $\sqrt{x}$ | `sqrt(x)` |
| $\text{sen}(x)$ | `sin(x)` |

> [!TIP]
> No **Ponto Fixo**, digite a função de iteração $g(x)$, e não $f(x)$. Para resolver $x^3 - x - 2 = 0$, por exemplo, use `(x+2)^(1/3)`, que converge para 1.5214.

> [!NOTE]
> **Jacobi** e **Gauss-Seidel** têm convergência garantida quando a matriz é estritamente diagonal dominante. Fora desse caso, podem não convergir.

## Tecnologias

| Tecnologia | Uso no projeto |
| :--- | :--- |
| [React Native](https://reactnative.dev) e [Expo](https://expo.dev) | Base do aplicativo |
| [TypeScript](https://www.typescriptlang.org) | Linguagem |
| [Expo Router](https://docs.expo.dev/router/introduction/) | Navegação entre as telas |
| [math.js](https://mathjs.org) | Interpretação das funções digitadas |

Com exceção da leitura das funções, os métodos numéricos foram implementados no próprio projeto.

## Como executar

### Pré-requisitos

- [Node.js](https://nodejs.org) 20.19.4 ou superior
- Um celular com o [Expo Go](https://expo.dev/go) compatível com o **SDK 54**, ou um emulador

### 1. Clone o repositório e instale as dependências

O aplicativo fica dentro da pasta `numerico`:

```bash
git clone https://github.com/MuriloMoretto/NumCalc.git
cd NumCalc/numerico
npm install
```

### 2. Inicie o projeto

```bash
npx expo start
```

Leia o QR code com o Expo Go no Android, ou com a câmera no iPhone. O celular e o computador precisam estar na mesma rede.

## Estrutura do projeto

```text
NumCalc/
├── docs/screenshots/        # Imagens deste README
└── numerico/                # Aplicativo
    ├── app/
    │   ├── _layout.tsx      # Navegação e títulos das telas
    │   ├── index.tsx        # Tela inicial
    │   ├── raizes.tsx       # Raízes de funções
    │   ├── sistemas.tsx     # Sistemas lineares
    │   ├── curvas.tsx       # Ajuste de curvas
    │   └── sobre.tsx        # Sobre o aplicativo
    ├── assets/              # Ícones
    ├── app.json             # Configuração do Expo
    ├── eas.json             # Perfis de build do EAS
    └── package.json         # Dependências e scripts
```

## Equipe

**Desenvolvimento**

- Carlos Eduardo Rodrigues Silva
- Daniel Lucarelli Cerri
- Melck Silva de Oliveira Nascimento
- Murilo Moretto Marques ([@MuriloMoretto](https://github.com/MuriloMoretto))

**Disciplina**

- Computação Numérica, Prof. Guilherme Biazzi Gonçalves
- Ciência da Computação, UNISAGRADO

<br>

<div align="center">

Feito com 💚 em Bauru, SP

</div>
