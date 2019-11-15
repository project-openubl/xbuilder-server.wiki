Este projecto puede ser inicializado localmente siguiendo los siguientes pasos:

## Opcion 1
```
git clone https://github.com/project-openubl/xml-builder.git
cd xml-builder
./mvnw compile quarkus:dev
```

## Opcion 2
```
git clone https://github.com/project-openubl/xml-builder.git
cd xml-builder
mvn clean package -DskipTests
java -jar target/xml-builder-*-runner.jar
```

Despues de haber iniciado el servidor puedes verificar su funcionamiento en http://localhost:8080