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
 