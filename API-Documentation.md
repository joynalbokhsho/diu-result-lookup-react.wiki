# API Documentation

DIU Result Lookup integrates with a custom API to retrieve student and result data. This document provides details about the API endpoints, request parameters, response formats, and integration methods.

## API Base URL

All API requests are made to:

```
https://diuapi.joynalbokhsho.me/api
```

## Endpoints

### 1. Student Information

Retrieves basic student information based on student ID.

**Endpoint:** `/studentInfo`

**Method:** GET

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| studentId | string | Yes | The ID of the student (e.g., "251-12-345") |

**Response Format:**

```json
{
  "studentId": "251-12-345",
  "studentName": "Student Name",
  "programName": "BSc in Computer Science & Engineering",
  "batchId": "51",
  "deptShortName": "CSE",
  "facultyName": "Faculty of Science and Information Technology"
}
```

**Example Request:**

```javascript
fetch('https://diuapi.joynalbokhsho.me/api/studentInfo?studentId=251-12-345')
  .then(response => response.json())
  .then(data => console.log(data));
```

### 2. Semester Result

Retrieves detailed semester results for a specific student and semester.

**Endpoint:** `/semesterResult`

**Method:** GET

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| studentId | string | Yes | The ID of the student (e.g., "251-12-345") |
| semesterId | string | Yes | The ID of the semester (e.g., "251" for Spring 2025) |

**Response Format:**

The response is an array of course objects:

```json
[
  {
    "studentId": "251-12-345",
    "semesterId": "251",
    "semesterName": "Spring",
    "semesterYear": "2025",
    "customCourseId": "CSE123",
    "courseTitle": "Introduction to Programming",
    "totalCredit": 3,
    "gradeLetter": "A",
    "pointEquivalent": 4.00,
    "cgpa": 3.85
  },
  // Additional course objects...
]
```

**Example Request:**

```javascript
fetch('https://diuapi.joynalbokhsho.me/api/semesterResult?semesterId=251&studentId=251-12-345')
  .then(response => response.json())
  .then(data => console.log(data));
```

### 3. API Status

Checks if the API server is currently online and operational.

**Endpoint:** `/status`

**Method:** GET

**Parameters:** None

**Response Format:**

```json
{
  "status": "online",
  "version": "1.0.0",
  "timestamp": "2025-05-05T12:00:00Z"
}
```

**Example Request:**

```javascript
fetch('https://diuapi.joynalbokhsho.me/api/status')
  .then(response => response.json())
  .then(data => console.log(data));
```

## Error Handling

The API returns standard HTTP status codes along with JSON error messages:

### Common Error Codes

| Status Code | Description |
|-------------|-------------|
| 400 | Bad Request - Invalid parameters |
| 404 | Not Found - Student or semester not found |
| 500 | Internal Server Error - Server-side issue |

### Error Response Format

```json
{
  "error": true,
  "message": "Descriptive error message",
  "code": 404
}
```

## Integration Examples

### Fetching Student Info and Results

```javascript
// Student info fetch
async function fetchStudentInfo(studentId) {
  try {
    const response = await fetch(`https://diuapi.joynalbokhsho.me/api/studentInfo?studentId=${studentId}`);
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Error fetching student info:", error);
    return null;
  }
}

// Results fetch
async function fetchSemesterResult(studentId, semesterId) {
  try {
    const response = await fetch(`https://diuapi.joynalbokhsho.me/api/semesterResult?semesterId=${semesterId}&studentId=${studentId}`);
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Error fetching results:", error);
    return null;
  }
}
```

### Checking Server Status

```javascript
async function checkServerStatus() {
  try {
    const response = await fetch('https://diuapi.joynalbokhsho.me/api/status');
    
    if (!response.ok) {
      return false;
    }
    
    const data = await response.json();
    return data.status === 'online';
  } catch (error) {
    console.error("Error checking server status:", error);
    return false;
  }
}
```

## Rate Limiting

The API implements rate limiting to prevent abuse:

- 60 requests per minute per IP address
- 1000 requests per day per IP address

Exceeding these limits will result in a 429 (Too Many Requests) response.

## Data Processing

When integrating with the API, you'll typically need to:

1. Fetch student information first to get basic student details
2. Fetch semester results using student ID and semester ID
3. Process the course array to calculate statistics (e.g., GPA)
4. Handle potential errors gracefully with user-friendly messages

## Security Considerations

- The API doesn't require authentication but may implement it in the future
- All requests should be made over HTTPS
- Do not store sensitive student data client-side for extended periods

---

Go back to [Home](Home) | Previous: [Component Documentation](Component-Documentation) | Next: [Deployment Guide](Deployment-Guide)