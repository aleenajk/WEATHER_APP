# Weather App

A simple **weather application** built with **Python** and **Flask** that fetches **real-time weather data** using the [OpenWeather API](https://openweathermap.org/).  
The user provides a **city name, state code, and country name**, and the app displays the current weather.

---

## Features
- Get real-time weather by city, state, and country
- Displays:
  - Temperature (°C)
  - Weather condition (e.g., Clear, Clouds, Rain)
  - Short description (e.g., scattered clouds, light rain)
  - Weather icon
- Built with a **Flask backend** and **HTML frontend**
- Uses **OpenWeather Geocoding API** to fetch latitude & longitude

---

## Technologies Used
- Python
- Flask
- Requests
- Python-dotenv
- HTML / CSS
- OpenWeather API

---

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/aleenajk/WEATHER_APP.git
   cd WEATHER_APP
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Linux/macOS
   venv\Scripts\activate      # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   - Create a `.env` file in the project root  
   - Add your [OpenWeather API key](https://openweathermap.org/api):
     ```
     API_KEY=your_api_key_here
     ```

5. **Run the Flask app**
   ```bash
   python app.py
   ```

6. **Open your browser**
   ```
   http://127.0.0.1:5000
   ```

---

## Sample Location Inputs

The app expects location input in the format:

```
city, STATE_CODE, COUNTRY_NAME
```

### Examples

#### India
- Bengaluru, KA, India
- Mumbai, MH, India
- Delhi, DL, India
- Kolkata, WB, India
- Chennai, TN, India
- Hyderabad, TG, India
- Pune, MH, India
- Jaipur, RJ, India

#### United States
- New York, NY, United States
- Los Angeles, CA, United States
- Chicago, IL, United States
- Houston, TX, United States
- Phoenix, AZ, United States
- Seattle, WA, United States
- Miami, FL, United States
- Dallas, TX, United States

#### United Kingdom
- London, ENG, United Kingdom
- Manchester, ENG, United Kingdom
- Birmingham, ENG, United Kingdom
- Liverpool, ENG, United Kingdom
- Leeds, ENG, United Kingdom

#### Canada
- Toronto, ON, Canada
- Vancouver, BC, Canada
- Montreal, QC, Canada
- Calgary, AB, Canada
- Ottawa, ON, Canada

#### Australia
- Sydney, NSW, Australia
- Melbourne, VIC, Australia
- Brisbane, QLD, Australia
- Perth, WA, Australia
- Adelaide, SA, Australia

---

## License
This project is open source and free to use.
