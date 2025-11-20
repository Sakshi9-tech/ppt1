# EtherXPPT - Technology Stack

## Programming Languages
- **JavaScript (ES6+)**: Primary language for both frontend and backend
- **JSX**: React component syntax for UI development
- **CSS**: Styling with Tailwind utility classes and custom CSS
- **HTML**: Template structure and semantic markup

## Frontend Technology Stack

### Core Framework
- **React 18.2.0**: Modern React with hooks, context, and concurrent features
- **React DOM 18.2.0**: DOM rendering and manipulation
- **React Router DOM 6.15.0**: Client-side routing and navigation

### Build Tools & Development
- **Vite 4.4.5**: Fast build tool and development server
- **@vitejs/plugin-react 4.0.3**: React integration for Vite
- **PostCSS 8.4.27**: CSS processing and transformation
- **Autoprefixer 10.4.14**: Automatic CSS vendor prefixing

### Styling Framework
- **Tailwind CSS 3.3.0**: Utility-first CSS framework
- **Custom CSS**: Theme-specific styling and animations

### Export & File Processing
- **pptxgenjs 3.12.0**: PowerPoint file generation
- **jsPDF 3.0.3**: PDF document creation
- **html2canvas 1.4.1**: Screenshot and image generation
- **JSZip 3.10.1**: Archive creation and PPTX parsing
- **file-saver 2.0.5**: Client-side file download utilities

### HTTP & Communication
- **Axios 1.5.0**: HTTP client for API requests

## Backend Technology Stack

### Core Framework
- **Node.js**: JavaScript runtime environment
- **Express.js 4.18.2**: Web application framework
- **ES Modules**: Modern module system (type: "module")

### Authentication & Security
- **jsonwebtoken 9.0.2**: JWT token generation and verification
- **bcryptjs 2.4.3**: Password hashing and verification
- **helmet 7.0.0**: Security headers middleware
- **express-rate-limit 6.10.0**: Rate limiting for API protection

### Database & Storage
- **mongoose 7.8.7**: MongoDB object modeling and connection

### Email & Communication
- **nodemailer 6.10.1**: Email service integration (Gmail SMTP)
- **socket.io 4.7.2**: Real-time communication capabilities

### Middleware & Utilities
- **cors 2.8.5**: Cross-origin resource sharing
- **dotenv 16.3.1**: Environment variable management
- **multer 1.4.4**: File upload handling

### Development Tools
- **nodemon 3.0.1**: Automatic server restart during development
- **jest 29.6.4**: Testing framework
- **concurrently 8.2.0**: Parallel script execution

## Development Commands

### Root Level Commands
```bash
npm run dev          # Start both client and server in development
npm run client       # Start only frontend development server
npm run server       # Start only backend production server
npm run build        # Build frontend for production
npm run install-all  # Install dependencies for all packages
```

### Frontend Commands (client/)
```bash
npm run dev          # Start Vite development server (localhost:5173)
npm run build        # Build for production
npm run preview      # Preview production build
```

### Backend Commands (server/)
```bash
npm start            # Start production server
npm run dev          # Start with nodemon (development)
npm run simple       # Start simple server implementation
npm run work         # Start working server implementation
npm run prod         # Start production server
npm run test         # Run Jest tests
npm run test-otp     # Test OTP functionality
```

## Environment Configuration

### Required Environment Variables (server/.env)
```bash
PORT=3000                           # Server port
CLIENT_URL=http://localhost:5173    # Frontend URL for CORS
JWT_SECRET=your_jwt_secret          # JWT signing secret
EMAIL_USER=your_gmail@gmail.com     # Gmail SMTP username
EMAIL_PASS=your_app_password        # Gmail app password
```

### Development URLs
- **Frontend**: http://localhost:5173 (Vite dev server)
- **Backend**: http://localhost:3000 (Express server)

## Build Configuration

### Vite Configuration (vite.config.js)
- React plugin integration
- Development server settings
- Build optimization

### Tailwind Configuration (tailwind.config.js)
- Custom color scheme (#1B1A17 background, #F0A500 accents)
- Responsive breakpoints
- Component class extraction

### PostCSS Configuration (postcss.config.js)
- Tailwind CSS processing
- Autoprefixer integration

## Version Requirements
- **Node.js**: v16 or higher
- **npm**: v7 or higher (for workspaces support)
- **Modern Browser**: Chrome 90+, Firefox 88+, Safari 14+

## Production Deployment
- **Frontend**: Static build served via CDN or web server
- **Backend**: Node.js server with PM2 or similar process manager
- **Database**: MongoDB Atlas or self-hosted MongoDB
- **Email**: Gmail SMTP or alternative email service

## Development Workflow
1. **Setup**: Run `npm run install-all` to install all dependencies
2. **Development**: Use `npm run dev` for concurrent frontend/backend development
3. **Testing**: Individual component testing and OTP functionality testing
4. **Building**: `npm run build` creates production-ready frontend assets
5. **Deployment**: Production server serves built frontend and API endpoints