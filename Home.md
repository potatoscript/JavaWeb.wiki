### home
- Web Browser →　Controller (Servlet) ⇔　Model (DataBase)
- Controller (Servlet) →　View (JSP) →　Web Browser

|||
|---|---|
| ■ [Create Simple Servlet](#Create-Servlet)||

[home](#home)
### Create Servlet
- Create a Simple Servlet Web page that print the adding result into the browser
- index.html
```html
<form action="add">
  Enter 1st Number : <input type="text" name="num1">
  Enter 2st Number : <input type="text" name="num2">
</form>
```
- AddServlet.java
```java
 package com.potatoscript;
 import javax.servlet.http.HttpServlet;
 
 public class AddServlet extends HttpServlet //to turn the class into a servlet you need to extends to HttpServlet
 {
   // HttpServletRequest object allow you to fetch data from the client which was handled by Tomcat
   // HttpServletResponse allow to send the result response to the client 
   public void service( HttpServletRequest req, HttpServletResponse res) throws IOException
   {
      int i = Integer.parseInt(req.getParameter("num1"));
      int j = Integer.parseInt(req.getParameter("num2"));
      int k = i + j;
      System.out.printIn("result is " + k); // print the result in the console
      PrintWritter out = res.getWriter();
      out.printIn("result is " + k);
   }
 }

```
- To let the Tomcat know which class you are going to call after click on the submit <br>
  you need to configure the `web.xml` file under `WebContent->WEB-INF` (deployment descriptor file)
- you need to provide the `fully qualify name` for the class name in the `<servlet-class>`
```xml
<?xml version="1.0" encoding="UTF...">
 <web-app xmlns:xsi = ...>
   <servlet>
      <servlet-name>abc</servlet-name>
      <servlet-class>com.potatoscript.AddServlet</servlet-class>
   </servlet>
   <servlet-mapping>
      <servlet-name>abc</servlet-name>
      <url-pattern>/add</url-pattern>
   </servlet-mapping>
 </web-app>
</?xml>
```
