# AI Virtual Assistant

A full-stack voice-enabled AI virtual assistant application that allows users to create and customize their own personal AI assistant with voice recognition and natural language processing capabilities.

## 🌟 Features

- **Voice Recognition**: Continuous voice listening and command recognition using Web Speech API
- **Natural Language Processing**: Powered by Google's Gemini AI for intelligent command interpretation
- **Customizable Assistant**:
  - Choose from pre-designed avatars or upload custom images
  - Name your assistant
  - Personalized greetings and responses
- **Multi-functional Commands**:
  - Google searches
  - YouTube video searches and playback
  - Calculator access
  - Social media quick access (Instagram, Facebook)
  - Weather information
  - Date, time, and calendar queries
  - General knowledge questions
- **User Authentication**: Secure sign-up and sign-in functionality
- **Command History**: Track all your voice commands
- **Text-to-Speech**: Voice responses from your assistant
- **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🛠 Tech Stack

### Frontend

- **React** (v19.1.0) - UI library
- **Vite** (v6.3.5) - Build tool and dev server
- **React Router DOM** (v7.6.0) - Client-side routing
- **Axios** (v1.9.0) - HTTP client
- **Tailwind CSS** (v4.1.6) - Styling framework
- **React Icons** (v5.5.0) - Icon library
- **Web Speech API** - Voice recognition and synthesis

### Backend

- **Node.js** with **Express** (v5.1.0) - Server framework
- **MongoDB** with **Mongoose** (v8.14.2) - Database
- **JWT** (jsonwebtoken v9.0.2) - Authentication
- **bcryptjs** (v3.0.2) - Password hashing
- **Cloudinary** (v2.6.1) - Image storage
- **Multer** (v1.4.5-lts.2) - File upload handling
- **Google Gemini AI** - Natural language processing
- **Moment.js** (v2.30.1) - Date/time formatting
- **CORS** (v2.8.5) - Cross-origin resource sharing
- **Cookie Parser** (v1.4.7) - Cookie handling
- **dotenv** (v16.5.0) - Environment variable management

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (local installation or MongoDB Atlas account)
- **Cloudinary Account** (for image uploads)
- **Google Gemini API Key** (for AI functionality)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <https://github.com/devwithmohit/Voice-Ai-Agent.git>
cd Ai-virtual-assiassant
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` directory:

```env
PORT=8000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
GEMINI_API_URL=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=YOUR_API_KEY
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install
```

Update the `serverUrl` in `frontend/src/context/UserContext.jsx` if needed (default: `http://localhost:8000`)

## 🎯 Usage

### Starting the Application

**Terminal 1 - Backend:**

```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**

```bash
cd frontend
npm run dev
```

The application will be available at `http://localhost:5173`

### Using the Assistant

1. **Sign Up**: Create a new account with your name, email, and password
2. **Customize**:
   - Select an avatar for your assistant or upload a custom image
   - Name your assistant
3. **Interact**:
   - Say your assistant's name followed by a command
   - Examples:
     - "[Assistant Name], search Google for React tutorials"
     - "[Assistant Name], play Shape of You on YouTube"
     - "[Assistant Name], what time is it?"
     - "[Assistant Name], open calculator"
     - "[Assistant Name], what's the weather?"

### Voice Commands

The assistant responds to various command types:

- **Search**: "search Google for...", "find on YouTube..."
- **Actions**: "open calculator", "open Instagram", "show weather"
- **Information**: "what time is it?", "what's the date?", "what day is it?"
- **General**: Ask factual questions for AI-powered responses

## 📁 Project Structure

```
Ai-virtual-assiassant/
├── backend/
│   ├── config/
│   │   ├── cloudinary.js      # Cloudinary configuration
│   │   ├── db.js               # MongoDB connection
│   │   └── token.js            # JWT token generation
│   ├── controllers/
│   │   ├── auth.controllers.js # Authentication logic
│   │   └── user.controllers.js # User and assistant operations
│   ├── middlewares/
│   │   ├── isAuth.js           # Authentication middleware
│   │   └── multer.js           # File upload middleware
│   ├── models/
│   │   └── user.model.js       # User schema
│   ├── routes/
│   │   ├── auth.routes.js      # Auth endpoints
│   │   └── user.routes.js      # User endpoints
│   ├── public/                 # Temporary file storage
│   ├── gemini.js               # Gemini AI integration
│   ├── index.js                # Server entry point
│   └── package.json
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── assets/             # Images and media files
    │   ├── components/
    │   │   └── Card.jsx        # Assistant avatar card
    │   ├── context/
    │   │   └── UserContext.jsx # Global state management
    │   ├── pages/
    │   │   ├── Customize.jsx   # Avatar selection
    │   │   ├── Customize2.jsx  # Assistant naming
    │   │   ├── Home.jsx        # Main interface
    │   │   ├── SignIn.jsx      # Login page
    │   │   └── SignUp.jsx      # Registration page
    │   ├── App.jsx             # Route configuration
    │   ├── main.jsx            # App entry point
    │   └── index.css           # Global styles
    ├── index.html
    ├── vite.config.js
    └── package.json
```

## 🔌 API Documentation

### Authentication Endpoints

#### Sign Up

```http
POST /api/auth/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Sign In

```http
POST /api/auth/signin
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Logout

```http
GET /api/auth/logout
```

### User Endpoints

#### Get Current User

```http
GET /api/user/current
Authorization: Cookie (token)
```

#### Update Assistant

```http
POST /api/user/update
Authorization: Cookie (token)
Content-Type: multipart/form-data

{
  "assistantName": "Shifra",
  "assistantImage": <file> | "imageUrl": "<url>"
}
```

#### Ask Assistant

```http
POST /api/user/asktoassistant
Authorization: Cookie (token)
Content-Type: application/json

{
  "command": "Shifra, what time is it?"
}

Response:
{
  "type": "get-time",
  "userInput": "what time is it?",
  "response": "current time is 03:45 PM"
}
```

## 🔐 Environment Variables

### Backend (.env)

| Variable              | Description                  | Example                                                                                           |
| --------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------- |
| PORT                  | Server port                  | `8000`                                                                                            |
| MONGODB_URL           | MongoDB connection string    | `mongodb://localhost:27017/ai-assistant`                                                          |
| JWT_SECRET            | Secret key for JWT           | `your_secret_key_here`                                                                            |
| CLOUDINARY_CLOUD_NAME | Cloudinary cloud name        | `your_cloud_name`                                                                                 |
| CLOUDINARY_API_KEY    | Cloudinary API key           | `123456789012345`                                                                                 |
| CLOUDINARY_API_SECRET | Cloudinary API secret        | `your_api_secret`                                                                                 |
| GEMINI_API_URL        | Gemini API endpoint with key | `https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=YOUR_KEY` |

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style Guidelines

- Follow ESLint configuration for frontend code
- Use meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused
- Write clean, maintainable code

## 🐛 Known Issues

- Speech recognition requires HTTPS in production (or localhost for development)
- Browser compatibility: Best experience on Chrome/Edge (Web Speech API support)
- Continuous listening may consume more battery on mobile devices

## 📝 License

This project is licensed under the ISC License.

## 👤 Author

**MOHIT SINGH RAWAT**

- Email: msrawat.devops@gmail.com
- GitHub: [@devwithmohit](https://github.com/devwithmohit)

## 🙏 Acknowledgments

- Google Gemini AI for natural language processing
- Cloudinary for image hosting
- MongoDB for database services
- The React and Node.js communities

## 📞 Support

For support, email msrawat.devops@gmail.com or open an issue in the repository.

---

**Note**: This is an educational project. Ensure you comply with all API terms of service and rate limits when deploying to production.
