# Work-Allocation-to-User

A web-based Work Allocation System that allows administrators to assign tasks to users, track task status, monitor progress, and manage workload efficiently.

## 📋 Overview

This application provides a comprehensive solution for managing work allocation and user management. It includes features for:

- **User Work Allocation**: Assign work items to users with detailed tracking
- **Task Management**: Create, update, and monitor task status
- **Progress Tracking**: Real-time monitoring of task completion and workload
- **Role-Based Access**: Support for Admin and Supervisor roles with different permissions
- **Search & Filter**: Advanced search capabilities across all columns
- **Export Functionality**: Export work allocation details to Excel

## 🏗️ Architecture

### Frontend Components

- **HTML5/CSS3**: Responsive UI with Bootstrap 5
- **JavaScript**: Dynamic form handling and table operations
- **jQuery**: DOM manipulation and event handling
- **Bootstrap Components**: Modal dialogs, tables, forms, and pagination

### Key Features

#### 1. **Work Allocation Form**
- Multiple input fields for work allocation details
- Form validation
- Data persistence using localStorage
- Real-time form filling

#### 2. **Data Table**
- 17 columns for comprehensive work information
- Column-wise search functionality
- Row actions (Edit, Delete)
- Pagination support
- Hover effects and responsive design

#### 3. **Modal Details View**
- Displays detailed work allocation information
- Excel export capability
- Responsive layout with Bootstrap modal

#### 4. **Role-Based Features**
- **Admin**: Full access to all features
- **Supervisor**: Limited access based on company assignment

## 🔧 Technology Stack

- **Framework**: Bootstrap 5
- **Icons**: Font Awesome, Material Icons, Bootstrap Icons
- **Spreadsheet Export**: XLSX library
- **Server Communication**: Custom JavaScript API calls

## 📁 File Structure

```
Work-Allocation-to-User/
├── README.md
├── index.html
└── Javascript/
    └── jsadminConsole.js
```

## 🎨 UI Components

### Form Fields

The application manages the following data fields:

- **Subdivision Information**: Name, Code
- **Town Information**: Name, Code
- **Substation Information**: Name, Code, ID, UID
- **Feeder Information**: Name, Code, ID, UID
- **Location Data**: Longitude, Latitude
- **User Credentials**: UserID, Password
- **Status Tracking**: Feeder Survey Work Status

### Table Columns

| Column | Description |
|--------|-------------|
| SubDivision Name | Name of the subdivision |
| SubDivision Code | Subdivision identifier code |
| Town Name | Name of the town |
| Town Code | Town identifier code |
| Substation Name | Name of the substation |
| Substation Code | Substation identifier code |
| Substation ID | Unique substation ID |
| Substation UID | Substation unique identifier |
| Feeder Name | Name of the feeder |
| Feeder Code | Feeder identifier code |
| Feeder ID | Unique feeder ID |
| Feeder UID | Feeder unique identifier |
| Longitude | Geographic longitude |
| Latitude | Geographic latitude |
| User ID | Assigned user identifier |
| Password | User password (encrypted in production) |
| Feeder Survey Work Status | Current status of the survey work |
| Action | Edit/Delete buttons |

## 🚀 Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Bootstrap 5 compatible environment
- jQuery 3.5.1 or higher

### Installation

1. Clone the repository
```bash
git clone https://github.com/Anshuk0011/Work-Allocation-to-User.git
```

2. Navigate to the project directory
```bash
cd Work-Allocation-to-User
```

3. Open `index.html` in your web browser or serve using a web server

### Configuration

Before deployment, configure the following:

- **API Endpoints**: Update API endpoint references in `Javascript/jsadminConsole.js`
- **Authentication**: Configure authentication headers for API calls
- **Database Connection**: Update database connection strings

⚠️ **Security Note**: Store sensitive configuration in environment variables, not in client-side code.

## 🔐 Security Considerations

- **API Credentials**: Store API keys and endpoints in server-side configuration
- **User Passwords**: Hash and encrypt passwords before transmission
- **CORS**: Configure CORS policies appropriately
- **Input Validation**: All user inputs should be validated on both client and server
- **Authentication**: Implement proper authentication mechanisms (JWT, OAuth, etc.)
- **Authorization**: Enforce role-based access control (RBAC)

## 💾 Data Management

### localStorage Operations

The application uses browser localStorage for:
- Temporary form data storage
- Session data management
- Work allocation row caching

⚠️ **Production Note**: Replace localStorage with server-side sessions for production environments.

## 📊 Key Functions

### Search Functionality

- Real-time column-wise search across all table columns
- Case-insensitive search matching
- Instant table filtering

### Export Feature

- Export work allocation details to Excel format
- Includes all relevant columns
- Professional formatting

### Pagination

- Navigate through large datasets efficiently
- Configurable page size
- Next/Previous controls

## 🔄 API Integration

The application communicates with backend services through:

- **Endpoint**: `[CONFIGURE_YOUR_API_ENDPOINT]`
- **Authentication**: `[CONFIGURE_AUTHENTICATION_METHOD]`
- **Methods**: GET, POST, PUT, DELETE
- **Response Format**: JSON

### API Functions

- `fetchWorkUserAPI()` - Retrieve work user data
- `fetchAndPopulateTable()` - Populate table with allocation data
- `saveWorkAllocation()` - Save new work allocation
- `updateWorkAllocation()` - Update existing allocation
- `deleteWorkAllocation()` - Remove allocation

⚠️ **Note**: API endpoints and credentials have been abstracted for security. Refer to API documentation for specific endpoint configurations.

## 📱 Responsive Design

The application is fully responsive and works across:
- Desktop browsers (1920x1080 and above)
- Tablet devices (768px and above)
- Mobile devices (with responsive layout adjustments)

## 🧪 Testing

### Manual Testing Checklist

- [ ] Form validation
- [ ] Data persistence
- [ ] Search functionality
- [ ] Export to Excel
- [ ] Modal operations
- [ ] Role-based access
- [ ] Cross-browser compatibility
- [ ] Responsive design on different screen sizes

## 🐛 Known Issues & Limitations

- localStorage data is lost on browser cache clear
- Maximum localStorage size varies by browser (~5-10MB)
- Password should not be stored in plaintext (use encryption)
- Session timeout is not implemented

## 📝 Future Enhancements

- [ ] Server-side session management
- [ ] Real-time data synchronization
- [ ] Advanced reporting capabilities
- [ ] Batch upload functionality
- [ ] Audit trail logging
- [ ] Email notifications
- [ ] Mobile app version
- [ ] API documentation (Swagger/OpenAPI)

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📧 Support

For issues, questions, or suggestions, please create an issue in the GitHub repository or contact the development team.

## 👤 Author

**Anshuk0011**

- GitHub: [@Anshuk0011](https://github.com/Anshuk0011)

## 🙏 Acknowledgments

- Bootstrap 5 for responsive UI framework
- Font Awesome for icons
- jQuery for DOM manipulation
- XLSX for Excel export functionality

---

**Last Updated**: June 2, 2026

**Version**: 1.0.0

**Status**: Active Development
