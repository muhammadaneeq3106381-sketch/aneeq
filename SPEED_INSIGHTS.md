# Vercel Speed Insights Configuration

This project has been configured with Vercel Speed Insights to track and monitor Web Vitals performance metrics.

## What is Speed Insights?

Speed Insights provides real-time performance monitoring for your web application, tracking metrics like:
- Largest Contentful Paint (LCP)
- First Input Delay (FID)
- Cumulative Layout Shift (CLS)
- First Contentful Paint (FCP)
- Time to First Byte (TTFB)
- Interaction to Next Paint (INP)

## Implementation

### Package Installation
The `@vercel/speed-insights` package has been added to the project dependencies:

```json
"dependencies": {
  "@vercel/speed-insights": "^2.0.0"
}
```

### EJS Template Integration

A reusable partial has been created at `views/partials/speed-insights.ejs` that contains the Speed Insights tracking script.

To enable Speed Insights on any page, include this partial in your EJS template's `<head>` section:

```ejs
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><%= title %></title>
  
  <!-- Vercel Speed Insights -->
  <%- include('partials/speed-insights') %>
  
  <!-- Other head content -->
</head>
<body>
  <!-- Page content -->
</body>
</html>
```

### How It Works

1. The partial injects a small inline script that initializes the Speed Insights queue
2. It loads the tracking script asynchronously from `/_vercel/speed-insights/script.js`
3. The tracking script is automatically served by Vercel after deployment
4. Web Vitals data is collected from real user interactions and sent to Vercel

### Vercel Dashboard Setup

To view your Speed Insights data:

1. Deploy your application to Vercel
2. Navigate to your project in the Vercel dashboard
3. Go to the "Speed Insights" tab
4. Click "Enable" if not already enabled
5. After deployment, data will begin appearing as users visit your site

### Local Development

During local development, the Speed Insights script will not send data to Vercel. The tracking is only active when deployed to Vercel's platform.

### Important Notes

- Speed Insights requires your application to be deployed on Vercel
- The `/_vercel/speed-insights/*` routes are automatically created after enabling Speed Insights in your Vercel project settings
- Data appears in the dashboard within a few hours of user traffic
- The script is lightweight and loads asynchronously to minimize performance impact

## Documentation

For more information, refer to the official documentation:
- [Speed Insights Quickstart](https://vercel.com/docs/speed-insights/quickstart)
- [Speed Insights Dashboard](https://vercel.com/docs/speed-insights)

## Support

For issues or questions about Speed Insights, consult:
- [Vercel Documentation](https://vercel.com/docs)
- [Vercel Support](https://vercel.com/support)
