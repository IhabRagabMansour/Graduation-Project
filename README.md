# Vehicle & Camera Monitoring System

A comprehensive web-based surveillance and vehicle tracking system built with Flask and PostgreSQL. This system provides real-time monitoring of security cameras, vehicle tracking, parking management, and violation detection for controlled environments such as campuses, parking facilities, and secure areas.

## Features

### Core Functionality

- **Real-time Camera Monitoring**
  - Live video streaming from multiple cameras
  - Camera status tracking (Online/Offline)
  - Malfunction detection (Blurred, Background Change, Stop working)
  - Camera specifications management (Resolution, FPS, Vendor)

- **Vehicle Tracking System**
  - License plate-based vehicle registration
  - Real-time vehicle state monitoring (Speed, Orientation, Idle time)
  - Status tracking (Entering, Exiting, Moving Inside, Parking, Violating)
  - Vehicle type classification (Car, Bus, Van)

- **Violation Detection & Alerts**
  - Automatic violation detection (Speed, Direction, Parking violations)
  - Real-time alert notifications via WebSocket
  - Alert history and management dashboard
  - Background monitoring system

- **Parking Management**
  - Parking area and spot tracking
  - Real-time occupancy monitoring (Free/Occupied spots)
  - Location-based parking information
  - Parking history logs

- **Analytics Dashboard**
  - Camera status visualization
  - Vehicle distribution by type and location
  - Violation statistics
  - Parking occupancy metrics
  - Malfunction tracking by location

- **User Management**
  - User registration and authentication
  - Role-based access control (Admin/Regular users)
  - User profile management
  - Session-based authentication

## Technology Stack

### Backend
- **Flask 2.1.4** - Web application framework
- **PostgreSQL** - Primary database
- **SQLAlchemy 2.5.2** - ORM for database operations
- **Flask-Migrate** - Database migration management
- **Flask-SocketIO** - Real-time WebSocket communication
- **Flask-CORS** - Cross-Origin Resource Sharing support
- **psycopg2 2.9.2** - PostgreSQL adapter

### Frontend
- **Jinja2** - Template engine
- **ApexCharts** - Data visualization library
- **Bootstrap** - UI framework
- **HTML5/CSS3/JavaScript**

### Computer Vision
- **OpenCV 4.5.5.62** - Video processing and streaming

### Forms & Validation
- **WTForms 3.0.0** - Form handling
- **Flask-WTF 1.0.0** - Flask integration for WTForms
- **email-validator 1.1.3** - Email validation

## Installation

### Prerequisites

- Python 3.7+
- PostgreSQL 12+
- pip (Python package manager)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Graduation-Project
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure PostgreSQL Database**

   Create a PostgreSQL database:
   ```sql
   CREATE DATABASE gradproject;
   CREATE USER postgres WITH PASSWORD 'your_password';
   GRANT ALL PRIVILEGES ON DATABASE gradproject TO postgres;
   ```

5. **Update Database Configuration**

   Edit `config.py` and update the database URI:
   ```python
   app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://postgres:your_password@localhost/gradproject'
   ```

6. **Update Secret Key**

   In `config.py`, replace the secret key with a secure random value:
   ```python
   app.config['SECRET_KEY'] = 'your-secure-secret-key-here'
   ```

7. **Initialize the database**
   ```bash
   flask db init
   flask db migrate -m "Initial migration"
   flask db upgrade
   ```

8. **Prepare video data**

   Place your camera video files in the `Data/` directory with naming convention:
   - `Data/[camera_id].avi` (e.g., `Data/15.avi`)
   - For parking videos: `Data/Parking/[area_id].mp4`

9. **Run the application**
   ```bash
   python app.py
   ```

10. **Access the application**

    Open your browser and navigate to: `http://localhost:5000`

## Default Admin Credentials

- **Email:** admin@zewailcity.edu.eg
- **Password:** 123

**Important:** Change these credentials immediately after first login!

## Project Structure

```
Graduation-Project/
├── app.py                  # Application entry point
├── config.py              # Flask configuration and database setup
├── database.py            # SQLAlchemy database models
├── routes.py              # URL routes and view functions
├── forms.py               # WTForms form definitions
├── camera.py              # Video streaming functionality
├── kpis.py                # KPI calculations (placeholder)
├── requirements.txt       # Python dependencies
│
├── Data/                  # Video files directory
│   ├── *.avi             # Camera video files
│   └── Parking/          # Parking area videos
│       └── *.mp4
│
├── migrations/            # Database migration files
│   ├── alembic.ini
│   ├── env.py
│   └── versions/
│
├── templates/             # HTML templates
│   ├── base.html         # Base template
│   ├── dashboard.html    # Main dashboard
│   ├── pages-login.html  # Login page
│   ├── pages-register.html # Registration page
│   ├── cameras-table.html # Camera management
│   ├── vehicles-table.html # Vehicle management
│   ├── alerts.html       # Alerts dashboard
│   ├── stream.html       # Video streaming page
│   └── ...
│
└── static/                # Static assets
    ├── css/
    ├── js/
    └── vendor/
        └── apexcharts/
```

## Database Schema

### Main Tables

**User**
- User authentication and profile information
- Fields: id, full_name, email, password, company, job, country, phone

**Camera**
- Camera hardware specifications
- Fields: camera_id, camera_name, location, vendor, resolution, fps

**CameraState**
- Camera operational status tracking
- Fields: id, camera_id, camera_path, active_time, stop_time, status, malfunction

**Vehicle**
- Vehicle registry
- Fields: id, plate_number, type, color, location

**VehicleState**
- Real-time vehicle tracking data
- Fields: id, plate_number, timestamp, Vehicle_image, speed, orientation, idle_time, status, violation, camera_id

**Alerts**
- Violation alerts
- Fields: violation_id, car_id, camera_id, type, alert_time, opened

**Parkingareas**
- Parking location management
- Fields: area_id, free, occupied, location

**Parkingspots**
- Individual parking spot tracking
- Fields: spot_id, status, area_id

**Parkingstatus**
- Parking history logs
- Fields: status_id, spot_id, car_id, status, status_time

## API Routes

### Authentication
- `GET/POST /pages_login` - User login
- `GET/POST /pages_register` - User registration
- `GET /logout` - User logout

### Dashboard
- `GET /` - Main dashboard with analytics

### User Management
- `GET /users_profile` - View user profile
- `GET/POST /users_edit/<id>` - Edit user profile

### Camera Management
- `GET/POST /add_camera` - Add new camera
- `GET/POST /table_cameras` - View and filter cameras
- `GET/POST /edit_camera/<camera_id>` - Edit camera details
- `POST /delete_camera/<camera_id>` - Delete camera

### Vehicle Management
- `GET/POST /add_vehicle` - Add new vehicle
- `GET/POST /table_vehicles` - View and filter vehicles
- `GET/POST /edit_vehicle/<vehicle_id>` - Edit vehicle details
- `POST /delete_vehicle/<vehicle_id>` - Delete vehicle

### Video Streaming
- `GET /camerapage` - Camera streaming page
- `GET /camera_feed/<camera_id>` - Live camera feed
- `GET /thumbnail_feed/<camera_id>` - Camera thumbnail

### Alerts
- `GET /alerts` - View alerts dashboard
- `POST /alertsupdate` - Initialize alert monitoring

### Other
- `GET /pages_faq` - FAQ page

## Usage

### Adding a Camera

1. Navigate to **Add Camera** page
2. Fill in camera details:
   - Camera name and location
   - Vendor and technical specs (Resolution, FPS)
   - Upload camera video file
   - Set active/stop times
   - Select status and malfunction type
3. Click **Add Camera**

### Adding a Vehicle

1. Navigate to **Add Vehicle** page
2. Enter vehicle information:
   - Plate number, type, and color
   - Location
   - Upload vehicle image
   - Set speed, orientation, and idle time
   - Select status and violation type
3. Click **Add Vehicle**

### Monitoring Cameras

1. Go to **Camera Streaming** page
2. View live feeds from all registered cameras
3. Click on thumbnails to view full-size streams

### Viewing Alerts

1. Navigate to **Alerts** page (Admin only)
2. View all violation alerts with timestamps
3. Alerts are automatically marked as opened when viewed

### Filtering Data

Use the filter forms on camera and vehicle tables to search by:
- Camera: Name, location, status, malfunction, active date
- Vehicle: Plate number, type, color, speed, status, violation

## Security Considerations

### Important Security Updates Needed

⚠️ **Before deploying to production, address these security issues:**

1. **Password Security**
   - Implement password hashing (use werkzeug.security or bcrypt)
   - Current implementation stores passwords in plain text

2. **Secret Key**
   - Replace hardcoded secret key with environment variable
   - Generate a secure random key

3. **Database Credentials**
   - Move database URI to environment variables
   - Never commit credentials to version control

4. **Debug Mode**
   - Disable debug mode in production (`app.debug = False`)

5. **Input Validation**
   - Add server-side validation for all user inputs
   - Implement SQL injection prevention (SQLAlchemy helps with this)

6. **CSRF Protection**
   - Verify Flask-WTF CSRF protection is active on all forms

### Recommended .env Configuration

Create a `.env` file (add to .gitignore):
```env
SECRET_KEY=your-secret-key-here
DATABASE_URL=postgresql://user:password@localhost/gradproject
FLASK_ENV=production
DEBUG=False
```

## Development

### Running in Development Mode

```bash
export FLASK_ENV=development
export FLASK_DEBUG=1
python app.py
```

### Database Migrations

Create a new migration after model changes:
```bash
flask db migrate -m "Description of changes"
flask db upgrade
```

Rollback migration:
```bash
flask db downgrade
```

## Troubleshooting

### Common Issues

**Database Connection Error**
- Verify PostgreSQL is running
- Check database credentials in `config.py`
- Ensure database exists

**Video Streaming Not Working**
- Check video file paths in `Data/` directory
- Verify OpenCV is properly installed
- Ensure video file formats are supported (.avi, .mp4)

**Import Errors**
- Reinstall dependencies: `pip install -r requirements.txt`
- Check Python version compatibility

**Session/Login Issues**
- Clear browser cookies
- Check secret key configuration
- Verify database user table

## Future Enhancements

- [ ] Implement automated license plate recognition (ALPR)
- [ ] Add real-time video analytics for violation detection
- [ ] Implement password hashing and enhanced security
- [ ] Add export functionality for reports (PDF, Excel)
- [ ] Implement REST API for mobile app integration
- [ ] Add email notifications for critical alerts
- [ ] Implement advanced analytics and KPI dashboard
- [ ] Add support for IP camera streams (RTSP)
- [ ] Multi-language support
- [ ] Docker containerization

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is part of an academic graduation project.

## Acknowledgments

- Zewail City of Science and Technology
- Flask and SQLAlchemy communities
- OpenCV contributors

## Contact

For questions or support, please contact the development team.

---

**Note:** This is an academic project. For production deployment, ensure all security recommendations are implemented.
