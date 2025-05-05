# curl

`curl` (short for **Client URL**) is a command-line tool used to **send and receive data** to/from servers over various protocols, most commonly **HTTP** or **HTTPS**.

### 💡 In Simple Terms:

`curl` lets you test or interact with web APIs or websites **from the terminal**.

---

### 🔧 Common Use Cases:

| Task                         | Example Command                                                                                 |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| 🔍 Get a webpage or API data | `curl https://example.com`                                                                      |
| 📤 Send JSON data to an API  | `curl -X POST -H "Content-Type: application/json" -d '{"name":"Lucy"}' https://api.example.com` |
| 📄 Download a file           | `curl -O https://example.com/file.pdf`                                                          |
| 📬 Send form data            | `curl -d "username=admin&password=1234" https://example.com/login`                              |

---

### 🧪 Example (Real-Life Use):

To test your own local Japanese vocabulary app backend:

```bash
curl http://localhost:5000/api/vocab
```

It will return all vocab entries in your database (like a test client calling your API).

---


### ✅ 1. **Check if curl is installed**

```bash
curl --version
```

If it's not installed:

* **Ubuntu**: `sudo apt install curl`
* **Windows (WSL)**: Should be preinstalled
* **Windows CMD/Powershell**: Also supported natively in recent versions

---

### 🌐 2. **Make a GET Request**

```bash
curl https://jsonplaceholder.typicode.com/posts
```

This fetches data from a fake REST API.

**Tip**: Use `| less` to scroll the result

```bash
curl https://jsonplaceholder.typicode.com/posts | less
```

---

### 🧾 3. **Save Output to a File**

```bash
curl https://example.com -o example.html
```

---

### 💌 4. **Send a POST Request with JSON**

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
-H "Content-Type: application/json" \
-d '{"title":"Hello","body":"World","userId":1}'
```

---

### 🗃 5. **Send Form Data (like login info)**

```bash
curl -X POST -d "username=admin&password=1234" https://example.com/login
```

---

### 🔐 6. **Set Headers (e.g., for authentication)**

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.example.com/data
```

---

### 🔄 7. **Follow Redirects**

```bash
curl -L https://bit.ly/3URL
```

---

### 🧪 8. **Test Your Local API**

```bash
curl http://localhost:5000/api/items
```

To test POST:

```bash
curl -X POST http://localhost:5000/api/items \
-H "Content-Type: application/json" \
-d '{"name":"Potato"}'
```

---

### 🧠 9. **More Useful Options**

* `-I` – Only show HTTP headers:
  `curl -I https://example.com`
* `-u` – Basic auth:
  `curl -u username:password https://example.com`
* `-v` – Verbose/debug:
  `curl -v https://example.com`

---


## 🧾 **Basic `curl` Cheat Sheet**

### 📥 GET request (default)

```bash
curl https://example.com
```

### 📤 POST request (send form data)

```bash
curl -X POST -d "username=lucy&password=1234" https://example.com/login
```

### 📤 POST JSON data

```bash
curl -X POST -H "Content-Type: application/json" \
-d '{"word": "挑む", "meaning": "to challenge"}' \
https://api.example.com/vocab
```

### 🧾 GET with headers

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" https://api.example.com/data
```

### 📎 Upload a file

```bash
curl -F "file=@path/to/file.jpg" https://example.com/upload
```

### 💾 Save output to a file

```bash
curl -o output.html https://example.com
```

### 💡 Follow redirects

```bash
curl -L https://example.com
```

### 🛠 Debug / show full request and response

```bash
curl -v https://example.com
```

### 🧠 See only headers

```bash
curl -I https://example.com
```

---

## 🔐 Auth Examples

### Basic Auth

```bash
curl -u username:password https://example.com
```

---

## 🧪 Test Local Backend (Example)

```bash
curl http://localhost:8000/api/items
```

---


