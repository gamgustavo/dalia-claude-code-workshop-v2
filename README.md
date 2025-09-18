# Static Website for AWS Amplify

This is a simple, responsive static website configured for deployment on AWS Amplify.

## Files Structure

- `index.html` - Main HTML file with hero section, navigation, and content sections
- `styles.css` - Responsive CSS styling with mobile-first design
- `amplify.yml` - AWS Amplify build configuration
- `redirects.json` - Redirect rules in JSON format
- `_redirects` - Alternative redirect rules format
- `customHttp.yml` - Custom HTTP headers for security and caching

## Features

- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Modern gradient hero section
- ✅ Smooth scrolling navigation
- ✅ Mobile hamburger menu
- ✅ Optimized for AWS Amplify hosting
- ✅ Security headers configured
- ✅ Cache control optimization
- ✅ SEO-friendly redirect rules

## Deployment to AWS Amplify

### Option 1: Using Git Repository

1. Push this code to a GitHub, GitLab, or Bitbucket repository
2. Go to AWS Amplify Console
3. Click "New app" → "Host web app"
4. Connect your repository
5. Amplify will automatically detect the `amplify.yml` configuration
6. Click "Save and deploy"

### Option 2: Manual Deployment

1. Go to AWS Amplify Console
2. Click "New app" → "Host web app"
3. Choose "Deploy without Git provider"
4. Drag and drop your project folder or upload a ZIP file
5. Deploy

### Option 3: Using AWS CLI

```bash
# Install Amplify CLI if not already installed
npm install -g @aws-amplify/cli

# Initialize Amplify in your project
amplify init

# Add hosting
amplify add hosting

# Choose "Hosting with Amplify Console"
# Choose "Manual deployment"

# Publish
amplify publish
```

## Configuration Details

### Build Configuration (`amplify.yml`)
- No build step required (static files)
- Serves all files from root directory
- Custom cache headers for optimal performance

### Redirect Rules
- Default document: `index.html`
- Section redirects (e.g., `/about` → `/#about`)
- 404 fallback to index page
- SEO-friendly URL handling

### Security Headers
- Strict-Transport-Security (HSTS)
- X-Frame-Options (Clickjacking protection)
- X-Content-Type-Options (MIME sniffing protection)
- X-XSS-Protection (XSS attack protection)
- Referrer-Policy (Privacy protection)

### Cache Strategy
- HTML: No cache (always fresh)
- CSS/JS: Immutable (1 year cache)
- Images: 1 day client cache, 1 year CDN cache
- Fonts: Immutable (1 year cache)

## Post-Deployment

After deployment, your site will be available at:
- `https://[branch-name].[app-id].amplifyapp.com`

You can add a custom domain through the Amplify Console:
1. Go to your app in Amplify Console
2. Click "Domain management"
3. Add your custom domain
4. Follow DNS configuration instructions

## Local Development

To view the site locally:
1. Open `index.html` in a web browser
2. Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js (if http-server is installed)
   npx http-server
   ```

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)