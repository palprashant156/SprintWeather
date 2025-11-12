# Weather Widget

A modern, responsive weather widget built with vanilla JavaScript that demonstrates best practices for working with APIs, async/await patterns, and DOM manipulation.

## 🌤️ Features

- **City Search** – Search for weather data by entering any city name
- **Real-time Weather Data** – Displays current temperature, weather conditions, humidity, wind speed, and "feels like" temperature
- **Temperature Unit Toggle** – Switch between Celsius (°C) and Fahrenheit (°F) with instant conversion
- **Error Handling** – User-friendly error messages for invalid cities and network issues
- **Loading States** – Visual feedback while fetching data
- **Responsive Design** – Works seamlessly on desktop, tablet, and mobile devices
- **No API Key Required** – Uses Open-Meteo's free, public weather APIs
- **CORS-Enabled** – Works directly in the browser without backend proxies

## 🚀 Quick Start

1. **Open the Application**
   - Simply open `index.html` in your web browser
   - No installation, dependencies, or build tools required

2. **Search for a City**
   - Type a city name in the search input field
   - Press Enter or click the Search button
   - Weather data will be fetched and displayed instantly

3. **Toggle Temperature Units**
   - Click the C/F toggle button to switch between units
   - All temperatures update automatically
   - Your preference is maintained across searches

## 🛠️ Technical Details

### Technologies Used

- **HTML5** – Semantic markup for accessibility
- **CSS3** – Responsive layout with Flexbox
- **Vanilla JavaScript** – No frameworks or dependencies
  - `fetch()` API for HTTP requests
  - `async/await` for clean asynchronous code
  - Promise-based error handling

### APIs Used

#### Open-Meteo Geocoding API
- **Endpoint:** `https://geocoding-api.open-meteo.com/v1/search`
- **Purpose:** Convert city names to geographic coordinates
- **Free Tier:** ✅ Unlimited requests, no API key required
- **Response:** Returns latitude, longitude, and city details

#### Open-Meteo Weather Forecast API
- **Endpoint:** `https://api.open-meteo.com/v1/forecast`
- **Purpose:** Fetch current weather conditions for a location
- **Parameters:**
  - `latitude` and `longitude` – Location coordinates
  - `current` – Requested weather parameters
  - `timezone` – Auto-detected from location
- **Free Tier:** ✅ Unlimited requests, no API key required
- **Response:** Current weather data with automatic timezone handling

### Code Structure

```
weather-widget/
├── index.html          # Main HTML file (includes CSS and JS)
└── README.md          # This file
```

### Key Functions

#### `async searchCity(cityName)`
- Takes a city name as input
- Calls the Geocoding API to get coordinates
- Triggers weather data fetch
- Handles city not found errors

#### `async fetchWeather(latitude, longitude)`
- Fetches current weather for given coordinates
- Automatically detects timezone
- Returns weather data object
- Handles network errors

#### `displayWeather(data)`
- Updates the DOM with weather information
- Applies proper formatting and units
- Displays weather emoji based on conditions
- Shows loading/error states

#### `toggleUnit()`
- Switches between Celsius and Fahrenheit
- Converts all displayed temperatures
- Updates unit labels
- Maintains state across searches

#### `convertTemperature(celsius, toUnit)`
- Converts between temperature units
- Formula: °F = (°C × 9/5) + 32
- Returns properly formatted value

### Temperature Unit Conversion

The widget supports two temperature units:

| Unit | Label | Formula |
|------|-------|---------|
| Celsius | °C | Source unit (no conversion) |
| Fahrenheit | °F | (°C × 9/5) + 32 |

## 📱 Browser Compatibility

- Chrome/Edge 55+
- Firefox 52+
- Safari 11+
- Opera 42+
- Mobile browsers (iOS Safari, Chrome Mobile)

**Note:** Requires support for:
- `fetch()` API
- `async/await` syntax
- ES6 features (arrow functions, template literals, const/let)

## 🎨 Features Breakdown

### Weather Display
- **Temperature** – Large, prominent display in selected unit
- **Feels Like** – Apparent temperature for comfort perception
- **Weather Condition** – Text description with emoji indicator
- **Humidity** – Relative humidity percentage
- **Wind Speed** – Speed in km/h or mph (based on location)
- **Pressure** – Atmospheric pressure in hPa
- **Location** – City name and timezone
- **Last Updated** – Timestamp of data fetch

### Error Handling

The widget gracefully handles multiple error scenarios:

- **City Not Found** – "City not found. Please try another search."
- **Network Error** – "Failed to fetch weather data. Please check your connection."
- **Invalid Input** – Validates city name before API call
- **Empty Search** – Prevents searches with empty input

### Weather Emoji Mapping

| Weather Code | Condition | Emoji |
|--------------|-----------|-------|
| 0, 1 | Clear/Sunny | ☀️ |
| 2, 3 | Cloudy | ☁️ |
| 45, 48 | Foggy | 🌫️ |
| 51-67 | Rainy | 🌧️ |
| 71-77 | Snowy | ❄️ |
| 80, 81, 82 | Rain Showers | 🌧️ |
| 85, 86 | Snow Showers | ❄️ |
| 95, 96, 99 | Thunderstorm | ⛈️ |

## 📝 Usage Example

```javascript
// Search for weather
const cityInput = "London";
searchCity(cityInput);
// Fetches geocoding data, then weather data
// Displays results in the widget

// Toggle temperature unit
toggleUnit();
// Switches from °C to °F or vice versa

// Convert temperature programmatically
const fahrenheit = convertTemperature(20, "F");
// Returns: 68
```

## 🔒 Privacy & Security

- **No Data Collection** – The widget doesn't store or transmit any user data
- **No Backend Required** – All API calls go directly from browser to Open-Meteo
- **No API Keys** – Uses public, free APIs with no secrets exposed
- **CORS-Enabled** – Requests work directly in the browser
- **No Tracking** – No analytics or third-party tracking

## 📜 Attribution & License

This project uses the **Open-Meteo Weather API**, which is free and open-source.

**Attribution Required:** Per the CC BY 4.0 license, please include:
> "Weather data by [Open-Meteo.com](https://open-meteo.com/)"

**Open-Meteo License:** [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)

## 🚀 Future Enhancements

Potential features to extend the widget:

- **Search History** – Remember recently searched cities
- **Favorites** – Save favorite locations for quick access
- **5-Day Forecast** – Extended weather forecast
- **Hourly Forecast** – Hour-by-hour weather breakdown
- **Multiple Languages** – Translate weather descriptions
- **LocalStorage** – Persist user preferences
- **Geolocation** – Auto-fetch weather for user's location
- **Weather Alerts** – Notify for severe weather conditions
- **Dark Mode** – Theme toggle for visual preferences
- **Advanced Metrics** – UV index, air quality, pollen count
- **Chart Visualization** – Temperature trends over time

## 🐛 Troubleshooting

### Weather data not loading
- Check internet connection
- Verify the city name is spelled correctly
- Try a major city name (e.g., "London" instead of a small town)
- Check browser console for error messages

### Temperature not converting
- Ensure JavaScript is enabled in your browser
- Try toggling the C/F button again
- Refresh the page and search again

### "City not found" error
- Try alternative spellings or nearby major cities
- Use English city names (API supports English queries)
- Check if the city name is accurate

## 📚 Learning Resources

This project demonstrates several important concepts:

- **Async/Await** – Modern JavaScript asynchronous patterns
- **Fetch API** – Making HTTP requests from the browser
- **Error Handling** – Try-catch blocks and promise rejection handling
- **DOM Manipulation** – Updating HTML elements dynamically
- **Responsive Design** – CSS Flexbox for mobile-friendly layouts
- **API Integration** – Working with third-party REST APIs
- **User Experience** – Loading states, error messages, smooth interactions

## 💡 Tips for Developers

1. **Extend the Widget** – Fork this code and add more features
2. **Mobile First** – Design starts mobile, scales up to desktop
3. **No Dependencies** – Pure JavaScript makes it lightweight and fast
4. **Accessible** – Semantic HTML improves screen reader support
5. **Fast** – No build process, runs immediately in browser

## 📞 Support

For issues with the Open-Meteo API:
- [Open-Meteo Documentation](https://open-meteo.com/en/docs)
- [Open-Meteo GitHub](https://github.com/open-meteo/open-meteo)

For browser compatibility:
- [MDN Web Docs - Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN Web Docs - Async/Await](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Promises)

## 📄 License

This Weather Widget is released under the MIT License. You are free to use, modify, and distribute this code.

**Attribution to Open-Meteo** is required per their CC BY 4.0 license (see Attribution & License section above).

---

**Built with ❤️ using Vanilla JavaScript**

Last Updated: November 2025