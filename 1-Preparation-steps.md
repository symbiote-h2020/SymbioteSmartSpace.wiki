In order to make your platform L3/4-compliant to need to deploy the components described below

***Infrastructure components***

| Component                     | Supported Version | Exposed ports                                     | Purpose                                                                                                                                                                                                            |
|-------------------------------|-------------------|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RabbitMQ                      | 3.6+              | 15672 - Web based management 5672 - AMQP protocol | For communication between  all cloud components                                                                                                                                                                    |
| MongoDB                       | 3.6+              | 27017 - Mongo DB access port                      | All components use this database when they are running on one  machine but it can be split to more then one database.                                                                                              |
| gradle                        | 4.6+              |                                                   | If there is a need to build the components                                                                                                                                                                      |


***Microservices***

| Component                                        | Supported Version | Exposed ports | Purpose                                                                                                                                                                                             |
|--------------------------------------------------|-------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Smart Space Middleware | 2.+               | 8080    | It includes all the necessary components (e.g. innkeeper, RAP).                                                                                                  |
| Local AuthenticationAuthorizationManager                       |  3.1+              | 8443 - HTTP  | This component is responsible for security. This is LAAM (Local Authentication and Authorisation Manager). This port is used for communication to Core services.                                                                                 |

For the example integration process described below, we assume the following addresses of various Core and Cloud components (NOTE: those
are supposed to be changed to real addresses of Core and Cloud services during integration):

| Parameter                                      | URL                                                   |
|------------------------------------------------|-------------------------------------------------------|
| Admin GUI                                      | https://symbiote-open.man.poznan.pl/administration     |
| Cloud Core Interface                           | https://symbiote-open.man.poznan.pl/cloudCoreInterface |
| Core Interface                                 | https://symbiote-open.man.poznan.pl/coreInterface      |
| AuthenticationAuthorizationManager (LAAM)                      | https://mySSP:8443                          |
| Smart Space Middleware                   | https://mySSP:8080                         |

In this table, mySSP is your platform DNS entry. In next sections we use concrete examples with symbiotedoc.tel.fer.hr DNS entry.