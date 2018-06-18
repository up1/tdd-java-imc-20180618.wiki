Welcome to the tdd-java-imc-20180618 wiki!

## Run with Apache Maven

### 1. Testing (Compile + Testing)
```
$mvnw clean test
```

### 2. Package (Compile + Testing + Create JAR file)
```
$mvnw clean package
```

### 3. Run code coverage with Cobertura
```
$mvnw clean package
$mvnw cobertura:cobertura
```

### 4. Start Spring boot Application
```
$mvnw spring-boot:run
```

### 5. Start Spring boot Application with JAR file
```
$mvnw clean package
$java -jar target/<filename>.jar
```

