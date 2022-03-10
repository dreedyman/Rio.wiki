Rio provides the ability to deploy and provision service artifacts and their dependencies. The resolution of artifacts is done from configured repositories, and becomes a natural extension of the build, test and deploy lifecycle.

As Rio deploys services, service artifacts and dependencies are automatically provisioned and installed on compute resources that meet declared requirements of services being deployed.

![resolver](https://user-images.githubusercontent.com/239597/157737726-f3928023-a095-45af-becc-a989fdbb6af8.png)

Rio addresses the issue of duplicating dependency management configuration between the development and deployment phases by ensuring that the versioned components that have been used in development, test and qualification are seamlessly carried over.

## Support

The Rio Resolver currently resolves artifacts using configured Maven 2 repositories. Using the declaration(s) found in Resolver configuration, and Maven POMs and settings. The Rio Resolver is implemented using Aether, and the Rio Resolver simply uses Maven repositories to obtain declared artifacts and dependencies.

The Resolver configuration by default is in ${rio.home}/config/resolverConfig.groovy directory. This file is used to configure the SettableResolver, defining the resolver jar file as well as the remote Maven repositories and any flatDir repositories that the resolver will use. 

```
```
