### Microservices configuration with spring boot using properties , YAML and so on.
  # Property files using Spring Boot 
Externalizing the configuration by using the property files and read in project.

Project source code is https://github.com/harinathatechnical/microservices/tree/spring-boot-config

Use the @Value annotation to read the property value like @Value("${my.greeting}")

@Value("hello") -> this will directly read the value as hello instead of place holder.

Start the above project and start the service check the following link http://localhost:8080/greeting 

Use the following lines in properties file itself ${} will resolve values.

     app.name=My app
     app.description=Welcome to ${app.name}

Are we getting benefit from this ? its not because still the property file is there inside the jar so if we want to change the values we need to change the property and re-deploy the application.

### Accessing external properties in Spring boot

run the application using jar with the below 

`GitHub\spring-boot-config\target>java -jar spring-boot-config-0.0.1-SNAPSHOT.jar`

create the application.properties file in same location as jar and run above command then the values have taken from the external application.

we can use command line arguments to pass external properties values like below 

GitHub\spring-boot-config\target>java -jar spring-boot-config-0.0.1-SNAPSHOT.jar --my.greeting="hello from command"

# @Value

When the property is not found then it give the following error while starting nested exception is java.lang.IllegalArgumentException: Could not resolve placeholder 'my.greeting' in value "${my.greeting}"

we can use below one to pass default value if not exist

    @Value("${my.greeting: default value}")

    private String greetingMessage;

    @Value("Some static text")

    private String staticText;

we use above to pass some static text

application.properties contains as `my.list.values=one,two,three`

    @Value("${my.list.values}")

    private List<String> listValues;

The above one when read the data from ${my.list.values} it is ',' separated values so it convert to list

key and value pairs logic as below 

application.properties has 

dbValues={connectionString:'http://___' , userName:'foo', password:'pass'}

    @Value("#{${dbValues}}") 

    private Map<String,String> dbValues;

After '#' is a spring expression evaluation language (SPEL) 

# @configurationProperties

is used to read all the properties at a time instead of reading one by one.

application.properties

db.connection={connectionString:'http://___' , userName:'foo', password:'pass'}
db.host=127.0.0.1
db.port=foo

ex:- @ConfigurationProperties("db") here it looks for all properties which is start with "db." and injecting values based on the member variable match string. (class as DbSettings.java)

If the port value changed from int to string will get the following error 

Failed to bind properties under 'db.port' to int:

    Property: db.port
    Value: foo
    Origin: class path resource [application.properties]:8:9
    Reason: failed to convert java.lang.String to int

## @value vs @ConfigurationProperties 

if we have one the values like single messages "my.greeting= Hello" choose the @value 

if we grouped the properties into single like db settings choose @ConfigurationProperties
And we use this if use this in multiple locations in the project like dbsettings 

# Spring Boot Actuator 
have specific end point to get all the configurations.

Add the following dependency in pom.xml

                <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>

Its not expose all the endpoints by default we have to tell the system to expose by add the below one in application.properties in prod not good to expose all 

management.endpoints.web.exposure.include=*

restart the application and access the below url 

http://localhost:8080/actuator/configprops





 