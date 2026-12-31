<div align="center">
  <img src="assets/logo.png" alt="Fleet Route Optimizer Logo" width="400px"/>
</div>

<h1 align="center"> Fleet Route Optimizer [CVRPTW]</h1>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.121.0-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18.0+-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge&logo=opensourceinitiative&logoColor=white)

![OR-Tools](https://img.shields.io/badge/OR--Tools-Solver-4285F4?style=flat-square&logo=google&logoColor=white)
![Gurobi](https://img.shields.io/badge/Gurobi-Solver-EE3124?style=flat-square)
![OSRM](https://img.shields.io/badge/OSRM-Routing-39A9DB?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-Cache-003B57?style=flat-square&logo=sqlite&logoColor=white)

</div>

> **Capacitated Vehicle Routing Problem with Time Windows** - An advanced optimization system for logistics and delivery route planning
> ⚠️ **Note**: This is not a production-ready project but has a clean architecture, demonstrating professional vehicle routing optimization techniques.

<div align="center">

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=9CSNUCM9FX53S)

**💙 Support this project! If you find it useful, consider buying me a coffee ☕**

</div>


## 📋 Overview

Fleet Route Optimizer is a comprehensive web-based application for solving complex vehicle routing problems with constraints including:

- **Vehicle Capacity**: Each vehicle has a maximum load capacity
- **Time Windows**: Deliveries must be made within specific time slots
- **Fleet Optimization**: Minimize number of vehicles while maximizing utilization
- **Real Distance Matrix**: Uses actual travel distances and times (morning/afternoon/evening traffic)
- **Dynamic Service Time**: Calculated based on delivery size (10 min + 2 min per unit)

### ✨ Key Features

- 🎯 **Two Solver Engines**: OR-Tools (open-source) and Gurobi (commercial)
- 📊 **Interactive Web UI**: Real-time visualization and route management
- 🗺️ **Map Integration**: Visual representation of routes on interactive maps
- 💾 **Distance Cache**: Persistent storage to avoid redundant calculations
- 🌐 **Real Distance Matrix**: OSRM routing service for accurate travel times
- 🕐 **Time-Based Routing**: Different travel times for morning/afternoon/evening traffic
- 📈 **Detailed Analytics**: Comprehensive metrics and statistics
- 🐳 **Docker Support**: Easy deployment with Docker Compose
- 🏗️ **Clean Architecture**: Modular, maintainable, and scalable codebase
- 🔄 **Server-Sent Events**: Real-time log streaming during optimization
- 🎨 **Pydantic Models**: Type-safe data validation and serialization

<div align="center">
  <img src="assets/screenshots/demo.gif" alt="Fleet Route Optimizer Demo" width="auto"/>
</div>

## 🏗️ Project Structure

```
src/
  api/routes.py, dependencies.py   HTTP endpoints and API key check
  core/solvers/                    base.py, factory.py, ortools_solver.py, gurobi_solver.py
  models/api.py                    Problem file validation
  services/                        solver_service, problem_builder, distance_cache,
                                   solution_builder (all metrics), result_store
  config/, utils/, errors.py, app.py
webui/src/                         App.js, api.js, problem.js, components/
tests/                             Backend tests
inputs/                            Example problems
results/                           Saved solutions (one JSON file per run)
docker/                            Compose setup
```

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- Node.js 18+ (for Web UI)
- (Optional) Gurobi license for Gurobi solver

### Installation

1. **Clone the repository**:
```bash
git clone <repository-url>
cd solver
```

2. **Create virtual environment**:
```bash
python -m venv venv
# Windows
.\venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```

3. **Install dependencies**:
```bash
pip install -r requirements.txt
# Optional Gurobi engine:
pip install -r requirements-gurobi.txt
# To run tests:
pip install -r requirements-dev.txt
```

4. **Configure environment** (optional):
```bash
cp .env.example .env
# Edit .env with your settings (API_TITLE, PORT, DEFAULT_SOLVER, etc.)
```

5. **Run the API server**:
```bash
# Recommended: New modular architecture
python -m src.app

# Alternative: Using uvicorn directly
uvicorn src.app:app --port 8000 --reload
```

6. **Run the Web UI** (separate terminal):
```bash
cd webui
npm ci
npm start
```

7. **Access the application**:
- Web UI: http://localhost:3000
- API Docs (Swagger): http://localhost:8000/docs
- API Docs (ReDoc): http://localhost:8000/redoc

8. **(Optional) Enable API Authentication**:
```bash
# Edit .env file and set API_KEY
API_KEY=your-secret-key-here

# Restart API server
```

## 📚 API Endpoints

| Endpoint | Auth | Description |
|---|---|---|
| `GET /health` | no | `ready` or `busy` |
| `GET /config` | no | Installed solvers, whether a key is required |
| `POST /solve` | yes | Solve a problem file |
| `POST /solve-stream` | yes | Same, as Server-Sent Events: `log`, then `result` or `error` |
| `GET /results` | yes | Latest 50 saved runs |
| `GET` / `DELETE /results/{id}` | yes | Open or delete a run |
| `GET /examples/{name}` | no | One example, e.g. `CVRPTW_SMALL.json` |
| `GET /download-examples` | no | All examples as a ZIP |

A successful response holds `id`, `status`, `date`, `solver`, `distance_source`
(`osrm`, `mixed` or `estimated`), `summary`, `routes[].stops[]` and `dropped_customers`.
Errors: 422 invalid file, 400 unknown or missing solver, 503 solver busy.

Time windows limit when unloading may **start**. Unloading takes 10 min + 2 min per unit.
Each vehicle must be back at the depot before its shift ends.

### 🔐 API Authentication

The API supports optional API key authentication. When enabled, all protected endpoints require an `api-key` header.

**Enable Authentication:**

Set the `API_KEY` environment variable in your `.env` file:

```bash
API_KEY=your-secret-key-here
```

**Making Authenticated Requests:**

```bash
# Using curl
curl -X POST "http://localhost:8000/solve?solver=ortools" \
  -H "api-key: your-secret-key-here" \
  -H "Content-Type: application/json" \
  -d @inputs/CVRPTW_SMALL.json

# Using JavaScript fetch
fetch('http://localhost:8000/solve?solver=ortools', {
  method: 'POST',
  headers: {
    'api-key': 'your-secret-key-here',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(problemData)
})

# Using Python requests
import requests

headers = {
    'api-key': 'your-secret-key-here',
    'Content-Type': 'application/json'
}

response = requests.post(
    'http://localhost:8000/solve?solver=ortools',
    json=problem_data,
    headers=headers
)
```

**Protected endpoints** also include the `/results` routes.

**Protected Endpoints:**
- `POST /solve` - Requires authentication
- `POST /solve-stream` - Requires authentication

**Public Endpoints:**
- `GET /health` - No authentication required
- `GET /download-examples` - No authentication required

**Note:** If `API_KEY` is not set, authentication is disabled and all endpoints are publicly accessible.

### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `time_limit` | int | 60 | Time limit in seconds (1-3600) |
| `solver` | str | "ortools" | Solver type: "ortools" or "gurobi" |
| `vehicle_penalty_weight` | float | Auto | Weight for minimizing vehicles (OR-Tools: 100000, Gurobi: 1000) |
| `distance_weight` | float | 1.0 | Weight for distance minimization |
| `mip_gap` | float | 0.01 | MIP optimality gap for Gurobi (1% default) |

## ⚙️ Configuration

Configuration is managed through environment variables (`.env` file) or `src/config/settings.py`:

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_NAME` | "Fleet Route Optimizer API" | Application name |
| `API_HOST` | 127.0.0.1 | API server host |
| `API_PORT` | 8000 | API server port |
| `DEBUG` | false | Debug mode |
| `API_KEY` | (empty) | API authentication key (optional) |
| `DEFAULT_SOLVER` | ortools | Default solver (ortools/gurobi) |
| `ORTOOLS_VEHICLE_PENALTY` | 100000.0 | OR-Tools vehicle penalty weight |
| `GUROBI_VEHICLE_PENALTY` | 1000.0 | Gurobi vehicle penalty weight |
| `DISTANCE_CACHE_DB` | distance_cache.db | SQLite database path |
| `OSRM_BASE_URL` | http://router.project-osrm.org | OSRM API base URL |
| `LOG_LEVEL` | INFO | Logging level |
| `CORS_ORIGINS` | localhost:3000 | Allowed web origins |
| `RESULTS_DIR` | results | Saved solutions |

## 🔧 Development

```bash
python -m pytest -q
cd webui && npm test -- --watchAll=false && npm run build
```

To add a solver: subclass `BaseSolver`, return a list of `RoutePlan` (vehicle, visit order, times),
then register it in `factory.py` and `SolverType`. Metrics are computed for you.

## 📦 Dependencies

### Core Dependencies

- **FastAPI** (0.121.0+): Modern web framework
- **Pydantic** (2.0+): Data validation and settings
- **pydantic-settings** (2.0+): Environment-based configuration
- **OR-Tools** (9.7+): Constraint programming solver
- **Gurobi** (11.0+): Commercial optimization solver (optional)
- **python-dotenv** (1.0+): Environment variable management
- **uvicorn**: ASGI server

### Development Dependencies

All dependencies are listed in `requirements.txt`. Install with:

```bash
pip install -r requirements.txt
```

## 🐳 Docker Deployment

```bash
# Build and run with Docker Compose
cd docker
docker-compose up --build

# Access services
# API: http://localhost:8000
# Web UI: http://localhost:3000
```

## 📊 Performance Considerations

- **Distance Cache**: Uses SQLite to cache OSRM API calls, drastically reducing API requests
- **Traffic Patterns**: Adjusts travel times based on delivery time windows (morning/afternoon/evening)
- **Service Time**: Dynamic calculation based on delivery size (10 min base + 2 min per unit)
- **Solver Selection**: OR-Tools for speed, Gurobi for optimality
- **Modular Architecture**: Improved maintainability and testability
- **Type Safety**: Pydantic models ensure data integrity

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Follow the existing code structure and style
4. Add type hints and docstrings
5. Update tests if applicable
6. Commit your changes (`git commit -m 'Add amazing feature'`)
7. Push to the branch (`git push origin feature/amazing-feature`)
8. Submit a pull request

### Code Style

- Follow PEP 8 guidelines
- Use type hints for all functions
- Add comprehensive docstrings
- Keep functions small and focused
- Use Pydantic models for data validation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Google OR-Tools**: Powerful open-source optimization library
- **Gurobi**: Industry-leading mathematical optimization solver
- **OSRM**: Open Source Routing Machine for real-world routing data
- **FastAPI**: Modern, fast web framework for building APIs
- **React**: Frontend library for building user interfaces
- **Pydantic**: Data validation using Python type annotations

## 📞 Support

For questions, issues, or suggestions:
- 📝 Open an issue on GitHub

## 🚀 Roadmap

- [ ] Complete unit test coverage
- [ ] Add integration tests
- [ ] Add more solver engines (e.g., LocalSolver, HGS-CVRP)
- [ ] WebSocket support for real-time updates
- [ ] Enhanced map visualization
- [ ] Multi-depot support
- [ ] Vehicle type constraints

---

<div align="center">

**Fleet Route Optimizer [CVRPTW]**

Made with ❤️ for logistics optimization

🚚 Clean Architecture • 🏗️ Modular Design • ⚡ High Performance

</div>
