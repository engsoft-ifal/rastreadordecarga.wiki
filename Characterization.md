A caracterização (ou definição) cuidadosa das classes é uma atividade chave quando se faz um Projeto Dirigido por Domínio (DDD). Felizmente, na maioria das vezes, é bastante óbvio a que categoria (ou divisão) uma determinada classe pertence. Outras vezes não é tão fácil de classificar e, então, é necessária uma análise mais cuidadosa, em colaboração com a equipe e possíveis refatorações.

Os mais difíceis de classificar são tipicamente Entidades (Entities), Agregados (Aggregates), Objetos de Valor (Value Objects) e Eventos de Domínio (Domain Events). Quando possível, você deve favorecer Objetos de Valor em detrimento de Entidades ou Eventos de Domínio, pois eles requerem menos atenção durante a implementação. Objetos de Valor podem ser criados e descartados à vontade, e como eles são imutáveis, podemos passá-los (como parâmetro, por exemplo) como quisermos. Devemos mais cuidadosos com as Entidades, pois a identidade e o ciclo de vida têm que ser cuidadosamente gerenciados.

Abaixo está uma breve passagem pelas classes chave da aplicação e a motivação por trás de sua escolha de implementação.

## Entidades (Entities)

[Cargo](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/cargo/Cargo.java) tem tanto **uma identidade única clara** quanto **um ciclo de vida com transições de estado**, portanto é uma **entidade**. Trata-se obviamente de um conceito chave no domínio. Muitas instâncias de Cargo existirão no sistema simultaneamente. As diferentes instâncias podem ter a mesma origem e destino, podem até conter os mesmos tipo de coisas (ou valores nos atributos), mas é importante para nós sermos capazes de rastrear instâncias individuais de carga. Em nosso caso, a identidade da carga é sua identificação de rastreamento. A identificação de rastreamento é atribuída no momento da criação e nunca é alterada. 
Este é o identificador usado para rastrear a localização da carga (por exemplo, a partir do site de rastreamento).


O estado da carga mudará durante sua vida útil. Seu _status_ de transporte começará como NOT\_RECEIVED, ou seja, reservado mas ainda não entregue à companhia de navegação no porto, e no caso normal terminará sua vida útil como CLAIMED (note que esta é uma propriedade da carga [Delivery](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/cargo/Delivery.java)), rastreando o estado atual da carga. Durante a vida útil de uma carga ela pode receber novos destinos, seu itinerário pode ser alterado muitas vezes e sua entrega será recalculada à medida que novos [HandlingEvents](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/handling/HandlingEvent.java) forem recebidos.

[[images/cargo.png|ALT TEXT]]


[Voyage](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/voyage/Voyage.java) significa a viagem de uma embarcação da origem ao destino, normalmente composta de vários segmentos \([CarrierMovements](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/voyage/CarrierMovement.java)\). 
Na aplicação, uma [Voyage](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/voyage/Voyage.java) consiste de uma [Schedule](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/voyage/Schedule.java) com os diferentes [CarrierMovements](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/voyage/CarrierMovement.java) nela e tem uma noção muito clara de identidade, [VoyageNumber](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/voyage/VoyageNumber.java). Esta identificação pode ser algo como um número de vôo para embarques aéreos ou um número de viagem de navio, lembrando que isso não é o nome ou a identificação do navio real.

Sem surpresas, entidades de domínio são geralmente implementadas como entidades de Jakarta Persistence. Observe, entretanto, que às vezes é necessário ou conveniente implementar objetos de valor como entidades de Jakarta persistence também.

## Value Objects (Objetos de Valor)


Uma [Leg](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/cargo/Leg.java) consiste em um ponto de partida e um ponto de chegada \(de [Location](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/location/Location.java) e para [Location](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/location/Location.java)\), e equivale a uma \"perna\" ou um trajeto de uma viagem. Uma perna não tem sentido de identidade; duas pernas com o mesmo localização inicial, localização final e viagem, pelo nosso modelo, são completamente intercambiáveis (sem identificação única). Como resultado, implementamos a perna como um Objeto de Valor imutável.

Um [Itinerary](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/cargo/Itinerary.java) consiste de uma lista de legs, com o local de carga (load) da primeira Leg da lista como ponto de partida do itinerário e o local de descarga (unload) do última Leg como destino final. 
O mesmo raciocínio que se aplica a Itinerary bem como a Leg, eles não têm identidade e são implementados como Objetos de Valor. Agora, uma carga pode certamente ter seu itinerário atualizado. Uma maneira de realizar isto seria manter a instância do itinerário original e atualizar as pernas/trajetos na lista do itinerário, neste caso o itinerário deve ser mutável e deve ser implementado como uma entidade. Com o itinerário como objeto de valor, como no caso de nosso modelo e implementação, atualizá-lo é, na verdade, uma operação para criar um novo itinerário completo através do [RoutingService](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/service/RoutingService.java), substituindo o antigo intinerário. A implementação do gerenciamento do itinerários de uma carga é simplificada, mantendo o itinerário como um Objeto de Valor.

[[images/leg.png|ATL TEXT]]

Objetos de valor são tipicamente implementados como objetos embutidos de Jakarta Persistence (Jakarta Persistence Embedded Object). Entretanto, às vezes é útil e válido implementá-los como entidades de Jakarta Persistence.

## Domain Events (Eventos de Domínio)

Alumas coisas claramente possuem identidade, mas não possuem ciclo de vida, ou então possuem um ciclo-de-vida bem limitado com apenas um estado. Nós chamamos estas coisas de Eventos de Domínio e eles podem ser vistos como um híbrido entre Entidades e Objetos de Valor. Em nossa aplicação [HandlingEvent](https://github.com/engsoft-ifal/rastreadordecarga/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/handling/HandlingEvent.java) é um evento de Domínioque representa um evento da vida real como um carregamento (load) ou descarregamento (unload) de uma carga, desembaraço aduaneiro (alfandega) e etc. Um HandlingEvent têm uma data/hora de conclusão, uma data/hora de registro. A data/hora de conclusão é a data em que o evento ocorreu e a data/hora de registro é a data em que o evento foi recebido pelo sistema. O ID do evento é composto da carga (Cargo), viagem (Voyage), data de conclusão, local e tipo \(LOAD, UNLOAD etc\).

[[images/handling_event.png|ATL TEXT]]

Eventos de Domínio são usualmente implementadas como entidades Jakarta Persistence.

## Aggregates

In real life most things are connected, directly or indirectly. Mimicking this approach when building large software systems tends to bring unnecessary complexity and poor performance. DDD provides tactics to help you sort these things out, aggregates being one of the most important ones. Aggregates help with decoupling of large structures by setting rules for relations between entities. An aggregate is essentially a very closely related set of entities and value objects. An aggregate root is a special kind of entity in the aggregate that controls external access to the set of closely related entities and value objects.

Cargo is the central aggregate in the application. The classes in the cargo aggregate are in the [org.eclipse.cargotracker.domain.model.cargo](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/cargo) package. Cargo is the aggregate root and the aggregate also contains the Value Objects delivery, itinerary, leg and a few more classes.

[[images/aggregate.png|ATL TEXT]]

Handling is another important aggregate. It contains the handling events that are registered throughout a cargo's progress from NOT\_RECEIVED to CLAIMED. The handling events have a relation to the cargo for which the event belongs. This is allowed since cargo itself is an aggregate root.

The main reason for not making handling event part of the cargo aggregate is performance. Handling events are received from external parties and systems, e.g. warehouse management systems, port handling systems, that call our [HandlingReportService](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/interfaces/handling/rest/HandlingReportService.java) REST web service implementation. The number of events can be very high and it is important that our web service can dispatch the remote calls quickly. To be able to support this use case we need to handle the web service calls asynchronously, i.e. we do not want to load the big cargo structure synchronously for each received handling event. Since all relationships in an aggregate must be handled synchronously we put the handling event in an aggregate of its own and we are able processes the events quickly and at the same time eliminate lock contention in the system.

## Repositories

With the aggregates and their roots identified it is fairly trivial to identify the Repositories. Repositories retrieve and save aggregate roots from and to persistent storage. In our application there is one Repository per aggregate root. For example, the [CargoRepository](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/cargo/CargoRepository.java) is responsible for finding and storing cargo aggregates. The finders return Cargo instances or lists of Cargo instances.

[[images/cargo_repository.png|ATL TEXT]]

While Repository interfaces are part of the domain layer, their implementations are part of the infrastructure layer. For example the CargoRepository has a Jakarta Persistence implementation in the infrastructure layer, [JpaCargoRepository](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/infrastructure/persistence/jpa/JpaCargoRepository.java).

Repositories in Jakarta EE are typically implemented using Jakarta Persistence and CDI. The DeltaSpike Data module is particularly helpful in implementing repositories. 

## Factories

In some cases creating entities are not as trivial as simply calling the new operator. In such cases, you will want to encapsulate entity creation using Factories. In our application, [HandlingEventFactory](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/domain/model/handling/HandlingEventFactory.java) is used to create handling events.

Factories are typically implemented using CDI.

## Domain Services

Domain services encapsulate key domain concepts that just are not naturally modeled as things. However, domain service method arguments and the return values are usually domain classes. Sometimes only the service interface \(what the service does\) is part of the domain layer, but the implementation \(how the service does it\) is part of the infrastructure layer. This is analogous to how repository interfaces are part of the domain layer, but the JPA implementations are not.

A good example of that is the [RoutingService](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/domain/service/RoutingService.java), which provides access to the routing system and is used to find possible routes for a given specification. The implementation, [ExternalRoutingService](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/infrastructure/routing/ExternalRoutingService.java), communicates with another system and translates to/from an external API/data model in the infrastructure layer.

[[images/routing_service.png|ATL TEXT]]

On the other hand, if the service can be implemented strictly using the domain layer, both the interface and the implementation could be part of the domain layer.

## Application Services

Application services represent the high level business operations for the system and constitute the application layer. They provide a high-level abstraction for clients to use when interacting with the domain. The [org.eclipse.cargotracker.application](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/application) package contains all the services for the application such as [BookingService](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/application/BookingService.java) and [HandlingEventService](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/application/HandlingEventService.java). The application services are a natural place to apply concerns such as pooling, transactions and security. This is why application services are typically implemented using Enterprise Beans or transactional CDI beans.

[[images/booking_service.png|ATL TEXT]]


In some situations, e.g. when dealing with graphs of lazy-loaded domain objects or when passing services' return values over network boundaries, the services are wrapped in facades. The facades handle ORM session management issues and/or convert the domain objects to more portable Data Transfer Objects that can be tailored to specific use cases. In that case, we consider the DTO-serializing facade part of the interfaces layer. See [BookingServiceFacade](https://github.com/eclipse-ee4j/cargotracker/blob/master/src/main/java/org/eclipse/cargotracker/interfaces/booking/facade/BookingServiceFacade.java) for an example.

