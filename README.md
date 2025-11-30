<img src="./public/logo.png" style="margin-bottom: 10px;"/>

# 🧩 Gerador de Avatares SVG — Projeto A3 de Computação Gráfica

Este projeto é uma **biblioteca para gerar ícones de perfil SVG** de forma pseudo-aleatória a partir de um texto fornecido pelo usuário.  
O avatar é construído combinando diferentes partes visuais e variações estéticas, garantindo que cada entrada gere um resultado único.

# 🏗 Arquitetura

Framework: Vue.js

Organização: componente principal responsável por receber um input de texto e gerar um avatar combinando várias camadas SVG (corpo, cabelo, chapéu, óculos, bigode, etc.).

Assets: todas as partes visuais são armazenadas como arquivos SVG no projeto e usadas como camadas que se sobrepõem para compor o avatar.

## 🎨 O que o avatar pode variar?

Os avatares são montados combinando componentes SVG, podendo mudar entre:

- 🎨 **Cor do corpo**  
- 💇 **Cabelo**  
- 👒 **Chapéu**  
- 👓 **Óculos**  
- 👨‍🦰 **Bigode**

Cada item é selecionado com base em um hash ligado ao texto de entrada, garantindo **consistência** (a mesma palavra sempre gera o mesmo avatar).


## Como rodar?

Clone ou faça o download deste repositório. Acesse a pasta, instale as dependências e execute-o com `npm run dev`  

```bash
git clone https://github.com/nathanielrei/Gerador-de-Avatares-SVG-Projeto-A3-de-Computacao-Grafica-.git
cd svguid
npm install
npm run dev
```

Abra o navegador e acesse a url: `http://localhost:5173/`

<img src="./assets/tela01.png" style="margin-bottom: 10px;"/>

Cada identificador digitado irá gerar uma chave hash que poderá ser visualizada a partir do botão ao lado.

<img src="./assets/tela02.png" style=""/>
<img src="./assets/tela03.png" style="margin-bottom: 10px;"/>


## 📚 Sobre o projeto

Este gerador foi desenvolvido como parte da A3 da disciplina de Computação Gráfica, utilizando conceitos de composição de imagens vetoriais e geração pseudo-aleatória baseada em strings de chaves hash.

## integrantes:

Enzo Silva Araújo                   RA: 8222248346<br>
Henrique Brenner Alves Matias       RA: 824221613 <br>
José Iran Barbosa Fernandes Júnior  RA: 822163632 <br>
Matheus De Paula Oliveira           RA: 822160889 <br>
Nathan Ferreira dos Reis            RA: 822156739 <br>
Victor de Carvalho Araújo           RA: 822133651 <br>

