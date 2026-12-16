# Casa em Chamas

Mini jogo de exploração desenvolvido com **HTML5 e CSS3**, sem JavaScript. O jogador assume o papel de um bombeiro e navega pelos cômodos usando links HTML.

## Como jogar

1. Abra `index.html` no navegador.
2. Clique em **Começar missão**.
3. A primeira localização é a **Rua**.
4. Escolha uma das passagens disponíveis em cada cômodo.
5. O jogo termina ao chegar ao `Quarto2.html`, onde a pessoa é encontrada.

## Estrutura

```text
casa_em_chamas/
├── index.html
├── Rua.html
├── Sala.html
├── Cozinha.html
├── Quarto.html
├── Quarto2.html
├── Banheiro.html
├── Corredor.html
├── Garagem.html
├── Quintal.html
├── README.md
└── assets/
    └── img/
```

## Mapa de navegação

- **Rua:** Sala, Quarto ou Garagem.
- **Sala:** Corredor, Cozinha ou Rua.
- **Cozinha:** Sala ou Quintal.
- **Quarto:** Corredor ou Rua.
- **Corredor:** Sala, Banheiro, Quarto, Quarto 2 ou Garagem.
- **Banheiro:** Corredor.
- **Garagem:** Rua ou Corredor.
- **Quintal:** Cozinha ou Rua.
- **Quarto 2:** destino final; missão concluída.

## Sobre `assets/img`

A pasta `assets/img/` é o local convencional para guardar imagens do projeto (por exemplo, fotos/ilustrações de geladeira, fogão, cama e sofá). Neste protótipo ela fica preparada, mas a interface usa emojis e CSS para não depender de imagens externas. Para adicionar imagens, salve os arquivos nessa pasta e use, por exemplo:

```html
<img src="assets/img/geladeira.svg" alt="Geladeira" />
```

Se preferir nomes sem espaços e sem acentos, use `Quarto.html` em vez de `Quarto .html`. O arquivo `Quarto2.html` representa o segundo quarto e é o destino da missão.

## Tecnologias

- HTML5: estrutura e navegação entre páginas.
- CSS3: apresentação visual, incluído dentro de cada arquivo HTML.
- JavaScript: não utilizado.

## Observação

O mapa é implementado por links entre páginas independentes. Não há dicas sobre qual caminho seguir; o jogador recebe apenas a localização atual e as passagens disponíveis.
