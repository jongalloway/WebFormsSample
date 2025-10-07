# WebFormsSample - Migration to .NET 9 + Blazor

This repository contains the WebFormsSample application undergoing migration from ASP.NET WebForms to .NET 9 with Blazor using the Strangler Fig pattern.

## ?? Project Status

**Current Phase**: Phase 0 - Repository Restructuring ?  
**Next Phase**: Phase 1 - Foundation & Setup (Test Projects, Blazor App, YARP Proxy)

## ??? Repository Structure

```
WebFormsSample/
??? src/                                    # Source code
?   ??? WebFormsSample.Legacy/              # Original ASP.NET WebForms application
?   ??? WebFormsSample.Core/                # (Planned) Shared .NET Standard 2.0 library
?   ??? WebFormsSample.BlazorApp/           # (Planned) New Blazor Server application
?
??? tests/                                  # Test projects
?   ??? WebFormsSample.Core.Tests/          # (Planned) .NET 9 xUnit tests
?   ??? WebFormsSample.Integration.Tests/   # (Planned) Integration tests
?
??? docs/                                   # Documentation
?
??? UPGRADE_PLAN.md                         # Detailed migration plan
??? RESTRUCTURE_SUMMARY.md                  # Restructuring summary
??? README.md                               # This file
```

## ?? Quick Start

### Prerequisites

- **Visual Studio 2022** (v17.9 or later)
- **.NET 9 SDK** (for new Blazor app and tests)
- **.NET Framework 4.8.1 Developer Pack** (for legacy WebForms app)
- **SQL Server LocalDB** (for database)
- **Git** for version control

### Running the WebForms Application

1. **Clone the repository**:
   ```bash
   git clone https://github.com/jongalloway/WebFormsSample.git
   cd WebFormsSample
   ```

2. **Open in Visual Studio**:
   - Navigate to `src/WebFormsSample.Legacy/`
   - Open the project in Visual Studio 2022
   - (Note: Solution file coming in Phase 1)

3. **Restore NuGet packages**:
   - Right-click on the project ? Restore NuGet Packages

4. **Run the application**:
   - Press F5 or click Start Debugging
   - Application will run on IIS Express

### Database Setup

The application uses SQL Server LocalDB with Entity Framework 6.

- Connection string is in `src/WebFormsSample.Legacy/Web.config`
- Database will be created automatically on first run
- Look for: `(LocalDb)\MSSQLLocalDB`

## ?? Migration Strategy

This project uses the **Strangler Fig Pattern** for migration:

1. **Phase 0**: Repository Restructuring ?
2. **Phase 1**: Foundation & Setup
   - Create .NET Standard 2.0 Core library
   - Create .NET 9 test projects
   - Create Blazor Server app
   - Configure YARP reverse proxy
3. **Phase 2**: Shared Infrastructure
   - Extract business logic
   - Implement shared data access
4. **Phase 3**: Incremental Page Migration
   - Migrate pages one by one
   - Update YARP routing
5. **Phase 4**: Decommissioning
   - Remove WebForms app
   - Optimize Blazor app

For detailed migration plan, see [UPGRADE_PLAN.md](UPGRADE_PLAN.md)

## ?? Testing

### Current State
- No automated tests yet
- Tests will be added in Phase 1

### Planned Testing Strategy
- **Unit Tests**: xUnit on .NET 9 for extracted business logic
- **Integration Tests**: Testing YARP proxy and full workflows
- **Target Coverage**: 80%+

## ?? Development Workflow

### Branching Strategy
- `main` - Main development branch
- `pre-restructure-backup` - Backup before restructuring
- Feature branches for new development

### Key Technologies

**Legacy Application**:
- ASP.NET WebForms (.NET Framework 4.8.1)
- Entity Framework 6
- ASP.NET Identity
- Bootstrap 3
- jQuery

**New Application** (Planned):
- .NET 9
- Blazor Server
- YARP Reverse Proxy
- Modern authentication

## ?? Documentation

- [UPGRADE_PLAN.md](UPGRADE_PLAN.md) - Complete migration plan with all phases
- [RESTRUCTURE_SUMMARY.md](RESTRUCTURE_SUMMARY.md) - Summary of Phase 0 restructuring

## ?? Contributing

### Getting Started
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Code Style
- Follow existing code patterns
- Write unit tests for new code
- Update documentation as needed

## ?? Notes

### Why Strangler Fig?
- **Zero downtime** during migration
- **Incremental progress** reduces risk
- **Rollback capability** at any point
- **Continuous testing** throughout migration

### Repository Changes (Phase 0)
- ? Moved `WebFormsSample/` ? `src/WebFormsSample.Legacy/`
- ? Created `src/`, `tests/`, `docs/` directories
- ? Removed old `packages/` folder
- ? Created comprehensive `.gitignore`
- ? Created migration documentation

## ?? Known Issues

- None at this time

## ?? Support

For questions or issues:
- Open an issue on GitHub
- Review the UPGRADE_PLAN.md for migration details

## ?? License

[Specify your license here]

---

**Last Updated**: December 2024  
**Migration Started**: Phase 0 Complete  
**Target Completion**: TBD
