### 1. POM - Hibernate Dependancies
```
<!-- Add Hibernate as a dependency -->
<dependency>
 	<groupId>org.hibernate</groupId>
 	<artifactId>hibernate-core</artifactId>
 	<version>5.2.12.Final</version>
 </dependency>
```
and
```
<!-- https://mvnrepository.com/artifact/org.hibernate/hibernate-c3p0 -->
<!-- Add the Hibernate c3p0 connection pooling dependency -->
 <dependency>
   <groupId>org.hibernate</groupId>
   <artifactId>hibernate-c3p0</artifactId>
   <version>5.2.12.Final</version>
 </dependency>		
```
### 2. Create model classes (Javabeans/POJOs)

    Standard private instance variables
    Standard public getter/setter methods
    No-argument constructor


### 3. Configure Hibernate

* Add a file must be named: hibernate.cfg.xml (in resources directory)
Note:  Do not let Intellij manage hibernate.  Turn off (hit gear icon)
Note:  use <mapping class> to control classes
*
    Defines the connection driver, url, username and password.
    Defines the dialect (Which SQL variant Hibernate should use)
    Defines which classes will be mapped to the database
    Example hibernate.cfg.xml


### 4.Add hibernate annotations to your entity to perform mapping.
* Example entity with annotations
* use Hibernate documentation to help with this
* @Entity - this class is to be controlled by Hibernate
* @Table - matches your table
* @Column
* @Id - Hibernate must have a unique id in order to work.  To reason to put @Column, because the Id is the column name


Create a DAO using the Hibernate Session Factory to do the CRUD work.

    The factory should be instantiated once and used throughout your application.
    Example Util Class to Create the SessionFactory
    Example DAO implementation

Add one or more junit tests to test each method in your DAO. Create a test database to aid in clean-up of test data.

    Example Dao Unit Test




# Code 