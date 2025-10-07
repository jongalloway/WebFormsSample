# WebForms to .NET 9 + Blazor Migration Plan

## Project Overview
Migration of WebFormsSample application from ASP.NET WebForms to .NET 9 using Blazor with the Strangler Fig pattern.

**Repository**: https://github.com/jongalloway/WebFormsSample  
**Branch**: upgrade-prep  
**Target Framework**: .NET 9  
**Migration Strategy**: Strangler Fig Pattern with YARP Reverse Proxy

---

## Migration Strategy: Strangler Fig Pattern

The Strangler Fig pattern allows for incremental migration by:
1. Creating a new .NET 9 Blazor application as a reverse proxy
2. Routing all requests to the legacy WebForms app initially
3. Gradually replacing functionality page-by-page or feature-by-feature
4. Eventually decommissioning the WebForms application

### Benefits
- **Zero downtime**: Both systems run concurrently
- **Incremental migration**: Reduce risk by migrating in small chunks
- **Rollback capability**: Easy to revert changes if issues arise
- **Continuous testing**: Each phase can be thoroughly tested
- **Business continuity**: No "big bang" deployment

---

## Phase 0: Repository Restructuring (Prerequisite)

### Current Directory Structure Issues

The current repository structure has the WebForms application nested inside a subdirectory:

```
Q:\source\WebFormsSample\           (Repository root)
├── packages\                        (NuGet packages - old style)
└── WebFormsSample\                  (Actual application)
    ├── Account\
    ├── App_Code\
    └── Web.config
```

**Problems:**
- ❌ No solution file (`.sln`)
- ❌ Old-style `packages` folder
- ❌ Difficult to add sibling projects
- ❌ No proper `.gitignore`

### Recommended Directory Structure

```
Q:\source\WebFormsSample\           (Repository root)
├── .gitignore
├── README.md
├── UPGRADE_PLAN.md                  (This document)
├── WebFormsSample.sln               (Solution file)
│
├── src\
│   ├── WebFormsSample.Legacy\       (Renamed WebForms app)
│   ├── WebFormsSample.Core\         (.NET Standard 2.0 library)
│   └── WebFormsSample.BlazorApp\    (New Blazor app)
│
├── tests\
│   ├── WebFormsSample.Core.Tests\   (.NET 9 xUnit)
│   └── WebFormsSample.Integration.Tests\
│
└── docs\
```

### Restructuring Tasks

#### 0.1 Pre-Restructuring Backup
- [ ] Commit all current changes
- [ ] Create backup branch: `git checkout -b pre-restructure-backup`
- [ ] Push backup branch
- [ ] Return to upgrade-prep: `git checkout upgrade-prep`

#### 0.2 Create New Directory Structure
- [ ] Create `src\` directory at root
- [ ] Create `tests\` directory at root
- [ ] Create `docs\` directory at root

#### 0.3 Reorganize WebForms Application
**Option A: Keep as-is (Recommended for Phase 1)**
- [ ] Move `WebFormsSample\` → `src\WebFormsSample.Legacy\`
- [ ] Update IIS/IIS Express configuration

**Option B: Convert to SDK-Style (Advanced - Later)**
- [ ] Convert to SDK-style .csproj
- [ ] **Note**: Can be done later via Upgrade Assistant

**Recommendation**: Use **Option A**. Keep WebForms intact.

#### 0.4 Clean Up Root Directory
- [ ] Delete or archive `packages\` folder
- [ ] Create `.gitignore` for .NET 9 + WebForms
- [ ] Create or update `README.md`

#### 0.5 Create Solution File
- [ ] Create `WebFormsSample.sln` at root
- [ ] Configure solution folders (src, tests, docs)

#### 0.6 Update .gitignore
Create comprehensive `.gitignore`:
```gitignore
.vs/
[Bb]in/
[Oo]bj/
*.user
*.suo
**/packages/*
*.mdf
*.ldf
App_Data/*.mdf
App_Data/*.ldf
```

#### 0.7 Validate Restructuring
- [ ] Verify WebForms app runs from new location
- [ ] Test all pages and authentication
- [ ] Commit restructured repository

### Why Restructure First?

**Benefits:**
✅ Clean separation of legacy and new code  
✅ Solution file enables Visual Studio integration  
✅ Easier to add new projects  
✅ Industry standard structure  

**Risks:**
- ⚠️ Breaking existing deployment scripts
- ⚠️ Team members need to update local paths
- ⚠️ IIS/IIS Express configuration changes

**Mitigation:**
- Document all path changes
- Update team via email/chat
- Provide setup script for quick reconfiguration
- Keep backup branch for rollback

**Timeline**: 2-4 hours

---

## Phase 1: Foundation & Setup

### Objectives
- Set up new .NET 9 Blazor infrastructure
- Configure YARP reverse proxy to route all traffic to WebForms
- Establish testing framework
- Document current WebForms application architecture

### Prerequisites
- ✅ Phase 0 (Repository Restructuring) completed
- ✅ Solution file created
- ✅ Development environment configured

### Tasks

#### 1.1 Project Analysis & Documentation
- [ ] Inventory all WebForms pages (.aspx files)
- [ ] Document current application dependencies
- [ ] Map authentication/authorization mechanisms
- [ ] Identify shared components and user controls (.ascx)
- [ ] Document database connections and data access patterns
- [ ] List third-party libraries and dependencies
- [ ] Catalog static resources (CSS, JavaScript, images)

#### 1.2 Create Unit Test Project
**Priority**: HIGH - Foundation for quality assurance

##### Testing Strategy for .NET Framework WebForms

The existing WebForms application is on .NET Framework, which presents testing challenges. We'll use a **hybrid extraction approach**:

**Approach: Extract-Test-Reuse Pattern**
1. Extract business logic from WebForms code-behind into standalone classes
2. Test the extracted logic in .NET 9 test project
3. Reference extracted logic from both WebForms (via .NET Standard bridge) and new Blazor app
4. Gradually replace WebForms code-behind with calls to extracted services

##### Test Project Structure

Create **two test projects** for comprehensive coverage:

**A. WebFormsSample.Core.Tests** (.NET 9 - Primary)
- Target framework: .NET 9
- Tests extracted business logic, services, and utilities
- Uses modern xUnit, Moq, FluentAssertions
- This becomes the primary test suite

**B. WebFormsSample.Legacy.Tests** (.NET Framework 4.x - Temporary)
- Target framework: .NET Framework 4.8 (or whatever WebForms uses)
- Tests code that hasn't been extracted yet
- Uses MSTest or NUnit (better .NET Framework support)
- Will be phased out as logic is extracted

##### Detailed Steps

- [ ] **1.2.1 Create Shared Core Library**
  - Create `WebFormsSample.Core` class library (**.NET Standard 2.0**)
  - Why .NET Standard 2.0? Can be referenced by both .NET Framework AND .NET 9!
  - Project structure:
    ```
    WebFormsSample.Core/
    ├── WebFormsSample.Core.csproj
    ├── Services/
    │   ├── IdentityService.cs
    │   └── ValidationService.cs
    ├── Models/
    │   └── (DTOs and business models)
    ├── Interfaces/
    │   └── (service interfaces)
    └── Utilities/
        └── (helper classes)
    ```

- [ ] **1.2.2 Create Primary Test Project** (.NET 9)
  - Create xUnit test project: `WebFormsSample.Core.Tests`
  - Target framework: .NET 9
  - References: `WebFormsSample.Core`
  - Project structure:
    ```
    WebFormsSample.Core.Tests/
    ├── WebFormsSample.Core.Tests.csproj
    ├── Services/
    │   ├── IdentityServiceTests.cs
    │   └── ValidationServiceTests.cs
    ├── Models/
    │   └── (model tests)
    ├── Utilities/
    │   └── (utility tests)
    └── TestHelpers/
        ├── TestDataBuilder.cs
        └── MockHelpers.cs
    ```

- [ ] **1.2.3 Add Required NuGet Packages** (Core.Tests)
  - `xunit` (v2.9.0+)
  - `xunit.runner.visualstudio`
  - `Microsoft.NET.Test.Sdk`
  - `Moq` (v4.20.0+)
  - `FluentAssertions` (v6.12.0+)
  - `Microsoft.EntityFrameworkCore.InMemory` (for testing data access)
  - `Bogus` (for test data generation)

- [ ] **1.2.4 Create Legacy Test Project** (.NET Framework - Optional)
  - Create NUnit test project: `WebFormsSample.Legacy.Tests`
  - Target framework: .NET Framework 4.8
  - References: Original `WebFormsSample` project
  - **Note**: Only if you need to test existing coupled code before extraction

- [ ] **1.2.5 Extract First Business Logic Example**
  
  **Example: Extract Identity Helper Logic**
  
  Current code (`IdentityModels.cs` in WebForms):
  ```csharp
  public static class IdentityHelper
  {
      public static void SignIn(UserManager manager, ApplicationUser user, bool isPersistent)
      {
          // Tightly coupled to HttpContext
      }
  }
  ```
  
  Extract to (`WebFormsSample.Core/Services/AuthenticationService.cs`):
  ```csharp
  public interface IAuthenticationService
  {
      AuthenticationResult CreateIdentity(string userId, string userName);
      bool ValidateReturnUrl(string url);
  }
  
  public class AuthenticationService : IAuthenticationService
  {
      // Pure business logic - no HttpContext dependency
      public bool ValidateReturnUrl(string url)
      {
          return !string.IsNullOrEmpty(url) && 
                 ((url[0] == '/' && (url.Length == 1 || 
                  (url[1] != '/' && url[1] != '\\'))) || 
                  (url.Length > 1 && url[0] == '~' && url[1] == '/'));
      }
  }
  ```

- [ ] **1.2.6 Write First Tests**
  
  Example test (`WebFormsSample.Core.Tests/Services/AuthenticationServiceTests.cs`):
  ```csharp
  public class AuthenticationServiceTests
  {
      private readonly AuthenticationService _sut;
      
      public AuthenticationServiceTests()
      {
          _sut = new AuthenticationService();
      }
      
      [Theory]
      [InlineData("/Home", true)]
      [InlineData("~/About", true)]
      [InlineData("//external.com", false)]
      [InlineData("http://external.com", false)]
      [InlineData("", false)]
      public void ValidateReturnUrl_ShouldValidateCorrectly(string url, bool expected)
      {
          // Act
          var result = _sut.ValidateReturnUrl(url);
          
          // Assert
          result.Should().Be(expected);
      }
  }
  ```

- [ ] **1.2.7 Update WebForms to Use Extracted Logic**
  
  Update `IdentityModels.cs` to delegate to the service:
  ```csharp
  public static class IdentityHelper
  {
      private static readonly IAuthenticationService _authService = 
          new AuthenticationService();
      
      private static bool IsLocalUrl(string url)
      {
          // Delegate to tested service
          return _authService.ValidateReturnUrl(url);
      }
  }
  ```

- [ ] **1.2.8 Extraction Priority List**
  
  Extract and test in this order:
  1. ✅ **URL validation logic** (already shown above)
  2. **Model validation rules** (email formats, required fields)
  3. **Business calculations** (any math or business rules)
  4. **Data transformation logic** (formatting, parsing)
  5. **Authentication/authorization logic** (claims, roles)
  6. **Database queries** (via repository pattern)

- [ ] **1.2.9 Set Up Continuous Integration**
  - Configure CI pipeline to run `WebFormsSample.Core.Tests`
  - Set minimum code coverage threshold (start with 60%, target 80%)
  - Add test results to build output
  - Configure pre-commit hooks (optional)

##### Testing Guidelines

**What to Extract First:**
- ✅ Static helper methods
- ✅ Validation logic
- ✅ Business rules
- ✅ Data transformations
- ✅ Utility functions

**What to Leave for Later:**
- ❌ Page lifecycle code (Page_Load, etc.)
- ❌ ViewState management
- ❌ Postback handlers
- ❌ Tightly coupled control manipulation

**Best Practices:**
- Keep extracted code **pure** (no side effects when possible)
- Use **dependency injection** for services
- Mock **external dependencies** (database, file system, HTTP)
- Write tests **before** extracting complex logic (TDD approach)
- Use **meaningful test names** that describe behavior

##### Benefits of This Approach

1. **Immediate Value**: Tests run on modern .NET 9 tooling
2. **Progressive Enhancement**: Extract and test incrementally
3. **Code Reuse**: Extracted logic works in both WebForms AND Blazor
4. **Safety Net**: Tests ensure extracted logic works correctly
5. **Future-Proof**: Extracted code is already .NET 9 compatible
6. **Better Architecture**: Forces separation of concerns

##### Success Metrics for 1.2

- ✅ At least one service extracted and tested
- ✅ Test project builds and runs successfully
- ✅ CI pipeline runs tests automatically
- ✅ Code coverage report generated
- ✅ Team understands extraction pattern
- ✅ Documentation of testing approach complete

#### 1.3 Create .NET 9 Blazor Server Application
- [ ] Create new Blazor Server project: `WebFormsSample.BlazorApp`
  - Target framework: .NET 9
  - Enable individual accounts (if needed for authentication)

- [ ] Project structure:
  ```
  WebFormsSample.BlazorApp/
  ├── WebFormsSample.BlazorApp.csproj
  ├── Program.cs
  ├── appsettings.json
  ├── Components/
  │   ├── Layout/
  │   ├── Pages/
  │   └── Shared/
  ├── Services/
  └── wwwroot/
  ```

#### 1.4 Configure YARP Reverse Proxy
- [ ] Add YARP NuGet package: `Yarp.ReverseProxy`

- [ ] Configure YARP in `appsettings.json`:
  ```json
  {
    "ReverseProxy": {
      "Routes": {
        "catch-all": {
          "ClusterId": "webforms-cluster",
          "Match": {
            "Path": "{**catch-all}"
          }
        }
      },
      "Clusters": {
        "webforms-cluster": {
          "Destinations": {
            "webforms": {
              "Address": "http://localhost:[WEBFORMS_PORT]"
            }
          }
        }
      }
    }
  }
  ```

- [ ] Register YARP services in `Program.cs`
- [ ] Add health checks for WebForms backend
- [ ] Configure request/response headers
- [ ] Set up logging and telemetry

#### 1.5 Solution Structure
- [ ] Create solution file: `WebFormsSample.sln`
- [ ] Add all projects to solution:
  - WebFormsSample (existing WebForms project)
  - WebFormsSample.BlazorApp (new Blazor app)
  - WebFormsSample.Tests (new test project)
  - WebFormsSample.Shared (optional - for shared models/DTOs)

#### 1.6 Development Environment Setup
- [ ] Update `.gitignore` for new projects
- [ ] Document local development setup in README.md
- [ ] Configure IIS Express or Kestrel for both applications
- [ ] Set up Docker containers (optional) for consistent environment
- [ ] Configure debugging for multi-project solution

#### 1.7 Testing & Validation
- [ ] Verify WebForms app runs independently
- [ ] Verify Blazor app proxies all requests to WebForms
- [ ] Test authentication flow through proxy
- [ ] Test static resource loading (CSS, JS, images)
- [ ] Verify session state persistence
- [ ] Load testing to ensure no performance degradation

---

## Phase 2: Shared Infrastructure (Future)

### Objectives
- Extract and share business logic
- Implement shared data access layer
- Create shared authentication/authorization

### Tasks (Detailed planning in next iteration)
- [ ] Create `WebFormsSample.Core` class library
- [ ] Extract business logic from WebForms code-behind
- [ ] Implement repository pattern for data access
- [ ] Set up shared authentication middleware
- [ ] Configure shared configuration management

---

## Phase 3: Incremental Page Migration (Future)

### Strategy
Start with simple, low-risk pages and gradually move to complex ones.

### Suggested Migration Order
1. **Static/informational pages** (About, Contact)
2. **Read-only pages** (displaying data)
3. **Simple forms** (basic CRUD operations)
4. **Complex interactive pages**
5. **Pages with complex state management**

### Per-Page Migration Process
1. Analyze page functionality
2. Create Blazor component
3. Migrate business logic to service layer
4. Write unit tests for component
5. Update YARP routing to new Blazor page
6. Integration testing
7. Deploy to staging
8. Monitor and validate
9. Deploy to production

---

## Phase 4: Decommissioning (Future)

### Objectives
- Remove WebForms application
- Clean up proxy configuration
- Optimize Blazor application

---

## Success Criteria

### Phase 1 Completion Criteria
- ✅ Unit test project created and running
- ✅ Blazor app successfully proxies all requests
- ✅ No functional regression from end-user perspective
- ✅ All static resources load correctly
- ✅ Authentication/authorization works through proxy
- ✅ Monitoring and logging in place
- ✅ Documentation complete

### Overall Migration Success Metrics
- Zero downtime during migration
- No loss of functionality
- Improved performance (target: 20% faster page loads)
- Improved maintainability
- Modern development experience (.NET 9)
- Automated test coverage >80%

---

## Risk Management

### Identified Risks
1. **Session State**: WebForms session state may not persist through proxy
   - Mitigation: Test thoroughly, consider distributed session state

2. **ViewState**: Complex WebForms controls rely on ViewState
   - Mitigation: Keep WebForms pages active until fully migrated

3. **Authentication**: Cookie-based auth may have issues across applications
   - Mitigation: Use shared authentication configuration

4. **Performance**: Proxy adds latency
