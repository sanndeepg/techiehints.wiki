Welcome to the techiehints wiki!

Application Environment.

Spring 4.3  

Java 1.8  

Tomcat 8.5  


urls ending .page, .action will be rendering the pages under /WEB-INF/jsp/

Example:

/techweb/samples/my/home.page
will render -> /WEB-INF/jsp/home.jsp with the help of ViewResolver configuration in /WEB-INF/web-dispatcher.xml.

for more details on Spring MVC: 
https://in.techiehints.com/wps/2017/08/28/how-springmvc-architecture-works/