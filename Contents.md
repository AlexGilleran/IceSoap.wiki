### [Installation](https://github.com/AlexGilleran/IceSoap/wiki/Installation)
Takes you through downloading and installing IceSoap.

### Getting Started
The Getting Started guide takes you through each step of the process of using IceSoap. It assumes you have a basic knowledge of how to work with Java and Android.

  1. **[Getting Started 1](https://github.com/AlexGilleran/IceSoap/wiki/Getting-Started-%281%29)** Identifying the requests and responses of your target service, using SoapUI
  1. **[Getting Started 2](https://github.com/AlexGilleran/IceSoap/wiki/Getting-Started-%282%29)** Creating `SOAPEnvelopes` based on the requests you identified in GettingStarted1.
  1. **[Getting Started 3](https://github.com/AlexGilleran/IceSoap/wiki/Getting-Started-%283%29)** Creating the classes you want to have retrieved and annotating them to work with IceSoap
  1. **[Getting Started 4](https://github.com/AlexGilleran/IceSoap/wiki/Getting-Started-%284%29)** Tying your envelopes and response classes together with `Request`s
  1. **[Getting Started 5](https://github.com/AlexGilleran/IceSoap/wiki/Getting-Started-%285%29)** Putting everything together and using IceSoap in your app.

The guide is long for something labelled "Getting Started", but the idea is to provide you with everything you need to know to get started with it. If I've missed something important, please make a comment or shoot me an email.

### [Migrating](https://github.com/AlexGilleran/IceSoap/wiki/Migrating)
Takes you through changes that have to be made when changing versions.

### [Processors](https://github.com/AlexGilleran/IceSoap/wiki/Processors)
Explains IceSoap processors, which allow you to define custom transforms of Strings in envelopes to other types.

### [Soap v1.2](https://github.com/AlexGilleran/IceSoap/wiki/SOAP-v1.2)
How to use IceSoap to consume SOAP 1.2 services - chances are you don't need this as most SOAP services are 1.2.

### [Using Custom Ports and SSL](https://github.com/AlexGilleran/IceSoap/wiki/Using-Custom-Ports-and-SSL)
How to override IceSoap's standard SSL config to use features like self-signed certificates or certificate pinning.

### [Using Custom SOAP Faults](https://github.com/AlexGilleran/IceSoap/wiki/Using-Custom-SOAP-Faults)
SOAP services will often pass error details in custom schemas - this shows you how to parse these with IceSoap how you would a normal envelope.

### [Javadoc](http://alexgilleran.github.io/IceSoap/javadoc/)
Explains the API