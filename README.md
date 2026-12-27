# App Amazfit Mapas

Mapas para ver no pulso no **Amazfit Bip 6**, sem internet. Os dois primeiros são a capital de **São Paulo** e o Continente de **The Witcher**.

![Telas do app](mapas-telas.png)

## Como usar

- **Arrastar** move o mapa.
- **+** e **−** aproximam e afastam. Quanto mais perto, mais nomes aparecem.
- **Botão de cima** do relógio abre as opções e, apertado de novo, volta ao mapa.
- Em São Paulo, as opções ligam e desligam **Metrô e trem** e **Vias**, cada um por si.
- **Trocar de mapa** e **Sair do app** também ficam nas opções.

O app lembra o último mapa, o lugar onde você parou em cada um e as opções ligadas.

## Como instalar

1. Salve a imagem `qrcode-mapas.png` na galeria do celular.
2. No app Zepp, abra **Perfil > Configurações > Sobre** e toque 7 vezes no ícone da Zepp. Se você já fez isso para outro app, pule.
3. Volte ao **Perfil**, abra o **Bip 6** e desça até **Modo desenvolvedor**.
4. Abra o leitor de QR code, toque no botão da galeria e escolha a imagem.
5. Confirme a instalação. O download tem 7 MB, e o app ocupa cerca de 44 MB no relógio.

![QR code de instalação](qrcode-mapas.png)

## Sobre os mapas

- **São Paulo:** distritos, rios, vias e metrô vêm de dados abertos da Prefeitura (GeoSampa) e da SPTrans. É um mapa de consulta, não um GPS: o ponto em que uma avenida muda de nome é aproximado.
- **The Witcher:** o desenho é o do projeto [Mapas Interativos](https://github.com/nickolassoares007/mapas-interativos). Não existe mapa oficial do autor, então as posições são aproximadas. Projeto de fã, sem ligação com o autor ou as editoras.

## Como entra um mapa novo

1. Desenhe o mapa em alguns tamanhos, um por zoom, e salve em PNG.
2. Acrescente o mapa em `desenho/mapas.json`, com nome, cor de fundo, ponto inicial e opções.
3. Rode `python3 desenho/cortar.py PASTA_DAS_IMAGENS`, os testes e o empacotamento.

A lista de mapas cabe dois na tela. Para o terceiro, ela precisa ganhar rolagem.

## O que é cada arquivo

| Arquivo | Para que serve |
|---|---|
| `mapas-1.zip` | O app pronto. É ele que o QR code baixa. Não mude o nome nem apague. |
| `qrcode-mapas.png` | QR code de instalação |
| `mapas-telas.png` | Imagem das telas |
| `mapas-codigo.zip` | Código-fonte e desenho dos mapas |

## Versões

- **0.1.0**: primeira versão, com São Paulo e The Witcher.
