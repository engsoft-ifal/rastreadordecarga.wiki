A aplicação Rastreador de Carga é organizada em camadas como a mostra a figura abaixo: 

[[images/layers.jpg|ATL TEXT]]

Como você pode ver, existem várias cadamas verticais: interfaces, application and domain, cada uma com um suporte específico da infraestrutura. Na aplicação, os [nomes do pacote](https://github.com/engsoft-ifal/rastreadordecarga/tree/master/src/main/java/org/eclipse/cargotracker) refletem estas camadas. 

## Interfaces

Esta camada manipula tudo que interage com o sistema \(incluindo humanos :smile:\), coisas como serviços web REST, WebSocket endpoints, web UIs, external messaging end-points and batch processes. Ele manipula interpretação, valida entradas (input validation) e tradução de dados que chegam ao sistema. Essa camada também é responsável pela serialização de dados para saída externa, como HTML, JSON ou XML através do HTTP até os navegadoes ou web service clients, ou classes DTOs, e interfaces de fachada (facade) distribuídas para clientes remotos.

O pacote [org.eclipse.cargotracker.interfaces](https://github.com//engsoft-ifal/rastreadordecarga/tree/master/src/main/java/org/eclipse/cargotracker/interfaces) guarda todas as classes de camada de interface da aplicação. Nós temos duas interfaces web UI - uma para [booking](https://github.com/engsoft-ifal/rastreadordecarga/tree/master/src/main/java/org/eclipse/cargotracker/interfaces/booking) e outra para [tracking](https://github.com/engsoft-ifal/rastreadordecarga/tree/master/src/main/java/org/eclipse/cargotracker/interfaces/tracking) assim como uma [REST interface](https://github.com/engsoft-ifal/rastreadordecarga/tree/master/src/main/java/org/eclipse/cargotracker/interfaces/handling/rest/HandlingReportService.java) e uma interface para um agendado de processamento de arquivos [scheduled file processor](https://github.com/engsoft-ifal/rastreadordecarga/tree/master/src/main/java/org/eclipse/cargotracker/interfaces/handling/file/UploadDirectoryScanner.java) para reportar handling events. 
A interface web é escrita em HTML/JavaScript/Jakarta Faces, a interface REST usa Jakarta REST enquanto o file processor usa @Scheduled/Jakarta Batch. 
Os frameworks web modernos naturalmente forçam a separação de interesses com MVC, então não existe muita carga que vocês precisa fazer. 
Além disso, você pode aplicar uma camada de fachada se necessário (por exemplo, sua equipe de UI está bem separada da equipe de services ou você deseja permanecer estritamente agnóstico da camada de UI). Caso contrário, você pode usar _adapters_ para adaptar as classes de domínio à sua visão de UI. Nós demonstramos ambas as técnicas na aplicação usando padrões de projeto bem compreendidos, tais como Fachada, DTO, Assembler e Adapter (além do MVC, claro).

Além de Jakarta Faces, REST e Enterprise Beans, outras tecnologias de Jakarta EE tipicamente utilizadas na camada de interface são Jakarta EE Security, CDI, Bean Validation, JSON Processing/JSON Binding/XML Binding (para serialização), Batch, Messaging e WebSocket.

## Application

The application layer is responsible for driving the workflow of the application, matching the business use cases at hand. These operations are interface-independent and can be both synchronous or asynchronous. This layer is well suited for spanning transactions, high-level logging and security.

Note, the application layer is very thin in terms of domain logic - it merely coordinates the domain layer objects to perform the actual work. This is very different from traditional tiered architectures that tend to look more procedural with a lot of business logic in the application layer.

The [org.eclpse.cargotracker.application](https://github.com/eclipse-ee4j/cargotracker/tree/master/src/main/java/org/eclipse/cargotracker/application) package contains all the application classes. The application layer is typically implemented using Enterprise Beans or CDI beans. Other Jakarta EE APIs likely to be used in this layer are Jakarta EE Security, Interceptors, Transactions \(in very rare situations where you would like to manage transactions yourself\) and Concurrency.

## Domain

The domain layer is the heart of the software, and this is where the interesting stuff happens. There is one package per aggregate and to each aggregate belongs entities, value objects, domain events, a repository interface and sometimes factories \(see the Characterization section for details\). The aggregate roots are [Cargo](https://github.com/eclipse-ee4j/cargotracker/tree/master/src/main/java/org/eclipse/cargotracker/domain/model/cargo/Cargo.java), [HandlingEvent](https://github.com/eclipse-ee4j/cargotracker/tree/master/src/main/java/org/eclipse/cargotracker/domain/model/handling/HandlingEvent.java), [Location](https://github.com/eclipse-ee4j/cargotracker/tree/master/src/main/java/org/eclipse/cargotracker/domain/model/location/Location.java) and [Voyage](https://github.com/eclipse-ee4j/cargotracker/tree/master/src/main/java/org/eclipse/cargotracker/domain/model/voyage/Voyage.java).

The core of the business logic, such as determining whether a handling event should be registered and how the delivery of a cargo is affected by handling, belongs here. The structure and naming of aggregates, classes and methods in the domain layer should follow the real world as closely as possible, and you should be able to explain to a business domain expert how this part of the software works by drawing a few simple diagrams and using the actual class and method names of the source code. Note that it is not uncommon for some domain classes to simply model data and not contain any business logic.

The domain layer is usually implemented primarily using Jakarta Persistence, Bean Validation and CDI.

## Infrastructure

In addition to the three vertical layers, there is also the infrastructure. As the picture shows, it supports all of the three layers in different ways, sometimes facilitating communication between the layers. In the most common case the infrastructure layer consists of Repository implementations interacting with a database. In simple terms, the infrastructure consists of everything that exists independently of our application: external/third-party resources, persistence/database engines, messaging back-ends, legacy systems, and so on.

All of the infrastructure classes are in the [org.eclipse.cargotracker.infrastructure](https://github.com/eclipse-ee4j/cargotracker/tree/master/src/main/java/org/eclipse/cargotracker/infrastructure) package. We use Jakarta Persistence, CDI, Messaging and the REST client API in this layer. The application will mostly have Jakarta Persistence code in this layer encapsulated with thin CDI bean Repository classes. Other Jakarta EE APIs commonly used in this layer include Jakarta Mail and XML Web Services clients.

## Are Layers Mandatory?

Very few things in DDD are mandatory, layering is no exception. You should use layers if you believe they add value in keeping your application maintainable. Indeed even if you do choose to use layers, you do not need to use them everywhere in your application as an absolute requirement. If you look closely in the application as well as the opening image in this section, it is perfectly OK to skip layers per use case. For example, it is quite common for the interface layer to skip the application layer and communicate directly with the domain layer. In many other cases, having a layer will clearly add value by separating concerns, improving testability, reducing coupling and enhancing semantic clarity. A helpful example of this is the [BookingService](https://github.com/eclipse-ee4j/cargotracker/tree/master/src/main/java/org/eclipse/cargotracker/application/internal/DefaultBookingService.java) implementation.
