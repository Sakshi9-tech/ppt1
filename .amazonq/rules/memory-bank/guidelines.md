# EtherXPPT - Development Guidelines

## Code Quality Standards

### Import Organization
- **ES6 Modules**: Use `import/export` syntax consistently across all files
- **External Libraries First**: Import external dependencies before internal modules
- **Grouped Imports**: Group imports by type (React, libraries, contexts, components, utilities)
- **Relative Paths**: Use relative imports for internal modules (`../contexts/`, `./components/`)

### Naming Conventions
- **Components**: PascalCase for React components (`SlideEditor`, `PresentationContext`)
- **Functions**: camelCase for functions and methods (`generateToken`, `handleMouseDown`)
- **Constants**: UPPER_SNAKE_CASE for constants (`JWT_SECRET`, `EMAIL_USER`)
- **Files**: PascalCase for components, camelCase for utilities (`exportUtils.js`, `authController.js`)
- **Variables**: camelCase with descriptive names (`selectedElement`, `isDragging`, `dragOffset`)

### Error Handling Patterns
- **Try-Catch Blocks**: Wrap async operations in comprehensive try-catch blocks
- **Console Logging**: Use descriptive console.error messages with context
- **User-Friendly Messages**: Return generic error messages to users, log detailed errors server-side
- **Status Codes**: Use appropriate HTTP status codes (400 for validation, 401 for auth, 500 for server errors)

```javascript
try {
  const result = await someAsyncOperation();
  res.json({ message: 'Success', data: result });
} catch (error) {
  console.error('Operation failed:', error);
  res.status(500).json({ message: 'Server error during operation' });
}
```

## React Development Patterns

### Component Structure
- **Functional Components**: Use functional components with hooks exclusively
- **Custom Hooks**: Extract reusable logic into custom hooks (`usePresentation`)
- **Context Pattern**: Use React Context for global state management
- **Ref Usage**: Use `useRef` for DOM manipulation and element references

### State Management
- **useState**: Local component state with descriptive initial values
- **useEffect**: Side effects with proper dependency arrays and cleanup
- **Context Providers**: Centralized state management for presentation data
- **Auto-save**: Implement periodic auto-save with `setInterval` in `useEffect`

```javascript
const [selectedElement, setSelectedElement] = useState(null);
const [isDragging, setIsDragging] = useState(false);
const [dragOffset, setDragOffset] = useState({ x: 0, y: 0 });

useEffect(() => {
  const interval = setInterval(() => {
    localStorage.setItem('presentation', JSON.stringify(slides));
  }, 30000);
  return () => clearInterval(interval);
}, [slides]);
```

### Event Handling
- **Descriptive Names**: Use descriptive event handler names (`handleMouseDown`, `handleTitleEdit`)
- **Event Prevention**: Use `e.preventDefault()` and `e.stopPropagation()` when needed
- **Cleanup**: Remove event listeners in useEffect cleanup functions
- **Conditional Logic**: Check for element existence before operations

## Backend Development Standards

### Express.js Patterns
- **Middleware Chain**: Use middleware for authentication, validation, and security
- **Route Organization**: Separate routes into dedicated files by feature
- **Controller Pattern**: Delegate business logic to controller functions
- **Error Middleware**: Implement centralized error handling middleware

### Security Implementation
- **Rate Limiting**: Implement rate limiting for sensitive endpoints (OTP, auth)
- **JWT Tokens**: Use JWT for stateless authentication with proper expiration
- **Password Hashing**: Use bcrypt with salt rounds of 12 for password security
- **Input Validation**: Validate all inputs before processing
- **CORS Configuration**: Configure CORS with specific origins and credentials

```javascript
// Rate limiting pattern
const otpLimiter = rateLimit({
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 3,
  message: { message: 'Too many OTP requests, please try again after 1 hour' }
});

// Security middleware
app.use(helmet());
app.use(cors({
  origin: process.env.CLIENT_URL || 'http://localhost:5173',
  credentials: true
}));
```

### Data Validation
- **Required Fields**: Check for required fields before processing
- **Email Validation**: Use regex patterns for email format validation
- **Password Strength**: Enforce minimum password length (6 characters)
- **Sanitization**: Strip HTML tags from user input when needed

## Utility Functions and Helpers

### Export/Import Utilities
- **Format Conversion**: Implement comprehensive format conversion (PPTX, PDF, HTML, JSON)
- **Error Handling**: Wrap file operations in try-catch blocks
- **Promise-based**: Use Promise-based APIs for file operations
- **Blob Handling**: Use proper blob creation and file saving patterns

```javascript
export const exportToPDF = async (slides, filename = 'presentation.pdf') => {
  const pdf = new jsPDF('landscape', 'mm', 'a4');
  // Implementation with proper error handling
};

const hexToRgb = (hex) => {
  const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
  return result ? {
    r: parseInt(result[1], 16),
    g: parseInt(result[2], 16),
    b: parseInt(result[3], 16)
  } : null;
};
```

### Context Management
- **Provider Pattern**: Wrap application in context providers for global state
- **Custom Hooks**: Create custom hooks for context consumption
- **Error Boundaries**: Implement error checking for context usage
- **State Updates**: Use immutable update patterns for state modifications

## Styling and UI Patterns

### Tailwind CSS Usage
- **Utility Classes**: Use Tailwind utility classes for consistent styling
- **Dark Mode**: Implement dark mode variants (`dark:bg-gray-800`)
- **Responsive Design**: Use responsive prefixes for mobile compatibility
- **Custom Colors**: Define custom color schemes in configuration

### Component Styling
- **Conditional Classes**: Use template literals for conditional class application
- **Hover States**: Implement hover effects for interactive elements
- **Focus States**: Add focus styles for accessibility
- **Consistent Spacing**: Use consistent padding and margin patterns

```javascript
className={`absolute cursor-move border-2 ${
  selectedElement === element.id ? 'border-blue-500' : 'border-transparent hover:border-blue-300'
}`}
```

## API Design Patterns

### Endpoint Structure
- **RESTful Routes**: Follow REST conventions for API endpoints
- **Consistent Responses**: Use consistent JSON response structure
- **Status Messages**: Include descriptive success and error messages
- **Data Validation**: Validate request data before processing

### Authentication Flow
- **Token Generation**: Generate JWT tokens with proper expiration
- **Session Management**: Maintain session state for authenticated users
- **OTP Implementation**: Implement secure OTP generation and verification
- **Email Integration**: Use professional email templates for notifications

```javascript
// Consistent response pattern
res.status(201).json({
  message: 'User registered successfully',
  token,
  user: { name, email }
});

// Error response pattern
res.status(400).json({ 
  message: 'Invalid or expired OTP',
  attemptsLeft: 3 - storedData.attempts
});
```

## Performance Optimization

### Frontend Optimization
- **Lazy Loading**: Implement lazy loading for large components
- **Memoization**: Use React.memo for expensive components
- **Debouncing**: Debounce user input for search and auto-save
- **Canvas Optimization**: Optimize canvas operations for slide rendering

### Backend Optimization
- **Caching**: Implement appropriate caching strategies
- **Database Queries**: Optimize database queries and indexing
- **Memory Management**: Use Map objects for in-memory storage when appropriate
- **Rate Limiting**: Implement rate limiting to prevent abuse

## Testing and Debugging

### Development Practices
- **Console Logging**: Use descriptive console logs with emojis for visual distinction
- **Error Messages**: Provide clear, actionable error messages
- **Validation Feedback**: Give immediate feedback for user input validation
- **Progress Indicators**: Show loading states for async operations

```javascript
console.log(`🚀 EtherXPPT Production Server running on port ${PORT}`);
console.log(`📧 Email service: ${process.env.EMAIL_USER}`);
console.log(`✅ OTP verified for ${email}`);
```

### Code Documentation
- **Inline Comments**: Add comments for complex business logic
- **Function Documentation**: Document function parameters and return values
- **API Documentation**: Document API endpoints with examples
- **README Updates**: Keep README files current with latest features