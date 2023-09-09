# Class Diagram_V1

## Some commentary on design choices

Entity creation is layered like: all `Admins` can create all entities and `Psychologists` can create `Clients`. Entity deletion is severely limited. All `Persons` are Concrete Classes of the Abstract class **Person**. Business Logic methods are Segregated into Services Interfaces.

![UML Class Diagram](https://github.com/tiagospeckart/la-vie-spring/blob/main/diagrams/v1_ClassDiagram.png)