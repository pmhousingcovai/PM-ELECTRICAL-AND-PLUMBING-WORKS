# PM Electrical and Plumbing Works

Professional electrical and plumbing services web application.

## 🚀 Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Service Showcase**: Display of all electrical and plumbing services offered
- **Modern UI**: Clean and professional design with smooth animations
- **Performance Monitoring**: Integrated with Vercel Speed Insights for real-time performance tracking

## 📊 Vercel Speed Insights

This project is configured with **Vercel Speed Insights** to monitor and track real user performance metrics. Speed Insights provides:

- Real User Monitoring (RUM) data
- Core Web Vitals tracking
- Performance scores and metrics
- Detailed performance analytics in the Vercel dashboard

### How It Works

Speed Insights is integrated using the vanilla JavaScript approach:

1. **Initialization Script** (in `<head>`):
   ```html
   <script>
     window.si = window.si || function () { 
       (window.siq = window.siq || []).push(arguments); 
     };
   </script>
   ```

2. **Speed Insights Script** (loaded asynchronously):
   ```html
   <script defer src="/_vercel/speed-insights/script.js"></script>
   ```

### Viewing Speed Insights Data

After deploying to Vercel:
1. Go to your Vercel dashboard
2. Select your project
3. Navigate to the "Speed Insights" tab
4. View real-time performance metrics and Core Web Vitals

## 🛠️ Deployment

This project is designed to be deployed on Vercel:

### Option 1: Deploy with Vercel CLI
```bash
# Install Vercel CLI globally
npm i -g vercel

# Deploy
vercel
```

### Option 2: Deploy via Git Integration
1. Push your code to GitHub
2. Import the repository in Vercel
3. Vercel will automatically detect the configuration and deploy

### Option 3: Deploy Button
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/pmhousingcovai/PM-ELECTRICAL-AND-PLUMBING-WORKS)

## 📁 Project Structure

```
.
├── index.html          # Main application file with Speed Insights integration
├── vercel.json         # Vercel deployment configuration
└── README.md          # Project documentation
```

## 🔧 Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with flexbox and grid
- **JavaScript**: Interactive functionality
- **Vercel Speed Insights**: Performance monitoring
- **Vercel**: Hosting and deployment platform

## 📝 Configuration Files

### vercel.json
Configures the Vercel deployment with:
- Static file serving
- Security headers
- Routing rules

## 🎨 Customization

To customize the application:

1. **Update Content**: Edit the service descriptions in `index.html`
2. **Modify Styling**: Adjust the CSS in the `<style>` section
3. **Add Features**: Include additional JavaScript functionality as needed

## 📈 Performance

With Vercel Speed Insights enabled, you can:
- Monitor real user performance metrics
- Track Core Web Vitals (LCP, FID, CLS)
- Identify performance bottlenecks
- Optimize user experience based on real data

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available for use.

## 📞 Support

For questions or support, please open an issue in the repository.

---

**Note**: Speed Insights data will only be available after deploying to Vercel and receiving real user traffic.
