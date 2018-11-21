
###    Editar  el archivo weblogic.xml  
En la etiqueta context-root debera ir el nombre de la url de la aplicación
```
<?xml version="1.0" encoding="UTF-8"?>
<weblogic-web-app xmlns="http://xmlns.oracle.com/weblogic/weblogic-web-app"  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  xsi:schemaLocation="http://xmlns.oracle.com/weblogic/weblogic-web-app http://xmlns.oracle.com/weblogic/weblogic-web-app/1.0/weblogic-web-app.xsd">
    <context-root>/curso-webHHR</context-root>
    <library-ref>
        <library-name>jsf</library-name>
        <specification-version>2.0</specification-version>
        <implementation-version>1.0.0.0_2-0-2</implementation-version>
        <exact-match>false</exact-match>
    </library-ref>
    <library-ref>
        <library-name>jax-rs</library-name>
        <specification-version>1.1</specification-version>
        <implementation-version>1.9</implementation-version>
        <exact-match>false</exact-match>
    </library-ref>
  
    
</weblogic-web-app>
```

### Dependecias pom.xml 
```
   <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <scope>test</scope>
            <version>4.12</version>
        </dependency>
        <dependency>
            <groupId>javax.mail</groupId>
            <artifactId>mail</artifactId>
            <version>1.4</version>
        </dependency>
       
        <dependency>
            <groupId>com.sun.jersey</groupId>
            <artifactId>jersey-bundle</artifactId>
            <version>1.9</version>
            <scope>provided</scope>
        </dependency>
        
        <dependency>
            <groupId>javax.ws.rs</groupId>
            <artifactId>jsr311-api</artifactId>
            <scope>provided</scope>
            <version>1.1</version>
        </dependency>
      
        <dependency>
            <groupId>javax</groupId>
            <artifactId>javaee-api</artifactId>
            <scope>provided</scope>
            <version>6.0</version>
        </dependency>
   .....
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>2.0.2</version>
        <configuration>
          <source>1.7</source>
          <target>1.7</target>
        </configuration>
      </plugin>
    </plugins>

```

## Configuración para servicios REST 
crear una clase en el proyecto web con un metodo llamado  , en la clase se debe de agregar la anotación. @ApplicationPath("/rest")


```
 public Set<Class<?>> getClasses() {
        Set<Class<?>> s = new HashSet<Class<?>>();

        s.add(MedicoRest.class);
        s.add(PacienteRest.class);
        s.add(Login.class);
        s.add(MemberSaldosRest.class);
        s.add(EjecutaCreaCitasRest.class);
        s.add(VentaRest.class);

        return s;
    }
```
### Agregar en el archivo web.xml

```
    <servlet>
        <display-name>Jersey Application</display-name>
        <servlet-name>JerseyApp</servlet-name>
        <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
        <init-param>
            <param-name>javax.ws.rs.Application</param-name>
            <param-value>farmacos.com.mx.services.ApplicationConfig</param-value>
        </init-param>
    </servlet>
    <servlet-mapping>
        <servlet-name>JerseyApp</servlet-name>
        <url-pattern>/rest/*</url-pattern>
    </servlet-mapping>
```

**Crear una nueva clase que publique un metodo**

En este ejemplo solo sera un método que regresa 

```
@Path("/curso")
public class CursoRest {
    
    @GET
    @Path("/test")
    public String testRest() {
       
        return "Test servicio Rest";
    }

}
```
