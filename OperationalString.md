The OperationalString is the unit of deployment in Rio. It contains definitions that provide context on how to provision, manage, monitor and instantiate services through the network. An OperationalString is created through the use of a Groovy DSL. This section will walk you through the details of the OperationalString.

Why the name OperationalString? The name comes from creating a string (collection) of services that execute in an operational context. The OperationalString is sometimes referred to as an opstring as well.

he image below depicts the sections of an OperationalString. We will drill into each of these sections and explain the elements that make them up.

![opstring](https://user-images.githubusercontent.com/239597/157748368-8733f54b-ecdc-42b4-abde-c28a74caf7f3.png)

The OperationalString contains service declarations. Each enclosing `service` declaration defines instantiation properties, associations (what other services this service is associated to), service SLA policies (scalability, etc ...), initialization parameters and configuration.

The `spring` element is a way to easily declare the deployment and activation of a Spring application using Rio. Using the Spring bean, a Spring application can be dynamically deployed and managed using Rio.

The `serviceExec` element provides the declarative support needed to encapsulate the control and monitoring of external services. Service control adapters represent applications/services, adding network wide visibility and control. Using this approach, we can attach monitoring, metering and SLA control to existing applications.

The OperationalString is also a reflexive entity. This means the OperationalString can include other OperationalStrings, creating a composite (nested) deployment. With this approach a single deployment can include multiple OperationalStrings.

This link will display a context free grammar representation of the Rio DSL, using EBNF to document the Rio DSL syntax. The syntax diagrams below have been generated from the referenced EBNF.

Notation:

| Item          | Description |
|---------------|-------------|
| Non-terminals | Are highlighted and displayed as plain text, as in `service-header`. |
| Terminals     | Are quoted and highlighted in green, for example `deployment` is a Rio DSL element. |
| |             | Denotes alternatives |
| ()            | (parenthesis) are used to denote grouping. |  
| ?             | Denotes the optional appearance of a symbol or group of symbols. |
| *             | You can optionally append a list of one or more non-terminals. |
| ;             | Is used to denote the end of each production. |

### Deployment
![opstring](https://user-images.githubusercontent.com/239597/157752089-11f6da5b-061d-46e3-9785-3b251438fd63.jpg)

#### `opstring_body`
![opstring_body](https://user-images.githubusercontent.com/239597/157752124-82a4ef49-53be-4949-9f02-471e3154f03b.jpg)

![include](https://user-images.githubusercontent.com/239597/157752275-f5c78624-537c-4bbd-8d38-fffc3a23098c.jpg)

#### Service Discovery
![groups](https://user-images.githubusercontent.com/239597/157752441-9b5ff760-2e51-4c36-95fd-50d6b322068b.jpg)

![locators](https://user-images.githubusercontent.com/239597/157752451-661b913e-273d-4ae4-a45c-271fd32d16b2.jpg)

#### Service Instantiation
![artifact](https://user-images.githubusercontent.com/239597/157752510-945d5a3f-9ba1-41d0-b0a9-afe85c14bf51.jpg)
![resources]

![codebase](https://user-images.githubusercontent.com/239597/157752560-d2b7b939-b0f9-432e-801e-2d1312aec766.jpg)
ttps://user-images.githubusercontent.com/239597/157752534-97b02109-bbd0-40f4-b2f4-d170aaa7a295.jpg)

![spring](https://user-images.githubusercontent.com/239597/157752640-8d2afd4c-d129-49d7-938a-afa13fe22376.jpg)
mages.githubusercontent.com/239597/157752602-618416c8-bf75-447f-8c66-07c95be2adb6.jpg)

![service_exec](https://user-images.githubusercontent.com/239597/157752675-72d0fadd-8953-4dc1-8feb-8cac355a5563.jpg)

![execute](https://user-images.githubusercontent.com/239597/157752725-0c981e68-3f1c-4c3a-a582-24a8c95dacd7.jpg)

![property](https://user-images.githubusercontent.com/239597/157752779-32d86310-da10-4120-a048-1bddee97b077.jpg)


#### `service_header`
![service_header](https://user-images.githubusercontent.com/239597/157752830-37e45b71-b209-4b7f-995f-f391bff64090.jpg)

#### `instantiation_attrs`
![instantiation_attrs](https://user-images.githubusercontent.com/239597/157752889-811b96f1-c085-491c-8540-8e48806459c1.jpg)

![implementation](https://user-images.githubusercontent.com/239597/157752964-f7a04a0b-a803-477f-8b5a-d4d0d49c72d0.jpg)

![interfaces](https://user-images.githubusercontent.com/239597/157752988-c2d9643b-3353-4d04-acea-48f55d8b5454.jpg)

#### `common`
![common](https://user-images.githubusercontent.com/239597/157753032-f78d34c1-e18c-4ea5-bde8-deba7c201601.jpg)

### Service Associations 
![associations](https://user-images.githubusercontent.com/239597/157753258-4690246a-bf7e-43ac-886e-cada0fa89ece.jpg)

![association](https://user-images.githubusercontent.com/239597/157753294-6830a46b-2317-4213-8c0d-90017bdc49bb.jpg)

#### `association_management`
![proxyType](https://user-images.githubusercontent.com/239597/157753321-c6377256-ec17-4eb4-bb2b-ed81bd6f3c39.jpg)

![strategy](https://user-images.githubusercontent.com/239597/157753351-08d2c4f8-c70e-46bc-b3c8-b58489794489.jpg))

![inject](https://user-images.githubusercontent.com/239597/157753377-f993f829-e76b-4874-8681-a01b0aa2bdd2.jpg)

![filter](https://user-images.githubusercontent.com/239597/157753403-7b310a6e-b96c-4359-91f1-b5ce0ff54f6b.jpg)

![serviceDiscoveryTimeout](https://user-images.githubusercontent.com/239597/157753432-6e902a7f-6ae5-4954-917d-2d4dafc164c0.jpg)


### Service SLA Behavior
####`sla_policy`
#### `declarative_monitor`



