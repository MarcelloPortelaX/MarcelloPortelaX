<a href="https://demeterkit.vercel.app/"><img src="assets/caderno.webp" width="100%" alt="Marcello Portela, Engenharia Florestal na UFLA. O caderno do DemeterKit se abre e uma árvore cresce na página."></a>

<p align="center">
  <a href="#forja"><strong>Forja</strong></a> &nbsp; · &nbsp;
  <a href="https://demeterkit.vercel.app/"><strong>DemeterKit</strong></a> &nbsp; · &nbsp;
  <a href="https://marcelloportelax.github.io/DemeterRealm/">Árvore interativa</a> &nbsp; · &nbsp;
  <a href="https://br.linkedin.com/in/marcello-portela-5097673b2">LinkedIn</a>
</p>

Sou o Marcello. Estudo Engenharia Florestal na Universidade Federal de Lavras e faço estágio em pesquisa aplicada e desenvolvimento de software no LEMAF.

Construo ferramentas para medir árvores e estudar florestas em 3D. No DemeterKit, parto dos dados de inventário para simular um plantio. Na Forja, começo com os pontos que o laser registrou em uma árvore e tento reconstruir o tronco.

## Forja

**GeoBioLab · Árvores digitais, forjadas a partir da luz.**

<img src="assets/forja.webp" width="100%" alt="Animação da Forja. À esquerda, uma árvore em uma nuvem de pontos LiDAR. No centro, a reconstrução do fuste e um corte transversal. À direita, a árvore do GeoBioLab surge na bigorna.">

Como a gente pode cortar uma árvore sem derrubá-la?

Essa é a ideia por trás da Forja, no GeoBioLab. Aqui em Lavras, estamos estudando árvores de uma avenida da UFLA. Com os dados do levantamento LiDAR, faço cortes virtuais em diferentes alturas do tronco. Em cada corte, examino o contorno que os pontos formam e estimo o diâmetro.

Às vezes o laser registra só um lado da árvore. Se faltam pontos para medir uma seção, deixo aquele trecho de fora do cálculo. É por isso que falo em **volume parcial**.

Trabalho com sensoriamento remoto e reconstrução 3D e tenho interesse em gêmeos digitais para o inventário florestal. Se você trabalha com levantamentos LiDAR ou arborização urbana, [me chame para uma demonstração da Forja](https://www.linkedin.com/in/marcello-portela-5097673b2/).

## DemeterKit

<a href="https://demeterkit.vercel.app/#atlas"><img src="assets/mirante.webp" width="48%" alt="Vista do lago e dos talhões a partir do Mirante Norte"></a><a href="https://demeterkit.vercel.app/#experiencia"><img src="assets/drone.webp" width="48%" alt="Drone em voo entre as árvores no DemeterKit"></a>

Criei o [DemeterKit](https://demeterkit.vercel.app/) para ensinar inventário florestal e hoje lidero o desenvolvimento do simulador em C++ e Unreal Engine 5. O aluno pode sobrevoar os 10 talhões de *Pinus* com um drone, escolher onde instalar uma parcela e descer a campo para medir as árvores. O caderno da capa acompanha o aluno ao longo das 34 aulas.

[Explorar o atlas](https://demeterkit.vercel.app/#atlas) · [Ver o simulador em ação](https://demeterkit.vercel.app/#experiencia) · [Consultar as aulas](https://demeterkit.vercel.app/#curso)

### Como conferi o plantio virtual

No [DemeterCIUFLA](https://github.com/MarcelloPortelaX/DemeterCIUFLA), a tabela tinha 513 registros. Se eu colocasse uma árvore em cada posição, o plantio ficaria errado. Havia 23 falhas de plantio simuladas. Além de conferir os 490 fustes, verifiquei se os espaços vazios estavam nos lugares certos.

[Assistir à demonstração](assets/demeter-ciufla-demo.mp4)

## Ferramentas para o trabalho de campo

No [DemeterCarbono](https://github.com/MarcelloPortelaX/DemeterCarbono), experimentei desenvolver para celular com TypeScript, React Native e Expo. O aplicativo ajuda a selecionar áreas para restauração florestal e agrofloresta. Dá para desenhar o perímetro da propriedade e registrar a visita sem sinal de internet, deixando a sincronização para mais tarde.

No computador, uso o [DemeterGIS](https://github.com/MarcelloPortelaX/DemeterGIS) para consultar o mapa e a tabela de atributos lado a lado. Para analisar as planilhas de inventário, desenvolvi o [DemeterDashboard](https://github.com/MarcelloPortelaX/DemeterDashboard) em Python, com Dash e Plotly.

## Experimentos com JavaScript

No [DemeterRealm](https://github.com/MarcelloPortelaX/DemeterRealm), desenhei uma árvore em Canvas e usei os ramos como menu. [Dá para navegar por ela aqui.](https://marcelloportelax.github.io/DemeterRealm/)

<p align="center">
  <img src="assets/lilium.webp" width="46%" alt="Lilium, animação de um lírio violeta que cresce e abre as pétalas">
  <img src="assets/portal.webp" width="46%" alt="Arcane Cam, prévia isolada do portal esmeralda em movimento">
</p>

À esquerda, o **Lilium**. Modelei a curvatura das pétalas do lírio e variei o instante em que cada uma começa a abrir.

À direita, um dos efeitos do **Arcane Cam**. Usei o MediaPipe para acompanhar os movimentos da mão pela webcam. Para abrir o portal, desenho um círculo no ar com a ponta do indicador.

## Na UFLA

Coordeno a comunicação técnico-científica do NEMAF, participo da gestão da Enactus UFLA e do Projeto Recriar. Também ajudei a organizar o VII MensuFlor.

[Marcello Portela no LinkedIn](https://br.linkedin.com/in/marcello-portela-5097673b2)
