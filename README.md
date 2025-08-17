# Weather Forecast App

A beautiful, responsive weather application that provides real-time weather information for any city worldwide. Built with vanilla JavaScript and featuring a modern glassmorphism design with animated gradients.

## 🌤️ Live Demo

**[Try the app here →](https://rumman05.github.io/Weather-App/)**

## ✨ Features

- **Real-time weather data** from Visual Crossing Weather API
- **Beautiful animated UI** with glassmorphism effects and gradient backgrounds
- **Responsive design** that works on desktop, tablet, and mobile devices
- **Comprehensive weather information** including temperature, feels-like temperature, humidity, and conditions
- **Weather icons** that match current conditions and time of day
- **Loading states** and error handling for better user experience
- **Temperature conversion** from Fahrenheit to Celsius

## 📱 What You'll See

The app displays:
- Current location and date
- Weather conditions with appropriate icons
- Current temperature and "feels like" temperature
- Humidity percentage
- Dynamic weather icons based on conditions and time of day

## 🛠️ Technologies Used

- **HTML5** - Semantic markup structure
- **CSS3** - Advanced styling with animations, gradients, and glassmorphism
- **JavaScript (ES6+)** - Modern JavaScript with modules, async/await, and error handling
- **Visual Crossing Weather API** - Real-time weather data
- **Google Fonts** - Inter font family for typography
- **GitHub Pages** - Deployment and hosting

## 🚀 Getting Started

### Prerequisites

- A modern web browser that supports ES6 modules
- A Visual Crossing Weather API key (free tier available)
- A local development server (like Live Server for VS Code)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/rumman05/Weather-App.git
   cd Weather-App
   ```

2. **Get a Weather API key**:
   - Sign up at [Visual Crossing Weather](https://www.visualcrossing.com/weather-api)
   - Get your free API key from the dashboard

3. **Configure the API key**:
   - Open `Weather.js`
   - Replace the API key in the fetch URL with your own:
   ```javascript
   const response = await fetch(`https://weather.visualcrossing.com/VisualCrossingWebServices/rest/services/timeline/${encodeURIComponent(city)}?key=YOUR_API_KEY_HERE`);
   ```

4. **Set up the file structure**:
   ```
   weather-app/
   ├── index.html (use template.html as base)
   ├── index.js
   ├── Weather.js
   ├── Display.js
   ├── styles.css
   └── images/
       ├── partially-cloudy.png
       ├── partially-cloudy-night.png
       ├── cloudy.png
       ├── snow.png
       ├── snow-day.png
       ├── snow-night.png
       ├── rain.png
       ├── day-shower.png
       ├── night-shower.png
       ├── fog.png
       ├── thunder-rain.png
       ├── thunder-day.png
       ├── thunder-night.png
       ├── wind.png
       ├── clear-day.png
       └── clear-night.png
   ```

5. **Add weather icons**:
   - Download weather icons for all the conditions listed above
   - Place them in the `images/` folder with the exact filenames shown

6. **Update HTML**:
   - Copy the content from `template.html` to create your `index.html`
   - Add a script tag to import your `index.js`:
   ```html
   <script type="module" src="index.js"></script>
   ```

7. **Run the application**:
   - Use a local development server (required for ES6 modules)
   - Open `index.html` in your browser via the server

## 📁 File Structure

- **`index.html`** - Main HTML structure with form and title
- **`index.js`** - Main application logic and event handling
- **`Weather.js`** - Weather API integration and data processing
- **`Display.js`** - UI rendering functions for weather display, loading, and error states
- **`styles.css`** - All styling including animations, responsive design, and glassmorphism effects
- **`images/`** - Weather condition icons

## API Integration

The app uses the Visual Crossing Weather API which provides:
- Current weather conditions
- Temperature data (converted from Fahrenheit to Celsius)
- Humidity information
- Weather icons based on conditions and time of day
- Location information

### Error Handling

The application includes comprehensive error handling for:
- Invalid city names (400 error)
- API key issues (401 error)
- Rate limiting (429 error)
- Network connectivity issues
- Incomplete weather data

## 🔧 Customization

### Styling
- Modify the gradient colors in `styles.css` under the `body` background property
- Adjust the glassmorphism effects by changing `backdrop-filter` and `rgba` values
- Update typography by changing the Google Fonts import

### Weather Icons
- Replace icons in the `images/` folder with your preferred weather icon set
- Ensure filenames match exactly what's referenced in `Display.js`

### API Configuration
- Switch to a different weather API by modifying the fetch URL and data processing in `Weather.js`
- Add additional weather parameters by extending the weather object structure

## Browser Support

- **Modern browsers** with ES6 module support
- **Chrome 61+**
- **Firefox 60+**
- **Safari 10.1+**
- **Edge 16+**

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## ⚠️ Troubleshooting

### Common Issues

**"Module not found" errors:**
- Ensure you're running the app through a local server, not opening the HTML file directly
- Check that all file paths are correct and case-sensitive

**API key errors:**
- Verify your API key is correctly inserted in `Weather.js`
- Check that your API key hasn't exceeded its free tier limits

**Weather icons not displaying:**
- Confirm all icon files exist in the `images/` folder with exact filenames
- Check browser console for 404 errors on missing images

**Styling issues:**
- Ensure `styles.css` is properly linked in your HTML
- Check that the Google Fonts import is working

For additional help, check the browser console for error messages and ensure all files are properly linked and accessible.
