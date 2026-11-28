# Solar Cast – AI-Powered Solar Power Forecasting Backend

![NestJS](https://shields.io)
![TypeScript](https://shields.io)
![Node.js](https://shields.io)
![Renewable Energy AI](https://shields.io)

## Overview

**Solar Cast Backend Application** (`solar_cast_backend_application`) is the server-side REST API powering **Solar Cast**, an AI-driven solar power forecasting system designed to support solar energy management systems and optimal economic dispatch planning.

Built with **NestJS** and **TypeScript**, this backend service ingests meteorological and historical power generation parameters, validates incoming requests, interfaces with machine learning inference models, and delivers short-term and multi-horizon solar power output predictions to client applications.

## Key Features & Objectives

- **Solar Output Prediction API:** Processes meteorological and historical time-series inputs to forecast upcoming solar power generation (such as next-hour and multi-hour trajectories).
- **Input Validation & Data Structuring:** Uses NestJS Data Transfer Objects (DTOs) and validation pipes to ensure clean, reliable payloads before inference.
- **Modular NestJS Architecture:** Organizes controllers, services, and ML inference connectors into maintainable, scalable modules.
- **Energy Management Integration:** Designed to serve real-time predictions to frontend dashboards, microgrid controllers, and economic dispatch workflows.

## System Workflow

1. **Client Request:** The frontend dashboard or energy management client submits meteorological and historical generation data via REST endpoints.
2. **Validation & Preprocessing:** The NestJS controller validates the incoming payload structure and prepares features for inference.
3. **AI Model Inference:** The service passes the structured features to the forecasting model/inference layer to compute predicted solar power output.
4. **JSON Response:** The API returns the forecasted power values and metadata to the client for visualization or dispatch scheduling.

## Project Structure

```text
solar_cast_backend_application/
├── src/                    # Core NestJS application source code (controllers, services, DTOs, modules)
├── test/                   # End-to-end (e2e) and integration test suites
├── .gitignore              # Git ignore rules
├── .prettierrc             # Code formatting rules
├── eslint.config.mjs       # ESLint configuration
├── nest-cli.json           # NestJS CLI configuration
├── package.json            # Project dependencies and npm scripts
├── tsconfig.build.json     # TypeScript build configuration
└── tsconfig.json           # Base TypeScript configuration
```

## Getting Started

### Prerequisites

- **Node.js** (v18 or higher recommended)
- **npm** or **yarn**
- Configured ML model service or inference weights (if running external Python/ONNX inference)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd solar_cast_backend_application
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the root directory and configure your server port and model/database settings:
   ```env
   PORT=3000
   # MODEL_SERVICE_URL=http://localhost:8000
   ```

### Running the Application

```bash
# Development mode
npm run start

# Watch mode (auto-reload on file changes)
npm run start:dev

# Production mode
npm run start:prod
```

### Running Tests

```bash
# Unit tests
npm run test

# End-to-end (e2e) tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## Related Repositories

- **Frontend Application:** [Solar Cast Frontend Application](https://github.com) – Client dashboard for visualizing solar power forecasts and meteorological inputs.

## Author

**Wilfred Kisitu**  
Computer Engineer | Applied AI Researcher  
- **GitHub:** [@wilfredKisitu](https://github.com/wilfredKisitu)
