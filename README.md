# 📝 MERN Task Manager

A full-stack task management application built with the MERN stack (MongoDB, Express.js, React, Node.js) and deployed on Microsoft Azure.

![MERN Stack](https://img.shields.io/badge/Stack-MERN-green)
![Node.js](https://img.shields.io/badge/Node.js-18+-brightgreen)
![React](https://img.shields.io/badge/React-18+-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green)
![Azure](https://img.shields.io/badge/Deployed-Azure-0078D4)

## 🌟 Features

- ✅ Create, Read, Update, and Delete tasks
- ✅ Set task priority (Low, Medium, High)
- ✅ Track task status (Pending, In Progress, Completed)
- ✅ Set due dates for tasks
- ✅ Filter tasks by status
- ✅ Responsive design for mobile and desktop
- ✅ Real-time task statistics
- ✅ Modern and intuitive UI

## 🛠️ Tech Stack

### Frontend
- **React** - UI library
- **Axios** - HTTP client
- **CSS3** - Styling

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB

### Deployment
- **MongoDB Atlas** - Cloud database
- **Microsoft Azure** - Cloud hosting platform

## 📁 Project Structure

```
mern-task-manager/
├── backend/
│   ├── controllers/
│   │   └── taskController.js
│   ├── models/
│   │   └── Task.js
│   ├── routes/
│   │   └── taskRoutes.js
│   ├── .env
│   ├── .gitignore
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── TaskForm.js
│   │   │   ├── TaskForm.css
│   │   │   ├── TaskItem.js
│   │   │   └── TaskItem.css
│   │   ├── services/
│   │   │   └── taskService.js
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   ├── .env
│   ├── package.json
│   └── .gitignore
├── .gitignore
├── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v14 or higher)
- [npm](https://www.npmjs.com/) (comes with Node.js)
- [Git](https://git-scm.com/)
- [MongoDB Atlas Account](https://www.mongodb.com/cloud/atlas/register) (free tier)

### Installation

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd mern-task-manager
```

2. **Install backend dependencies**
```bash
cd backend
npm install
```

3. **Install frontend dependencies**
```bash
cd ../frontend
npm install
```

### Configuration

#### Backend Setup

1. Create a `.env` file in the `backend` folder:
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/taskmanager?retryWrites=true&w=majority
PORT=5000
NODE_ENV=development
```

2. Replace the `MONGODB_URI` with your MongoDB Atlas connection string

#### Frontend Setup

1. Create a `.env` file in the `frontend` folder:
```env
REACT_APP_API_URL=http://localhost:5000/api/tasks
```

### Running the Application

#### Development Mode

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```
Backend will run on `http://localhost:5000`

**Terminal 2 - Frontend:**
```bash
cd frontend
npm start
```
Frontend will run on `http://localhost:3000`

#### Production Build

```bash
# Build frontend
cd frontend
npm run build

# Start backend (which serves the frontend)
cd ../backend
npm start
```

## 📡 API Endpoints

### Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get single task |
| POST | `/api/tasks` | Create new task |
| PUT | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |

### Request/Response Examples

**Create Task (POST /api/tasks)**
```json
{
  "title": "Complete project",
  "description": "Finish the MERN stack project",
  "priority": "high",
  "status": "in-progress",
  "dueDate": "2025-12-31"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "_id": "67890abcdef",
    "title": "Complete project",
    "description": "Finish the MERN stack project",
    "priority": "high",
    "status": "in-progress",
    "dueDate": "2025-12-31T00:00:00.000Z",
    "createdAt": "2025-11-11T10:30:00.000Z",
    "updatedAt": "2025-11-11T10:30:00.000Z"
  }
}
```

## ☁️ Deployment to Azure

### Prerequisites
- Azure account (free tier available)
- MongoDB Atlas cluster set up

### Deployment Steps

1. **Build the React frontend**
```bash
cd frontend
npm run build
```

2. **Create Azure Web App**
   - Go to [Azure Portal](https://portal.azure.com)
   - Create a new Web App
   - Choose Node.js 18 LTS runtime
   - Select Linux OS

3. **Configure Deployment**
   - Go to Deployment Center
   - Select Local Git
   - Get deployment credentials

4. **Set Environment Variables in Azure**
   - Go to Configuration > Application Settings
   - Add:
     - `MONGODB_URI`: Your MongoDB Atlas connection string
     - `NODE_ENV`: production
     - `PORT`: 8080

5. **Deploy Code**
```bash
git remote add azure <your-azure-git-url>
git push azure main
```

6. **Configure Startup Command**
   - Go to Configuration > General Settings
   - Set Startup Command: `npm start`
   - Save and restart

Your app will be live at: `https://your-app-name.azurewebsites.net`

## 🧪 Testing

### Test Backend API

```bash
# Get all tasks
curl http://localhost:5000/api/tasks

# Create a task
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Task","priority":"high"}'
```

### Test in Browser

1. Open `http://localhost:3000`
2. Create a new task
3. Edit the task
4. Change status
5. Delete the task

## 🐛 Troubleshooting

### Backend Issues

**MongoDB Connection Error**
- Verify MongoDB Atlas connection string
- Check IP whitelist (allow 0.0.0.0/0 for testing)
- Ensure database user has correct permissions

**Port Already in Use**
```bash
# Find process using port 5000
netstat -ano | findstr :5000

# Kill the process
taskkill /PID <process-id> /F
```

### Frontend Issues

**API Connection Error**
- Ensure backend is running on port 5000
- Check CORS configuration
- Verify API_URL in .env file

**Build Errors**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Azure Deployment Issues

**App Not Starting**
- Check logs in Azure Portal > Log Stream
- Verify environment variables are set
- Ensure startup command is correct

**MongoDB Connection on Azure**
- Whitelist Azure IP addresses in MongoDB Atlas
- Use 0.0.0.0/0 for testing (not recommended for production)

## 📚 Learning Resources

- [MongoDB Documentation](https://docs.mongodb.com/)
- [Express.js Guide](https://expressjs.com/en/guide/routing.html)
- [React Documentation](https://react.dev/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Azure App Service Documentation](https://learn.microsoft.com/en-us/azure/app-service/)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/muoki-anna)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/muoki-anna)

## 🙏 Acknowledgments

- MongoDB Atlas for free database hosting
- Microsoft Azure for cloud deployment
- Create React App for frontend boilerplate
- The MERN stack community

## 📧 Contact

For questions or support, please leave a comment here in github


---

**Built with ❤️ using the MERN Stack**
