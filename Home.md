Welcome to the official handover Wiki for **Group 12**’s COMP30022 project with **Provision IT** on Proposition 2: Schema for Fractionalised Ownership of Real World Assets!

This page consolidates all deliverables, documents, and setup instructions for the client.

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Project Scope](#project-scope)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Database Schema](#database-schema)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Development Guidelines](#development-guidelines)

---

## Overview

This project provides a comprehensive database schema and Flask API backend for managing fractionalized real-world assets, developed for **Provision-it**. The system enables tracking, trading, and reporting of asset fractions at scale with **functionality and scalability** in mind.

### Key Features

- **Database Schema**: PostgreSQL with comprehensive fractionalized asset management
- **RESTful API**: Complete Flask API with MVC architecture
- **Trading System**: Buy/sell asset fractions with real-time updates
- **Ownership Ledger**: Complete history and snapshots of ownership
- **Asset Valuation**: Reporting for both whole and fractional valuations
- **Platform Management**: Manager roles for asset approval and fraction management

---

## Problem Statement

We think creating a database schema for fractionalised ownership of real world assets will solve the problem of tracking, trading, and reporting asset fractions at scale.

**We'll know we've succeeded if:**
- Users can create assets, divide them into fractions, and trade them reliably
- The system maintains a clear ledger of ownership history and asset values (whole and fractional) at any point in time
- Queries remain performant even as the number of assets and trades grows large

---

## Project Scope

### Must Have ✅
- Database schema for assets, fractions, holdings, users, and transactions
- Ability to trade fractions between owners with real-time updates
- Ownership ledger to view history and snapshots
- Asset valuation reporting (whole + fractional)
- Platform manager role for approving assets and setting fraction counts

### Nice to Have 🎯
- Support for multiple asset categories (property, collectibles, etc.)
- Query optimization and performance reports
- Performance/stress testing framework
- Basic UI with light/dark mode
- API layer with OpenAPI routes
- User authentication & activity tracking

### Not in Scope ❌
- Real-time price feeds and external market integration
- Guest user roles
- Advanced trading features (bidding/auctions)
- Blockchain/tokenisation implementation

---

## Quick Start

### Prerequisites

- **Python 3.8+** - [Download Python](https://www.python.org/downloads/)
- **PostgreSQL 12+** - See installation instructions below
- **Git** - For cloning the repository

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Provision-it_forked
   ```

2. **Run automated setup**
   ```bash
   # macOS/Linux
   chmod +x setup_env.sh
   ./setup_env.sh
   
   # Windows
   setup_env.bat
   ```

3. **Create and initialize database**
   ```bash
   # Create database
   createdb -U your_username provision_it
   
   # Initialize schema and data
   python init_db_postgres.py
   ```

4. **Start the application**
   ```bash
   # Activate virtual environment
   source venv/bin/activate  # macOS/Linux
   venv\Scripts\activate     # Windows
   
   # Start application
   python run.py
   ```

5. **Verify installation**
   ```bash
   # Test health endpoints
   curl http://localhost:5001/health
   curl http://localhost:5001/health/db
   curl http://localhost:5001/health/detailed
   ```

---

## Architecture

### MVC Architecture Overview

The application follows a proper MVC (Model-View-Controller) architecture:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│     Routes       │───▶│   Controllers    │───▶│    Services     │
│  (URL Mapping)   │    │ (Request Handle) │    │ (Business Logic)│
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                       │
┌─────────────────┐    ┌─────────────────┐             │
│      Views       │◀───│   Controllers    │◀──────────┘
│ (Response Format)│    │ (Request Handle) │
└─────────────────┘    └─────────────────┘
                                │
                       ┌─────────────────┐
                       │     Models      │
                       │ (Data Structure)│
                       └─────────────────┘
```

### Project Structure

```
Provision-it_forked/
├── app/                         # Main application code
│   ├── controllers/             # MVC Controllers
│   ├── services/                # MVC Services (business logic)
│   ├── views/                   # MVC Views (response formatting)
│   ├── routes/                  # URL routing with Blueprint auto-discovery
│   ├── models.py                # SQLAlchemy models
│   ├── database.py              # Database configuration
│   └── decorators.py            # Authentication and validation decorators
├── frontend/                    # HTML templates and styling
│   ├── *.html                   # Web interface templates
│   ├── common.css               # Styling and layout
│   └── Icons/                   # Application icons
├── test/                        # Comprehensive test suite
│   ├── tests/
│   │   ├── E2E/                # End-to-end tests with Playwright
│   │   ├── integration/        # Integration tests
│   │   ├── Jest/               # Frontend JavaScript tests
│   │   └── unit/               # Unit tests
│   └── test_database/          # Testing database utilities
├── Document/                   # Documentation
│   ├── Deployment.md           # Deployment guide
│   ├── API_DOCUMENTATION.md    # API documentation
│   └── ER_diagram.png          # Database schema diagram
├── schema_postgres.sql         # Main database schema
├── import_postgres.sql         # Initial data import
├── fix_sequences.sql           # Sequence synchronization fixes
├── init_db_postgres.py         # Database initialization script
├── run.py                      # Application entry point
├── run_tests.py                # Test runner
├── setup_env.sh                # Unix/Linux/macOS setup script
├── setup_env.bat               # Windows setup script
└── requirements.txt            # Python dependencies
```

---

## Database Schema

### Core Entities

The database schema is designed specifically for fractionalized real-world asset management:

| Entity | Description | Key Features |
|--------|-------------|--------------|
| **Users** | User accounts and profiles | Authentication, authorization, portfolio tracking |
| **Assets** | Real-world assets | Properties, collectibles, fractionalization metadata |
| **Fractions** | Fractional ownership units | Individual portions of assets, ownership tracking |
| **Transactions** | Buy/sell transaction records | Complete ownership transfer history |
| **Offers** | Trading offers and bids | Market place functionality |
| **AssetValueHistory** | Historical value tracking | Both whole and fractional valuations |

### Schema Benefits

- **Reliable Ownership Tracking**: Complete history of all ownership changes
- **Real-time Trading**: Immediate updates to ownership records
- **Comprehensive Reporting**: Historical data for both whole and fractional valuations
- **Scalable Design**: Optimized for large numbers of assets and transactions

### Database Files

- `schema_postgres.sql` - Main database schema with tables, functions, triggers
- `import_postgres.sql` - Initial data import for testing
- `fix_sequences.sql` - Fix sequence synchronization issues
- `init_db_postgres.py` - Database initialization script

---

## API Documentation

### Architecture Layers

#### Models (`app/models.py`)
- **User**: User authentication and authorization
- **Asset**: Fractional ownership assets
- **Fraction**: Individual asset fractions
- **Transaction**: Fraction trading transactions

#### Services (`app/services/`)
Business logic layer handling:
- **HealthService**: System health checks
- **UserService**: User management operations
- **AssetService**: Asset management operations
- **FractionService**: Fraction management operations
- **TransactionService**: Transaction management operations

#### Controllers (`app/controllers/`)
HTTP request handling:
- Validates incoming requests
- Calls appropriate services
- Handles errors and exceptions

#### Views (`app/views/`)
Response formatting:
- Formats data for JSON responses
- Handles error responses

#### Routes (`app/routes/`)
URL routing:
- Maps URLs to controller methods
- Handles HTTP methods (GET, POST, PUT, DELETE)

### Key API Endpoints

#### Health Checks
- `GET /health` - Basic application health
- `GET /health/db` - Database connectivity check
- `GET /health/detailed` - Comprehensive system status

#### User Management
- `POST /api/users` - Create new user
- `GET /api/users/<user_id>` - Get user by ID
- `GET /api/users` - Get all users (paginated)
- `PUT /api/users/<user_id>` - Update user
- `DELETE /api/users/<user_id>` - Delete user

#### Asset Management
- `POST /api/assets` - Create new asset
- `GET /api/assets/<asset_id>` - Get asset by ID
- `GET /api/assets` - Get all assets (paginated)
- `PUT /api/assets/<asset_id>` - Update asset
- `DELETE /api/assets/<asset_id>` - Delete asset

#### Fraction Management
- `POST /api/fractions` - Create new fraction
- `GET /api/fractions/<fraction_id>` - Get fraction by ID
- `GET /api/fractions/owner/<owner_id>` - Get user's fractions
- `GET /api/fractions/asset/<asset_id>` - Get asset's fractions

#### Transaction Management
- `POST /api/transactions` - Create new transaction
- `GET /api/transactions/<transaction_id>` - Get transaction by ID
- `GET /api/transactions` - Get all transactions (paginated)
- `GET /api/transactions/user/<user_id>` - Get user's transactions

---

## Testing

### Test Categories

```bash
# Run all tests
python run_tests.py

# Run specific test categories
python run_tests.py --unit              # Unit tests only
python run_tests.py --integration       # Integration tests only
python run_tests.py --e2e --auto-flask  # End-to-end tests
python run_tests.py --coverage          # With coverage report
python run_tests.py --verbose           # With more details
```

### Test Structure

- **Unit Tests**: Individual component testing
- **Integration Tests**: Component interaction testing
- **E2E Tests**: Full application workflow testing with Playwright
- **Frontend Tests**: JavaScript functionality testing with Jest
- **Infrastructure Tests**: Database and system testing

---

## Deployment

### Development Deployment

1. **Environment Setup**
   ```bash
   python -m venv venv
   source venv/bin/activate  # macOS/Linux
   venv\Scripts\activate     # Windows
   pip install -r requirements.txt
   ```

2. **Database Configuration**
   ```bash
   # Create .env file with database settings
   DATABASE_URL=postgresql://username:password@localhost:5432/provision_it
   ```

3. **Database Initialization**
   ```bash
   createdb -U your_username provision_it
   python init_db_postgres.py
   ```

4. **Start Application**
   ```bash
   python run.py
   ```

### Production Deployment

1. **Security Configuration**
   ```bash
   # Generate secure secret key
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

2. **Production WSGI Server**
   ```bash
   pip install gunicorn
   gunicorn -w 4 -b 0.0.0.0:5001 run:app
   ```

3. **Environment Variables**
   - Set `FLASK_ENV=production`
   - Configure production database
   - Enable HTTPS
   - Set up proper database permissions

### Database Management

#### Initialize Database
```bash
createdb -U your_username provision_it
python init_db_postgres.py
```

#### Drop Database
```bash
# macOS/Linux
dropdb -U your_username provision_it

# Windows
dropdb -U your_username provision_it

# Kill connections if needed
psql -U your_username -d postgres
SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'provision_it'
  AND pid <> pg_backend_pid();
```

---

## Troubleshooting

### Common Issues

#### PostgreSQL Connection Issues
```bash
# Check if PostgreSQL is running
brew services list | grep postgresql  # macOS
sudo systemctl status postgresql      # Linux

# Start PostgreSQL
brew services start postgresql@17    # macOS
sudo systemctl start postgresql      # Linux
```

#### Python Version Issues
```bash
# Check Python version
python --version

# Install Python 3.8+ if needed
brew install python@3.11  # macOS
sudo apt install python3.11  # Linux
```

#### Virtual Environment Issues
```bash
# Ensure virtual environment is activated
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

#### Database Permission Issues
```bash
# Grant permissions
psql -U postgres -c "GRANT ALL PRIVILEGES ON DATABASE provision_it TO your_username;"

# Create new user
psql -U postgres -c "CREATE USER your_username WITH PASSWORD 'your_password';"
psql -U postgres -c "GRANT ALL PRIVILEGES ON DATABASE provision_it TO your_username;"
```

#### Port Already in Use
```bash
# Find process using port 5001
lsof -i :5001  # macOS/Linux
netstat -ano | findstr :5001  # Windows

# Change port in .env file
FLASK_PORT=5002
```

### Getting Help

1. **Check logs**: Look at terminal output for specific error messages
2. **Verify prerequisites**: Ensure Python 3.8+ and PostgreSQL are installed
3. **Test database connection**: Use `psql` to verify PostgreSQL connectivity
4. **Check file permissions**: Ensure read/write access to project directory
5. **Review .env file**: Verify all database connection details

---

## Development Guidelines

### MVC Architecture Benefits

1. **Separation of Concerns**: Each layer has specific responsibilities
2. **Maintainability**: Easy to modify and extend functionality
3. **Testability**: Each layer can be tested independently
4. **Reusability**: Services can be reused across different controllers
5. **Scalability**: Easy to add new features without affecting existing code
6. **Code Organization**: Clear structure makes codebase easier to navigate

### Development Workflow

#### For New Team Members
1. Clone the repository
2. Run setup script: `./setup_env.sh` or `setup_env.bat`
3. Create database: `createdb -U your_username provision_it`
4. Initialize database: `python init_db_postgres.py`
5. Run tests: `python run_tests.py`
6. Start development: `python run.py`

#### Adding New Features
- **New APIs**: Create `.py` file in `app/routes/` with Blueprint named `bp`
- **New Models**: Add to `app/models.py` and update `schema_postgres.sql`
- **New Tests**: Add to `tests/` directory
- **No core file changes needed** for new API routes!

### Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `FLASK_ENV` | Flask environment | `development` |
| `FLASK_DEBUG` | Debug mode | `true` |
| `FLASK_HOST` | Server host | `127.0.0.1` |
| `FLASK_PORT` | Server port | `5001` |
| `SECRET_KEY` | Flask secret key | Generated automatically |
| `DATABASE_URL` | PostgreSQL connection string | Configured during setup |

---

## Additional Resources

- [Flask Documentation](https://flask.palletsprojects.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)

---

**Client**: Provision-it  
**Project**: Fractionalized Real-World Assets Database Schema  
**License**: MIT License

---

*This wiki provides comprehensive documentation for the Provision-it fractionalized real-world assets database schema project. For specific implementation details, refer to the source code and individual documentation files.*
---

## 🧩 Project Overview

This project implements a proof-of-concept schema and system for **fractionalised ownership of real-world assets**.
It supports asset creation, fraction trading, valuation tracking, and historical ledger views.

---

## 📦 Deliverables Summary

| Category | Item | Location |
|-----------|------|----------|
| **Documentation** | [Handover Guide (PDF)](../Document/handover_guide.pdf) | `/Document/handover_guide.pdf` |
|  | [ER Diagram](../Document/ER_diagram.png) | Database overview |
|  | [Deployment Instructions](../Document/Deployment.md) | Setup & run guide |
|  | [User Manual](./Document/user_manual.pdf) | For client usage |
| **Codebase** | [Backend Folder](./app) | Flask application & models |
|  | [Frontend Folder](./frontend) | UI templates & components |
| **Testing** | [Unit Tests](./test/tests/unit) | pytest suite |
|  | [Integration Tests](./test/tests/integration) | multi functional behaviour |
|  | [E2E Tests](./test/tests/E2E) | Playwright tests |
|  | [Jest Tests](./test/tests/Jest) | Jest JavaScript tests |
|  | [Infrastructure Tests](./test/tests/infrastructure) | database tests |

---

## ⚙️ Deployment Steps (Summary)

1. Clone the repo  
   ```bash
   git clone https://github.com/<your-org>/<repo>.git
   cd Provision-it
   ```

For full details, see the [Deployment Instructions](https://github.com/Evelyn-0yi/Provision-it/blob/development2/Document/Deployment.md).
