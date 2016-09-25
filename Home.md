<h1>4DFLib</h1>
<h2>4DF (4th Dimensional Form) Library and ORM Tool</h2>
Author: Brian Gormanly
bgormanly@gmail.com
4dflib.com
Copyright &copy; 2015-2016

<h2>0. Introduction</h2>
<h4>What is 4DFLib?</h4>
* A lightweight Object Relational Mapping library, no XML or wiring, uses reflection to automatically manage persistence of your data model.  Just tell it where your model objects are and have them extend CommonState.
* A framework that keeps track of all history for data. Data automatically persists accurately through time.  
* Common extensible access APIs available to your data model that provide simple and universal services for saving, querying and auditing history.
* A simple, pure ORM tool used as a simple dependency, does not commit you to any specific language or framework, only the JVM is required.
* Built to be database agnostic, currently works with PostgreSQL, MySQL and HyperSQL.
* Open Source free to use library, licensed under the LGPL.

4DF is a Library that manages your applications interaction with the database, providing ORM, database abstraction and 4DF or 4th Dimensional Form data which means that all data is saved in every state in every table over time. Nothing is ever deleted or updated, and you do not need to anything to implement this behavior, it happens automatically. It also provides a basic service layer for accessing your data through time, allowing you to retrieve current and historical data and filtering by time ranges.

4DFLib currently works with HyperSQL (HSQLDB), PostgreSQL and MySQL, but many more are planned soon and you can easily 
implement your own database see:
* [CorePersistenceImpl](../blob/master/src/main/java/com/fdflib/persistence/impl/CorePersistenceImpl.java);
* and example connections in the [database package.](../tree/master/src/main/java/com/fdflib/persistence/database) 
* and dynamic queries builders in the [queries package.](../tree/master/src/main/java/com/fdflib/persistence/queries)

`We welcome pull requests with new database implementations.  4DFLib can support connecting to both relational and NoSQL persistence.`

<h2>2. Logging</h2>

4DFLib using SLF4J for logging for Logging Facade.  You can plug in your
desired logging framework at deployment time.



<h2>Additional Information</h2>

For more information see the follow blog posts:
    [http://www.dailydevshot.com/4df-4th-dimensional-form-normalize-your-data-with-time/](http://www.dailydevshot.com/4df-4th-dimensional-form-normalize-your-data-with-time/)
    [http://www.dailydevshot.com/4df-4th-dimensional-form-building-a-relational-database-with-a-memory-longer-then-a-goldfish/](http://www.dailydevshot.com/4df-4th-dimensional-form-building-a-relational-database-with-a-memory-longer-then-a-goldfish/)

4DFLib Website: [http://4dflib.com](http://4dflib.com)
