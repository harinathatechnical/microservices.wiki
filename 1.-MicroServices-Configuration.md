# Micro Services configuration :

## Why ?
1. Separation between code and config. Ex: DB connection and credentials those are not part of business logic.
1. which are not hardcode in code.

Example configurations :- 

*  Data base connections
*  credentials
*  Feature flags ( enable based on requirement some business logic )
*  Business logic config params
*  Scenario testing
*  Spring Boot configurations

Usually we have to push config into PROD with out having build and test ex: increase the thread count.

## Types of Config files formats 
1.   XML files
1.   Properties files
1.   YAML
1.   JSON

## What all are the problems ?
Its not a problem with the config files inside the jar but when using micro services means multiple services talk to each other and each micro service have multiple instances as part of scalable.

### Solutions:-
* Externalized
* Environment specific
* Consistent ( same micro service have 10 instances all have same config file)
* Version Histroy
* Real time management 

 
