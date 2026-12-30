[**Read in English**](https://github.com/MarcelloPortelaX/MarcelloPortelaX/blob/main/README.en.md) &nbsp; I build software for forest inventory, LiDAR stem reconstruction and 3D simulation.

<a href="https://demeterkit.vercel.app/"><img src="assets/caderno.webp" width="100%" alt="Marcello Portela, Engenharia Florestal na UFLA. O caderno do DemeterKit se abre e uma árvore cresce na página."></a>

Sou o Marcello. Estudo Engenharia Florestal na Universidade Federal de Lavras e faço estágio em pesquisa aplicada e desenvolvimento de software no LEMAF.

Desenvolvo software para biometria florestal. No DemeterKit, uso os diâmetros e as alturas de uma planilha de inventário para construir uma floresta em 3D. Na Forja, começo com uma nuvem de pontos e preciso descobrir quanto mede o tronco.

## Forja

<img src="assets/forja.webp" width="100%" alt="Animação da Forja. À esquerda, uma árvore em uma nuvem de pontos LiDAR. No centro, a reconstrução do fuste e um corte transversal. À direita, a árvore do GeoBioLab surge na bigorna.">

No GeoBioLab, estamos estudando árvores de uma avenida da UFLA, aqui em Lavras. Desenvolvo a Forja para reconstruir o fuste em 3D a partir de levantamentos LiDAR e estimar o volume de madeira sem derrubar a árvore.

Faço cortes virtuais em várias alturas e calculo a área do polígono que acompanha o contorno de cada seção. Para estimar o volume entre dois cortes, comparo dois métodos de cubagem. **Smalian** usa a média das áreas nas pontas. **Newton** também leva em conta a área no meio do trecho, com peso quatro.

<p align="center"><strong>Smalian</strong> &nbsp; V = L(A₁ + A₂)/2 &nbsp;&nbsp;&nbsp; <strong>Newton</strong> &nbsp; V = L(A₁ + 4Aₘ + A₂)/6</p>

L é o comprimento do trecho, A₁ e A₂ são as áreas das extremidades e Aₘ é a área da seção central. Quando o laser alcança só um lado do tronco, a área calculada depende muito de como fecho o contorno. Se faltam pontos para sustentar a medida, deixo o trecho fora da soma e informo o volume parcial.

[Entre em contato para uma demonstração da Forja](https://www.linkedin.com/in/marcello-portela-5097673b2/)

## DemeterKit

<a href="https://demeterkit.vercel.app/#atlas"><img src="assets/mirante.webp" width="48%" alt="Vista do lago e dos talhões a partir do Mirante Norte"></a><a href="https://demeterkit.vercel.app/#experiencia"><img src="assets/drone.webp" width="48%" alt="Drone em voo entre as árvores no DemeterKit"></a>

Criei o [DemeterKit](https://demeterkit.vercel.app/) para ensinar inventário florestal. Hoje lidero o desenvolvimento em C++ e Unreal Engine 5. Ao longo de [34 aulas](https://demeterkit.vercel.app/#curso), o aluno pode sobrevoar os [10 talhões de *Pinus*](https://demeterkit.vercel.app/#atlas), instalar parcelas e registrar as medições no caderno de campo.

Para estudar o efeito do arranjo espacial, quis mudar as árvores de lugar sem alterar a distribuição de diâmetros e alturas. No [DemeterCIUFLA](https://github.com/MarcelloPortelaX/DemeterCIUFLA), fiz uma segunda distribuição espacial por permutação dentro de cada parcela. Mantive o diâmetro e a altura de cada fuste como um par. Quando vários fustes ocupavam o mesmo ponto, movi o grupo inteiro.

Na conferência dos 513 registros, contei **490 fustes em 488 posições ocupadas**, além de 23 falhas de plantio simuladas. Também conferi o diâmetro no modelo 3D a 1,30 m do solo. As coordenadas desse estudo são simuladas. Tenho interesse em gêmeos digitais e, nesse estudo, quis verificar até onde a cena reproduzia os dados de entrada.

[Ver o simulador em ação](https://demeterkit.vercel.app/#experiencia) &nbsp;&nbsp; [Consultar o método e os resultados](https://github.com/MarcelloPortelaX/DemeterCIUFLA/blob/main/results/material-e-metodos-resultados.md) &nbsp;&nbsp; [Assistir ao experimento](assets/demeter-ciufla-demo.mp4)

## Da medição à planilha

Se eu medir 21 cm de diâmetro numa árvore de 20 cm, o erro é de 5%. Na área da seção circular, ele sobe para **10,25%**, porque o diâmetro entra ao quadrado. É um bom exemplo de por que vale a pena voltar à medida de campo quando um valor chama atenção no gráfico.

No [DemeterDashboard](https://github.com/MarcelloPortelaX/DemeterDashboard), uso Python, Dash e Plotly para comparar povoamentos. O [cálculo da área basal](https://github.com/MarcelloPortelaX/DemeterDashboard/blob/main/demeter/metrics.py) parte do diâmetro à altura do peito (DAP) em centímetros. Divido por 200 para obter o raio em metros e calculo a área em metros quadrados.

No [DemeterGIS](https://github.com/MarcelloPortelaX/DemeterGIS), reuni o mapa e a tabela de atributos para consultar os dados locais no computador. Já o [DemeterCarbono](https://github.com/MarcelloPortelaX/DemeterCarbono) foi minha experiência com TypeScript, React Native e Expo no celular. Quem visita uma propriedade pode marcar o perímetro e registrar informações para a triagem de áreas de restauração e agrofloresta, mesmo sem sinal. A sincronização fica para depois.

## Experimentos com JavaScript

<p align="center">
  <img src="assets/lilium.webp" width="46%" alt="Lilium, animação de um lírio violeta que cresce e abre as pétalas">
  <img src="assets/portal.webp" width="46%" alt="Arcane Cam, prévia isolada do portal esmeralda em movimento">
</p>

No **Lilium**, modelei a curvatura de cada pétala em 3D e variei o tempo de abertura até o lírio florescer. No **Arcane Cam**, uso o MediaPipe para acompanhar a mão pela webcam. Desenhar um círculo no ar com o indicador abre o portal verde.

Também desenhei uma árvore em Canvas e usei os ramos como menu no [DemeterRealm](https://github.com/MarcelloPortelaX/DemeterRealm). [Explore a árvore interativa](https://marcelloportelax.github.io/DemeterRealm/).

## Na UFLA

Coordeno a comunicação técnico-científica do NEMAF e participo da gestão da Enactus UFLA e do Projeto Recriar. Também ajudei a organizar o VII MensuFlor.

[Marcello Portela no LinkedIn](https://www.linkedin.com/in/marcello-portela-5097673b2/)
