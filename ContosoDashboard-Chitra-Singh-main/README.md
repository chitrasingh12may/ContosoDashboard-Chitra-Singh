ContosoDashboard

The ContosoDashboard application is intended for TRAINING PURPOSES ONLY.

The ContosoDashboard repository contains the starter-code project for training in Spec-Driven Development (SDD) using the GitHub Spec Kit. ContosoDashboard is a fictional application created solely for educational purposes.

The project codebase is NOT intended for production environments.
The project architecture is NOT intended to serve as a reference architecture for production applications.
The project is NOT actively maintained and may contain bugs or security vulnerabilities.
The project is provided "as-is", without warranties or support of any kind.
The project implements mock authentication and authorization for training purposes only.
The project does NOT implement cloud integration or external service dependencies. It runs locally and offline to maximize training availability.
The project demonstrates good coding practices, simplified for a training context, with known and documented limitations.
🔒 Security Features (Training Implementation)

This application includes a mock authentication system designed for training without requiring external dependencies.

✅ Cookie-based authentication with 8-hour sliding expiration
✅ Claims-based identity with user roles
✅ Razor Pages for login/logout with proper HTTP request handling
✅ Custom authentication state provider for Blazor Server integration
✅ Authorization enforcement on all protected pages using the [Authorize] attribute
✅ Role-based access control (RBAC) with hierarchical permissions
✅ Service-level security to prevent unauthorized data access
✅ IDOR (Insecure Direct Object Reference) protection
✅ Defense in depth through middleware, page attributes, and service-level checks
✅ Security headers (CSP, X-Frame-Options, X-XSS-Protection, etc.)
✅ Cookie security with sliding expiration
✅ User isolation: each user can access only their authorized data
✅ No external services required, making the application suitable for offline training

Note: The mock authentication system is intended for training purposes only. Production deployments require proper identity providers, password hashing, MFA, OAuth 2.0/OpenID Connect, and compliance with applicable security standards (including WCAG 2.1 and TLS encryption), along with audit logging.

Mock Login System

Available Users (no password required; select a user from the dropdown):

Display Name	Email	Role	Department
System Administrator	admin@contoso.com	Administrator	IT
Camille Nicole	camille.nicole@contoso.com	Project Manager	Engineering
Floris Kregel	floris.kregel@contoso.com	Team Lead	Engineering
Ni Kang	ni.kang@contoso.com	Employee	Engineering

Login Process:

Navigate to /login (you will be redirected automatically if you are not authenticated).
Select a user from the dropdown.
Click Login. You will be redirected to the dashboard as the selected user.

⚠️ Important: This mock authentication system is for training purposes only. Production applications should use Azure AD, Microsoft Entra ID, Identity Server, Auth0, or similar identity providers with proper password hashing, MFA, and OAuth 2.0/OpenID Connect.

Overview

ContosoDashboard is built using ASP.NET Core 8.0 with Blazor Server and provides a centralized platform for:

Task management and tracking
Project oversight and collaboration
Team coordination
Notifications and announcements
User profile management
Features
✅ Implemented Features
Mock Authentication System: User-selection login, cookie-based authentication, and claims-based identity.
Authorization Enforcement: [Authorize] attributes on protected pages and role-based authorization policies.
Dashboard Home Page: Personalized dashboard with summary cards displaying active tasks, due dates, projects, and notifications.
Task Management: View, filter, sort, and update tasks with priority levels and status tracking.
Project Management: Browse projects with completion percentages, team members, and status indicators.
Project Details: Detailed project view with task lists, team members, and project statistics.
Team Directory: Browse team members by department, including their status, roles, and contact information.
Notifications Center: View and manage notifications with read/unread status and priority indicators.
User Profile: Update personal information, availability status, and notification preferences.
Service-Level Security: Authorization checks to help prevent IDOR vulnerabilities.
Data Models: Entity Framework models for Users, Tasks, Projects, Notifications, and Announcements.
Business Services: Service layer covering core functionality, including Tasks, Projects, Users, Notifications, and Dashboard operations.
Database Context: EF Core DbContext with entity relationships, indexes, and seed data.
🔧 Technical Stack
Framework: ASP.NET Core 8.0
UI: Blazor Server
Database: SQL Server LocalDB with Entity Framework Core
Authentication: Cookie-based mock authentication for training (with Azure AD/Microsoft Entra ID migration in mind)
Authorization: Claims-based identity with role-based access control
Styling: Bootstrap 5.3 with Bootstrap Icons
Architecture: Separation of concerns across Models, Services, Data, and Pages layers
Security: IDOR protection, service-level authorization, and [Authorize] attributes
Architecture Principles
Offline-First with Cloud Migration Path

This training application follows an offline-first architecture with abstraction layers designed to support future migration to Azure services.

Current Implementation (Training/Offline):

Database: SQL Server LocalDB for local development.
File Storage: Local filesystem for file-based features.
Authentication: Cookie-based mock authentication.

Production Migration Path:

Database: Azure SQL Database (update the connection string and any provider-specific configuration as required).
File Storage: Azure Blob Storage (replace the IFileStorageService implementation).
Authentication: Microsoft Entra ID (replace the authentication configuration and middleware as required).

Key Design Pattern - Infrastructure Abstraction:

Infrastructure dependencies use interface abstractions to support switching between local and cloud implementations.

csharp
// Example: File storage abstraction
public interface IFileStorageService
{
    Task<string> UploadAsync(Stream fileStream, string fileName, string contentType);
    Task DeleteAsync(string filePath);
    Task<Stream> DownloadAsync(string filePath);
}

// Training: LocalFileStorageService (uses System.IO)
// Production: AzureBlobStorageService (uses Azure SDK)
// Switch implementations through dependency injection.


Benefits of This Approach:

Students learn abstraction patterns and dependency injection.
Training works offline without requiring Azure subscriptions or cloud infrastructure costs.
Migration to production can be simplified through configuration and implementation changes.
Business logic can remain independent of infrastructure implementations.
Demonstrates industry-standard separation of concerns.

File Upload Best Practice: When implementing file uploads, generate unique file paths (using GUIDs) before inserting records into the database. This helps prevent duplicate key violations and orphaned records.

Getting Started
Prerequisites
.NET 8.0 SDK or later
SQL Server LocalDB
Visual Studio 2022 or Visual Studio Code
Quick Start
Navigate to the project directory:
powershell
cd ContosoDashboard

Run the application (the database will be created automatically if it does not exist):
powershell
dotnet run

Open your browser and navigate to http://localhost:5000.
Log in by selecting any user from the dropdown. No password is required.

The application automatically creates and seeds the database on first run with sample users, projects, tasks, and announcements.

Testing Security Features
Test 1: Authentication Required
Open the application in an incognito/private browser window.
Try navigating to https://localhost:xxxx/tasks.
Expected: You are redirected to /login.
Test 2: User Isolation
Log in as Ni Kang.
Note the tasks and projects displayed.
Log out and log in as Floris Kregel.
Expected: Different tasks and projects are displayed based on the logged-in user's permissions.
Test 3: IDOR Protection
Log in as Ni Kang and view a project (note the ID in the URL).
Log out and log in as System Administrator.
Try accessing the same project using its URL.
Expected: Access is granted only if the user is a member of that project, according to the application's authorization rules.
Test 4: Role-Based Features
Log in as different users to observe varying access levels:
Employee: View assigned tasks and update task status.
Project Manager: Manage projects and assign tasks.
Administrator: Access administrative functionality.
Project Structure
plaintext
ContosoDashboard/
├── Data/
│   └── ApplicationDbContext.cs         # EF Core database context
├── Models/
│   ├── User.cs                         # User entity with roles
│   ├── TaskItem.cs                     # Task entity
│   ├── Project.cs                      # Project entity
│   ├── TaskComment.cs                  # Task comments
│   ├── Notification.cs                 # User notifications
│   ├── ProjectMember.cs                # Project team members
│   └── Announcement.cs                 # System announcements
├── Services/
│   ├── IUserService.cs / UserService.cs
│   ├── ITaskService.cs / TaskService.cs
│   ├── IProjectService.cs / ProjectService.cs
│   ├── INotificationService.cs / NotificationService.cs
│   ├── IDashboardService.cs / DashboardService.cs
│   └── CustomAuthenticationStateProvider.cs  # Blazor Server auth integration
├── Pages/
│   ├── Index.razor                     # Dashboard home page
│   ├── Login.cshtml / Login.cshtml.cs  # Mock authentication login (Razor Page)
│   ├── Logout.cshtml / Logout.cshtml.cs # Logout handler (Razor Page)
│   ├── Tasks.razor                     # Task list and management
│   ├── Projects.razor                  # Project list view
│   ├── ProjectDetails.razor            # Individual project details
│   ├── Team.razor                      # Team member directory
│   ├── Notifications.razor             # Notification center
│   ├── Profile.razor                   # User profile page
│   └── _Host.cshtml                    # Blazor Server host page
├── Shared/
│   ├── MainLayout.razor                # Main layout template
│   └── NavMenu.razor                   # Navigation sidebar
├── wwwroot/
│   └── css/site.css                    # Custom styles
├── Program.cs                          # Application entry point
├── appsettings.json                    # Configuration
└── ContosoDashboard.csproj             # Project file

Configuration
Database Connection

The default connection string in appsettings.json uses SQL Server LocalDB:

json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=ContosoDashboard;Trusted_Connection=True;MultipleActiveResultSets=true"
}


Update this connection string if you are using a different SQL Server instance.

Production Authentication Guidance

This training application uses mock authentication. Production applications should implement the following:

Integrate a proper identity provider (Microsoft Entra ID, Identity Server, Auth0, etc.).
Implement secure password hashing and salting (e.g., bcrypt or PBKDF2), where applicable.
Enable multi-factor authentication (MFA).
Implement OAuth 2.0/OpenID Connect protocols.
Add rate limiting and account lockout policies.
Implement comprehensive audit logging.
Use secure session management with appropriate idle timeouts.
Define and enforce appropriate password complexity and rotation policies, where applicable.

Refer to Microsoft's ASP.NET Core Security documentation for production implementation guidance.

User Roles

The application supports four role levels with hierarchical permissions:

Employee: View and update assigned tasks, view projects where the user is a member, and manage their own profile.
TeamLead: All Employee permissions, plus the ability to view team member activities.
ProjectManager: All TeamLead permissions, plus the ability to create and manage projects and assign tasks.
Administrator: Full system access, including administrative functionality.
Sample Data

The application includes pre-seeded data for testing.

Users (all available for mock login):

admin@contoso.com - System Administrator (Administrator role)
camille.nicole@contoso.com - Camille Nicole (Project Manager role)
floris.kregel@contoso.com - Floris Kregel (Team Lead role)
ni.kang@contoso.com - Ni Kang (Employee role)

Sample Project:

ContosoDashboard Development: Includes three sample tasks in various states.
Application Pages
Page	Route	Description	Authentication Required
Login	/login	User selection for mock authentication	No
Dashboard	/	Summary, announcements, and quick actions	Yes
Tasks	/tasks	View and manage your tasks	Yes
Projects	/projects	View your projects	Yes
Project Details	/projects/{id}	Detailed project view	Yes (member only)
Team	/team	View team members	Yes
Notifications	/notifications	Manage notifications	Yes
Profile	/profile	Edit your profile	Yes
Logout	/logout	End session and clear cookies	Yes
Key Functionalities
Dashboard (Home Page)
Summary cards displaying key metrics.
Active announcements.
Quick action links.
Recent notifications feed.
Task Management
Filter tasks by status, priority, and project.
Update task statuses using dropdown controls.
Priority-based color coding.
Overdue task highlighting.
Project Management
Project cards with progress bars.
Completion percentage calculations.
Team member visibility.
Project status indicators.
User Profile
Edit personal profile information.
Manage availability status.
Configure notification preferences.
Display user initials when no profile photo is available.
Troubleshooting
Can't Log In
Ensure the database has been created by running dotnet run.
Verify that the seeded users exist in the database.
Clear browser cookies and try again.
Redirected to Login After Logging In
Ensure browser cookies are enabled.
Clear the browser cache and cookies.
Try using an incognito/private browsing window.
Can't Access a Page
Verify that you are logged in (your username should appear in the top-right corner).
Check whether your role has permission to access the requested resource.
Verify that you are a member of the project or have the required permissions to access the task.
Database Issues

Option 1: Recreate the Database Using LocalDB

powershell
sqllocaldb stop mssqllocaldb
sqllocaldb delete mssqllocaldb
# Run the application again to recreate the database.


Option 2: Using EF Core Tools

Delete the database:
powershell
dotnet ef database drop --force

Recreate the database by running the application. It will automatically create and seed the database.

Note: The application uses EnsureCreated() for development. Running dotnet run automatically creates and seeds the database if it does not already exist.

Security Concepts and Patterns

This training application demonstrates the following security concepts and patterns:

Authentication Patterns: Implementing and configuring authentication.
Authorization Enforcement: Using authorization attributes and policies.
Claims-Based Identity: Working with user claims and identities.
IDOR Prevention: Implementing service-level authorization checks.
Security Best Practices: Applying defense in depth and the principle of least privilege.
ASP.NET Core Security: Understanding industry-standard security patterns and middleware.
Known Limitations (Training Context)

This is a training application, not production-ready software. Known limitations include:

Mock Authentication: No real passwords are required. Anyone can select any available user account.
No Rate Limiting: The application does not implement rate limiting or protection against repeated login attempts.
No Audit Logging: Security events, including logins, authentication failures, and data changes, are not logged.
Simplified Input Validation: Production applications require more comprehensive input validation.
No Session Timeout Warnings: Users are not notified before their sessions expire.
CSP Includes Unsafe Directives: 'unsafe-inline' and 'unsafe-eval' are required for the current Blazor Server implementation but are not ideal from a security perspective.
No Email Verification: User email addresses are not validated.
No Account Lockout: Failed login attempts do not trigger account lockout policies.

These limitations are intentional and are maintained to keep the training application simple and self-contained. Production applications must address these security concerns before deployment.

Code Quality Features

The application demonstrates several good coding practices:

Database indexes on frequently queried fields to improve performance.
Async/await patterns throughout the application for non-blocking operations.
Entity Framework Core eager loading (.Include()) to help prevent N+1 query problems.
Clear separation of concerns across Models, Services, Data, and Pages.
Dependency injection to promote loose coupling and testability.