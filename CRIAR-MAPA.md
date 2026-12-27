---
name: criar-mapa-amazfit
description: Use quando o Nick pedir um mapa novo para o app Mapas do Amazfit Bip 6 (cidade, país, livro, jogo ou lugar inventado), quiser mudar um mapa que já está no app, ou pedir um mapa no mesmo estilo dos mapas de The Witcher e de São Paulo.
---

# Criar um mapa para o app Mapas

O app mostra mapas prontos, cortados em quadrados de 240 pontos. Criar um mapa é: juntar os dados, desenhar no estilo da estante, gerar as imagens de cada zoom, inscrever no app e empacotar uma versão nova.

O código do app não muda. A lista de mapas, os zooms e as opções saem de `desenho/mapas.json`.

## Como o Nick quer que seja feito

1. **Por partes.** Mostre o mapa e espere a aprovação antes de colocar no app. Só empacote depois do sim.
2. **Só o que ele pediu.** Sem busca, sem botões extras e sem funções novas por conta própria.
3. **Pouca informação de cada vez.** De longe, só o essencial. O resto aparece ao aproximar ou por uma opção de ligar e desligar.
4. **Mapa de livro ou jogo:** entram todos os lugares, sem esconder nada por spoiler. Ficam de fora personagens, resumos e caminhos.
5. **O repositório é público.** Não escreva nele nada pessoal: endereço, rotina, em que parte do livro ele está.

Pergunte antes de desenhar só o que o pedido não disser: qual lugar, o que não pode faltar e o que deve ter chave de ligar e desligar.

## Preparar

O código está em `mapas-codigo.zip`, neste repositório.

```bash
git clone https://github.com/nickolassoares007/app-amazfit-mapas
cd app-amazfit-mapas && unzip -q mapas-codigo.zip && cd mapas
npm install
pip install --break-system-packages pillow cairocffi imagequant segno playwright
python3 desenho/cortar.py            # refaz as figuras do app
node --test testes/app.test.js       # tudo tem que passar antes de mexer
```

Precisa também do Chrome ou do Chromium, que desenha os mapas, e da fonte Roboto, para os cartões e as telas.

| Pasta | O que tem |
|---|---|
| `desenho/mapas.json` | A lista de mapas do app |
| `desenho/imagens/` | Uma imagem por zoom e combinação de opções |
| `desenho/cortar.py` | Corta as imagens e gera `lib/dados-mapas.js` e os cartões |
| `desenho-dos-mapas/modelo/` | Desenhista pronto: transforma um `mapa.json` em mapa no estilo certo |
| `desenho-dos-mapas/sao-paulo/` | Exemplo de cidade real, com dados públicos |
| `desenho-dos-mapas/the-witcher/` | Exemplo de mundo inventado, com relevo |
| `testes/` | Relógio simulado, testes e empacotamento |

## O estilo

A aparência é de atlas antigo: papel claro, regiões em cores suaves, nomes em letra de livro e traço escuro. O arquivo `modelo/estilo.css` já traz tudo isto.

| Elemento | Como é |
|---|---|
| Terra | `#f1e9d2` |
| Fundo | `#2b5560` com ondas se houver mar; `#d3ccb8` se for terra vizinha |
| Regiões | Cor suave a 24%, com uma faixa mais forte por dentro da borda |
| Cores das regiões | Verde `#4f8a55`, ocre `#c4882f`, azul `#3f78a6`, roxo `#8a5a94`, vermelho `#a8434e` |
| Divisas | Tracejado fino marrom `#4a3b2a` |
| Contorno | Linha escura `#2b2117`, a mais forte do mapa |
| Água | Rios `#2b7391`, lagos `#4d94ad` |
| Vias | Miolo creme `#fff3d2` com borda marrom `#5d3d1d` |
| Linhas de transporte | A cor oficial de cada linha, com contorno claro e a sigla numa bolinha |
| Nome de região | IM Fell English, maiúsculas espaçadas, `#5a2417` |
| Nome de lugar, estação e via | Alegreya Sans; negrito para os principais |
| Nome de água | IM Fell English itálico, azul-escuro |
| Contorno das letras | Todo nome tem contorno claro, para ler por cima de qualquer cor |

Vizinhos nunca têm a mesma cor. Relevo (montanhas, árvores) entra em mapa de fantasia; em cidade, não.

Desenhe a partir de dados ou descrições. Não copie o desenho de um mapa publicado em livro, jogo ou site.

## Os zooms

A tela tem 390 x 450 pontos. Cada zoom é uma imagem inteira do mapa, e cada um tem o dobro do tamanho do anterior.

| Zoom | Largura da imagem | O que aparece |
|---|---|---|
| 1 | 440 a 500 | O mapa todo: só regiões e as vias maiores |
| 2 | o dobro | Capitais, lugares importantes, nomes curtos das vias |
| 3 | 4 vezes | Quase tudo, com nomes completos |
| 4 (só em mapa denso) | 8 vezes | Tudo |

Nenhuma imagem pode ser menor que a tela. Três zooms bastam na maioria dos mapas. Uma cidade grande pede quatro.

**Letras:** o tamanho é em pontos da tela, igual em qualquer zoom. Nunca menos de 17; o normal é de 19 a 24.

**Ordem dos nomes:** quem vem antes escolhe o lugar, e ninguém cobre ninguém. A ordem é capitais, estações principais, vias, regiões, lugares e água. O nome que não couber some naquele zoom e volta no seguinte. No último zoom, os lugares e as estações passam na frente, porque ali nenhum pode faltar.

**Vias:** o nome acompanha o traçado e se repete a cada 380 pontos, para sempre haver um na tela.

## Desenhar com o modelo

Copie `modelo/exemplo.json` para `desenho-dos-mapas/NOME/mapa.json` e troque os dados. As medidas são livres: escolha `w` e `h` e use as mesmas unidades em todos os pontos.

| Campo | O que é |
|---|---|
| `id`, `nome` | `id` curto, sem acento nem espaço. O nome aparece no app |
| `w`, `h`, `zooms` | Tamanho do mapa e a escala de cada zoom. `w` vezes o primeiro zoom deve dar de 440 a 500 |
| `fundo`, `mar` | Cor do fundo. `mar: true` desenha as ondas |
| `inicio` | Onde o mapa abre, em fração: `[0.5, 0.5]` é o meio |
| `cartao` | Canto do recorte de 352 x 144 que vira miniatura na lista, tirado do zoom 1 |
| `opcoes` | Chaves do menu: `["vias", "Vias", false]` é o campo, o nome no app e se começa ligada |
| `curvas` | `false` para dados reais, com traçado exato. Sem ele, as linhas ficam suaves |
| `terra` | Contornos da terra |
| `regioes` | `nome`, `cor`, `pontos` e, nas maiores, `grande: true` |
| `rios`, `lagos`, `verdes` | Água e parques. Rio tem `largura` |
| `montanhas`, `arvores` | `[x, y, tamanho]` |
| `vias` | `nome`, `curto`, `pontos` e `tipo`: `g` para as grandes, `a` para as menores |
| `linhas` | `sigla`, `cor`, `pontos` e `estacoes` com `nome`, `x`, `y`, `principal` |
| `lugares` | `nome`, `x`, `y`, `tipo` (`capital`, `cidade`, `fortaleza`, `local`) e `nivel`: 1 aparece já no segundo zoom, 2 no terceiro e 3 só no último |

**Regiões vizinhas repetem exatamente os mesmos pontos na divisa, e os da costa são os mesmos de `terra`.** Sem isso, sobram frestas entre elas.

```bash
python3 desenho-dos-mapas/modelo/desenhar.py desenho-dos-mapas/NOME/mapa.json
```

O comando salva as imagens em `desenho/imagens/`, inscreve o mapa em `desenho/mapas.json` e avisa quais nomes ficaram sem lugar. Abra as imagens e olhe cada zoom antes de mostrar.

Se o mapa pedir algo que o modelo não faz, desenhe do seu jeito, no mesmo estilo. Salve as imagens com a mesma regra de nomes (`id` + combinação + `_` + zoom, como `sp10_3.webp`) e escreva a entrada em `desenho/mapas.json`.

## Opções de ligar e desligar

- Cabem **até duas** por mapa.
- Cada combinação é um conjunto de imagens: uma opção dobra o mapa, duas quadruplicam.
- No nome do arquivo, `1` é ligada e `0` é desligada, na ordem de `opcoes`. Em São Paulo, `10` é metrô ligado e vias desligadas.
- Desligar uma camada some com ela inteira, traço e nome.

## Dados

**Lugar real:** use dados públicos (prefeituras, IBGE, OpenStreetMap, repositórios no GitHub) e diga a fonte no README. Converta longitude e latitude com a mesma escala nos dois eixos: `x = longitude * cos(latitude média)`, `y = -latitude`. Confira pelo menos cinco pontos conhecidos. Uma rua que muda de nome no caminho vira dois trechos, cada um com o seu nome.

**Lugar inventado:** siga as pistas da obra (ao norte de, na foz do rio, a dois dias de). Quando a posição for escolha sua, conte ao Nick e registre no README.

Para refazer São Paulo desde os dados brutos, baixe os três repositórios em `desenho-dos-mapas/sao-paulo/dados-brutos/`:

```bash
cd desenho-dos-mapas/sao-paulo && mkdir -p dados-brutos && cd dados-brutos
git clone --depth 1 https://github.com/codigourbano/distritos-sp
git clone --depth 1 https://github.com/nucleo-digital/sp-mapas
git clone --depth 1 https://github.com/jtrecenti/sptrans
cd ../ferramentas && python3 vias.py && python3 desenhar_mapa.py && python3 ../relogio/gerar.py
```

## Colocar no app

Só depois da aprovação do Nick. `N` é o número da versão, um a mais que o do último `mapas-N.zip`.

```bash
python3 desenho/cortar.py
node --test testes/app.test.js
python3 testes/telas.py
python3 testes/empacotar.py N
```

Tudo sai em `entrega/`:

| Arquivo | Para que serve |
|---|---|
| `mapas-N.zip` | O app. O número novo no nome evita que o celular baixe a versão antiga |
| `qrcode-mapas.png` | QR code que aponta para o `mapas-N.zip` |
| `mapas-telas.png` | Imagem para o README |
| `mapas-codigo.zip` | O código com o mapa novo. Sem ele, o próximo mapa começaria do código antigo |

Atualize também o `README.md`: o nome do mapa, a fonte dos dados, o nome do arquivo novo e a lista de versões.

**Limites:** `mapas-N.zip` até 20 MB (limite do jsDelivr, que entrega o arquivo ao celular) e `mapas-codigo.zip` até 25 MB (limite do site do GitHub). O comando avisa se passar. Com dois mapas, o app tem 7 MB para baixar e 44 MB no relógio, e roda sem engasgar.

## Entregar ao Nick

Mande os cinco arquivos e estes passos:

1. No GitHub, enviar os arquivos ao repositório `app-amazfit-mapas`, sem mudar os nomes.
2. No app Zepp, abrir o **Modo desenvolvedor** do Bip 6 e ler o `qrcode-mapas.png` pela galeria.
3. Instalar por cima do app atual, sem apagar.
4. Conferir no relógio e só então apagar do repositório o `mapas-N.zip` anterior.

## Conferir antes de entregar

- [ ] Todos os testes passam
- [ ] Cada zoom foi olhado, em todas as combinações de opções
- [ ] No último zoom, nenhum lugar ficou sem nome
- [ ] Nenhum nome está cortado, em cima de outro ou menor que 17 pontos
- [ ] Em lugar real, as posições foram conferidas com pontos conhecidos
- [ ] Os mapas antigos continuam na lista e abrem
- [ ] README atualizado e sem dados pessoais

## O que já se sabe do relógio

- O botão de cima abre as opções: o app recebe o toque simples, mesmo com a documentação da Zepp dizendo o contrário.
- O botão de baixo fica livre para o relógio.
- Apagar um elemento da tela durante o toque trava o relógio. Por isso as trocas de tela esperam 20 ms.
- Cada quadrado ocupa 58 KB no relógio, qualquer que seja o desenho. Quadrados iguais são guardados uma vez só.
- O número do app (`appId` 1096718) não pode mudar, senão ele instala como outro aplicativo.
