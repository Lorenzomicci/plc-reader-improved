# PLC Reader Improved

A production-ready PLC reader application built with clean architecture principles, designed to read from and write to Beckhoff TwinCAT PLCs with MongoDB persistence.

## Architecture Overview

This project follows Clean Architecture principles with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│                  PlcReader.Api                   │
│              (Presentation Layer)                │
│           Controllers, API Endpoints             │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│            PlcReader.Application                 │
│              (Business Logic)                    │
│          Services, Use Cases                     │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│           PlcReader.Infrastructure               │
│           (External Concerns)                    │
│      TwinCAT Client, MongoDB Repository          │
└────────────────┬────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────┐
│              PlcReader.Core                      │
│              (Domain Layer)                      │
│      Models, Interfaces, Exceptions              │
└─────────────────────────────────────────────────┘
```

## Features

- ✅ Clean Architecture with 4 distinct layers
- ✅ Dependency Injection using native Microsoft DI
- ✅ RESTful API with Swagger/OpenAPI documentation
- ✅ Async/await throughout for better performance
- ✅ Structured logging with ILogger
- ✅ MongoDB persistence for historical data
- ✅ Custom exception handling
- ✅ Options pattern for type-safe configuration
- ✅ Repository pattern for data access
- ✅ Fully testable with interface-based design

## Prerequisites

- .NET 8.0 SDK or later
- MongoDB (local or remote instance)
- Beckhoff TwinCAT runtime (for PLC communication)
- Visual Studio 2022 or VS Code (recommended)

## Quick Start

1. Clone the repository
2. Update appsettings.json with your PLC IP and MongoDB connection
3. Run the application
4. Access Swagger UI at https://localhost:5001/swagger

## API Endpoints

### Read Variable
```http
GET /api/plc/variables/{variableName}
```

### Write Variable
```http
POST /api/plc/variables/{variableName}
Content-Type: application/json

{
  "value": "your_value"
}
```

### Get Historical Data
```http
GET /api/plc/variables/{variableName}/history?from=2025-01-01&to=2025-12-31
```

## Design Patterns Used

- **Repository Pattern**: Abstraction for data access
- **Dependency Injection**: Loose coupling between components
- **Options Pattern**: Type-safe configuration
- **SOLID Principles**: Throughout the codebase

## License

MIT