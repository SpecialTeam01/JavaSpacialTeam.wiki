**Stellar Odyssey** aplicación web Java EE basada en Servlets, JDBC y JSP para gestionar:

- Astronautas  
- Planetas  
- Misiones

## Características

- CRUD completo para Astronautas, Planetas y Misiones
- Relación muchos a muchos entre las 3 entidades de la base de datos. 
- Vistas JSP estilizadas con Bootstrap
- JDBC 

## Tecnologías

- Java 11
- Servlet 4.0 & JSP
- MariaDB
- Apache Tomcat 9
- Boostrap

## Herramientas 

- IDE IntelliJ (Ultimate Edition)
- HeidiSQL
- GitHub
- Copilot y ChatGPT 4o para la generación de imágenes
- Lottiefiles para las animaciones

## Instalación

1. Clonar el repositorio
```bash
git clone https://github.com/SpecialTeam01/JavaSpacialTeam
```
2. Base Datos
* Configurar la base de datos con el script Consulta.sql
* Actualizar utils/DBConnection.java con tus credenciales

3. Usamos Mavem desplegar y replegar
```bash
mvn tomcat7:deploy para desplegar
mvn tomcat7:undeploy para replegar
mvn tomcat7:redeploy para redesplegar
```