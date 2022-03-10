This tutorial describes how to create, develop and deploy a simple Hello World application using Rio.

# Introduction
Rio provides a dynamic service oriented architecture, allowing the development, deployment and management of services through the network. Rio provides the ability to develop POJO based services, Spring supported deployment as well as using the Rio Service Bean approach.
Service Beans provide a simple component model defining lifecycle semantics of a dynamic service (start, init, advertise, unadvertise, stop, destroy). The fundamental premise is for the infrastructure to provide an easy to use programming model, whole maintaining access to lower level APIs such as Watches, Associations and Remote Events.

The POJO approach leverages the Service Bean model, allowing POJOs to be developed and deployed without using any Rio infrastructure code. Our example in this section uses a simple Hello World Plain Old Java Object (POJO). The bean is dynamically made available as a distributed service by Rio, allowing the bean to be accessed remotely, with built-in management, fault detection and automated deployment.

This example will also use a test client, showing how the service can be tested and invoked.

