# 🎪 Eventra ESRS — PHP Backend

> A comprehensive PHP backend for the **Eventra Event and Venue Management System**, featuring JWT authentication, role-based access, and a full booking & event planning workflow.

---

## ✨ Features

### 🔐 User Authentication & Authorization
- JWT-based authentication
- Role-based access control
- Password reset functionality
- Email verification (framework ready)

### 🏛️ Venue Management
- Full CRUD operations for venues
- Venue availability checking
- Search and filter functionality
- Image management

### 📅 Booking System
- Create venue bookings
- Booking approval workflow
- Status tracking — `pending` · `approved` · `rejected`
- Facility requests

### 🗂️ Event Planning
- Event plan creation
- Multi-stage approval process
- Document management
- Approval tracking

### 🤝 Service Provider Management
- Service request handling
- Provider-specific dashboards
- Request approval workflow

### 🛠️ Admin Tools
- User management
- System logs
- Analytics and reports
- Activity tracking

---

## 🗃️ Database Schema

MySQL database with the following core tables:

| Table | Description |
|---|---|
| `users` | User accounts and profiles |
| `venues` | Venue information |
| `bookings` | Venue booking requests |
| `event_plans` | Event planning proposals |
| `service_requests` | Service provider requests |
| `notifications` | User notifications |
| `activity_logs` | System activity tracking |

---

## 🔌 API Endpoints

### 🔐 Authentication
| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/login` | User login |
| `POST` | `/api/auth/register` | User registration |
| `POST` | `/api/auth/password-reset` | Request password reset |
| `POST` | `/api/auth/reset-password` | Complete password reset |

### 🏛️ Venues
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/venues/read` | Get all venues |
| `POST` | `/api/venues/create` | Create new venue |
| `PUT` | `/api/venues/update.php` | Update venue |
| `DELETE` | `/api/venues/delete.php` | Delete venue |

### 📅 Bookings
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/bookings/read` | Get all bookings |
| `POST` | `/api/bookings/create` | Create new booking |
| `PUT` | `/api/bookings/update.php` | Update booking |
| `POST` | `/api/bookings/approve.php` | Approve booking |
| `POST` | `/api/bookings/reject.php` | Reject booking |

### 👤 Users
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/users/read` | Get all users |
| `GET` | `/api/users/read_one.php` | Get single user |
| `PUT` | `/api/users/update.php` | Update user |
| `DELETE` | `/api/users/delete.php` | Delete user |

---

## 🚀 Installation

### 1️⃣ Database Setup
```sql
mysql -u root -p < database_schema.sql
```

### 2️⃣ Configuration
- Update DB credentials in `config/database.php`
- Configure CORS settings in `config/cors.php`
- Set JWT secret key in `utils/JWTUtil.php`

### 3️⃣ Server Requirements

| Requirement | Version |
|---|---|
| PHP | 7.4 or higher |
| MySQL | 5.7 or higher |
| Web Server | Apache / Nginx |
| PHP Extension | PDO MySQL |

### 4️⃣ File Permissions
```bash
chmod 755 Backend/
chmod 644 Backend/config/*.php
chmod 644 Backend/models/*.php
chmod 644 Backend/utils/*.php
chmod 644 Backend/api/**/*.php
```

---

## 💡 Usage

### 🔑 Authentication Flow

**Step 1 — Login**
```javascript
fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'user@example.com',
    password: 'password123',
    role: 'student'
  })
})
```

**Step 2 — Use the JWT Token**
```javascript
fetch('/api/venues/read', {
  headers: {
    'Authorization': 'Bearer ' + token,
    'Content-Type': 'application/json'
  }
})
```

### 📋 Creating a Booking
```javascript
fetch('/api/bookings/create', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer ' + token,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    user_id: 1,
    venue_id: 1,
    event_title: 'Research Conference 2025',
    description: 'Annual research conference',
    date: '2025-01-15',
    time: '10:00:00',
    participants: 600,
    facilities: ['Projector', 'Microphone']
  })
})
```

---

## 🛡️ Security Features

| Feature | Details |
|---|---|
| 🧹 Input Sanitization | All user inputs are sanitized before processing |
| 💉 SQL Injection Prevention | Prepared statements used throughout |
| 🔑 JWT Authentication | Secure token-based authentication |
| 🌐 CORS Protection | Cross-origin request handling |
| 👮 Role-based Access | Scoped permissions per user role |

---

## ⚠️ Error Handling

| Code | Meaning |
|---|---|
| `200` | ✅ Success |
| `201` | ✅ Created |
| `400` | ❌ Bad Request |
| `401` | 🔒 Unauthorized |
| `403` | 🚫 Forbidden |
| `404` | 🔍 Not Found |
| `409` | ⚠️ Conflict |
| `503` | 🔧 Service Unavailable |

---


---

## 🧪 Testing

### 🗂️ Sample Data
The schema includes default test data:
- 👤 Admin: `superadmin@university.edu` / `password123`
- 🏛️ Sample venues and users
- 🎭 Authority accounts for different roles

### 🔧 API Testing with curl
```bash
curl -X POST http://localhost/Eventra/Backend/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"superadmin@university.edu","password":"password123","role":"super-admin"}'
```

> 💡 You can also use **Postman** or any REST client to test endpoints.

---

## 🌍 Deployment

### ✅ Production Checklist
- [ ] Enable HTTPS
- [ ] Set proper file permissions
- [ ] Configure error logging
- [ ] Set up database backups
- [ ] Enable PHP OPcache
- [ ] Configure MySQL query cache
- [ ] Use CDN for static assets

### 🔐 Environment Variables to Configure
- Database credentials
- JWT secret key
- CORS allowed origins

---

## 📝 License

This project is part of the **Eventra ESRS** system.
