<picture><source media="(prefers-color-scheme: dark)" srcset=".github/media/banner-dark.png"><img alt="Zero Hour Reforged" src=".github/media/banner-light.png" width="800"></picture>

[English](README.md) · **Português (Brasil)**

A EA publicou o código-fonte de Command & Conquer: Generals e Zero Hour em fevereiro de 2025. O Zero
Hour Reforged é esse código trabalhado como jogo: cerca de sessenta bugs que a EA lançou em 2003
corrigidos, um computador que constrói uma base de verdade (renda de 1,5x, maior quando fica para trás,
nenhuma outra vantagem), um renderizador Direct3D 11 e uma interface nova. No Windows x64, instala-se por
um launcher gratuito; no macOS e no Linux, compila-se a partir deste repositório.

Jogo v3.8.0, lançado em 04/11/2026. Launcher v1.9.3, lançado no mesmo dia. A branch `main` traz trabalho
mais novo que isso, e a compilação dela se identifica como v4.0.0; esse trabalho está no topo do
[CHANGELOG.md](CHANGELOG.md) (em inglês) e aparece marcado como `main` nas tabelas abaixo.

[![versão](https://img.shields.io/github/v/release/olcayseygan/CnCGeneralsZH-Reforged?style=for-the-badge&label=vers%C3%A3o&labelColor=0c1220&color=4459b6)](https://github.com/olcayseygan/CnCGeneralsZH-Reforged/releases/latest)
[![último commit](https://img.shields.io/github/last-commit/olcayseygan/CnCGeneralsZH-Reforged/main?style=for-the-badge&label=%C3%BAltimo%20commit&labelColor=0c1220&color=4459b6)](https://github.com/olcayseygan/CnCGeneralsZH-Reforged/commits/main)
[![licença](https://img.shields.io/badge/licen%C3%A7a-GPL--3.0%20%2B%20termos%20da%20EA-4459b6?style=for-the-badge&labelColor=0c1220)](LICENSE.md)

[zerohour.gg](https://zerohour.gg) · [Jogar](#jogar) · [O que ele traz](#o-que-ele-traz) · [Todas as mudanças](CHANGELOG.md) · [Compilar](#compilar) · [Como é testado](#como-é-testado) · [O que ainda falta](#o-que-ainda-falta) · [Ajude](#ajude) · [Discussões](https://github.com/olcayseygan/CnCGeneralsZH-Reforged/discussions)

<img src=".github/media/hero.jpg" alt="Batalha em uma praia em torno de dois poços de petróleo: tanques e Humvees americanos à esquerda, tanques chineses e infantaria da GLA à direita, um Helix chinês e um MiG no céu, sem interface na tela" width="100%">

<sub>Três exércitos disputam os poços de petróleo em uma praia, com um Helix e um MiG no ar e a interface oculta.</sub>

## Onde roda

| Plataforma | Desenha com | Situação |
|:--|:--|:--|
| Windows x64 | Direct3D 11, ou Direct3D 9 com `-d3d9` | a versão que o launcher instala |
| Windows ARM64 | o mesmo, com o carregador de texturas do próprio port no lugar de `d3dx9_43.dll`, que não existe para ARM64 | compila; o mesmo código, forçado no x64, desenha o que o x64 desenha, mas ainda não rodou em uma máquina ARM64 |
| macOS, Apple silicon | Metal, via SDL3 | jogável, como `Zero Hour Reforged.app` (assinatura ad hoc, sem notarização) |
| macOS, Intel | Metal, via SDL3 | compila e roda |
| Linux x86_64 e Steam Deck | Vulkan, via SDL3 | jogável; gera AppImage, `.deb`, `.rpm`, pacote do Arch e Flatpak, nenhum deles com arquivos da EA |
| Linux arm64 | Vulkan, via SDL3 | compila e passa no ctest, ainda sem pacote |

Nada disso roda sob Wine ou Proton. Um replay gravado em um Mac é reproduzido no Linux e no Windows com o
mesmo checksum, e um Mac e um PC com Linux já jogaram uma partida em LAN sem divergir uma única vez.

## Antes e agora

| | Antes | Agora | Desde |
|:--|:--|:--|:--|
| Programa | 32 bits, trava e fecha ao passar de 4 GB | 64 bits | 2.0.0 |
| Ritmo da partida | 1,0x | 1,5x, a menos que você escolha outra velocidade, ainda com 30 passos de batalha por segundo | `main` |
| Jogadores em uma partida | 8 | 32 | `main` |
| Fim de partida com 4 jogadores, quadros acima de 16,7 ms | 23% | 0,8%, com a batalha calculada em uma thread própria | 3.2.0 |
| Pior turno de lógica | `2.976 ms` | `243 ms` | 0.0.1-alpha |
| Uma rota de 23 células | `55.000` células examinadas em `256 ms` | `10.000` células em `25 ms` | 0.0.1-alpha |
| Busca de rotas ao longo de uma partida | `11,8 s` | `1,6 s` | 0.0.1-alpha |
| Uma tela de fogo e fumaça | 459 lotes de desenho, `11,6 ms` por quadro | 177 lotes, `6,7 ms` | 1.0.3 |
| Sprites de fumaça e fogo na tela | acima de uns 16.000, o resto era descartado sem aviso | todos os 101.000 de um teste desenhados, `8,3 ms` por quadro | 1.0.3 |
| Renda de suprimentos, uma pilha, três lados | GLA de 27 a 90 por segundo conforme a distância do depósito, China de 47 a 56, EUA 55 | os três de 49 a 60, perto ou longe | 3.0.0 |
| Um tiro de tanque em um soldado | 6 de dano, 30 acertos para matar um Ranger | 60 de dano, três acertos | 3.2.0 |
| Meia-volta de um Raptor em cruzeiro | `1,7 s`, deslizando de lado | `3,2 s`, inclinado | 3.2.0 |
| Veterania por um abate | toda para o último tiro | um quarto para o último tiro, o resto dividido pelo dano causado nos últimos dez segundos | 2.4.0 |
| Mapas listados em uma sala de rede | 100, e 300 no skirmish | 4.096 | 3.3.0 |
| Primeira nuvem de toxina em uma instalação nova | congelamento de `3,5 s` | sem congelamento, os shaders vêm com o jogo | 3.3.0 |
| Primeiro ataque de superarma em uma instalação nova | um engasgo de `110` a `130 ms` cada | nenhum | 3.3.0 |
| Sombras do sol em uma batalha de 560 unidades | `0,90 ms` de cada quadro | `0,36 ms` | 3.4.0 |
| Um Humvee enviado a 300 de distância na diagonal | `5,6 s` | `3,6 s`, com o código de movimento e os números da própria EA | 3.5.0 |
| Meia-volta de um Crusader | `180` graus por segundo, parando e girando no lugar antes | `270`, fazendo a curva em movimento | 3.8.0 |
| Desenho de um quadro no fim de uma partida de 8 jogadores, modo clássico | `9,6 ms` | `5,4 ms` | 3.6.0 |
| Primeiro poço de petróleo de um computador Hard, quatro jogadores em Twilight Flame | 4 min 40 s | 2 min 20 s | 3.6.0 |
| Texturas do jogo base | as cópias reduzidas do Zero Hour | 481 originais com quatro vezes a resolução | 0.0.1-alpha |

## O que ele traz

Cada linha informa a versão do jogo em que a novidade chegou. `main` significa que está nesta branch e é
mais nova que a v3.8.0. O [CHANGELOG.md](CHANGELOG.md) tem as medições por trás de cada linha.

Na `main`, o jogo também está em português: em **Options > Gameplay > Language**, escolha **Português
(Brasil)** e reinicie o jogo. Esta página mantém em inglês os nomes de opções, botões e unidades, que é como
eles aparecem na v3.8.0 e em uma instalação recém-feita.

### Gráficos

| O quê | Desde |
|:--|:--|
| O Direct3D 11 desenha por padrão e `-d3d9` traz de volta o renderizador antigo; com Classic Graphics desligado, brilho e suavização de bordas só no campo de batalha | 1.0.0 |
| As sombras ficam mais suaves e claras conforme o objeto sai do chão: a de um helicóptero se espalha quando ele sobe, a de um tanque continua nítida | 2.0.0 |
| Classic Graphics é o visual de 2003 e o que aparece na primeira abertura, com explosões e fumaça; desmarque e a predefinição High monta a imagem Reforged | 2.0.0, primeira abertura 3.6.0 |
| Fullscreen Fit escolhe entre esticar ou usar faixas quando a resolução não tem o formato do monitor | 2.6.0 |
| A tela de opções inteira voltou para dentro do jogo, com todas as páginas que o launcher configura | 3.1.0 |
| A tela de opções redesenhada para combinar com os outros menus | 3.2.0 |
| As árvores projetam a sombra da própria copa, com os vãos entre as folhas, no Direct3D 11 no Windows e no Linux | 3.3.0 |
| O Linux desenha as sombras do sol e da fumaça que o Windows já tinha | 3.3.0 |
| Água moderna, em Options > Water Style: ondas que refletem o sol, espuma na margem e nos cascos dos barcos; Classic continua sendo o padrão | 3.3.0 |
| Nuvens tóxicas volumétricas, em Options > Cloud Style: campos de toxina, antraz e radiação como fumaça em movimento, no tamanho e na duração reais; Classic continua sendo o padrão | 3.3.0 |
| O fogo queima: 182 tipos de chama começam em branco incandescente e esfriam por amarelo, laranja e vermelho até virar fuligem | 3.3.0 |
| Warm Light and Haze, Team Color Glow e Water Foam, três efeitos do Direct3D 11, desligados até serem marcados | 3.3.0 |
| Os shaders de explosão, fumaça iluminada e nuvens vêm com o jogo, e os que ninguém gravou são compilados em paralelo, sem travar a imagem | 3.3.0 |
| A fumaça além do limite de partículas é desenhada pela placa de vídeo em vez de apagada da mais antiga para a mais nova; um milhão de partículas custa cerca de quatro milissegundos no Direct3D 11 | 3.4.0 |
| Um controle deslizante Performance / Quality que move todas as opções gráficas juntas | 3.4.0 |
| Multisampling de 2x a 8x, com alpha-to-coverage para suavizar cercas e folhagem; Smooth Motion interpola as unidades entre os passos da batalha, na `main` em qualquer tela e ligado por padrão | 3.5.0 |
| Mais nove efeitos, cada um com sua caixa em Options e desligado até ser marcado: Battle Marks, Firelight, Ambient Occlusion, Sky And Ground Light, Internal HDR Tone Mapping, Weather, Water Splashes, Atmosphere e Collapsing Buildings; as posições mais altas do controle deslizante os ligam | 3.6.0 |
| Todas as unidades e construções americanas remodeladas sobre a forma original da EA, com upgrades e General's Powers visíveis nelas, exceto a infantaria da campanha e o Avenger; é um download opcional de cerca de 8,8 GB, e quem tem e quem não tem jogam a mesma partida | `main` |

![Combate noturno em um vale com rio sob luar azul: uma explosão e um trecho de chão em chamas iluminam as árvores ao redor enquanto um A-10 e Comanches passam no céu](.github/media/night-fire.jpg)

<sub>Combate noturno em um vale com rio: o fogo no chão ilumina as árvores por baixo enquanto um A-10 e Comanches passam no céu.</sub>

![Água moderna: dois PT Boats sobem um canal entre penhascos, afastando-se de uma ponte de pedra e madeira, cada um deixando um rastro de espuma branca; uma praia no canto superior direito, sem interface na tela](.github/media/water.jpg)

<sub>Água moderna, em Options > Water Style: dois PT Boats deixam rastros de espuma em um canal. No jogo desde a 3.3.0.</sub>

![Nuvem volumétrica de uma Anthrax Bomb: fumaça roxa espalhada sobre um combate entre GLA e americanos em uma praia com poços de petróleo, o bombardeiro saindo à esquerda sobre a água, Comanches e um barco no canto superior direito, sem interface na tela](.github/media/hazard.jpg)

<sub>Nuvem de uma Anthrax Bomb em modo volumétrico, em Options > Cloud Style. No jogo desde a 3.3.0.</sub>

### A batalha

| O quê | Desde |
|:--|:--|
| A veterania é dividida entre todos que feriram o alvo nos últimos dez segundos; curar também conta | 2.4.0 |
| Os três lados coletam uma pilha de suprimentos no mesmo ritmo, perto ou longe do ponto de entrega | 3.0.0 |
| A batalha roda a 30 passos por segundo, como em 2003, em qualquer velocidade de jogo; as versões 3.0.0 a 3.8.0 rodavam a 60 | `main` |
| A batalha é calculada em uma thread própria, ao lado do desenho | 3.2.0 |
| Game speed substitui o Turbo: 1,0x, 1,25x, 1,5x ou 2,0x no lobby de skirmish, e em Options para as missões, começando em 1,5x; toda partida em rede roda a 1,5x | `main` |
| Até 32 jogadores em uma partida, em skirmish, em LAN e online, em mapas gerados que crescem com o número de jogadores | `main` |
| A patente do general vai até dez: as patentes 6 a 10 oferecem, cada uma, a escolha entre dois talentos, e o que você recusa fica perdido até o fim da partida | `main` |
| Os jatos se inclinam nas curvas, fazem curvas abertas em velocidade, decolam pela pista, voam um circuito de pouso e taxiam sobre as rodas | 3.2.0 |
| Um jato abatido causa 80 de dano onde cai, 160 no caso de um B-52 ou avião de carga, e deixa fogo por cerca de seis segundos; o dono e os aliados são poupados | 3.2.0 |
| Um tiro de tanque que acerta um soldado causa os mesmos 60 que causa em um tanque, em vez de 6 | 3.2.0 |
| Os mísseis serpenteiam alguns graus em voo, e a oscilação some ao se aproximarem do alvo | 3.2.0 |
| Um hacker sem ordens por dez segundos entra em um Internet Center com vaga ou abre o laptop ali mesmo | 3.3.0 |
| Turkiye (Turquia), um quarto lado, ainda experimental: um exército próprio que mata de longe e não enxerga sozinho, com foguetes que só acertam onde miram dentro do círculo de um dos seus radares | 3.3.0 |
| Um plano de jogo para a Turkiye: Spotter Team mais barato, um Siper que serve de radar avançado, um Bayraktar com círculo de radar próprio, 21 upgrades e uma artilharia que atira mais rápido depois de um abate observado | `main` |
| Tanques, carros e motos voltam a usar o código de movimento e os números da EA, e os soldados viram e param com os pés no chão | 3.5.0 |
| Os veículos viram uma vez e meia mais rápido e fazem a curva em movimento, onde antes paravam e giravam no lugar | 3.8.0 |
| Regular, Veteran, Elite e Heroic com os abates e bônus da EA, e com as divisas da EA | 3.6.0 |
| Uma caixa Handicap em cada vaga, de 100% a 10%: em 50%, as unidades e construções do jogador têm metade da vida, as armas e superarmas causam metade do dano, e construir e recarregar leva o dobro do tempo | 3.6.0 |
| Um tiro de algo que você não vê abre a névoa em volta do atirador por dois segundos e meio | 3.7.0 |
| Um quadrado oculto fica visível quando seis dos oito ao redor são vistos: somem os buraquinhos que uma árvore ou um relevo deixava na visão de uma unidade, e a sombra de uma crista continua | 3.7.0 |
| Um jato esvazia o pente que começou antes de se afastar, como os jatos da EA, em vez de desistir entre dois disparos | `main` |
| Com a regra de superarmas em No, o computador não constrói mais o silo nuclear da China; antes ele o erguia como superarma mesmo assim | `main` |
| A névoa deixada pela bomba de um Alpha Aurora termina com a bomba, em vez de ficar até o fim da partida | `main` |

### O computador como adversário

Um único valor errado fazia a IA de skirmish da EA construir apenas o que o script marcava como urgente, mais
uma usina de energia. Agora ela constrói uma base, explora com uma unidade barata e só leva em conta o que viu.
Easy, Medium e Hard diferem no que o computador pode decidir. Desde a 3.6.0, cada vaga do computador ganha uma vez e meia
o que você ganharia pelo que produz jogando, em qualquer nível, e mais ainda quando o time dele fica atrás do
time inimigo mais forte: rumo ao dobro quando vale três quartos daquele time e ao triplo quando vale um
quarto, em passos de até 25 pontos a cada trinta segundos. Preços, velocidade de construção, visão e atributos das
unidades são iguais em todos os níveis. Medido com a renda dobrada fixa de antes, em 32 partidas sem
interface em mapas gerados, com as posições trocadas nos dois sentidos, o Hard venceu 17, o Easy venceu 5 e
10 chegaram ao limite de quadros sem decisão.

O computador da 3.6.0 usa as unidades típicas do seu general, funda uma segunda base em uma posição inicial
vazia, mantém os aviões longe de defesas antiaéreas conhecidas e toma poços de petróleo e docas de suprimentos
já na abertura: a pesquisa de captura começa até cinco segundos depois de o primeiro quartel ficar pronto, e
o primeiro poço de um computador Hard cai aos 2 minutos e 20 segundos em Twilight Flame com quatro jogadores,
onde antes caía aos 4 minutos e 40.

Desde a 3.2.0, cada vaga do computador no lobby também recebe uma personalidade, que diz como ele joga,
enquanto a dificuldade diz quão bem. Normal é o computador que você já conhece. As outras são Attacker, Turtle,
Economist, Air Force, Rusher, Raider, Tech, Infantry, Armor, Sneaky, Opportunist, Supporter, Counter e Random.
Nenhuma personalidade ganha mais que outra, constrói mais rápido ou tem unidades mais resistentes. Aliados com
personalidade atendem o time: um Air Force ataca quem atinge a sua base, um Economist manda dinheiro
a um aliado que ficou sem, e um sinalizador ou `help`, `attack` ou `money` digitado no chat pede isso a eles.

![A base de um computador GLA no nível Hard: palácios, quartéis e construções de suprimentos espalhados por terra vermelha, uma escaramuça em chamas na borda esquerda](.github/media/ai-base.jpg)

<sub>A base de um computador GLA no nível Hard, com a interface oculta.</sub>

![O lobby de skirmish: a vaga do jogador, um computador Easy jogando como Turtle com o China Nuke General e um computador Hard jogando como Air Force com o USA Air Force General, a prévia do mapa Iron Dragon e as regras da partida ao lado](.github/media/lobby.jpg)

<sub>O lobby de skirmish da 3.2.0: uma caixa de personalidade ao lado do nível de cada computador, com o mapa e as regras sempre à vista.</sub>

### Interface

| O quê | Desde |
|:--|:--|
| Uma superarma construída, carregada ou disparada em qualquer lugar mostra o nome piscando sob o relógio: a sua em branco, a de um aliado em azul, a de um inimigo em vermelho | 2.4.0 |
| Alemão ao lado de inglês e turco, escolhido em Options ou com `-language` | 2.5.0 |
| Os botões de comando ficam no meio da borda inferior, o radar à esquerda e a seleção à direita, cada um desenhado na altura da sua tela | 3.0.0 |
| Todas as teclas podem ser trocadas na página Hotkeys do launcher, com os conflitos marcados antes de jogar | 3.0.0 |
| Votação para expulsar: `/kick` e um nome abre uma votação de 30 segundos, que só passa se todos os outros jogadores vivos responderem `/yes` | 3.0.0 |
| A página Hotkeys também está no jogo, como última aba da tela de opções | 3.1.0 |
| Barras de vida um terço mais finas, com a vida perdida em um trecho escuro | 3.2.0 |
| Salas de skirmish, LAN e online refeitas: uma linha por vaga, cores de time, prévia quadrada do mapa, regras sempre à vista | 3.2.0 |
| Uma tela de carregamento com um cartão por jogador e, em rede, a barra de carregamento de cada um | 3.2.0 |
| Uma tela de pontuação com página de resumo, gráficos de dinheiro, exército e construção medidos a cada cinco segundos e uma linha do tempo da ordem de construção | 3.2.0 |
| Todas as missões da campanha abertas no menu da campanha | 3.2.0 |
| Jogo online com uma conta do zerohour.gg, aberto pela página Online do launcher: lobby, salas personalizadas, Quick Match, pontuação e classificação | `main` |
| Skins de tanque que a sua conta do zerohour.gg possui, escolhidas no menu online e mostradas só em partidas online; mudam a aparência, não a força | `main` |
| Três abas na barra de comando, Buildings, Ground units e Aircraft, listam o que a sua base inteira pode produzir sem selecionar uma fábrica | `main` |
| O ping e a taxa de quadros de cada jogador na tela de diplomacia (Tab) em partidas em rede, em amarelo para quem está atrasando o jogo | 3.3.0 |
| Ucraniano e russo, cada um em seu alfabeto, ao lado de inglês, turco e alemão; o francês veio na 3.4.0 | 3.3.0 |
| Português brasileiro no jogo inteiro, menos vozes e vídeos, escolhido em Options ou com `-language portuguese` | `main` |
| Uma aba Random na lista de mapas: um mapa no estilo de um dos originais, em qualquer tamanho de Tiny a Extra Large, montado conforme o número de jogadores da sala | 3.4.0 |
| Uma tela de exército em todos os lobbies: escolha em tela cheia, com retrato, a especialidade do exército e um sorteio entre os que você marcar | 3.4.0 |
| A música acompanha o combate, calma quando nada acontece e mais pesada quando os tiros começam, com um controle Master Volume e a escolha de dispositivo e alto-falantes | 3.4.0 |
| Som sem o túnel: o eco de 2,6 segundos que todo mapa tinha acabou, e Legacy Sound traz a mixagem original de volta | 3.6.0 |
| Mais cinco cores de jogador e, na `main`, oito novas (Teal, Lime, Navy, Magenta, Brown, Lavender, Coral e Olive) no lugar de Crimson, Azure e Salmon: dezesseis ao todo | 3.6.0, dezesseis na `main` |
| A barra de comando de cada lado pintada em estilo próprio: placas recortadas como as de um avião para os EUA, beirais curvos em laca vermelha e ouro para a China, sucata torta para a GLA, blindagem com luzes turquesa para a Turkiye | 3.6.0 |
| A barra redesenhada em aço escuro, em três níveis e três caixas rentes às bordas da tela, com o radar em caixa própria e o dinheiro maior atrás de um cifrão dourado | `main` |
| Quatro botões de ociosos, trabalhador, infantaria, veículo e aeronave: cada um seleciona a próxima unidade parada sem ordens e leva a câmera até ela | 3.6.0 |
| O que a sua base está produzindo aparece em imagens sobre o radar, e as contagens das superarmas em imagens na borda direita, a mais próxima primeiro, com borda na cor do dono na `main` | 3.6.0 |
| O cartão de um botão de construção na arte do próprio lado, com preço, tempo e uma fileira de ícones de atributos; na `main`, recortado do mesmo aço da barra | 3.7.0 |
| Assistir a uma partida: barra própria e um conjunto de gavetas com alavanca de câmera e um seletor de classificação com sete números; na `main`, o aço combina com o das barras dos jogadores | 3.6.0 |
| A tela do Tab pintada no aço do seu lado, sólida, com a linha de cada jogador em um rebaixo | `main` |
| As teclas trocadas são salvas onde o Linux as encontra de novo depois de reiniciar o jogo | `main` |

![Uma base americana aos 7 minutos e 24 segundos de uma partida contra um computador China no nível Hard, com a interface em turco: o exército avança para o norte levantando poeira, o Barracks está selecionado, a barra de comando fica no meio da borda inferior com $22000 na placa de dinheiro, o radar no canto inferior esquerdo, o retrato no canto inferior direito e o cartão do Ranger aberto com custo, pontos fortes, vida, dano, cadência, dano por segundo, alcance e tempo de construção](.github/media/hud-tr.jpg)

<sub>A interface da partida em turco, aos 7:24 contra um computador China no nível Hard, com o cartão do Ranger aberto.</sub>

![A tela de carregamento em 81%: oito cartões, o jogador "Reforged" como USA Superweapon General com três computadores Hard no time 1 e quatro computadores Hard no time 2, cada um com um general diferente](.github/media/loading.jpg)

<sub>A tela de carregamento da 3.2.0, oito jogadores, em 81%.</sub>

![A aba Build order da tela de pontuação depois de uma partida entre quatro computadores Hard: as linhas do resumo em cima, e as primeiras construções e unidades de cada jogador em uma linha do tempo embaixo](.github/media/score.jpg)

<sub>A tela de pontuação da 3.2.0 depois de quatro computadores Hard lutarem por cerca de quinze minutos.</sub>

### Replays

Assiste-se a um replay como um observador assiste a uma partida (2.2.0). Uma faixa na parte de baixo mostra
o tempo atual e a duração total; clique em qualquer ponto dela para pular até lá. Ao lado ficam a pausa e
cinco velocidades, de metade a oito vezes a velocidade em que a partida foi jogada. Cada partida é arquivada
com a própria data e hora no nome.

## Jogar

### Windows

1. Tenha o Zero Hour instalado pela Steam ou pelo EA app. Nenhum dado do jogo vem aqui; o launcher usa os
   arquivos dessa instalação.
2. Baixe o launcher em [zerohour.gg](https://zerohour.gg) e execute-o. O instalador não tem assinatura de
   código, então o SmartScreen do Windows pergunta uma vez antes de abrir.
3. O launcher encontra a pasta do Zero Hour e lista todos os arquivos que vai gravar antes de gravar
   qualquer um. Cada arquivo substituído ganha antes um backup. Clique em Install e depois em Play.

![A página Home do launcher em inglês: o logotipo e as abas no topo, uma imagem do jogo à esquerda, Installation Ready to play, Game v3.2.0 instalado, Launcher v1.7.0, um botão Play dourado e Reinstall](.github/media/launcher.jpg)

<sub>A página Home do launcher v1.7.0 com o jogo v3.2.0. O launcher atual é o v1.9.3.</sub>

O launcher baixa o jogo, confere cada arquivo com uma lista assinada e mantém o jogo e a si mesmo
atualizados. As páginas são Home, Maps, Replays, Hotkeys, Options, Health e Feedback, em inglês, turco,
alemão, ucraniano ou russo. Uninstall devolve os arquivos que o jogo tinha antes. Quando o jogo fecha por
erro, o launcher envia o relatório sem pedir nada a você.

### macOS e Linux

Ainda não há launcher para estes sistemas: o jogo é compilado a partir deste repositório com um comando (veja
[Compilar](#compilar)) e apontado para o Zero Hour que você já tem instalado. A pasta certa é a que contém
`INIZH.big`, com o Generals original dentro dela como `ZH_Generals/` ou ao lado, porque o Zero Hour monta os
dois. Os jogos salvos e replays vão para
`~/Library/Application Support/Command and Conquer Generals Zero Hour Data` no Mac e
`~/.local/share/Command and Conquer Generals Zero Hour Data` no Linux.

<details>
<summary>Onde ele procura o Zero Hour</summary>

<br>

Vale a primeira que servir (`PosixInstallRoot.cpp`, `PosixChooseInstallRoot`):

1. `-root <pasta>` na linha de comando
2. `InstallPath` no `Registry.ini` da pasta de dados acima, enquanto ela ainda tiver o jogo
3. Os lugares conhecidos abaixo, para a versão montada (`build-linux/ZeroHourReforged/bin/generals`) e os
   pacotes. Um `build-linux/generals` solto usa a própria pasta
4. Uma janela de escolha de pasta, repetida até a escolha conter o Zero Hour. A resposta vai para o `Registry.ini`

| Onde | Linux | macOS |
|:--|:--|:--|
| `~/Games/<nome>` | sim | sim |
| `<biblioteca>/steamapps/common/<nome>` em cada biblioteca da Steam: `~/.local/share/Steam`, `~/.steam/steam`, `~/.steam/root`, a do Flatpak em `~/.var/app/com.valvesoftware.Steam/.local/share/Steam`, e cada biblioteca listada no `libraryfolders.vdf` delas (inclusive a de um cartão SD) | sim | |
| `/Applications/<nome>` | | sim |
| Garrafas do CrossOver e do Whisky: `drive_c/Program Files*/` (`EA Games`, `Origin Games`, `Steam/steamapps/common`, `Command & Conquer The First Decade`, ou a própria pasta) `/<nome>` | | sim |

`<nome>` é qualquer um destes: `Command & Conquer Generals Zero Hour`, `Command and Conquer Generals Zero Hour`,
`Command & Conquer Generals - Zero Hour`, `Command & Conquer(tm) Generals Zero Hour` ou `Zero Hour`, escrito
exatamente assim. Uma pasta vale quando contém `INIZH.big` e o `Textures.big` do Generals original está nela,
em `ZH_Generals/`, em `../Command & Conquer Generals` ou `../Command & Conquer(tm) Generals` ao lado, ou na
pasta que `Generals\InstallPath` indica no `Registry.ini`. Dentro dessas pastas, maiúsculas e minúsculas nos
nomes de arquivo não importam. Quando só falta o Generals, a janela pede a pasta dele também.

</details>

A arte em alta resolução não tem download nesses sistemas. Copie os arquivos `Reforged*.big` à mão para
`ReforgedArt/` naquela pasta de dados, ou jogue com as texturas originais.

Não tem uma instalação para indicar? `./extract-game.sh <iso|pasta> [destino]` monta os jogos a partir de um
disco, de um `.iso` ou da cópia de uma instalação do Windows, sem instalar nada e sem Wine: o Zero Hour no
destino e o Generals em `destino/ZH_Generals`. O destino padrão é
`~/Games/Command & Conquer Generals Zero Hour`, depois de perguntar. Execute uma vez por disco. Ele precisa de
`7z` ou `bsdtar` para um `.iso`, e de `unshield` para discos com InstallShield. Os discos trazem a 1.00 e o motor
é o da 1.04, então os arquivos de uma instalação 1.04 (Steam, EA app) são mais seguros.

### Linha de comando

| Opção | O que faz |
|:--|:--|
| `-d3d9` | desenha com Direct3D 9 em vez de Direct3D 11 |
| `-dx11post off` | a imagem do Direct3D 11 sem as etapas de acabamento |
| `-win`, `-fullscreen`, `-borderless` | o modo de janela desta execução |
| `-xres <l>` `-yres <a>` | a resolução desta execução (largura e altura) |
| `-msaa [N]` | multisampling; sem número é 4x, com número pede N de 2 a 16 |
| `-language english\|turkish\|german\|ukrainian\|russian\|french\|portuguese` | o idioma desta execução, no lugar do salvo em Options |
| `-replay <nome>` | abre um replay da pasta de replays, com ou sem extensão |
| `-loadsave <nome>` | abre um jogo salvo da mesma forma |
| `-quickstart` | pula o vídeo de abertura, o mapa de fundo do menu e as animações do menu |
| `-nologo`, `-novideo` | pulam o logotipo da EA, ou todos os vídeos |
| `-noaudio` | começa com todos os sons desligados |

<details>
<summary>Para testes: partidas só entre computadores</summary>

<br>

| Opção | O que faz |
|:--|:--|
| `-autoskirmish <jogadores>` | começa um skirmish entre computadores sem passar pelos menus, de 2 a 32 vagas |
| `-gamespeed 100\|125\|150\|200` | a velocidade desse skirmish, em porcentagem do jogo original |
| `-aidiff easy\|medium\|hard` | a dificuldade desses jogadores |
| `-aipersona <vaga> <nome>` | dá uma personalidade a uma vaga pelo nome, gravada no replay como uma escolha do lobby |
| `-observer` | assiste à partida em vez de ocupar uma vaga |
| `-headless` | joga sem janela e sem som |

</details>

<details>
<summary>Ajustes que a tela de opções não mostra</summary>

<br>

`ShowAllyCursors = no` no `Options.ini`, na sua pasta Zero Hour Data, deixa de enviar a posição do seu mouse aos
aliados e de desenhar a deles.

O `Hotkeys.ini`, ao lado dele, aceita um bloco que traz de volta as teclas da barra de comando como o jogo as
lançou: atacar em movimento, parar, guardar, ponto de encontro, evacuar, vender e desembarque de combate nas letras
dos próprios rótulos, e cada botão que perdeu a letra para uma delas fica com a sua.

```ini
FixedOrderKeys
  Enabled = No
End
```

Outro bloco define as teclas da barra pela posição. Cada botão recebe a letra da célula em que está,
Q W E R T Y U sobre A S D F G H J ao longo das colunas (I O sobre K L na barra de nove colunas), e os upgrades da
barra recebem X C V B N em ordem. As teclas fixas ficam desligadas na barra enquanto ele estiver ligado.

```ini
CommandBarGrid
  Enabled = Yes
End
```

A letra própria de um botão ainda vence a da célula. `CommandButtonHotKey Command_TransportExit@3` com
`Key = M` dá a tecla a esse botão só enquanto ele estiver na terceira célula, para que cada botão de passageiro de
um transporte possa ter a sua.

</details>

## Compilar

Cada plataforma compila a partir de um clone novo com um único comando. Ele busca o que a EA removeu e o que
o GitHub não comporta, configura, compila em Release e deixa um jogo pronto para abrir. Coloque `test` depois da
configuração para rodar também os testes, como em `./build-linux.sh Release test`.

| Plataforma | Comando | Instale antes | Seus arquivos do Zero Hour |
|:--|:--|:--|:--|
| Windows x64 | `build.bat` | Visual Studio 2022 com a carga de trabalho de C++ para desktop | os `*.big` ao lado de `GeneralsMD/Run/generals.exe`, os do jogo base em `Run/ZH_Generals/` |
| Windows ARM64 | `build.bat` em uma máquina ARM64, ou `windows-ci.ps1 -Platform ARM64` no x64 (em `build-arm64`) | o mesmo, com as ferramentas de compilação ARM64 | como no x64 |
| macOS | `./build-macos.sh` | as ferramentas de linha de comando do Xcode e depois `brew install cmake ninja` | ficam onde estão instalados; `build-mac/Zero Hour Reforged.app` os encontra |
| Linux | `./build-linux.sh` | um compilador C++, CMake, Ninja e os cabeçalhos de X11, Wayland, EGL e Vulkan que o SDL3 usa; o script mostra a linha de apt, dnf ou pacman para o que faltar | ficam onde estão instalados; `build-linux/ZeroHourReforged/bin/generals` os encontra |

Os quatro aceitam os mesmos argumentos:

```console
build.bat                    :: Release
build.bat Debug              :: outra configuração (Release, RelWithDebInfo, Debug)
build.bat Release test       :: e roda o ctest
build.bat Release generals   :: só o jogo
build.bat clean              :: apaga antes a pasta de compilação
```

Somente 64 bits. A versão de 32 bits e o último assembly embutido saíram em setembro de 2026, e `-A Win32` agora
é um erro de configuração.

<details>
<summary>Windows em detalhes</summary>

<br>

Dê dois cliques em `build.bat`. Em um clone que nunca foi compilado, ele encontra o cmake, busca o que a EA
removeu, configura, compila e copia o exe e as cinco DLLs do FFmpeg para `GeneralsMD/Run/`, onde ficam os dados do
jogo e o único lugar em que ele abre. Leva cerca de três minutos em um desktop de 2024.

O único pré-requisito é o Visual Studio 2022 com a carga de trabalho de C++ para desktop. Ela traz a ATL, de
que `PreRTS.h` precisa; em uma instalação só do Build Tools, é preciso adicionar o componente
`Microsoft.VisualStudio.Component.VC.ATL`. Para rodar o jogo e os testes, a máquina precisa do DirectX End-User
Runtime (junho de 2010) por causa de `d3dx9_43.dll`: use o `directx_Jun2010_redist.exe` completo da Microsoft,
porque o `Microsoft.DirectX` do winget não instala nada.

O que o `build.bat` busca para os lugares que o repositório deixa vazios: zlib 1.1.4, LZH-Light 1.0, um SDK mínimo
do DirectX 8, o SDK do GameSpy e a arte em alta resolução do projeto, da release `art-latest` deste repositório,
conferida com o sha256 do `art.json`. Rodar de novo custa uma verificação de pasta por biblioteca. STLport, o SDK
do 3ds Max 4, NVASM e SafeDisc não são necessários. Os SDKs do Miles e do Bink também não: som e vídeo são
compilados no exe sobre XAudio2 e FFmpeg, e as `mss32.dll` e `BINKW32.DLL` originais são de 32 bits, que um
processo de 64 bits não consegue carregar.

Se a máquina precisar de outro cmake, gerador ou pasta de compilação, coloque as linhas `set` em `build.local.bat`,
ao lado de `build.bat`. O git o ignora, e ele é lido logo depois dos valores padrão.

`windows-ci.ps1` é a verificação completa do Windows em um comando: compilação, ctest, os testes de GPU na sessão
do desktop e os CRCs de replay.

As etapas por baixo, para quando você quiser só uma delas:

```console
cmake -S GeneralsMD/Code -B build64 -G "Visual Studio 17 2022" -A x64
cmake --build build64 --config Release
ctest --test-dir build64 -C Release --output-on-failure
```

</details>

<details>
<summary>macOS e Linux em detalhes</summary>

<br>

`build-macos.sh` e `build-linux.sh` rodam `GeneralsMD/Code/Tools/build-posix.sh`, que confere as ferramentas e diz o
que instalar, executa `vendor.sh`, configura com Ninja, compila, roda o ctest quando pedido e monta o jogo. Um
ajuste específico da máquina vai em `build.local.sh`, ignorado pelo git.

No Ubuntu 24.04, os pacotes do Linux são:

```sh
sudo apt-get install cmake ninja-build g++ git curl unzip xz-utils make pkg-config python3 libx11-dev \
  libxext-dev libxcursor-dev libxi-dev libxfixes-dev libxrandr-dev libxss-dev libxtst-dev libwayland-dev \
  libxkbcommon-dev wayland-protocols libegl-dev libdrm-dev libgbm-dev libvulkan-dev libfontconfig-dev lld unifdef
```

`GeneralsMD/Code/Tools/linux-portable.sh` compila dentro do SDK Steam Runtime 3 "sniper" da Valve e cria uma pasta
única que roda no SteamOS e em qualquer Linux de desktop dos últimos cinco anos, sem instalar nada.
`GeneralsMD/Code/Tools/linux-packages.sh` empacota essa pasta como AppImage, `.deb`, `.rpm`, `.pkg.tar.zst` do Arch e
um `.flatpak` de arquivo único, cada um gerado no docker e verificado para exigir no máximo a glibc 2.31.
`add-to-menu.sh`, na pasta que `./build-linux.sh` cria, coloca o jogo no menu de aplicativos com o ícone do Generals.

O jogo procura a instalação em `-root <pasta>`, depois no `Registry.ini` da pasta de dados do usuário, depois nos
lugares de costume e, por fim, em uma janela de escolha de pasta na primeira abertura. Nada é gravado na instalação
em si. O [PORTING.md](PORTING.md) (em inglês) tem todas as opções de compilação e os problemas conhecidos.

</details>

## Como é testado

Não há depurador na máquina em que o projeto é feito, então o jogo testa a si mesmo. As mudanças de código são
feitas com ajuda de IA, uma pessoa as dirige, e replays e medições as testam.

- O `ctest` roda 63 testes em uma compilação do Windows: os do motor e das bibliotecas, mais os do port para
  dispositivos, geradores de shader, sistemas de arquivos, entrada, áudio, LAN e empacotamento.
- Sem interface, um skirmish inteiro entre computadores acontece sem janela e sem som, igual em todas as execuções.
- Uma mudança de lógica é defendida com CRCs de replay. As versões de 32 e de 64 bits jogaram os mesmos 3000 quadros
  de computador contra computador com o mesmo checksum antes de a de 32 bits ser aposentada.
- Uma mudança de IA é defendida com partidas sem interface nas mesmas sementes, comparando a taxa de vitórias e a
  duração antes e depois.
- Uma mudança gráfica é defendida em pixels: o mesmo quadro da mesma partida em duas versões, contando os pixels
  diferentes.
- O renderizador SDL3 é julgado contra o FFReference, o pipeline de função fixa do Direct3D 9 calculado em precisão
  dupla a partir da documentação da Microsoft e escrito sem depender do dispositivo.
- Duas cópias em uma conexão real revelaram que todo replay multijogador acusava uma dessincronização falsa desde 2003.
- Cada correção foi provada recolocando o bug e vendo o teste falhar.

O que não deu certo continua registrado. A primeira reformulação do movimento em grupo e as sombras de árvores feitas
com volumes de stencil foram construídas, medidas e depois retiradas, e o CHANGELOG diz por quê.

## Por dentro

`Main/WinMain.cpp` cria um `Win32GameEngine` (`Main/PosixMain.cpp`, o equivalente em SDL3) e chama `GameMain`. Essa
classe é toda a ligação com o dispositivo: uma dúzia de fábricas escolhe a classe concreta por trás de cada interface
abstrata que o motor cita, e nada em `GameEngine/` cita um tipo de dispositivo.

A separação entre lógica e cliente é a fronteira do determinismo. `GameLogic` é dona de cada `Object` e de tudo o que
precisa ter o mesmo checksum em todas as máquinas de uma partida em rede; `GameClient` é dona dos elementos desenhados e
da entrada. A entrada nunca chega direto à lógica. Ela vira uma mensagem em um fluxo, e o que sobrevive aos
tradutores entra na lista de comandos do próximo quadro de lógica. No Windows, esse quadro é calculado em uma thread
própria enquanto o cliente desenha o anterior: desde a 3.2.0 fora das partidas em rede, e desde a 3.6.0 também nelas.
Os objetos são compostos de módulos declarados em INI, então um comportamento novo é uma classe de módulo e um bloco
INI, não uma edição em `Object`.

| Caminho | O que fica lá |
|:--|:--|
| `GeneralsMD/Code/GameEngine/` | o jogo em si: lógica, cliente, rede, leitura de INI |
| `GeneralsMD/Code/GameEngineDevice/` | os dispositivos: W3D e Direct3D 11, SDL3 e POSIX, Win32, áudio, vídeo |
| `GeneralsMD/Code/Libraries/Source/WWVegas/` | as bibliotecas da própria Westwood, mais antigas que o jogo e alheias a ele |
| `GeneralsMD/Code/Data/` | os INI, textos e páginas de interface do projeto, e os textos traduzidos |
| `GeneralsMD/Code/Tests/` | os programas de teste, entre eles o FFReference |
| `GeneralsMD/Code/Tools/` | os scripts de dependências, o empacotamento e a impressão digital da compilação |
| `GeneralsMD/Run/` | onde o exe é colocado, onde vão os seus `*.big` e o único lugar em que o jogo abre |
| `Generals/` | a árvore do jogo base como a EA a lançou; nada aqui a compila |
| `Tools/` | ferramentas de apoio em Python, entre elas o PathLab, para ideias de movimento, e as de balanceamento |

Entrar em uma partida em rede não compara mais os bytes do exe. O jogo calcula um CRC-32 das fontes listadas em
`GeneralsMD/Code/BuildFingerprint.manifest`, então duas compilações do mesmo código combinam, seja qual for o
compilador, e qualquer mudança no código as separa.

## O que ainda falta

- O jogo online precisa do launcher e, por isso, só existe no Windows por enquanto: aberto de qualquer outra forma, o
  jogo mostra o botão Online do menu principal apagado. A LAN funciona entre PCs separados. Toda partida em rede exige
  que todos os jogadores tenham a mesma versão.
- Um quadro no Direct3D 11 ainda custa um pouco mais que no Direct3D 9: 7,6 ms contra 6,3 ms em uma tela cheia de fogo
  de Inferno Cannon. `-d3d9` é o caminho de volta.
- As nuvens volumétricas continuam desligadas por padrão até que o custo delas em uma batalha grande seja medido.
- Não há suporte a controle nem a Direct3D 12.
- A versão para Windows ARM64 não rodou em uma máquina ARM64, e os pacotes de macOS e Linux não trazem a arte em alta
  resolução. Ainda não foi jogada uma partida entre Windows e Mac.
- Replays e jogos salvos no meio da partida da v3.8.0 ou anteriores não carregam na `main`, que voltou a 30 passos de
  batalha por segundo e aumentou o limite de jogadores. Replays de um estado anterior da `main` podem não carregar ou
  se desenrolar de outro jeito.
- O SafeDisc continua substituído por um stub.

## Ajude

A única máquina em que o projeto é feito não consegue testar uma partida em LAN entre dois PCs reais. Jogue uma,
Windows contra Windows ou Windows contra Mac, e relate em uma
[issue](https://github.com/olcayseygan/CnCGeneralsZH-Reforged/issues), tanto se correr bem quanto se der errado.

Pull requests são bem-vindos. O [CONTRIBUTING.md](CONTRIBUTING.md) (em inglês) traz o formato dos commits e a
verificação que todo pull request passa, e as
[Discussões](https://github.com/olcayseygan/CnCGeneralsZH-Reforged/discussions) estão abertas para o que ainda não é
uma issue.

## Créditos

A Electronic Arts liberou o código em 2025. İlyas Akın (ilyasakin) escreveu o port para macOS, Linux e Windows ARM64, e
Andreas Berger encontrou as falhas de compilação no macOS e no Linux que vieram depois da 3.0.0. As correções trazidas de
[TheSuperHackers/GeneralsGameCode](https://github.com/TheSuperHackers/GeneralsGameCode), o port da comunidade em CMake do
mesmo código, são creditadas onde entraram, no código e nos commits. As bibliotecas de terceiros são baixadas em versões
fixas e mantêm as próprias licenças; o [NOTICE.md](NOTICE.md) lista quem escreveu o quê e sob qual licença.

O README original da EA está no fim do [README em inglês](README.md#credits).

<sub>GPL v3 com termos adicionais, veja o [LICENSE.md](LICENSE.md). Lançamento para preservação © Electronic Arts. Sem afiliação nem endosso da Electronic Arts.</sub>
