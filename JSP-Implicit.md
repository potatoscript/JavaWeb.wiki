## 🚦 What are Implicit Objects in JSP?

🎉 **Implicit Objects** are **predefined objects** in JSP pages. You can use them directly in your JSP file **without declaring or creating** them. They are **automatically created by the JSP engine**.

> Think of them like tools in your magic backpack 🧳 that are **always there** whenever you need them on a JSP page!

---

## 📦 List of All JSP Implicit Objects

There are **9 main implicit objects** in JSP:

| 🔢 No. | 🧰 Name       | 📖 Type (Class)                        | 🧠 Purpose |
|-------|---------------|----------------------------------------|-----------|
| 1️⃣   | `request`     | `HttpServletRequest`                  | Get data from the client (like forms) |
| 2️⃣   | `response`    | `HttpServletResponse`                 | Send data back to the client |
| 3️⃣   | `out`         | `JspWriter`                          | Print things on the page |
| 4️⃣   | `session`     | `HttpSession`                        | Store user data between visits |
| 5️⃣   | `application` | `ServletContext`                     | Share data across the whole app |
| 6️⃣   | `config`      | `ServletConfig`                      | Configuration info of JSP |
| 7️⃣   | `pageContext` | `PageContext`                        | Provides access to all scope variables |
| 8️⃣   | `page`        | `Object`                             | Reference to current JSP page |
| 9️⃣   | `exception`   | `Throwable`                          | Used in error pages only |

---

## 🧠 Why are they called *Implicit*?

Because they are **"implicitly" available** – you don’t need to create them like:

```java
HttpServletRequest request = new HttpServletRequest(); ❌ (No need!)
```

Instead, you can **just use them**:

```jsp
<%= request.getParameter("name") %> ✅
```

---

## 🌟 Detailed Explanation of Each Object (With Icons!)

---

### 1️⃣ `request` 🌈

**Used to get info from the client**, like form input, headers, etc.

📦 Type: `HttpServletRequest`

#### Example:
```jsp
Name: <%= request.getParameter("username") %>
```

🧠 Use it when:
- You want to get **form data** submitted by the user
- You want to access **request headers**

#### Common Methods:
| Method | What it does |
|--------|--------------|
| `getParameter("x")` | Gets value of input `x` from form |
| `getMethod()` | Returns "GET" or "POST" |
| `getRequestURI()` | Gets the current page path |

---

### 2️⃣ `response` ✉️

**Used to send information to the client**, like redirecting or setting cookies.

📦 Type: `HttpServletResponse`

#### Example:
```jsp
<% response.sendRedirect("welcome.jsp"); %>
```

🧠 Use it when:
- You want to **redirect** the user
- You want to **set headers or cookies**

---

### 3️⃣ `out` 🖨️

**Used to print content on the web page**

📦 Type: `JspWriter`

#### Example:
```jsp
<% out.println("Hello, world!"); %>
```

🧠 Use it when:
- You want to print **text or HTML**
- You want to debug output

---

### 4️⃣ `session` 🧑‍🤝‍🧑

**Stores user data across multiple pages**

📦 Type: `HttpSession`

#### Example:
```jsp
<% session.setAttribute("name", "Lucy"); %>
Hello <%= session.getAttribute("name") %>
```

🧠 Use it when:
- You want to **remember users**
- You want to store data like login name or ID

---

### 5️⃣ `application` 🏢

**Shares data across the entire website**

📦 Type: `ServletContext`

#### Example:
```jsp
<% application.setAttribute("visits", 100); %>
Visitors: <%= application.getAttribute("visits") %>
```

🧠 Use it when:
- You want to share something across **all users/pages**
- Like a **counter** for visits

---

### 6️⃣ `config` ⚙️

**Gives configuration info about the JSP page**

📦 Type: `ServletConfig`

#### Example:
```jsp
<%= config.getServletName() %>
```

🧠 Use it when:
- You want to know **initial parameters**
- You need **config info** about the servlet

---

### 7️⃣ `pageContext` 📘

**Gives access to everything on the page: request, session, application, etc.**

📦 Type: `PageContext`

#### Example:
```jsp
<%= pageContext.getRequest().getParameter("name") %>
```

🧠 Use it when:
- You want **complete control**
- You want to **change scope**, or forward pages

---

### 8️⃣ `page` 📄

**Refers to the current JSP page object**

📦 Type: `Object` (actually the servlet class for the JSP)

#### Example:
```jsp
<%= page.getClass().getName() %>
```

🧠 Use it when:
- You want **metadata** about current page
- Rarely used

---

### 9️⃣ `exception` ❌

**Used only in error pages to handle exceptions**

📦 Type: `Throwable`

> 💡 Must use in pages with this directive:
```jsp
<%@ page isErrorPage="true" %>
```

#### Example:
```jsp
Oops! Error: <%= exception.getMessage() %>
```

🧠 Use it when:
- You create a **custom error page**
- Want to **show friendly messages**

---

## 💡 Real Example: Form with `request`, `session`, and `out`

### `form.html`
```html
<form action="welcome.jsp" method="post">
  Name: <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

### `welcome.jsp`
```jsp
<% 
  String name = request.getParameter("username");
  session.setAttribute("user", name);
%>
Hello <%= name %>! 👋
<br>
Session stored: <%= session.getAttribute("user") %>
```

---

## 🧁 Quick Summary Table

| Object | Use For | Type |
|--------|---------|------|
| `request` | Get client data | `HttpServletRequest` |
| `response` | Send data to client | `HttpServletResponse` |
| `out` | Print on page | `JspWriter` |
| `session` | Store user data | `HttpSession` |
| `application` | Global data | `ServletContext` |
| `config` | Config info | `ServletConfig` |
| `pageContext` | Page-level tools | `PageContext` |
| `page` | Current page | `Object` |
| `exception` | Error handling | `Throwable` |

---

