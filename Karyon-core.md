Karyon is designed to be container/framework agnostic and have the capability to be plugged into any container /framework that your application may run in.

[karyon-core](http://netflix.github.com/karyon/karyon-core-javadoc) module provides the core functionality of karyon; which can be adapted to various containers/frameworks using [karyon-extensions](http://netflix.github.com/karyon/karyon-extensions-javadoc)

There are 3 important constituents of karyon-core

### [ServerBootstrap](http://netflix.github.com/karyon/karyon-core-javadoc/com/netflix/karyon/server/ServerBootstrap.html)
This class bootstraps governator and provides various extension points to override the default bootstrapping. See the javadocs for details.

### [ServerInitializer](http://netflix.github.com/karyon/karyon-core-javadoc/com/netflix/karyon/server/lifecycle/ServerInitializer.html)
This class integrates with eureka, initializes [Application](http://netflix.github.com/karyon/karyon-core-javadoc/com/netflix/karyon/spi/Application.html) and [Components](http://netflix.github.com/karyon/karyon-core-javadoc/com/netflix/karyon/spi/Component.html) in the desired order.

### [KaryonServer](http://netflix.github.com/karyon/karyon-core-javadoc/com/netflix/karyon/server/KaryonServer.html)

