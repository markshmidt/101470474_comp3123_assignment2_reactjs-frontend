# COMP3123 Assignment 2 — Employee Management Frontend (React + Material UI)

This is the **React frontend** for the Employee Management System that consumes the Node.js backend API.

Built with:

- **React 18**
- **React Router**
- **Material UI (MUI)**
- **Axios**
- **JWT Auth Storage**
- **Responsive Design**

---

## Features

### Authentication Pages
- Login
- Signup
- Redirect to Employees after login
- JWT stored in localStorage

### Employee UI
- List employees (table)
- Search employees (department, position)
- Add employee
- Edit employee
- View details
- Delete employee
- Toolbar navigation (MUI AppBar)
- Protected routes (redirect when not logged in)

---
## Backend Connection (Axios)

```js
const axiosClient = axios.create({
  baseURL: "http://localhost:5000/api",
});
```
## Automatic JWT injection:

```js
axiosClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

---
## Docker Support

Frontend Dockerfile:
```bash
docker build -t assignment2-frontend .
docker run -p 3000:3000 assignment2-frontend
```

Used in docker-compose:
```bash
frontend:
  build: ./frontend
  depends_on:
    - backend
  ports:
    - "3000:3000"
```
---
## Author

Mariia Shmidt
COMP3123 — Full Stack Development
George Brown College

