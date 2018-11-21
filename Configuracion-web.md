##     Agregar  el archivo web.xml  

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

##   Editar  el archivo weblogic.xml  

