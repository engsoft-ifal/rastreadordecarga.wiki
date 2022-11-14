## UML, apenas o mínimo necessário

A Unified Modeling Language ou UML não é uma linguagem textual, mas um conjunto de técnicas de notação gráfica que fornecem uma "forma padrão de visualizar o design de um sistema [de software]". A UML evoluiu de 1995 até o presente através da unificação de modelagem de padrões de linguagem e tipos de diagrama.

Embora pesado, a UML é útil para modelagem de aplicações muito grandes divididas em subsistemas que são desenvolvidos por equipes distribuídas. Além disso, como a notação UML é agnóstica de linguagem, pode ser útil para coordenar equipes internacionais. Por causa da maturidade da UML, muitas ferramentas suportam seu uso. O maior desafio de uso da UML em time ágeis é manter os diagramas "em sincronia" entre o código e o design, e é por isso que a maioria dessas ferramentas tentam ir em ambas as direções: (forward engineering) criado diagrmas que sintetizam o código e (backward engineering) extraindo os diagramas UML a partir do código.

Neste projeto, vamos trabalhar com alguns diagramas UML, em especial diagram de classes e diagrama de sequência. E mesmo nesses diagramas, não usaremos todas as regras "a risca". A ideia é usar UML como um esbouço (sketch) para facilitar a comunicação com a equipe. 


***
## Modelo de domínio

...

### Cargo aggregate

O agregado cargo, o qual a entidade Cargo é a raiz do agregado. 

[[images/cargo-aggregate.png|ALT TEXT]]

### Handling aggregate

O agregado de handling, o qual a entidade HandlingEvent é a raiz do agregado.

[[images/handling-aggregate.png|ALT TEXT]]

### Location aggregate

O agregado location, o qual a entidade Location é a raiz do agregado.

[[images/location-aggregate.png|ALT TEXT]]

### Voyage aggregate

O agregado voyage, o qual a entidade Voyage é a raiz do agregado.

[[images/voyage-aggregate.png|ALT TEXT]]

