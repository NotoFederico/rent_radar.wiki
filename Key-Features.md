# ✨ Key Features

Rent Radar is built to automate the apartment hunting process. Below are the core capabilities of the system:

## 🔍 Automated Web Scraping
Monitors specific neighborhoods with custom filters including:
- Location
- Price range
- Surface area
- Parking availability

## 📱 Notifications & Alerts
- **Telegram Integration:** Get instant alerts on your phone for new listings.
- **Price Changes:** Receive updates if a tracked property increases or decreases in price.

## 📊 Data & Visualization
- **Persistent Storage:** Uses MongoDB to keep historical data for trend analysis.
- **Interactive Dashboard:** Visualizes property listings and market trends in real-time.

## ⚙️ Orchestration & Infrastructure
- **Airflow Orchestration:** Scheduled scraping jobs with configurable intervals.
- **Currency Conversion:** Automatic ARS/USD conversion with validation.
- **Fully Dockerized:** Easy one-command deployment using `docker-compose`.