# Badminton Court Booking System

A full-stack web application for managing badminton court bookings with dynamic pricing, equipment rental, and coach booking.

## Features

### Customer Features
- User registration and login
- Browse available courts, equipment, and coaches
- Real-time slot availability
- Dynamic pricing with breakdown
- Book courts with optional equipment and coaches
- View booking history
- Cancel bookings
- Change password

### Admin Features
- Complete CRUD operations for:
  - Courts (add, edit, delete, enable/disable)
  - Equipment (add, edit, delete, manage inventory)
  - Coaches (add, edit, delete, manage availability)
  - Pricing Rules (add, edit, delete, enable/disable)
- Manage all resources from dashboard
- Change password

## Tech Stack

- **Frontend**: React.js
- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL
- **Authentication**: bcrypt

## Installation

### Prerequisites
- Node.js (v14 or higher)
- PostgreSQL (v12 or higher)
- npm or yarn

### Backend Setup

1. Navigate to backend folder:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create PostgreSQL database:
```bash
createdb badminton_booking
```

4. Create `.env` file in backend folder:
```env
DATABASE_URL=postgresql://postgres:your_password@localhost:5432/badminton_booking
PORT=5000
NODE_ENV=development
```

5. Start backend server:
```bash
npm start
```

Server will run on http://localhost:5000

### Frontend Setup

1. Navigate to frontend folder:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start frontend:
```bash
npm start
```

Application will open on http://localhost:3000

## Default Credentials

### Admin Login
- **Username**: admin
- **Password**: admin123

### Customer
- Create new account via Sign Up button on homepage

## Usage

### For Customers
1. Visit homepage
2. Click "Sign Up Now" to create account
3. Login with credentials
4. Select date and time slot
5. Choose court type (Indoor/Outdoor)
6. Add optional equipment
7. Add optional coach
8. View price breakdown
9. Confirm booking

### For Admin
1. Visit homepage
2. Click "Admin Login"
3. Enter credentials (admin/admin123)
4. Access management dashboard
5. Manage Courts, Equipment, Coaches, and Pricing Rules

## API Endpoints

### Authentication
- POST `/api/auth/signup` - Register new user
- POST `/api/auth/login` - User login
- POST `/api/auth/change-password` - Change password

### Courts
- GET `/api/courts` - Get all courts
- POST `/api/courts` - Create court (Admin)
- PUT `/api/courts/:id` - Update court (Admin)
- DELETE `/api/courts/:id` - Delete court (Admin)

### Equipment
- GET `/api/equipment` - Get all equipment
- POST `/api/equipment` - Create equipment (Admin)
- PUT `/api/equipment/:id` - Update equipment (Admin)
- DELETE `/api/equipment/:id` - Delete equipment (Admin)

### Coaches
- GET `/api/coaches` - Get all coaches
- POST `/api/coaches` - Create coach (Admin)
- PUT `/api/coaches/:id` - Update coach (Admin)
- DELETE `/api/coaches/:id` - Delete coach (Admin)

### Pricing Rules
- GET `/api/pricing/rules` - Get all pricing rules
- POST `/api/pricing/rules` - Create rule (Admin)
- PUT `/api/pricing/rules/:id` - Update rule (Admin)
- DELETE `/api/pricing/rules/:id` - Delete rule (Admin)
- POST `/api/pricing/calculate` - Calculate booking price

### Bookings
- POST `/api/bookings` - Create booking
- GET `/api/bookings?userId={id}` - Get user bookings
- DELETE `/api/bookings/:id` - Cancel booking
- GET `/api/bookings/availability?date={date}` - Get available slots

## Database Schema

### Users
- id, username, email, password, role, created_at

### Courts
- id, name, court_type, base_price, is_active, created_at

### Equipment
- id, name, total_quantity, available_quantity, rental_price, created_at

### Coaches
- id, name, specialization, hourly_rate, is_available, created_at

### Pricing Rules
- id, rule_name, rule_type, multiplier_type, multiplier_value, conditions, priority, is_active, created_at

### Bookings
- id, user_id, court_id, booking_date, start_time, end_time, user_name, user_email, total_price, status, created_at

## Pricing Engine

Dynamic pricing based on:
- **Peak Hours**: 6-9 PM (+50%)
- **Weekend**: Saturday & Sunday (+30%)
- **Indoor Courts**: Premium pricing (+20%)
- **Early Bird**: 6-9 AM (-10%)

Rules are stackable and configurable via admin panel.

## Troubleshooting

### Database Connection Error
- Ensure PostgreSQL is running
- Check DATABASE_URL in .env file
- Verify database exists

### Port Already in Use
- Backend: Change PORT in .env
- Frontend: Change port in package.json

### Login Issues
- Clear browser cache
- Check console for errors
- Verify database has admin user

## Support

For issues or questions, please check the console logs for detailed error messages.
