# Spring Boot configuration YAML (Yet Another Markup Language)

Advantage is deal with the nesting structure Instead of repeat the same string always like a.b.c.d and a.b.c.g like this

use consistent intendence format with spaces instead of tab.
 
sample as below 

my:
  greeting: Hello
  list.values: one,two,three

app:
  name: My app
  description: Welcome to ${app.name}

dbValues: "{connectionString:'http://___' , userName:'foo', password:'pass'}"

db:
  connection: "{connectionString:'http://___' , userName:'foo', password:'pass'}"
  host: 127.0.0.1
  port: 1200

managementendpoints.web.exposure.include: "*"

