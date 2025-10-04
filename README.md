
* ✅ Create Book (POST)
* ✅ Get All Books (GET)
* ✅ Get Book by ID (GET)
* ✅ Update Book (PUT / PATCH)
* ✅ Delete Book (DELETE)
* ✅ Search Books (GET with query param)

---

# 📬 Testing Your API with Postman

---

## 🔧 Prerequisites

* ✅ Server is running on: `http://localhost:3000`
* ✅ All routes are under `/books`
* ✅ You're using JSON format for requests/responses

---

## 🧪 1. **Create a Book (POST)**

### 🔗 `POST /books`

In Postman:

* Method: `POST`
* URL: `http://localhost:3000/books`
* Headers:

  * `Content-Type: application/json`
* Body (raw, JSON):

```json
{
  "title": "Deep Work",
  "author": "Cal Newport"
}
```

🟢 **Expected Response:**

```json
{
  "id": 3,
  "title": "Deep Work",
  "author": "Cal Newport"
}
```

---

## 🔍 2. **Get All Books (GET)**

### 🔗 `GET /books`

* Method: `GET`
* URL: `http://localhost:3000/books`

🟢 Response: An array of all books

---

## 🔍 3. **Get Book by ID (GET)**

### 🔗 `GET /books/:id`

Example:

```
GET http://localhost:3000/books/2
```

🟢 Success:

```json
{
  "id": 2,
  "title": "Clean Code",
  "author": "Robert C. Martin"
}
```

🔴 If ID doesn't exist:

```json
{
  "error": "Book not found"
}
```

---

## ✏️ 4. **Update Book (PUT)**

### 🔗 `PUT /books/:id`

* URL: `http://localhost:3000/books/2`
* Method: `PUT`
* Body:

```json
{
  "title": "Clean Code (Updated)",
  "author": "Uncle Bob"
}
```

🟢 Response:

```json
{
  "id": 2,
  "title": "Clean Code (Updated)",
  "author": "Uncle Bob"
}
```

---

## 🔧 5. **Partial Update (PATCH)**

### 🔗 `PATCH /books/:id`

* URL: `http://localhost:3000/books/3`
* Method: `PATCH`
* Body:

```json
{
  "title": "Atomic Habits - Updated"
}
```

🟢 Response:

```json
{
  "id": 3,
  "title": "Atomic Habits - Updated",
  "author": "James Clear"
}
```

---

## 🗑️ 6. **Delete Book (DELETE)**

### 🔗 `DELETE /books/:id`

* Method: `DELETE`
* URL: `http://localhost:3000/books/3`

🟢 Response:

* Status: `204 No Content`
* No body

---

## 🔎 7. **Search Books (GET with query param)**

### 🔗 `GET /books/search/query?q=deep`

* URL: `http://localhost:3000/books/search/query?q=deep`

🟢 Response:

```json
[
  {
    "id": 5,
    "title": "Deep Work",
    "author": "Cal Newport"
  }
]
```

🔴 If nothing matches:

```json
[]
```

---

## 🛠️ Postman Collection (Optional)

If you want, I can help you generate a **Postman Collection JSON** you can import directly into Postman. Let me know and I’ll send it.

---

## 🔁 Bonus Tips

### 📌 Setting Default Headers

In Postman, you can:

* Go to the **"Headers"** tab
* Set `Content-Type: application/json` as default

### 🧪 Use Postman Environments (Optional)

You can set:

| Variable       | Value                   |
| -------------- | ----------------------- |
| `{{base_url}}` | `http://localhost:3000` |

Then use `{{base_url}}/books` in all requests.

---

Would you like me to generate and share the **Postman Collection export** now so you can import and test all these endpoints easily?
