## 📘 JSP Directives
**JSP Directives** provide instructions to the JSP container, influencing how the JSP page is processed and compiled into a servlet. They set global configurations for the JSP page and do not produce any output to the client

**General Syntax:**
```jsp
<%@ directiveName attribute="value" %>
```
There are three main types of JSP directives

1. **page**:Defines page-dependent attributes, such as scripting language, error pages, and buffer size
2. **include**:Includes a file during the translation phase
3. **taglib**:Declares a tag library, allowing the use of custom tags

---

## 1. 📄 The `page` Directive
The `page` directive provides information about the page, such as importing classes, defining content types, and error handlin.

**Syntax:*

```jsp
<%@ page attribute="value" %>
``


**Common Attributes:**

- **import** Imports Java classe.
 
```jsp
  <%@ page import="java.util.Date" %>
  ``


- **contentType** Defines the MIME type and character encodin.
 
```jsp
  <%@ page contentType="text/html; charset=UTF-8" %>
  ``


- **errorPage** Specifies the error page to redirect to in case of exception.
 
```jsp
  <%@ page errorPage="error.jsp" %>
  ``


- **isErrorPage** Indicates if the current page is an error pag.
 
```jsp
  <%@ page isErrorPage="true" %>
  ``


- **session** Specifies whether the page participates in HTTP session.
 
```jsp
  <%@ page session="false" %>
  ``


- **buffer** Sets the buffer size for the output strea.
 
```jsp
  <%@ page buffer="16kb" %>
  ``


- **autoFlush** Determines whether the buffer is automatically flushe.
 
```jsp
  <%@ page autoFlush="true" %>
  ``


- **language** Defines the scripting language used in the pag.
 
```jsp
  <%@ page language="java" %>
  ``


- **extends** Specifies a superclass that the generated servlet should exten.
 
```jsp
  <%@ page extends="com.example.MyServlet" %>
  ``


- **info** Provides a description of the JSP pag.
 
```jsp
  <%@ page info="This is a sample JSP page" %>
  ``


- **isThreadSafe** Indicates whether the JSP page is thread-saf.
 
```jsp
  <%@ page isThreadSafe="false" %>
  ``


- **errorPage** and **isErrorPage** Used together to handle exception.
For a comprehensive list of attributes and their usage, refer to the [JSP Directives – Page, Include and TagLib](https://beginnersbook.com/2013/05/jsp-tutorial-directives/) tutoria.

---

## 2. 📎 The `include` Directiv

The `include` directive allows you to include a static resource (like HTML or JSP fragments) during the translation phase. This is useful for reusing common code, such as headers or footes.

**Syntax:*

```jsp
<%@ include file="relativeURL" %>
``


**Example:*

```jsp
<%@ include file="header.jsp" %>
``


The content of `header.jsp` will be included in the current JSP file at translation tie.

**Note:* This is different from the `<jsp:include>` action, which includes content at request tie.

For more details, see the [JSP Directives Overview](https://www.tutorialspoint.com/jsp/jsp_directives.ht).

---

## 3. 🏷️ The `taglib` Directie

The `taglib` directive declares a tag library, enabling the use of custom tags in your JSP pages. This is essential for using JSTL (JavaServer Pages Standard Tag Library) or any custom tag librares.

**Syntax**

```jsp
<%@ taglib uri="URI" prefix="prefix" %>
``


**Example**

```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
``


This allows you to use JSTL core tags with the prefix `c`, such as `<c:forEach>`, `<c:if>`, tc.

For a practical implementation, refer to the [JSP Directive | Page | Include | Taglib](https://www.youtube.com/watch?v=LlVcQhKGVbU) video tutoral.

---

## 📝 Summry

| Directive | Purpose | Example |
|-----------|---------|---------|
| `page`    | Sets page-level attributes | `<%@ page import="java.util.Date" %>` |
| `include` | Includes a file during translation | `<%@ include file="header.jsp" %>` |
| `taglib`  | Declares a tag library | `<%@ taglib 