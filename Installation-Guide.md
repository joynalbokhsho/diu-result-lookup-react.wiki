# Installation Guide

This guide will walk you through the process of setting up the DIU Result Lookup application for local development.

## Prerequisites

Before you begin, make sure you have the following installed on your system:

- **Node.js** (v14+) - [Download Node.js](https://nodejs.org/)
- **npm** (v6+) or **yarn** (v1.22+) - npm comes with Node.js, or you can [install Yarn](https://yarnpkg.com/getting-started/install)
- **Git** - [Download Git](https://git-scm.com/downloads)

## Step 1: Clone the Repository

```bash
git clone https://github.com/joynalbokhsho/diu-result-lookup-react.git
cd diu-result-lookup-react
```

## Step 2: Install Dependencies

Using npm:

```bash
npm install
```

Or using Yarn:

```bash
yarn install
```

This will install all required dependencies listed in `package.json`.

## Step 3: Configure Environment Variables (Optional)

The application works with default settings, but you can customize certain aspects by creating a `.env` file in the root directory:

```
REACT_APP_API_URL=https://diuapi.joynalbokhsho.me/api
REACT_APP_DISCORD_WEBHOOK=your_discord_webhook_url
```

## Step 4: Start the Development Server

Using npm:

```bash
npm start
```

Or using Yarn:

```bash
yarn start
```

This will start the development server and open the application in your default web browser at [http://localhost:3000](http://localhost:3000).

## Step 5: Build for Production

When you're ready to build the application for production, run:

Using npm:

```bash
npm run build
```

Or using Yarn:

```bash
yarn build
```

This creates a `build` directory with optimized production files.

## Troubleshooting

### Common Issues

1. **Node.js version conflicts**
   - Solution: Use [nvm (Node Version Manager)](https://github.com/nvm-sh/nvm) to manage Node versions

2. **Port already in use**
   - Solution: Change the port by setting the `PORT` environment variable:
     ```bash
     PORT=3001 npm start
     ```

3. **API connectivity issues**
   - Solution: Check the server status at [https://diuapi.joynalbokhsho.me/api/status](https://diuapi.joynalbokhsho.me/api/status)

4. **Package installation errors**
   - Solution: Delete the `node_modules` folder and `package-lock.json` file, then run `npm install` again

## Development Best Practices

1. **Branch Management**
   - Always create feature branches from `main`
   - Use descriptive branch names (e.g., `feature/add-dark-mode`)

2. **Code Style**
   - Follow the existing code style for consistency
   - Use ES6+ features where appropriate
   - Document complex functions with comments

3. **Testing**
   - Run tests with `npm test` before submitting pull requests
   - Add new tests for new functionality

## Next Steps

After installation, you might want to:

1. Explore the [Application Architecture](Application-Architecture)
2. Understand the [Component Documentation](Component-Documentation)
3. Learn about the [API Documentation](API-Documentation)

---

Go back to [Home](Home) | Previous: [Features](Features) | Next: [Application Architecture](Application-Architecture)