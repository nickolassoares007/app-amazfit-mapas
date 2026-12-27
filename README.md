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

## O teste do botão

Antes de montar o app, foi preciso responder a uma dúvida: um app feito por fora pode usar o **botão de cima** do Bip 6?

A documentação da Zepp se contradiz. Uma parte diz que o toque simples nesse botão é reservado ao relógio. Outra traz um comando para o app receber os botões. Se o relógio não liberasse, as opções teriam que ficar em um botão na tela, por cima do mapa.

Para descobrir, foi criado um app pequeno, só para isso: o `teste-botao-1.zip`.

1. A tela pedia para apertar o botão de cima.
2. A cada aperto, o app anotava o que recebeu e esperava um segundo e meio.
3. Se continuasse aberto, mostrava **ficou**. Se o relógio o fechasse, mostrava **saiu**.

**Resultado:** no relógio de verdade, tudo deu **ficou**. Por isso o botão de cima abre as opções, e a tela fica só com o mapa e o zoom.

O app do teste e o QR code dele (`qrcode-teste-botao.png`) continuam aqui como registro dessa etapa. O app Mapas não precisa deles para funcionar.

## Como entra um mapa novo

Os mapas ficam dentro do app, então um mapa novo pede uma versão nova: um `mapas-N.zip` e um QR code atualizado, instalados por cima do app que já está no relógio.

O passo a passo completo, com o estilo do desenho, está em [CRIAR-MAPA.md](CRIAR-MAPA.md).

## O que é cada arquivo

| Arquivo | Para que serve |
|---|---|
| `mapas-1.zip` | O app pronto. É ele que o QR code baixa. Não mude o nome nem apague. |
| `qrcode-mapas.png` | QR code de instalação |
| `mapas-telas.png` | Imagem das telas |
| `mapas-codigo.zip` | Código-fonte e desenho dos mapas |
| `CRIAR-MAPA.md` | Guia para criar um mapa e colocar no app |
| `teste-botao-1.zip` | App pequeno que testou o botão de cima. Fica como registro |
| `qrcode-teste-botao.png` | QR code que instala o app do teste |

## Versões

- **0.1.0**: primeira versão, com São Paulo e The Witcher.
