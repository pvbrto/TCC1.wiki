-   **Modalidade:** Acadêmico - Projeto - Grupo

-   **Tema:** Identificação e Reidentificação Contínua de Pessoas em
    Ambientes de Tráfego Intenso Utilizando Algoritmos de Visão
    Computacional

-   **Alunos:**

    -   Gianluca Mariano Sobreiro (RA: 22.122.012-4)

    -   Guilherme Fornagiero de Carvalho (RA: 22.122.016-3)

    -   Paulo Vinicius Bessa de Brito (RA: 22.122.005-6)

    -   Pedro Augusto Bento Rocha (RA: 22.122.028-8)

    -   Thiago Garcia Santana (RA: 22.122.003-1)

-   **Orientador:** Prof. Dr. Ricardo de Carvalho Destro

-   **Co-orientador:** Prof. Dr. Rogerio Marcos Orefice

-   **Resumo:** O Metrô de São Paulo identificou a necessidade de um
    sistema de monitoramento para analisar o fluxo de passageiros entre
    diferentes estações, permitindo compreender quantas pessoas que
    estavam na estação A se deslocaram para a estação B, C ou outras.
    Esse monitoramento possibilita uma gestão mais eficiente do
    transporte, otimizando a distribuição de recursos operacionais e
    contribuindo para a segurança do sistema metroviário. Além do
    acompanhamento do fluxo de passageiros, o sistema também pode
    auxiliar na identificação automática de indivíduos específicos, como
    vendedores ambulantes não autorizados, suspeitos de furtos e outras
    ocorrências que impactam a operação do metrô. Para atender a essa
    demanda, o foco do projeto é desenvolver um algoritmo capaz de
    identificar os usuários, armazená-los em uma base de dados e
    permitir que algoritmos como YOLO e SAMURAI reconheçam que se trata
    da mesma pessoa ao longo das diferentes câmeras espalhadas pelas
    estações. O desafio consiste em garantir que a reidentificação seja
    precisa mesmo diante de mudanças de iluminação, ângulos de captura e
    variações sutis na aparência dos indivíduos. Com essa abordagem, o
    Metrô de São Paulo poderá obter dados detalhados sobre deslocamentos
    e padrões de circulação, facilitando a tomada de decisões
    estratégicas para a operação e segurança do transporte público.

# Lista de disciplinas aderentes

-   **CC1612 Desenvolvimento de Algoritmos:** Para realizar a criação do
    projeto, utilizaremos de práticas avançadas de programação e análise
    de algoritmos estudados em aula.

-   **CC3642 Orientação a Objetos:** Utilizaremos classes e objetos para
    modelar as entidades do sistema, como câmeras, pessoas e
    trajetórias. A herança e o polimorfismo serão aplicados para criar
    hierarquias de objetos, facilitando a manutenção e a extensão do
    código.

-   **CC4652 Estrutura de Dados:** Utilizaremos listas, árvores de busca
    e tabelas hash para organizar e acessar de forma eficiente os dados
    das pessoas e suas trajetórias. Grafos podem ser usados para
    representar a conexão entre câmeras e suas interações.

-   **CC5232 Banco de Dados:** Utilizaremos conceitos de bancos de dados
    relacionais, como normalização e SQL, para gerenciar e armazenar
    eficientemente os dados das pessoas identificadas, suas
    características físicas e trajetórias. A álgebra e o cálculo
    relacional serão aplicados para realizar consultas e manipulações de
    dados.

-   **CC1612 Análise e Complexidade de Algoritmos:** Utilizaremos
    práticas de análise de algoritmos para definir o Big O do nosso
    algoritmos, buscando o menor possível, pela quantidade de dados
    (inputs) que receberemos por segundo.

-   **CC6112 Computação Gráfica:** Utilizaremos conceitos de
    transformações 2D/3D, calibração de câmeras e projeções gráficas
    para o processamento das imagens e rastreamento preciso das pessoas
    nas estações.

-   **CC6112 Tópicos Avançados de Banco de Dados:** Por estarmos
    trabalhando com milhares de buscas e inserções no banco de dados por
    segundo, deveremos buscar as melhores práticas para otimizar a
    comunicação e relação entre tabelas e entidades.

-   **CC7711 Inteligência Artificial e Robótica:** Utilizaremos
    conceitos de buscas heurísticas, redes neurais e visão computacional
    para identificar e rastrear as pessoas nas estações, além de aplicar
    lógica fuzzy para otimizar o reconhecimento e o rastreamento.

-   **CC6112 Sistemas Distribuídos:** Como teremos um segundo projeto
    atuando em conjunto com o nosso, devemos realizar diversas
    requisições e respostas por segundo para ter uma comunicação
    contínua. Para isso, devemos estudar o melhor modelo de comunicação
    entre cliente (projeto do vespertino) e servidor (nosso projeto).