<h1 align="center">ChatApp Backend</h1>

##  Project Overview
This is the **backend** of the ChatApp project built using **Node.js, Express, MongoDB, and Gemini AI**.  
It provides:
- User authentication (Register & Login)
- Password encryption
- JWT-based authentication
- AI chat streaming API (Gemini)
- Clean MVC folder structure

---

##  Technologies Used
- Node.js
- Express.js
- MongoDB (Atlas / Local)
- Mongoose
- JWT (jsonwebtoken)
- bcryptjs
- dotenv
- cors
- Google Gemini AI API

---

##  Folder Structure
```
backend/
│
├── config/
│   └── db.js
│
├── controller/
│   ├── authController.js
│   └── chatController.js
│
├── models/
│   └── User.js
│
├── routes/
│   ├── authRoutes.js
│   └── chatRoute.js
│
├── .env
├── server.js
├── package.json
```

---

##  Environment Variables (.env)
Create a `.env` file in backend root:

```env
PORT=4000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

---

##  How to Run Backend
```bash
npm install
node server.js
```

Server will start at:
```
http://localhost:4000
```

---

##  API Endpoints

### Register
```
POST /api/auth/register
```

### Login
```
POST /api/auth/login
```

### Chat (Streaming)
```
POST /api/chat
```

---

##  Features
- Secure password hashing
- JWT authentication
- Streaming AI responses
- Clean and scalable structure

---

## 👨‍💻 Author
Built for MERN + AI learning and teaching.
