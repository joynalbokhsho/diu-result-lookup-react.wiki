# Component Documentation

This page provides detailed documentation for each component in the DIU Result Lookup application. Understanding these components will help you maintain and extend the application.

## Core Components

### App.jsx

The main container component that orchestrates the entire application.

**State Management:**
- `loading`: Boolean flag for loading state
- `error`: String message for errors
- `result`: Object containing result data
- `studentId`: String for student ID input
- `semesterId`: String for selected semester
- `serverOnline`: Boolean for API server status

**Key Functions:**
- `handleSearch`: Fetches student data and results
- `sendDiscordNotification`: Logs result lookups to Discord
- `handleNewSearch`: Resets the form for a new search
- `handleRetry`: Retry a failed search
- `handlePrint`: Triggers browser print functionality

**Lifecycle:**
- Uses `useEffect` for global error handling

### Hero.jsx

The search form and welcome section component.

**Props:**
- `studentId`: Current student ID value
- `setStudentId`: Function to update student ID
- `semesterId`: Current semester ID value
- `setSemesterId`: Function to update semester ID
- `onSubmit`: Form submission handler
- `serverOnline`: Boolean indicating if server is available
- `setServerOnline`: Function to update server status

**Key Features:**
- Responsive layout with Bootstrap grid
- Form validation
- Visual indicators for server status
- Semester selection dropdown with preset options
- Default semester selection (Spring 2025)

### ResultSection.jsx

Displays the student result data in a formatted view.

**Props:**
- `result`: Object containing result data
- `onPrint`: Function to handle print requests
- `onNewSearch`: Function to start a new search

**Key Features:**
- Student information display
- Semester GPA and CGPA calculation
- Course list with grade details
- Print functionality
- Motivational messages based on performance
- Responsive design for all screen sizes

### ServerStatus.jsx

Monitors the availability of the API server.

**Props:**
- `onStatusChange`: Callback function when server status changes

**Key Features:**
- Periodic API status checking
- Visual indicators for online/offline status
- Graceful error handling for network issues
- Auto-reconnect attempts

### ErrorContainer.jsx

Displays error messages to the user.

**Props:**
- `message`: Error message to display
- `onRetry`: Function to retry the failed operation

**Key Features:**
- Formatted error display
- Retry functionality
- Clear user guidance

### LoadingIndicator.jsx

Shows a loading spinner during data fetching operations.

**Key Features:**
- Animated spinner
- Visual feedback during API calls
- Accessible loading indicator

### FeaturesSection.jsx

Displays key features of the application.

**Key Features:**
- Feature cards with icons
- Responsive layout
- Marketing content for the application

### Navbar.jsx

The application header/navigation bar.

**Key Features:**
- DIU branding
- Responsive navigation
- Mobile-friendly menu

### Footer.jsx

The application footer.

**Key Features:**
- Copyright information
- External links
- Version information

## Component Relationships

```
App.jsx
├── Navbar.jsx
├── Hero.jsx
│   └── ServerStatus.jsx
├── LoadingIndicator.jsx (conditional)
├── ErrorContainer.jsx (conditional)
├── ResultSection.jsx (conditional)
├── FeaturesSection.jsx
└── Footer.jsx
```

## Props Reference

### App.jsx
- No props (root component)

### Hero.jsx
```javascript
Hero.propTypes = {
  studentId: PropTypes.string.isRequired,
  setStudentId: PropTypes.func.isRequired,
  semesterId: PropTypes.string.isRequired,
  setSemesterId: PropTypes.func.isRequired,
  onSubmit: PropTypes.func.isRequired,
  serverOnline: PropTypes.bool.isRequired,
  setServerOnline: PropTypes.func.isRequired
};
```

### ResultSection.jsx
```javascript
ResultSection.propTypes = {
  result: PropTypes.object.isRequired,
  onPrint: PropTypes.func.isRequired,
  onNewSearch: PropTypes.func.isRequired
};
```

### ErrorContainer.jsx
```javascript
ErrorContainer.propTypes = {
  message: PropTypes.string.isRequired,
  onRetry: PropTypes.func.isRequired
};
```

### ServerStatus.jsx
```javascript
ServerStatus.propTypes = {
  onStatusChange: PropTypes.func.isRequired
};
```

## Component Styling

The application uses a combination of:

- **Bootstrap 5.3**: For responsive grid, forms, and UI components
- **Custom CSS**: In `assets/styles.css` for application-specific styling
- **React Icons**: For consistent icon usage throughout the UI

## Best Practices for Component Development

1. **Keep components focused**: Each component should have a single responsibility
2. **Use PropTypes**: Define props with PropTypes for better documentation and debugging
3. **Maintain consistency**: Follow the established patterns when adding new components
4. **Consider performance**: Use React.memo for pure components to prevent unnecessary re-renders
5. **Handle errors gracefully**: Implement appropriate error handling in each component

---

Go back to [Home](Home) | Previous: [Application Architecture](Application-Architecture) | Next: [API Documentation](API-Documentation)