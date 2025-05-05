# Deployment Guide

This guide will walk you through the process of deploying the DIU Result Lookup application to different hosting platforms.

## Prerequisites

Before deploying, ensure you have:

1. A complete build of the application using `npm run build`
2. Git configured with appropriate credentials
3. Node.js and npm/yarn installed

## Deployment Options

DIU Result Lookup is designed to be easily deployed to various static hosting platforms. The project is currently configured for:

1. GitHub Pages
2. Cloudflare Pages

## GitHub Pages Deployment

GitHub Pages is a convenient way to host your application directly from your GitHub repository.

### Automated Deployment

The project is configured with gh-pages for simple deployment:

1. Ensure your GitHub repository is correctly set up in your package.json:

```json
{
  "name": "diu-result-lookup",
  "version": "2.0.1",
  "private": true,
  "homepage": "https://yourusername.github.io/diu-result-lookup-react",
  ...
}
```

2. Run the deploy script:

```bash
npm run deploy
```

This script:
- Runs a production build
- Pushes the build to the gh-pages branch
- Makes the site available at your GitHub Pages URL

### Manual Deployment

If you prefer manual deployment:

1. Build the application:

```bash
npm run build
```

2. Initialize a git repository in the build directory:

```bash
cd build
git init
git add .
git commit -m "Deploy to GitHub Pages"
```

3. Push to the gh-pages branch:

```bash
git push -f https://github.com/yourusername/diu-result-lookup-react.git main:gh-pages
```

## Cloudflare Pages Deployment

Cloudflare Pages offers fast global hosting with automatic HTTPS and continuous deployment.

### Setting up Cloudflare Pages:

1. Sign in to your Cloudflare dashboard
2. Navigate to Pages and click "Create a project"
3. Connect your GitHub account and select the repository
4. Configure build settings:
   - Framework preset: Create React App
   - Build command: `npm run build`
   - Build output directory: `build`
5. Click "Save and Deploy"

### Custom Domain Configuration:

1. In your Cloudflare Pages project, go to "Custom domains"
2. Click "Set up a custom domain"
3. Enter your domain (e.g., `diuresult.example.com`)
4. Follow the provided instructions to update DNS settings

## Redirects Configuration

The application includes a `_redirects` file in the public directory to handle client-side routing:

```
/* /index.html 200
```

This configuration ensures that all routes redirect to index.html, allowing React Router to handle client-side routing.

## Environment Variables

For production deployments, consider setting appropriate environment variables:

- `REACT_APP_API_URL`: API endpoint URL
- `REACT_APP_DISCORD_WEBHOOK`: Discord webhook URL for logging (if used)

### Setting Environment Variables on Cloudflare Pages:

1. Go to your Cloudflare Pages project
2. Navigate to Settings > Environment variables
3. Add the required environment variables
4. Trigger a new deployment

### Setting Environment Variables on GitHub Pages:

Since GitHub Pages doesn't have a built-in environment variable system, you'll need to:
1. Create a `.env.production` file with your variables
2. Ensure this file is included in the build process but not tracked in git

## Deployment Best Practices

1. **Test Before Deploying**: Always run a local production build and test it before deploying
   ```bash
   npm run build
   npx serve -s build
   ```

2. **Version Control**: Tag releases using semantic versioning
   ```bash
   git tag -a v2.0.1 -m "Release 2.0.1"
   git push origin v2.0.1
   ```

3. **CI/CD**: Consider implementing a continuous integration/continuous deployment pipeline
   - GitHub Actions can automate the deployment process
   - Netlify and Vercel are also excellent alternatives with automatic deployment

4. **Monitoring**: Set up basic monitoring for your deployed application
   - Cloudflare Analytics if using Cloudflare Pages
   - Google Analytics for user behavior tracking

## Troubleshooting Common Deployment Issues

### Blank Page After Deployment
- Check if the `homepage` in package.json is correctly set
- Verify that the `PUBLIC_URL` environment variable is set correctly
- Ensure the `_redirects` file is properly included in the build

### API Connection Issues
- Check CORS configuration on the API server
- Verify that the API URL is correctly set in environment variables
- Test the API endpoints directly to confirm they're accessible

### Assets Not Loading
- Check network tab in developer tools for 404 errors
- Confirm that assets have the correct paths in the build
- Verify that the CDN is correctly configured if using one

### Performance Issues
- Run Lighthouse audits to identify performance bottlenecks
- Optimize images and other assets
- Implement code splitting if not already done
- Consider using a CDN for better global performance

---

Go back to [Home](Home) | Previous: [API Documentation](API-Documentation) | Next: [User Guide](User-Guide)