# EtherXPPT - Project Structure

## Directory Organization

### Root Structure
```
Ether-x-ppt1/
├── client/                     # React frontend application
├── server/                     # Node.js backend server
├── package.json               # Root package with development scripts
└── README.md                  # Project documentation
```

### Frontend Structure (client/)
```
client/
├── public/                     # Static assets and HTML template
│   ├── index.html             # Main HTML template
│   └── vite.svg               # Vite logo
├── src/                       # React application source
│   ├── assets/                # Static assets and resources
│   │   └── icons/             # Application icons and images
│   ├── components/            # Reusable React components
│   ├── contexts/              # React Context providers
│   ├── pages/                 # Main application pages/routes
│   ├── styles/                # CSS and styling files
│   ├── utils/                 # Utility functions and helpers
│   ├── App.jsx                # Main application component
│   ├── main.jsx               # React application entry point
│   └── index.css              # Global styles
├── package.json               # Frontend dependencies
├── vite.config.js             # Vite build configuration
├── tailwind.config.js         # Tailwind CSS configuration
└── postcss.config.js          # PostCSS configuration
```

### Backend Structure (server/)
```
server/
├── src/                       # Server source code
│   ├── config/                # Configuration files
│   │   └── database.js        # Database connection setup
│   ├── controllers/           # Route controllers and business logic
│   │   ├── authController.js  # Authentication logic
│   │   └── simpleAuthController.js # Simplified auth implementation
│   ├── middleware/            # Express middleware functions
│   │   ├── auth.js            # JWT authentication middleware
│   │   └── validation.js      # Request validation middleware
│   ├── models/                # Data models and schemas
│   │   └── User.js            # User model definition
│   ├── routes/                # API route definitions
│   │   ├── auth.js            # Authentication routes
│   │   └── simpleAuth.js      # Simplified auth routes
│   ├── services/              # Business logic services
│   │   └── emailService.js    # Email/OTP service
│   └── server.js              # Main server application
├── production-server.js       # Production server configuration
├── simple-server.js           # Simplified server for development
├── working-server.js          # Alternative server implementation
├── test-otp.js               # OTP functionality testing
├── test-email.js             # Email service testing
├── .env.example              # Environment variables template
└── package.json              # Backend dependencies
```

## Core Components

### Frontend Components
- **SlideEditor.jsx**: Advanced slide editing interface with drag-and-drop functionality
- **PresentationManager.jsx**: File management system with folders and search
- **TemplateLibrary.jsx**: Professional template selection and management
- **ImportExport.jsx**: Multi-format export and import functionality
- **FormatPanel.jsx**: Text and element formatting controls
- **AddInsPanel.jsx**: Shape, icon, and element insertion tools
- **SlideShow.jsx**: Full-screen presentation mode
- **Toolbar.jsx**: Main application toolbar with quick actions

### Context Providers
- **PresentationContext.jsx**: Global state management for slides and presentations
- **AuthContext.jsx**: User authentication state and methods
- **ThemeContext.jsx**: Theme management and UI preferences

### Utility Modules
- **exportUtils.js**: Export functionality for multiple formats (PPTX, PDF, HTML, JSON)
- **cloudStorage.js**: Storage utilities and cloud integration preparation
- **api.js**: HTTP client configuration and API communication

### Backend Controllers
- **authController.js**: Complete authentication system with JWT and OTP
- **simpleAuthController.js**: Simplified authentication for development

### Services
- **emailService.js**: Gmail SMTP integration for OTP delivery and notifications

## Architectural Patterns

### Frontend Architecture
- **Component-based Design**: Modular React components with clear separation of concerns
- **Context Pattern**: Global state management using React Context API
- **Hook-based Logic**: Custom hooks for reusable stateful logic
- **Utility-first CSS**: Tailwind CSS for consistent and maintainable styling

### Backend Architecture
- **MVC Pattern**: Model-View-Controller separation with Express.js
- **Middleware Chain**: Layered middleware for authentication, validation, and security
- **Service Layer**: Business logic abstraction in dedicated service modules
- **RESTful API**: Standard REST endpoints for client-server communication

### Data Flow
1. **Client Requests**: React components make API calls through axios
2. **Authentication**: JWT middleware validates requests
3. **Route Handling**: Express routes delegate to appropriate controllers
4. **Business Logic**: Controllers use services for complex operations
5. **Response**: JSON responses sent back to React components
6. **State Updates**: Context providers update global application state

## Integration Points

### Frontend-Backend Communication
- **API Endpoints**: RESTful API for authentication and data operations
- **JWT Tokens**: Secure authentication token exchange
- **File Operations**: Local storage for presentations with cloud preparation

### External Integrations
- **Gmail SMTP**: Email service for OTP delivery
- **File System**: Local file operations for import/export
- **Browser APIs**: HTML5 Canvas, File API for advanced functionality

### Build and Development
- **Vite**: Fast development server and build tooling for frontend
- **Concurrently**: Parallel development server execution
- **Nodemon**: Automatic server restart during development
- **Tailwind**: Utility-first CSS framework with PostCSS processing