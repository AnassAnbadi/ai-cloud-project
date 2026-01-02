# CAN 2025 Smart Analytics Hub

An AI-powered football analytics dashboard featuring real-time predictions, interactive chat assistant, and comprehensive tournament statistics for the Africa Cup of Nations 2025.

## Features

- **Real-time Dashboard**: Live match statistics, team rankings, and performance metrics
- **AI Assistant**: Interactive chatbot for football insights and predictions
- **ML Predictions**: Machine learning models predicting match outcomes with confidence scores
- **Advanced Analytics**: Deep dive into team and player statistics with visual representations
- **Cloud Architecture**: Scalable microservices architecture with Docker containerization
- **Data-Driven**: PostgreSQL database with optimized queries and caching via Redis

## Technology Stack

### Frontend
- Next.js 15 with React 19
- TypeScript for type-safety
- Tailwind CSS for responsive design
- Recharts for data visualization
- AI SDK for intelligent interactions

### Backend
- Node.js with Express
- PostgreSQL for data persistence
- Redis for caching and sessions
- TypeScript for robust server-side code

### ML Service
- Python with FastAPI
- scikit-learn for predictions
- Sentiment analysis capabilities
- Model serving via REST API

### Infrastructure
- Docker & Docker Compose for containerization
- 5 containerized services (Frontend, Backend, ML, PostgreSQL, Redis)
- Health checks and logging for production readiness

## Quick Start

### Prerequisites
- Docker & Docker Compose (v3.8+)
- Node.js 20+ (for local development)
- Python 3.11+ (for local ML development)
- PostgreSQL 16+ (optional, uses Docker)

### Development Setup

1. Clone and setup environment:
```bash
git clone https://github.com/Anasrm -rf .gi /can-analytics-hub.git
cd can-analytics-hub
cp .env.example .env
```

2. Start all services:
```bash
make up
# or
./scripts/docker-start.sh
```

3. Access the application:
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001
- ML Service: http://localhost:5001
- PgAdmin (dev): http://localhost:5050

### Production Deployment

1. Build and push images to DockerHub:
```bash
./scripts/docker-push.sh
```

2. Deploy using production configuration:
```bash
make prod
# or
docker-compose -f docker-compose-prod.yml up -d
```

3. Verify services:
```bash
make health-check
```

## Project Structure

```
can-analytics-hub/
├── backend/                 # Node.js/Express API
│   ├── src/
│   │   ├── api/            # REST endpoints
│   │   ├── services/       # Business logic
│   │   ├── db/             # Database connection
│   │   └── types/          # TypeScript types
│   └── package.json
├── ml/                      # Python ML Service
│   ├── src/
│   │   ├── routes/         # API endpoints
│   │   ├── models/         # ML models
│   │   └── main.py         # FastAPI app
│   └── requirements.txt
├── frontend/                # Next.js Frontend
│   ├── app/
│   │   ├── page.tsx        # Home page
│   │   ├── dashboard/      # Dashboard page
│   │   ├── chat/           # Chat interface
│   │   └── matches/        # Matches page
│   ├── components/         # Reusable components
│   └── package.json
├── scripts/                 # Automation scripts
│   ├── init.sql            # Database schema
│   ├── docker-start.sh
│   ├── docker-push.sh
│   ├── health-check.sh
│   ├── backup.sh
│   └── restore.sh
├── docker-compose.yml      # Development setup
├── docker-compose-prod.yml # Production setup
├── Dockerfile.*            # Container definitions
├── Makefile               # Command shortcuts
└── README.md              # This file
```

## API Endpoints

### Matches
- `GET /api/matches` - Get all matches
- `GET /api/matches/:id` - Get match details
- `GET /api/matches/:id/predictions` - Get match predictions
- `POST /api/matches` - Create new match
- `PUT /api/matches/:id/score` - Update match score

### Teams
- `GET /api/teams` - Get all teams
- `GET /api/teams/rankings/table` - Get league table
- `GET /api/teams/:id` - Get team details
- `GET /api/teams/:id/stats` - Get team statistics

### Analytics
- `GET /api/analytics/team/:id` - Get team analytics
- `GET /api/analytics/match/:id` - Get match analytics
- `GET /api/analytics/tournament/stats` - Get tournament statistics

### ML Service
- `POST /api/predictions/match` - Get match predictions
- `POST /api/analyze-sentiment` - Analyze message sentiment
- `GET /health` - Health check

## Database Schema

### Core Tables
- **teams**: Tournament teams with metadata
- **matches**: Match records with scores and status
- **team_stats**: Aggregated team statistics
- **player_stats**: Individual player performance
- **match_predictions**: ML predictions for matches
- **chat_messages**: User-assistant conversation logs
- **users**: User accounts (extensible for future auth)

## Configuration

### Environment Variables

```env
# Database
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=can_analytics

# API
NODE_ENV=production
PORT=3001

# ML Service
ML_PORT=5001

# External Services
OPENAI_API_KEY=sk-your-key-here

# Frontend URLs
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_ML_URL=http://localhost:5001
```

## Commands

### Using Make (Recommended)
```bash
make help              # Show all available commands
make build            # Build Docker images
make up               # Start services
make down             # Stop services
make logs             # View service logs
make clean            # Remove containers and volumes
make health-check     # Check service health
make backup           # Backup database
make restore FILE=... # Restore database
make push             # Push to DockerHub
make dev              # Development mode
make prod             # Production mode
```

### Using Docker Compose Directly
```bash
# Development
docker-compose up -d

# View logs
docker-compose logs -f [service]

# Stop services
docker-compose down

# Production
docker-compose -f docker-compose-prod.yml up -d
```

## Development Workflow

1. Make code changes (hot reload enabled)
2. Changes automatically reflect in running containers
3. Access services at configured URLs
4. Commit and push to repository
5. GitHub Actions runs tests and builds

## Testing

```bash
# Backend tests
cd backend && npm test

# Frontend tests
cd frontend && npm test

# ML tests
cd ml && pytest
```

## Performance Optimization

- Redis caching for frequently accessed data
- Database indexing on commonly queried fields
- Optimized Docker images with multi-stage builds
- Connection pooling for database efficiency
- Gzip compression for API responses

## Security Considerations

- Environment variables for sensitive data
- CORS configuration for API security
- Helmet middleware for HTTP headers
- Input validation and sanitization
- Prepared statements for SQL queries
- Health checks and monitoring

## Deployment to Production

### Option 1: Docker on VPS
```bash
# SSH into server
ssh user@server.com

# Clone repository
git clone https://github.com/AnassAnbadi/can-analytics-hub.git
cd can-analytics-hub

# Setup environment
cp .env.example .env
# Edit .env with production values

# Start services
make prod
```

### Option 2: Kubernetes
```bash
# Create namespace
kubectl create namespace can-analytics

# Apply configurations
kubectl apply -f k8s/ -n can-analytics

# Check status
kubectl get pods -n can-analytics
```

### Option 3: Cloud Platforms
- **Vercel**: Deploy frontend
- **Railway/Render**: Deploy backend and ML services
- **AWS RDS**: Managed PostgreSQL
- **AWS ElastiCache**: Managed Redis

## Monitoring & Logging

- Docker logs: `docker-compose logs`
- Database logs: Check PostgreSQL container logs
- Application errors: Check service-specific logs
- Performance metrics: Monitor container resource usage

## Backup & Recovery

```bash
# Create backup
make backup

# View backups
ls -lah backups/

# Restore from backup
make restore FILE=backups/can_analytics_YYYYMMDD_HHMMSS.sql.gz
```

## Troubleshooting

### Services not starting
```bash
# Check logs
docker-compose logs

# Rebuild images
docker-compose build --no-cache

# Reset everything
make clean
make up
```

### Database connection errors
```bash
# Check database is running
docker-compose ps

# Verify connection string in .env
# Reset database
docker-compose exec postgres dropdb -U postgres can_analytics
docker-compose exec postgres createdb -U postgres can_analytics
docker-compose exec postgres psql -U postgres can_analytics < scripts/init.sql
```

### API not responding
```bash
# Check health
make health-check

# Check port availability
netstat -an | grep :3001

# Restart service
docker-compose restart backend
```

## Contributing

1. Create feature branch: `git checkout -b feature/amazing-feature`
2. Commit changes: `git commit -m 'Add amazing feature'`
3. Push to branch: `git push origin feature/amazing-feature`
4. Open Pull Request

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact: support@can-analytics-hub.com
- Documentation: https://docs.can-analytics-hub.com

## Acknowledgments

- CAN 2025 organizers
- Open source community
- Contributors and testers

---

**Built with Data, AI & Cloud** - Powered by Next.js, FastAPI, and Docker
