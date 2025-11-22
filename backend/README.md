# Backend API Documentation

## Quick Start

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file from `.env.example`

3. Start development server:
```bash
npm run dev
```

4. Access API documentation: `http://localhost:5000/api-docs`

## API Endpoints

### Authentication
- `POST /api/v1/auth/register` - Register user
- `POST /api/v1/auth/login` - Login user  
- `GET /api/v1/auth/profile` - Get profile (protected)

### Tasks
- `GET /api/v1/tasks` - List tasks (protected)
- `POST /api/v1/tasks` - Create task (protected)
- `GET /api/v1/tasks/:id` - Get task (protected)
- `PUT /api/v1/tasks/:id` - Update task (protected)
- `DELETE /api/v1/tasks/:id` - Delete task (protected)

## Environment Variables

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/scalable_api
JWT_SECRET=your_jwt_secret_here
JWT_EXPIRE=7d
BCRYPT_ROUNDS=12
```

## Security Features

- JWT Authentication
- Password hashing with bcrypt
- Input validation with Joi
- Rate limiting (100 requests/15min)
- CORS protection
- Helmet security headers

## Database Schema

### User Model
```javascript
{
  name: String (required, max 50 chars),
  email: String (required, unique, valid email),
  password: String (required, min 6 chars, hashed),
  role: String (enum: ['user', 'admin'], default: 'user'),
  timestamps: true
}
```

### Task Model
```javascript
{
  title: String (required, max 100 chars),
  description: String (required, max 500 chars),
  status: String (enum: ['pending', 'in-progress', 'completed']),
  priority: String (enum: ['low', 'medium', 'high']),
  dueDate: Date (required),
  createdBy: ObjectId (ref: User),
  timestamps: true
}
```