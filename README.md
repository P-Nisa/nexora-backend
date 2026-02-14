# NEXORA - AI-Powered Public Transport Routing System

An intelligent routing system that provides optimized public transport routes using real-time data and AI-based travel time prediction.

## 🚀 Features

- **AI-Powered Predictions**: Machine learning models predict realistic travel times
- **Multi-Modal Transport**: Bus, Metro, Auto, and Walking routes
- **Real-Time Traffic**: Dynamic routing based on current conditions
- **Interactive Maps**: Leaflet-powered map visualization
- **Route Optimization**: Dijkstra and A* algorithms for optimal paths
- **User Preferences**: Customize by transport mode, walking distance, and transfers
- **Historical Data**: Track and improve predictions over time

## 📋 Prerequisites

- **Docker & Docker Compose** (recommended)
- OR manually:
  - Python 3.11+
  - Node.js 18+
  - PostgreSQL 14+
  - Redis (optional)

## 🛠️ Installation & Setup

### Option 1: Docker Compose (Recommended)

1. **Clone the repository**
```bash
git clone <repository-url>
cd nexora
```

2. **Start all services**
```bash
docker-compose up -d
```

3. **Access the application**
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs

### Option 2: Manual Setup

#### Backend Setup

1. **Navigate to backend directory**
```bash
cd backend
```

2. **Create virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt --break-system-packages
```

4. **Setup PostgreSQL database**
```bash
# Create database
createdb nexora_db

# Run schema
psql -d nexora_db -f ../database/schema.sql

# Load seed data
psql -d nexora_db -f ../database/seed_data.sql
```

5. **Configure environment**
```bash
cp .env.example .env
# Edit .env with your database credentials
```

6. **Train initial ML model**
```bash
python ml/train_model.py --synthetic
```

7. **Start backend server**
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

#### Frontend Setup

1. **Navigate to frontend directory**
```bash
cd frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment**
```bash
# Create .env.local file
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
```

4. **Start development server**
```bash
npm run dev
```

5. **Access application**
```bash
open http://localhost:3000
```

## 📁 Project Structure

```
nexora/
├── backend/
│   ├── app/
│   │   ├── api/           # API endpoints
│   │   ├── models/        # Database models
│   │   ├── schemas/       # Pydantic schemas
│   │   ├── services/      # Business logic
│   │   └── utils/         # Utilities
│   ├── ml/                # Machine learning
│   └── requirements.txt
├── frontend/
│   └── src/
│       ├── app/           # Next.js pages
│       ├── components/    # React components
│       ├── services/      # API client
│       ├── types/         # TypeScript types
│       └── utils/         # Helper functions
├── database/
│   ├── schema.sql         # Database schema
│   └── seed_data.sql      # Sample data
└── docker-compose.yml
```

## 🔧 Configuration

### Backend Environment Variables

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/nexora_db

# API
API_HOST=0.0.0.0
API_PORT=8000

# ML Model
MODEL_PATH=ml/models/travel_time_model.pkl
ENABLE_AI_PREDICTION=True

# Routing
MAX_ROUTES=3
MAX_WALKING_DISTANCE=2.0
DELAY_THRESHOLD=5
```

### Frontend Environment Variables

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

## 🎯 Usage

### 1. Search for Routes

1. Open the application at http://localhost:3000
2. Select your starting point from the dropdown
3. Select your destination
4. (Optional) Configure preferences:
   - Preferred transport modes
   - Maximum walking distance
   - Minimize transfers
5. Click "Find Routes"

### 2. View Route Options

- See up to 3 optimized route options
- Each route shows:
  - AI-predicted travel time
  - Distance
  - Number of transfers
  - Transport modes used
  - Detailed step-by-step path

### 3. Explore on Map

- Click any route to view it on the interactive map
- See all stops and the complete route path
- Green marker = Starting point
- Red marker = Destination

### 4. API Documentation

Visit http://localhost:8000/docs for interactive API documentation

## 🧪 API Endpoints

### Routes
- `POST /api/v1/routes/search` - Search for routes
- `POST /api/v1/routes/save` - Save route for ML training
- `PUT /api/v1/routes/update` - Update with actual time
- `GET /api/v1/stops` - Get all stops

### Users
- `POST /api/v1/users` - Create user
- `GET /api/v1/users/{id}` - Get user
- `PUT /api/v1/users/{id}` - Update user

### Predictions
- `POST /api/v1/predict` - Get travel time prediction
- `GET /api/v1/model/info` - Get model information
- `POST /api/v1/model/train` - Trigger model training

## 🤖 Machine Learning

### Training the Model

```bash
# With synthetic data (for initial training)
python backend/ml/train_model.py --synthetic

# With real data (after collecting routes)
python backend/ml/train_model.py

# Specify model type
python backend/ml/train_model.py --model-type gradient_boosting
```

### Model Features

- Distance
- Time of day (morning, afternoon, evening, night)
- Day of week
- Number of transfers
- Traffic index
- Historical average time

### Model Types

- **Linear Regression**: Fast, simple baseline
- **Random Forest**: Better accuracy (default)
- **Gradient Boosting**: Highest accuracy, slower

## 🗺️ Routing Algorithms

### Dijkstra's Algorithm
- Finds shortest path by travel time
- Guarantees optimal solution
- Used for primary route

### A* Algorithm
- Heuristic-based pathfinding
- Faster than Dijkstra
- Uses geographic distance as heuristic
- Used for alternative routes

## 📊 Database Schema

### Core Tables

- **users**: User accounts and preferences
- **stops**: Transport stops with coordinates
- **edges**: Graph connections between stops
- **routes**: Historical route data for ML

## 🎨 Design System

The UI follows the mood board design with:

- **Colors**: Deep blue (#4169e1) to purple (#6b5eff) gradients
- **Effects**: Glass morphism, 3D spheres, floating animations
- **Typography**: Inter font family
- **Components**: Modern, minimal, with smooth transitions

## 🚧 Development

### Running Tests

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```

### Code Quality

```bash
# Backend linting
cd backend
black app/
flake8 app/

# Frontend linting
cd frontend
npm run lint
```

## 🐛 Troubleshooting

### Database Connection Issues

```bash
# Check PostgreSQL is running
pg_isready

# Verify database exists
psql -l | grep nexora_db
```

### Model Not Found

```bash
# Train initial model
cd backend
python ml/train_model.py --synthetic
```

### Port Already in Use

```bash
# Change ports in .env or docker-compose.yml
# Backend: API_PORT=8001
# Frontend: Update next.config.js
```

### Map Not Loading

- Ensure you're not blocking third-party scripts
- Check browser console for errors
- Leaflet requires client-side rendering (already configured)

## 📝 License

This project is created for educational purposes.

## 👥 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 🙏 Acknowledgments

- OpenStreetMap for map tiles
- Leaflet for map library
- FastAPI for backend framework
- Next.js for frontend framework
- scikit-learn for machine learning

## 📧 Support

For issues and questions, please open an issue on GitHub.

---

Built with ❤️ using AI, Python, TypeScript, and modern web technologies.
