# EVANGADI FORUM

A full-stack forum application built with React (frontend) and Node.js/Express (backend).

## 🚀 Features

- User authentication (register, login, password reset)
- Ask questions with tags and descriptions
- Answer questions with rich text support
- Edit questions and answers
- Search functionality
- Responsive design with Bootstrap
- MySQL database integration

## 🛠️ Tech Stack

### Frontend
- React 19.1.1
- Vite
- React Router DOM
- Axios
- Bootstrap 5.3.8
- React Bootstrap
- React Icons

### Backend
- Node.js
- Express.js
- MySQL2
- JWT Authentication
- Bcrypt for password hashing
- Nodemailer for email functionality
- CORS enabled

## 📁 Project Structure

```
EVANGADI-FORUM/
├── Client/                 # React frontend
│   ├── src/
│   │   ├── Components/     # Reusable components
│   │   ├── Pages/          # Page components
│   │   └── assets/         # Static assets
│   └── dist/              # Production build
├── Server/                 # Node.js backend
│   ├── controllers/        # Route controllers
│   ├── routes/            # API routes
│   ├── middleware/        # Custom middleware
│   ├── Database/          # Database configuration
│   └── utils/             # Utility functions
└── Files/                 # Additional files
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MySQL database
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/HaileDagne/EVANGADI-FORUM.git
   cd EVANGADI-FORUM
   ```

2. **Backend Setup**
   ```bash
   cd Server
   npm install
   ```

3. **Frontend Setup**
   ```bash
   cd ../Client
   npm install
   ```

4. **Environment Variables**
   
   Create a `.env` file in the Server directory with:
   ```env
   DB_HOST=your_database_host
   DB_USER=your_database_user
   DB_PASSWORD=your_database_password
   DB_NAME=your_database_name
   JWT_SECRET=your_jwt_secret
   EMAIL_USER=your_email
   EMAIL_PASS=your_email_password
   ```

5. **Database Setup**
   - Create a MySQL database
   - Import the database schema (if available)

### Running the Application

1. **Start the Backend Server**
   ```bash
   cd Server
   npm start
   ```
   Server will run on `http://localhost:5000`

2. **Start the Frontend Development Server**
   ```bash
   cd Client
   npm run dev
   ```
   Frontend will run on `http://localhost:5173`

## 📝 API Endpoints

### Authentication
- `POST /api/user/register` - User registration
- `POST /api/user/login` - User login
- `POST /api/user/forgot-password` - Password reset request
- `POST /api/user/reset-password` - Password reset

### Questions
- `GET /api/question` - Get all questions
- `POST /api/question` - Create new question
- `PUT /api/question/:id` - Update question
- `DELETE /api/question/:id` - Delete question

### Answers
- `GET /api/answer/:questionId` - Get answers for a question
- `POST /api/answer` - Create new answer
- `PUT /api/answer/:id` - Update answer
- `DELETE /api/answer/:id` - Delete answer

## 🌐 Deployment

### Frontend Deployment
The frontend can be deployed to:
- GitHub Pages
- Vercel
- Netlify

### Backend Deployment
The backend can be deployed to:
- Railway
- Render
- Heroku
- DigitalOcean

### Current Deployment
- Frontend: `https://evangadi-forum.norisk4you.com`
- Backend API: `https://forumhailed0db.carpnon.com/api`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 👨‍💻 Author

**Haile Dagne**
- GitHub: [@HaileDagne](https://github.com/HaileDagne)

## 🙏 Acknowledgments

- Evangadi Tech for the project inspiration
- All contributors and users of the forum
