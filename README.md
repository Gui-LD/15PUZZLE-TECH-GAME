# 🧩 Quebra-Cabeça 15

Um jogo clássico de raciocínio lógico (15-Puzzle), desenvolvido em HTML, CSS e JavaScript puro. O objetivo é organizar as peças numeradas de 1 a 15 em ordem crescente, deslizando-as pelo espaço vazio em um tabuleiro 4×4.

O jogo possui uma interface com visual tecnológico, inspirada em terminais, com tema escuro e detalhes em neon verde e azul.

## 🎮 Como jogar

O objetivo é organizar as peças na seguinte sequência:

```text
 1   2   3   4
 5   6   7   8
 9  10  11  12
13  14  15   _
```

O espaço vazio deve ficar na última posição.

### Controles

- **Clique nas peças:** movimenta uma peça em direção ao espaço vazio.
- **Clique em peças da mesma linha ou coluna:** permite deslizar várias posições de uma vez.
- **Setas do teclado (← ↑ ↓ →):** movimentam as peças.
- **U ou Ctrl + Z:** desfaz o último movimento.
- **N:** inicia uma nova partida.

## ✨ Funcionalidades

- Tabuleiro interativo de 4×4.
- Embaralhamento aleatório com garantia de que o jogo seja solucionável.
- Contador de movimentos.
- Cronômetro automático.
- Sistema de recorde com armazenamento local (`localStorage`).
- Função para desfazer movimentos.
- Efeitos sonoros durante as ações.
- Música de fundo no estilo chiptune.
- Identificação visual das peças posicionadas corretamente.
- Tela de vitória com informações da partida.
- Botão para iniciar uma nova partida.
- Interface responsiva para diferentes tamanhos de tela.
- Suporte à preferência de redução de animações do dispositivo.

## 🛠️ Tecnologias utilizadas

- **HTML5:** estrutura do jogo.
- **CSS3:** estilização, animações e layout responsivo.
- **JavaScript:** lógica, movimentação das peças, cronômetro, pontuação e áudio.
- **Web Audio API:** geração de efeitos sonoros e música.
- **LocalStorage:** armazenamento do recorde no navegador.

## 🚀 Como executar

O projeto não precisa de instalação de dependências ou servidor backend.

1. Baixe ou clone este repositório.
2. Localize o arquivo `index.html`.
3. Abra o arquivo diretamente em um navegador moderno.
4. Clique em **Novo jogo** para começar a jogar.

## 📁 Estrutura do projeto

```text
quebra-cabeca-15/
│
└── index.html
```

Todo o projeto está concentrado em um único arquivo HTML, incluindo estilos CSS e scripts JavaScript.

## 🏆 Objetivo

Organizar todas as peças de 1 a 15 no menor número possível de movimentos e no menor tempo possível.

Desafie sua lógica, desenvolva sua capacidade de raciocínio e tente superar seu próprio recorde!

---

**Desenvolvido com HTML, CSS e JavaScript.**
