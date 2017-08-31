Welcome to the techiehints wiki!

Application Environment.

Spring 4.3  
Java 1.8  
Tomcat 8.5  


urls ending .page, .action will be rendering the pages under /WEB-INF/jsp/

Configuration in web.xml

 >  ` <servlet>`  
>         `<servlet-name>Dispatcher</servlet-name>`  
>         `<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>`  
>         `<init-param>`  
>             `<param-name>contextConfigLocation</param-name>`  
>             `<param-value>/WEB-INF/web-dispatcher.xml</param-value>`  
>         `</init-param>`  
>         `<load-on-startup>1</load-on-startup>`  
>     `</servlet>`  
>      
>     `<servlet-mapping>`  
>         `<servlet-name>Dispatcher</servlet-name>`  
>         `<url-pattern>*.page</url-pattern>`  
>     `</servlet-mapping>`   

>     `<servlet-mapping>`   
>         `<servlet-name>Dispatcher</servlet-name>`   
>         `<url-pattern>*.action</url-pattern>`   
>     `</servlet-mapping>`   

Example:

/techweb/samples/my/home.page
will render -> /WEB-INF/jsp/home.jsp with the help of ViewResolver configuration in /WEB-INF/web-dispatcher.xml.

for more details on Spring MVC: 
https://in.techiehints.com/wps/2017/08/28/how-springmvc-architecture-works/