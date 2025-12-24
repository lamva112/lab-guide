# Bài 10: Dự án thực tế - Xây dựng ứng dụng full-stack

## 📖 Mục tiêu bài học

- Xây dựng ứng dụng full-stack với Docker
- Kết hợp tất cả kiến thức đã học
- Tạo production-ready setup
- Deploy và test ứng dụng

## 🎯 Dự án: Todo App với Node.js + React + MySQL

Chúng ta sẽ xây dựng một ứng dụng Todo full-stack với:
- **Backend**: Node.js + Express
- **Frontend**: React
- **Database**: MySQL
- **Cache**: Redis (optional)

## 🔧 Lab 1: Setup Project Structure

### Tạo cấu trúc thư mục

```bash
mkdir todo-app && cd todo-app
mkdir -p backend frontend database
```

Cấu trúc project:
```
todo-app/
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   └── .dockerignore
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── public/
│   ├── src/
│   └── .dockerignore
├── database/
│   └── init.sql
└── docker-compose.yml
```

## 🧪 Lab 2: Backend Setup

### Tạo Backend

`backend/package.json`:
```json
{
  "name": "todo-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mysql2": "^3.6.0",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

`backend/server.js`:
```javascript
const express = require('express');
const mysql = require('mysql2/promise');
const cors = require('cors');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3001;

// Middleware
app.use(cors());
app.use(express.json());

// Database connection
let pool;
async function initDB() {
  pool = mysql.createPool({
    host: process.env.DB_HOST || 'db',
    user: process.env.DB_USER || 'root',
    password: process.env.DB_PASSWORD || 'rootpassword',
    database: process.env.DB_NAME || 'todoapp',
    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
  });

  // Test connection
  try {
    const connection = await pool.getConnection();
    console.log('Database connected!');
    connection.release();
  } catch (error) {
    console.error('Database connection failed:', error);
    process.exit(1);
  }
}

// Routes
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Get all todos
app.get('/api/todos', async (req, res) => {
  try {
    const [todos] = await pool.execute('SELECT * FROM todos ORDER BY created_at DESC');
    res.json(todos);
  } catch (error) {
    console.error('Error fetching todos:', error);
    res.status(500).json({ error: 'Failed to fetch todos' });
  }
});

// Create todo
app.post('/api/todos', async (req, res) => {
  try {
    const { title, description } = req.body;
    if (!title) {
      return res.status(400).json({ error: 'Title is required' });
    }

    const [result] = await pool.execute(
      'INSERT INTO todos (title, description, completed) VALUES (?, ?, ?)',
      [title, description || '', false]
    );

    const [todo] = await pool.execute('SELECT * FROM todos WHERE id = ?', [result.insertId]);
    res.status(201).json(todo[0]);
  } catch (error) {
    console.error('Error creating todo:', error);
    res.status(500).json({ error: 'Failed to create todo' });
  }
});

// Update todo
app.put('/api/todos/:id', async (req, res) => {
  try {
    const { id } = req.params;
    const { title, description, completed } = req.body;

    await pool.execute(
      'UPDATE todos SET title = ?, description = ?, completed = ? WHERE id = ?',
      [title, description, completed, id]
    );

    const [todo] = await pool.execute('SELECT * FROM todos WHERE id = ?', [id]);
    res.json(todo[0]);
  } catch (error) {
    console.error('Error updating todo:', error);
    res.status(500).json({ error: 'Failed to update todo' });
  }
});

// Delete todo
app.delete('/api/todos/:id', async (req, res) => {
  try {
    const { id } = req.params;
    await pool.execute('DELETE FROM todos WHERE id = ?', [id]);
    res.json({ message: 'Todo deleted successfully' });
  } catch (error) {
    console.error('Error deleting todo:', error);
    res.status(500).json({ error: 'Failed to delete todo' });
  }
});

// Start server
async function start() {
  await initDB();
  app.listen(PORT, '0.0.0.0', () => {
    console.log(`Server running on port ${PORT}`);
  });
}

start();
```

`backend/Dockerfile`:
```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose port
EXPOSE 3001

# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3001/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

# Run application
CMD ["npm", "start"]
```

`backend/.dockerignore`:
```
node_modules
npm-debug.log
.git
.gitignore
.env
.DS_Store
*.md
```

## 🧪 Lab 3: Frontend Setup

### Tạo React App

`frontend/package.json`:
```json
{
  "name": "todo-frontend",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "axios": "^1.5.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "devDependencies": {
    "react-scripts": "5.0.1"
  }
}
```

`frontend/src/App.js`:
```javascript
import React, { useState, useEffect } from 'react';
import axios from 'axios';
import './App.css';

const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:3001';

function App() {
  const [todos, setTodos] = useState([]);
  const [title, setTitle] = useState('');
  const [description, setDescription] = useState('');
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    fetchTodos();
  }, []);

  const fetchTodos = async () => {
    try {
      const response = await axios.get(`${API_URL}/api/todos`);
      setTodos(response.data);
    } catch (error) {
      console.error('Error fetching todos:', error);
    }
  };

  const createTodo = async (e) => {
    e.preventDefault();
    if (!title.trim()) return;

    setLoading(true);
    try {
      await axios.post(`${API_URL}/api/todos`, {
        title,
        description
      });
      setTitle('');
      setDescription('');
      fetchTodos();
    } catch (error) {
      console.error('Error creating todo:', error);
    } finally {
      setLoading(false);
    }
  };

  const toggleTodo = async (id, completed) => {
    try {
      const todo = todos.find(t => t.id === id);
      await axios.put(`${API_URL}/api/todos/${id}`, {
        ...todo,
        completed: !completed
      });
      fetchTodos();
    } catch (error) {
      console.error('Error updating todo:', error);
    }
  };

  const deleteTodo = async (id) => {
    try {
      await axios.delete(`${API_URL}/api/todos/${id}`);
      fetchTodos();
    } catch (error) {
      console.error('Error deleting todo:', error);
    }
  };

  return (
    <div className="App">
      <header className="App-header">
        <h1>Todo App - Docker Edition</h1>
      </header>
      <main>
        <form onSubmit={createTodo} className="todo-form">
          <input
            type="text"
            placeholder="Todo title..."
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            required
          />
          <textarea
            placeholder="Description (optional)"
            value={description}
            onChange={(e) => setDescription(e.target.value)}
          />
          <button type="submit" disabled={loading}>
            {loading ? 'Adding...' : 'Add Todo'}
          </button>
        </form>

        <div className="todos-list">
          {todos.length === 0 ? (
            <p>No todos yet. Add one above!</p>
          ) : (
            todos.map(todo => (
              <div key={todo.id} className={`todo-item ${todo.completed ? 'completed' : ''}`}>
                <div className="todo-content">
                  <h3>{todo.title}</h3>
                  {todo.description && <p>{todo.description}</p>}
                  <small>{new Date(todo.created_at).toLocaleString()}</small>
                </div>
                <div className="todo-actions">
                  <button
                    onClick={() => toggleTodo(todo.id, todo.completed)}
                    className={todo.completed ? 'btn-complete' : 'btn-incomplete'}
                  >
                    {todo.completed ? '✓ Done' : 'Mark Done'}
                  </button>
                  <button
                    onClick={() => deleteTodo(todo.id)}
                    className="btn-delete"
                  >
                    Delete
                  </button>
                </div>
              </div>
            ))
          )}
        </div>
      </main>
    </div>
  );
}

export default App;
```

`frontend/src/App.css`:
```css
.App {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.App-header {
  text-align: center;
  margin-bottom: 30px;
}

.todo-form {
  background: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 30px;
}

.todo-form input,
.todo-form textarea {
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

.todo-form button {
  background: #4CAF50;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.todo-form button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.todos-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.todo-item {
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.todo-item.completed {
  opacity: 0.7;
}

.todo-item.completed h3 {
  text-decoration: line-through;
}

.todo-content h3 {
  margin: 0 0 10px 0;
}

.todo-content p {
  margin: 5px 0;
  color: #666;
}

.todo-content small {
  color: #999;
}

.todo-actions {
  display: flex;
  gap: 10px;
}

.todo-actions button {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn-complete {
  background: #4CAF50;
  color: white;
}

.btn-incomplete {
  background: #2196F3;
  color: white;
}

.btn-delete {
  background: #f44336;
  color: white;
}
```

`frontend/public/index.html`:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Todo App - Docker</title>
</head>
<body>
  <div id="root"></div>
</body>
</html>
```

`frontend/Dockerfile`:
```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

`frontend/nginx.conf`:
```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://backend:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

`frontend/.dockerignore`:
```
node_modules
build
.git
.gitignore
.DS_Store
*.md
```

## 🧪 Lab 4: Database Setup

`database/init.sql`:
```sql
CREATE DATABASE IF NOT EXISTS todoapp;
USE todoapp;

CREATE TABLE IF NOT EXISTS todos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    completed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Insert sample data
INSERT INTO todos (title, description, completed) VALUES
('Learn Docker', 'Complete Docker tutorial', false),
('Build Todo App', 'Create full-stack application', false);
```

## 🧪 Lab 5: Docker Compose Setup

`docker-compose.yml`:
```yaml
version: '3.8'

services:
  # Database
  db:
    image: mysql:8.0
    container_name: todo-db
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: todoapp
      MYSQL_USER: todouser
      MYSQL_PASSWORD: todopassword
    volumes:
      - db-data:/var/lib/mysql
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    ports:
      - "3306:3306"
    networks:
      - todo-network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-prootpassword"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # Backend
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: todo-backend
    environment:
      PORT: 3001
      DB_HOST: db
      DB_USER: todouser
      DB_PASSWORD: todopassword
      DB_NAME: todoapp
    ports:
      - "3001:3001"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - todo-network
    healthcheck:
      test: ["CMD", "node", "-e", "require('http').get('http://localhost:3001/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"]
      interval: 30s
      timeout: 3s
      retries: 3
    restart: unless-stopped

  # Frontend
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: todo-frontend
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - todo-network
    restart: unless-stopped

volumes:
  db-data:
    driver: local

networks:
  todo-network:
    driver: bridge
```

## 🧪 Lab 6: Build và Run

### Build và start

```bash
# Build và start tất cả services
docker compose up --build

# Hoặc chạy ở background
docker compose up -d --build

# Xem logs
docker compose logs -f

# Xem logs của service cụ thể
docker compose logs -f backend
```

### Kiểm tra services

```bash
# Xem status
docker compose ps

# Test backend
curl http://localhost:3001/health
curl http://localhost:3001/api/todos

# Mở browser
open http://localhost
```

### Stop và cleanup

```bash
# Stop services
docker compose stop

# Stop và xóa containers
docker compose down

# Stop, xóa containers và volumes
docker compose down -v
```

## 🧪 Lab 7: Production Setup

### Environment variables

Tạo `.env`:
```
DB_PASSWORD=your_secure_password
DB_USER=todouser
DB_NAME=todoapp
```

Update `docker-compose.yml`:
```yaml
services:
  db:
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
```

### Production Dockerfile optimizations

Update `backend/Dockerfile`:
```dockerfile
FROM node:18-alpine

WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

COPY . .

USER nodejs

EXPOSE 3001

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3001/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})"

CMD ["npm", "start"]
```

## 📝 Bài tập thực hành

1. **Hoàn thiện ứng dụng**:
   - Thêm validation
   - Thêm error handling
   - Improve UI/UX

2. **Thêm Redis cache**:
   ```yaml
   redis:
     image: redis:7-alpine
     networks:
       - todo-network
   ```

3. **Thêm monitoring**:
   - Setup healthchecks cho tất cả services
   - Add logging configuration
   - Monitor resource usage

4. **Deploy**:
   - Push images lên Docker Hub
   - Setup CI/CD
   - Deploy lên cloud (AWS, GCP, Azure)

## ✅ Checklist hoàn thành dự án

- [ ] Backend API hoạt động
- [ ] Frontend kết nối với backend
- [ ] Database persistent
- [ ] Healthchecks cho tất cả services
- [ ] Environment variables setup
- [ ] Security best practices
- [ ] Logging và monitoring
- [ ] Documentation

## 🎯 Tóm tắt

Trong bài này, bạn đã:
- ✅ Xây dựng ứng dụng full-stack với Docker
- ✅ Sử dụng Docker Compose cho multi-container
- ✅ Setup database với persistent storage
- ✅ Tạo production-ready setup
- ✅ Áp dụng tất cả best practices đã học

## 🎉 Chúc mừng!

Bạn đã hoàn thành khóa học Docker! Bây giờ bạn có thể:
- ✅ Sử dụng Docker trong development
- ✅ Containerize applications
- ✅ Deploy với Docker Compose
- ✅ Áp dụng best practices
- ✅ Xây dựng production-ready applications

## 📚 Tiếp tục học

- Docker Swarm (orchestration)
- Kubernetes (container orchestration)
- CI/CD với Docker
- Cloud deployment (AWS ECS, GKE, AKS)
- Docker security advanced topics

---

**Happy Dockerizing! 🐳**

