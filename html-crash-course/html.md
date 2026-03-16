# HTML Crash Course

[HTML Tutorial for Beginners: HTML Crash Course](https://www.youtube.com/watch?v=qz0aGYrrlhU&list=WL&index=7&t=2s)

## Introduction

The HTML is HyperText Markup Language.

### How the web works?

UniformResourceLocator: Web pages / Images / Videos / Audio / Documents / .etc

The client request and the server responds with the requested resource.

HTTP/HTTPS: HyperText Transfer Protocol / HyperText Transfer Protocol Secure

```bash
GET /index.html HTTP/1.1
Host: www.example.com
Accept-Language: en-US
```

All the message is structured that both client and server understand.

```html
HTTP/1.1 200 OK
Date: 1 Jan 2023
Content-Type: text/html

<!DOCTYPE html>
<html>
...
</html>
```

Document Object Model: The elements inside the HTML document.

<head>  → metadata, styles, scripts
<body>  → visible content