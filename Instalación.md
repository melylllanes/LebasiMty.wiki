#### Instalación y ejecucción de aplicación web:
1. Conar repositorio de branch master
2. Abrir Powershell o CMD en directorio de proyecto
3. Correr comando: `mvn package`
4. Correr comando: `java -jar .\target\spring-boot-0.0.1-SNAPSHOT.jar`
5. Abrir localhost http://localhost:8080/

#### ¿Cómo instalar el ambiente de desarrollo?

1. Instalar Java version 8 o mayor
   - https://www.java.com/es/download/ie_manual.jsp
2. Instalar Eclipse IDE for Enterprise Java and Web Developers
   - https://www.eclipse.org/downloads/packages/
3. Instalar Apache maven
   - https://maven.apache.org/download.cgi
5. Clonar repositorio
6. Abrir proyecto en IDE

#### ¿Cómo ejecutar pruebas manualmente?

1. Abrir Powershell o CMD en directorio de proyecto
2. Correr comando: `mvn test`


#### ¿Cómo implementar la solución en producción en un ambiente local o en la nube como Heroku?
Pasos para implementar base datos en nube usando Heroku:
1. Crear app nuevo
2. En el aparto de Reosurces le das clic en <strong>Find more add-ons</strong>.
3. Clic en Heroku Postgres y en Install Heroku Postgres
4. Agrega app que creaste al principio --> Sumbit
5. En el apartado de Resources dar clic en Heroku Postgres -- > Settings 
6. Clic en View Credentials --> Copiar y pegar credenciales en el archivo application.properties del proyecto
