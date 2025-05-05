# User Guide

This guide provides instructions on how to use the DIU Result Lookup application to check your academic results from Daffodil International University.

## Accessing the Application

The DIU Result Lookup application is available at two URLs:

- **Main Site**: [https://diu.joynalbokhsho.me](https://diu.joynalbokhsho.me)
- **Cloudflare Pages** (faster performance): [https://diuresult.pages.dev](https://diuresult.pages.dev)

Choose either link to access the application.

## How to Look Up Your Results

### Step 1: Enter Your Student ID

1. Open the DIU Result Lookup application in your web browser
2. Locate the "Search Your Result" form
3. Enter your Student ID in the format "XXX-XX-XXX" (e.g., "251-12-345")

![Student ID Input](https://i.imgur.com/example1.png)

### Step 2: Select a Semester

1. Click on the semester dropdown menu
2. Select the semester for which you want to check your results
3. Available semesters include:
   - Spring 2022
   - Summer 2022
   - Fall 2022
   - Spring 2023
   - Summer 2023
   - Fall 2023
   - Spring 2024
   - Summer 2024
   - Fall 2024
   - Spring 2025

![Semester Selection](https://i.imgur.com/example2.png)

### Step 3: Submit Your Search

1. Click the "Find Results" button
2. Wait for the application to retrieve your results
3. A loading indicator will appear while the results are being fetched

![Find Results Button](https://i.imgur.com/example3.png)

## Understanding Your Results

### Student Information Section

This section displays your personal academic information:

- Full Name
- Student ID
- Program/Department
- Batch
- Faculty

### Semester Results Section

This section shows your performance for the selected semester:

- Semester Name and Year
- Semester GPA (on a scale of 4.00)
- Cumulative GPA (CGPA)

### Course Results Table

This table lists all courses taken during the selected semester with the following details:

- Course Code
- Course Title
- Credit Hours
- Letter Grade (e.g., A, A-, B+, etc.)
- Grade Point (on a scale of 4.00)

![Results Display](https://i.imgur.com/example4.png)

### Motivational Message

Below your results, you'll see a personalized motivational message based on your academic performance.

## Additional Features

### Printing Your Results

To print your results:

1. Click the "Print Results" button in the results section
2. The browser's print dialog will open
3. Select your printer and print settings
4. Click "Print" to generate a hard copy of your results

The printed version is optimized for A4 paper and includes all essential information.

### New Search

To look up another result:

1. Click the "New Search" button
2. The form will reset, allowing you to enter a different Student ID or Semester
3. Follow the same steps as before to find results

### Server Status Indicator

The application includes a server status indicator that shows whether the DIU API is currently online:

- **Green Indicator**: Server is online and operational
- **Red Indicator**: Server is offline or experiencing issues

If the server is offline, search functionality will be disabled until the server comes back online.

![Server Status Indicator](https://i.imgur.com/example5.png)

## Troubleshooting

### Common Error Messages

#### "No results found for Student ID in the selected semester"
- Verify that you entered the correct Student ID
- Confirm that you selected the correct semester
- Check if you have officially registered for the selected semester

#### "Failed to fetch results. The server might be down or experiencing issues"
- Wait a few minutes and try again
- Check your internet connection
- Verify that the server status indicator shows the server is online

#### "Network error. Please check your connection and try again"
- Check your internet connection
- Try using a different network if available
- Refresh the page and try again

### Retry Option

If you encounter an error, you can use the "Retry" button to attempt the search again without re-entering your information.

## Browser Compatibility

DIU Result Lookup works best on modern browsers including:

- Google Chrome (latest 2 versions)
- Mozilla Firefox (latest 2 versions)
- Microsoft Edge (latest 2 versions)
- Safari (latest 2 versions)

For the best experience, ensure your browser is updated to the latest version.

## Mobile and Tablet Usage

The application is fully responsive and works on:

- Smartphones (Android and iOS)
- Tablets
- Desktop computers

The interface will automatically adjust to your device's screen size for optimal viewing.

## Privacy Information

- Your student information and results are never stored on our servers
- All data is fetched directly from the DIU API when you perform a search
- Search queries are logged for diagnostic purposes but do not include personal data

## Need Help?

If you encounter any issues not covered in this guide:

1. Check if the DIU API server is online
2. Try refreshing the page or using a different browser
3. Contact the developer via the GitHub repository

---

Go back to [Home](Home) | Previous: [Deployment Guide](Deployment-Guide) | Next: [Contributing Guidelines](Contributing-Guidelines)