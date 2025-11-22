# Scalable REST API with Authentication & CRUD Operations

A professional, secure, and scalable full-stack application built with Node.js/Express backend and React frontend.

## 🚀 Features

### Backend
- **Authentication**: JWT-based authentication with role-based access control
- **CRUD Operations**: Complete task management system
- **Security**: Password hashing, input validation, rate limiting, CORS
- **API Documentation**: Swagger/OpenAPI documentation
- **Database**: MongoDB with Mongoose ODM
- **Architecture**: Modular, scalable folder structure

### Frontend
- **React SPA**: Single-page application with routing
- **Authentication**: Login/Register with protected routes
- **Task Management**: Full CRUD operations for tasks
- **Responsive**: Clean, professional UI

## 🛠️ Tech Stack

**Backend:**
- Node.js + Express.js
- MongoDB + Mongoose
- JWT Authentication
- Joi Validation
- Swagger Documentation
- Security middleware (Helmet, CORS, Rate Limiting)

**Frontend:**
- React 18
- React Router v6
- Axios for API calls
- Context API for state management

## 📦 Installation & Setup

### Prerequisites
- Node.js (v16+)
- MongoDB (local or cloud)
- Git

### 1. Clone Repository
```bash
git clone <repository-url>
cd scalable-api-project
```

### 2. Backend Setup
```bash
cd backend
npm install
```

Create `.env` file:
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/scalable_api
JWT_SECRET=your_super_secret_jwt_key_here_change_in_production
JWT_EXPIRE=7d
BCRYPT_ROUNDS=12
```

Start backend:
```bash
npm run dev
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
npm start
```

### 4. Database Setup
- Install MongoDB locally or use MongoDB Atlas
- Update `MONGODB_URI` in `.env` file
- Database and collections will be created automatically

## 🔗 API Endpoints

### Authentication
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Login user
- `GET /api/v1/auth/profile` - Get user profile (protected)

### Tasks
- `GET /api/v1/tasks` - Get all tasks (protected)
- `POST /api/v1/tasks` - Create new task (protected)
- `GET /api/v1/tasks/:id` - Get task by ID (protected)
- `PUT /api/v1/tasks/:id` - Update task (protected)
- `DELETE /api/v1/tasks/:id` - Delete task (protected)

## 📚 API Documentation

Access Swagger documentation at: `http://localhost:5000/api-docs`

## 🔐 Authentication

### JWT Token Usage
Include JWT token in Authorization header:
```
Authorization: Bearer <your-jwt-token>
```

### User Roles
- **User**: Can manage their own tasks
- **Admin**: Full access (future enhancement)

## 🧪 Testing

### Backend Testing
```bash
cd backend
npm test
```

### Frontend Testing
```bash
cd frontend
npm test
```

## 🚀 Production Deployment

### Environment Variables
Update production environment variables:
```env
NODE_ENV=production
PORT=5000
MONGODB_URI=<production-mongodb-uri>
JWT_SECRET=<strong-production-secret>
```

### Build Frontend
```bash
cd frontend
npm run build
```

### Docker Deployment (Optional)
```bash
# Build and run with Docker
docker-compose up --build
```

## 📁 Project Structure

```
scalable-api-project/
├── backend/
│   ├── src/
│   │   ├── config/          # Database & app configuration
│   │   ├── controllers/     # Route controllers
│   │   ├── middleware/      # Custom middleware
│   │   ├── models/          # Database models
│   │   ├── routes/          # API routes
│   │   ├── services/        # Business logic
│   │   ├── utils/           # Utility functions
│   │   └── server.js        # Main server file
│   ├── package.json
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API services
│   │   ├── utils/           # Utility functions
│   │   └── App.js           # Main app component
│   ├── public/
│   └── package.json
└── README.md
```

## 🔧 Development

### Code Quality
- ESLint configuration
- Prettier formatting
- Consistent naming conventions
- Comprehensive error handling

### Security Features
- Password hashing with bcrypt
- JWT token authentication
- Input validation with Joi
- Rate limiting
- CORS configuration
- Helmet security headers

## 📈 Scalability Strategy

### Backend Scalability
1. **Microservices**: Split into user service, task service, notification service
2. **Database**: 
   - Read replicas for scaling reads
   - Sharding for horizontal scaling
   - Redis caching for frequently accessed data
3. **Load Balancing**: Nginx or AWS ALB for distributing traffic
4. **Containerization**: Docker + Kubernetes for orchestration
5. **Monitoring**: Logging with Winston, metrics with Prometheus

### Frontend Scalability
1. **Code Splitting**: React lazy loading for route-based splitting
2. **CDN**: Static asset delivery via CloudFront
3. **State Management**: Redux for complex state (when needed)
4. **Performance**: React.memo, useMemo, useCallback optimizations

### Infrastructure
1. **Cloud Deployment**: AWS ECS/EKS or Heroku
2. **Database**: MongoDB Atlas with auto-scaling
3. **Caching**: Redis cluster for session management
4. **Monitoring**: CloudWatch, DataDog, or New Relic
5. **CI/CD**: GitHub Actions or AWS CodePipeline

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📄 License

This project is licensed under the MIT License.

## 👥 Support

For support, email architect@company.com or create an issue in the repository.