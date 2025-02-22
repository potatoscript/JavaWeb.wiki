# 🚀 Java Web Development - JSP & Servlet Complete Guide

A **comprehensive** list of Java Web development tutorials, covering **Servlets, JSP, JDBC, session management, security, deployment, and more**.

## 📌 1. Introduction to Java Web Development
| Title | Description |
| ------ | ----------- |
| [What is Java Web Development?](https://github.com/potatoscript/JavaWeb/wiki/Introduction) | Overview of Java Web applications, architecture, and key technologies. |
| [Java Web Application Setup](https://github.com/potatoscript/JavaWeb/wiki/Setup) | Setting up a Java Web project using Eclipse, IntelliJ, Tomcat, and Maven. |
| [Understanding HTTP & Web Architecture](https://github.com/potatoscript/JavaWeb/wiki/HTTP-Web) | Basics of HTTP, request-response model, and how web applications work. |

## 📌 2. Java Servlets
| Title | Description |
| ------ | ----------- |
| [Servlet Basics](https://github.com/potatoscript/JavaWeb/wiki/Servlet) | Introduction to Servlets and handling HTTP requests and responses. |
| [Servlet Lifecycle](https://github.com/potatoscript/JavaWeb/wiki/Servlet-Lifecycle) | Understanding init(), service(), and destroy() methods. |
| [Handling GET & POST Requests](https://github.com/potatoscript/JavaWeb/wiki/GET-POST) | Processing form data with doGet() and doPost() methods. |
| [Servlet Config & Context](https://github.com/potatoscript/JavaWeb/wiki/Servlet-Config) | Using `ServletConfig` and `ServletContext` to manage application settings. |
| [RequestDispatcher & Forwarding](https://github.com/potatoscript/JavaWeb/wiki/RequestDispatcher) | Forwarding requests and including resources in Servlets. |

## 📌 3. JavaServer Pages (JSP)
| Title | Description |
| ------ | ----------- |
| [Introduction to JSP](https://github.com/potatoscript/JavaWeb/wiki/JSP) | Basics of JavaServer Pages (JSP) and dynamic web content. |
| [JSP Directives & Scripting Elements](https://github.com/potatoscript/JavaWeb/wiki/JSP-Directives) | Understanding directives (`<%@ page %>`), scriptlets, expressions, and declarations. |
| [JSP Implicit Objects](https://github.com/potatoscript/JavaWeb/wiki/JSP-Implicit) | Using implicit objects like `request`, `response`, `session`, and `application`. |
| [JSP & JavaBeans](https://github.com/potatoscript/JavaWeb/wiki/JSP-JavaBeans) | Separating business logic from JSP using JavaBeans. |

## 📌 4. JDBC & Database Connectivity
| Title | Description |
| ------ | ----------- |
| [JDBC Basics](https://github.com/potatoscript/system-java#JDBC-fetch-data-from-Database) | Connecting Java Web applications to databases with JDBC. |
| [CRUD Operations with JDBC](https://github.com/potatoscript/JavaWeb/wiki/JDBC-CRUD) | Performing Create, Read, Update, and Delete operations in MySQL/PostgreSQL. |
| [Using Connection Pooling](https://github.com/potatoscript/JavaWeb/wiki/JDBC-Pooling) | Improving database performance with connection pooling. |

## 📌 5. Session Management & Cookies
| Title | Description |
| ------ | ----------- |
| [Understanding Session Management](https://github.com/potatoscript/JavaWeb/wiki/Session) | How sessions work in Java Web applications. |
| [Using HTTP Sessions](https://github.com/potatoscript/JavaWeb/wiki/HTTP-Session) | Creating and managing user sessions in Servlets and JSP. |
| [Handling Cookies in Java Web](https://github.com/potatoscript/JavaWeb/wiki/Cookies) | Storing user data with cookies in Servlets and JSP. |

## 📌 6. Filters, Listeners, and Event Handling
| Title | Description |
| ------ | ----------- |
| [Servlet Filters](https://github.com/potatoscript/JavaWeb/wiki/Filters) | Using filters to modify requests and responses. |
| [Event Listeners in Java Web](https://github.com/potatoscript/JavaWeb/wiki/Listeners) | Handling application-wide events with ServletContextListener. |

## 📌 7. Error Handling & Logging
| Title | Description |
| ------ | ----------- |
| [Custom Error Pages](https://github.com/potatoscript/JavaWeb/wiki/ErrorPages) | Creating custom error pages for handling exceptions. |
| [Logging with Log4j](https://github.com/potatoscript/JavaWeb/wiki/Logging) | Implementing logging in Java Web applications using Log4j. |

## 📌 8. Security in Java Web Applications
| Title | Description |
| ------ | ----------- |
| [Introduction to Web Security](https://github.com/potatoscript/JavaWeb/wiki/Security) | Best practices for securing Java Web applications. |
| [User Authentication](https://github.com/potatoscript/JavaWeb/wiki/Authentication) | Implementing login and user authentication using Servlets and JSP. |
| [Authorization & Role-Based Access](https://github.com/potatoscript/JavaWeb/wiki/Authorization) | Managing user roles and access control. |
| [Preventing SQL Injection & XSS](https://github.com/potatoscript/JavaWeb/wiki/Security-Vulnerabilities) | Securing applications against common vulnerabilities. |

## 📌 9. RESTful Web Services (Bonus)
| Title | Description |
| ------ | ----------- |
| [Creating REST APIs with Servlets](https://github.com/potatoscript/JavaWeb/wiki/REST-Servlet) | Building RESTful APIs using Servlets and JSON. |
| [Consuming REST APIs](https://github.com/potatoscript/JavaWeb/wiki/REST-Client) | Making HTTP requests from Java applications. |

## 📌 10. Deployment & Performance Optimization
| Title | Description |
| ------ | ----------- |
| [WAR File Deployment](https://github.com/potatoscript/JavaWeb/wiki/Deployment) | Packaging and deploying Java Web applications as WAR files. |
| [Deploying on Tomcat](https://github.com/potatoscript/JavaWeb/wiki/Tomcat-Deployment) | Running Java Web applications on Apache Tomcat. |
| [Performance Optimization](https://github.com/potatoscript/JavaWeb/wiki/Optimization) | Caching, compression, and improving response times. |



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
