## Domínio

### Carga
 Esta é a classe central no modelo de domínio, e é a raiz do Agregado Carga-Intinerário-Perna-Entrega-EspecificacaoRota.
 
 <p>Uma Carga é identificada por uma identificação de rastreamento única, e sempre tem uma origem e uma especificação de rota. O ciclo de vida de uma carga começa com o procedimento de reserva, quando o ID de rastreamento é atribuído. Durante um (curto) período de tempo, entre a reserva e a rota inicial, a carga não tem itinerário.
 
 <p>O responsável pela reserva solicita uma lista de rotas possíveis, que corresponda à especificação da rota, e atribui a carga a uma rota. A rota para a qual uma carga é designada é descrita por um itinerário.
 
 <p>Uma carga pode ser redirecionada (re-roteada) durante o transporte, sob demanda do cliente, neste caso uma nova rota é especificada para a carga e uma nova rota é solicitada. O antigo itinerário, sendo este um objeto de valor, é descartado e um novo objeto é anexado.
 
 <p> Pode também acontecer que uma carga seja desviada acidentalmente, o que deve notificar a pessoa apropriada e também acionar um procedimento de redirecionamento (re-roteamento).
 
 <p> Quando uma carga é manipulada, o status da entrega muda. Tudo sobre a entrega da carga está contida no objeto de valor de Entrega, que é substituído sempre que uma carga é manipulada por um evento assíncrono acionado pelo registro de um evento de manipulação.
 
 <p>A entrega também pode ser afetada por mudanças de rota, ou seja, quando a especificação da rota muda, ou a carga é atribuída a uma nova rota. Nesse caso, a atualização da entrega é realizada de forma síncrona dentro do agregado de carga.
 
 <p>O ciclo de vida de uma carga termina quando a carga é reivindicada/reclamada (claimed) pelo cliente.
 
 <p>O agregado de carga, e todo o modelo de domínio, é construído para resolver o problema de reserva e rastreamento de carga. Todas as regras de negócio importantes para determinar se uma carga é ou não mal orientada, qual é o situação atual da carga (a bordo do navio, no porto, etc.) capturados neste agregado.

### Entrega
...

### Intinerario
...

### Perna
...

### EspecificacaoRota 
...