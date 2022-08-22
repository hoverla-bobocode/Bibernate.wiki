1) Integrates with [H2](https://www.h2database.com/html/main.html)
2) Implements JPA ????
3) Hibernate uses [Dialect](https://docs.jboss.org/hibernate/stable/orm/javadocs/org/hibernate/dialect/Dialect.html) interface to mitigate databases differences. We should definitely be inspired by it.
4) Types converters: support default for [basic types](https://docs.jboss.org/hibernate/orm/6.1/userguide/html_single/Hibernate_User_Guide.html#basic) and allow custom for user-defined classes (see [AttributeConverter](https://docs.jboss.org/hibernate/orm/6.1/userguide/html_single/Hibernate_User_Guide.html#basic-jpa-convert)). 
Custom converters take precedence over default. 
Side notes:
* [JDBC supported types](https://docs.oracle.com/cd/E19830-01/819-4721/beajw/index.html).
* Some database types differs, we should consider Dialect interface to help converters decide which type to convert to.
* We should have embeddable types support.
* By default non-mapped collections converted to array.
5) Let's spend less time on validation and more on actual features.
6) The basic requirements for entity should be. This are mixed JPA/Hibernate requirements, which seems the most adequate:
* The entity class must be annotated with the jakarta.persistence.Entity annotation. In Hibernate, by default, if the name attribute of the @Entity annotation is missing, the unqualified name of the entity class itself will be used as the entity name.
* The entity must have identifier field.
* The entity class must have a public or protected no-argument constructor. It may define additional constructors as well.
* An enum or interface may not be designated as an entity.
* The entity class must not be final. No methods or persistent instance variables of the entity class may be final (e.g. to be able to replace collections with their proxies).
* The entity class need not be a top-level class.
* All entity's fields must have public getters and setters.
7) Different schemas may be involved, we should consider it for future features that are optional for now.
8) To be able to use persistence.xml and Persistence class we have to implement [PersistenceProvider](https://docs.oracle.com/javaee/7/api/javax/persistence/spi/PersistenceProvider.html) interface
9) Connection pool support is conducted via ConnectionProvider interface
10) SQL dialect differences: 
* [https://en.wikibooks.org/wiki/SQL_Dialects_Reference/Print_version](https://en.wikibooks.org/wiki/SQL_Dialects_Reference/Print_version)
* [https://troels.arvin.dk/db/rdbms/](https://troels.arvin.dk/db/rdbms/)



