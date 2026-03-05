Local Retail Website – FastAPI + SQLite
Project Overview
This is a full-stack local retail system built using:
• FastAPI (Backend API)
• SQLite (Database)
• Vanilla JavaScript (Frontend)
• HTML & CSS
Features
• Register Customers
• Load All Products
• Filter Products by Category
• Full API Integration
How to Run
1. Install dependencies:
pip install fastapi uvicorn
2. Run backend:
uvicorn api_app:app --reload
3. Open another terminal inside the static folder:
python -m http.server 5500
4. Open browser:
http://127.0.0.1:5500
