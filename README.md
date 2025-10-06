# 📝 Full Stack Blog Website

A simple and functional full-stack blog website built using **Node.js**, **Express**, **MongoDB**, and **EJS** templating. It supports full CRUD operations, user authentication with JWT, and an admin dashboard for managing blog posts.

## 🚀 Features

- Admin login with secure JWT-based authentication
- Create, Read, Update, Delete (CRUD) blog posts
- EJS templating for dynamic rendering
- Password hashing using bcrypt
- MongoDB Atlas as the database
- Responsive design

## 🛠️ Tech Stack

- Node.js
- Express.js
- MongoDB & Mongoose
- EJS
- JWT for authentication
- bcrypt for password hashing
- Bootstrap (or your preferred styling framework)

## 📂 Project Structure

```
├── models/
│   ├── post.js
│   └── user.js
├── routes/
│   └── admin.js
├── views/
│   ├── layouts/
│   ├── admin/
│   └── partials/
├── public/
├── .env
├── app.js
└── README.md
```

## 🔒 Environment Variables

Create a `.env` file in the root directory and add:

```env
JWT_SECRET=your_jwt_secret
MONGODB_URI=your_mongodb_connection_string
PORT=10000
```

## 🚀 Getting Started Locally

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Rishu-2005/IBM_Project_Blog_Website.git
   cd IBM_Project_Blog_Website
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Set up your `.env` file** as described above.

4. **Run the application:**

   ```bash
   node app.js
   ```

5. **Visit in browser:**  
   `http://localhost:3000`

---

## 👨‍💻 Author

**Rishabh Gupta**  
GitHub: [@Rishu-2005](https://github.com/Rishu-2005)
