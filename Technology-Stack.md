# 🛠️ Technology Stack

Rent Radar relies on a modern, modular architecture utilizing the following technologies:

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Backend** | Python, FastAPI | Main API and logic handling. |
| **Scraping** | BeautifulSoup4, Requests | Parsing HTML and handling HTTP requests. |
| **Database** | MongoDB Atlas | NoSQL database for storing unstructured listing data. |
| **Orchestration** | Apache Airflow 2.8.1 | Scheduling and monitoring scraping pipelines. |
| **Frontend** | React.js | User interface for the dashboard. |
| **Web Server** | Nginx | Reverse proxy and serving static files. |
| **Notifications** | Telegram Bot API | Delivery channel for alerts. |
| **Infrastructure** | Docker, Docker Compose | Containerization for consistent environments. |

## Architecture Overview
The system uses a **Modular Architecture** where the FastAPI backend communicates with the React frontend via REST, while Nginx handles the routing. Airflow runs independently to trigger the Python scripts that populate the MongoDB database.