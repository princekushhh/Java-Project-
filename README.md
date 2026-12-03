<h1>FitPulse - Online Fitness Tracking Application (Spring Boot & React)</h1>h1>

  
FitPulse is a full-stack, SaaS-style online fitness tracking web application built using Java 17, Spring Boot 3.3.4, Spring Security (JWT), Spring Data JPA, H2 Database, and a modern React 18 + Vite + Tailwind CSS frontend.


  
The application is architected around clean Layered MVC Architecture, Object-Oriented Programming (OOP), Generics, Stateless JWT Role-Based Access Control, and RESTful API design with full unit-test coverage on core business services.


  

  
<h2>👥 Two-Role Platform Architecture</h2>

  
FitPulse supports a full 2-role authorization model enforced via Spring Security (WebSecurityConfig) and JWT claims:


  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
Role	Responsibilities & Capabilities
Administrator (ROLE_ADMIN)	Manages platform users (create, update, toggle status, role assignment), reviews the Content Approval Queue (approving or rejecting community fitness articles), creates and manages fitness challenges, monitors platform-wide statistics, audits ActivityLog records, and updates SystemSetting parameters.
Member / User (ROLE_USER)	Logs daily workouts with type, duration, intensity, and calories burned; sets and tracks personal FitnessGoal targets; joins public FitnessChallenge competitions and updates progress; inspects visual progress analytics (Recharts); receives rule-based FitnessRecommendation insights; reads notifications; and manages profile & security settings.

  

  
<h2>📊 Architecture & Engineering Matrix</h2>

  
This matrix maps key software engineering concepts directly to their implementation in the codebase:


  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
Engineering Pillar	Implementation Details	Key Classes & Interfaces
Interfaces & Generic Abstraction	Generic repository contracts and Spring Security/Boot lifecycle interfaces	Spring Data JpaRepository<T, Long> implemented across UserRepository, WorkoutRepository, FitnessGoalRepository, FitnessChallengeRepository, ChallengeParticipantRepository, FitnessContentRepository, FitnessRecommendationRepository, NotificationRepository, ActivityLogRepository, RoleRepository, SystemSettingRepository
UserDetails (CustomUserDetails), UserDetailsService (CustomUserDetailsService), CommandLineRunner (DataInitializer)
Generics & Unified DTO Contracts	Type-safe generic response envelopes and paginated wrappers	ApiResponse<T> (standardized success, message, data, timestamp)
PagedResponse<T> (generic pagination container for lists & admin audit logs)
Custom Exception Hierarchy	Domain-specific runtime exceptions mapped to HTTP status codes	ResourceNotFoundException (404 Not Found)
BadRequestException (400 Bad Request)
UnauthorizedException (401 Unauthorized)
Centralized @RestControllerAdvice in GlobalExceptionHandler
Collections, Enums & Streams	Strongly typed domain enums, List, Map, and Java Stream transformations	RoleType, UserStatus, WorkoutType, WorkoutIntensity, GoalType, GoalStatus, ChallengeDifficulty, ChallengeStatus, ContentStatus, ParticipantStatus, ActivityType
Map<String, Object> & Map<String, Long> in AdminController
Stream DTO mapping across WorkoutService, RecommendationService, GoalService
Stateless JWT Security	Token-based authentication and role-based authorization filters	JwtTokenProvider (HMAC-SHA signing & validation with jjwt 0.12.5)
JwtAuthenticationFilter (OncePerRequestFilter)
JwtAuthenticationEntryPoint (401 JSON handler)
BCryptPasswordEncoder & @PreAuthorize("hasAuthority('ROLE_ADMIN')")
Layered MVC & ORM Persistence	Clean separation between REST controllers, transactional services, JPA repositories, and entities	controller.* → service.* (@Transactional) → repository.* → entity.*
Hibernate JPA parameterized queries (zero SQL injection risk)
Automated Unit Testing	Service-layer unit tests with mocked repositories and security dependencies	JUnit 5 + Mockito tests: AuthServiceTest, WorkoutServiceTest, GoalServiceTest, ChallengeServiceTest, UserServiceTest

  

  
<h2>🌟 Application Features</h2>

  
Modern Web UI (React + Vite + Tailwind CSS)

  

  
Responsive SPA powered by React 18, React Router DOM v6, and Tailwind CSS.

  
Interactive data visualizations built with Recharts (ActivityBarChart, CalorieAreaChart, CategoryPieChart).

  
Centralized Axios client (axiosInstance.js) with automatic JWT attachment and Vite /api dev proxy (vite.config.js).

  
Dedicated UserLayout and AdminLayout with route guards (ProtectedRoute), toast notifications (ToastContext), and reusable UI primitives (Modal, ConfirmModal, ProgressBar, LoadingSpinner, EmptyState).

  

  
Member Dashboard (/user/*)

  

  
Overview Dashboard: Quick snapshot of recent workouts, active goals, calorie metrics, and challenge participation.

  
Workout Logger: Create, view, filter, and manage workouts across types (RUNNING, STRENGTH_TRAINING, HIIT, CYCLING, YOGA, CARDIO, WALKING, SWIMMING, etc.) and intensities (LOW, MEDIUM, HIGH).

  
Progress & Analytics: Visual charts tracking workout activity, calorie trends, and category breakdowns.

  
Fitness Goals: Create and track measurable goals (WORKOUT_FREQUENCY, WEIGHT, RUNNING_DISTANCE, CALORIES, etc.) with progress bars and completion status.

  
Challenges & History: Browse public challenges, join competitions, update progress, and view completed challenge history.

  
Smart Recommendations: Rule-based personalized workout, nutrition, and recovery recommendations (RecommendationService) driven by recent activity.

  
Notifications & Profile: Mark alerts as read and update personal fitness metrics (age, gender, height, weight, fitness level, goals) or change password.

  

  
Administrator Dashboard (/admin/*)

  

  
Platform Statistics: Real-time counts for total/active users, workouts, workouts this week, challenges, participants, pending content, and 30-day growth.

  
User Management: View, create, edit, and manage user accounts and roles.

  
Content Approval Queue: Review member-submitted articles (PENDING, APPROVED, REJECTED) across categories such as Workout Tips, Nutrition, and Recovery.

  
Challenge Management: Author and manage platform-wide fitness challenges with difficulty levels and target metrics.

  
Activity Audit Logs: Paginated, searchable audit trail (ActivityLog) tracking registrations, logins, workouts, goals, challenges, and content reviews.

  
System Settings: Configure runtime platform flags (registration_enabled, challenge_participation_enabled, default_workout_duration, content_approval_required, maintenance_mode, etc.).

  

  ```

  
<h2>🏗️ Project Directory Structure</h2>

java project/
├── README.md                                          # Project documentation
├── mvnw                                               # Maven wrapper script
├── scripts/
│   ├── start-db.sh                                    # Optional local MySQL helper script
│   └── stop-db.sh                                     # Optional MySQL shutdown script
├── backend/
│   ├── pom.xml                                        # Spring Boot 3.3.4 Maven build & dependencies
│   └── src/
│       ├── main/
│       │   ├── java/com/fitness/backend/
│       │   │   ├── FitnessApplication.java            # Spring Boot entry point
│       │   │   ├── config/
│       │   │   │   ├── DataInitializer.java           # Startup seed data (users, workouts, goals, challenges, content, settings)
│       │   │   │   └── WebSecurityConfig.java         # SecurityFilterChain, CORS, BCrypt, JWT filter wiring
│       │   │   ├── controller/                        # REST API endpoints (/api/*)
│       │   │   │   ├── AuthController.java            # /api/auth (register, login, forgot/reset password, me)
│       │   │   │   ├── UserController.java            # /api/users
│       │   │   │   ├── WorkoutController.java         # /api/workouts
│       │   │   │   ├── GoalController.java            # /api/goals
│       │   │   │   ├── ChallengeController.java       # /api/challenges
│       │   │   │   ├── ProgressController.java        # /api/progress
│       │   │   │   ├── ContentController.java         # /api/content
│       │   │   │   ├── RecommendationController.java  # /api/recommendations
│       │   │   │   ├── NotificationController.java    # /api/notifications
│       │   │   │   └── AdminController.java           # /api/admin (stats, activity logs, settings)
│       │   │   ├── dto/                               # Request/Response DTOs & generic wrappers
│       │   │   │   └── common/
│       │   │   │       ├── ApiResponse.java           # Generic ApiResponse<T>
│       │   │   │       └── PagedResponse.java         # Generic PagedResponse<T>
│       │   │   ├── entity/                            # JPA entities & domain enums
│       │   │   │   ├── User.java, Role.java, Workout.java, FitnessGoal.java
│       │   │   │   ├── FitnessChallenge.java, ChallengeParticipant.java
│       │   │   │   ├── FitnessContent.java, FitnessRecommendation.java
│       │   │   │   ├── Notification.java, ActivityLog.java, SystemSetting.java
│       │   │   │   └── enums/                         # RoleType, WorkoutType, GoalStatus, ContentStatus, etc.
│       │   │   ├── exception/                         # Custom exceptions & global REST advice
│       │   │   │   ├── BadRequestException.java
│       │   │   │   ├── ResourceNotFoundException.java
│       │   │   │   ├── UnauthorizedException.java
│       │   │   │   └── GlobalExceptionHandler.java
│       │   │   ├── repository/                        # Spring Data JPA repositories
│       │   │   ├── security/                          # JWT provider, filter, entry point & UserDetails
│       │   │   └── service/                           # Transactional business logic
│       │   └── resources/
│       │       └── application.properties             # Server port, H2 datasource, JPA & JWT config
│       └── test/java/com/fitness/backend/service/     # JUnit 5 + Mockito unit tests
│           ├── AuthServiceTest.java
│           ├── ChallengeServiceTest.java
│           ├── GoalServiceTest.java
│           ├── UserServiceTest.java
│           └── WorkoutServiceTest.java
└── frontend/
    ├── index.html                                     # HTML entry point ("FitPulse")
    ├── package.json                                   # React 18, Vite 5, Tailwind, Recharts, Axios
    ├── vite.config.js                                 # Dev server on port 3000 with /api proxy to 8080
    ├── tailwind.config.js
    └── src/
        ├── App.jsx
        ├── main.jsx
        ├── api/axiosInstance.js                       # Axios HTTP client with JWT interceptor
        ├── context/                                   # AuthContext & ToastContext
        ├── routes/                                    # AppRoutes & ProtectedRoute
        ├── components/                                # Charts, common UI components & role layouts
        └── pages/
            ├── public/                                # Landing, Login, Register, Forgot/Reset Password
            ├── user/                                  # UserDashboard, Workouts, Goals, Challenges, Progress, Recommendations, Profile
            └── admin/                                 # AdminDashboard, Users, Content, Challenges, Statistics, Settings, Activity

  

  
##🛠️ Prerequisites & Tech Stack

  

  
Java Development Kit (JDK): Version 17 or higher

  
Backend Framework: Spring Boot 3.3.4 (Web, Data JPA, Security, Validation)

  
Authentication: JSON Web Tokens (io.jsonwebtoken:jjwt-* 0.12.5) + BCrypt

  
Database: H2 In-Memory Database (jdbc:h2:mem:fitness_tracker, zero external DB setup required by default)

  
Build Tool: Apache Maven 3.8+ (or included ./mvnw wrapper)

  
Frontend Stack: Node.js 18+, React 18.3.1, Vite 5.4.8, Tailwind CSS 3.4.13, Recharts 2.12.7, Axios 1.7.7

  

 ```
  
<h2>🚀 Setup & Execution Guide</h2>
```
  
Step 1: Configuration & Seed Data

  
No external database setup is required out of the box—the backend uses an embedded H2 database configured in backend/src/main/resources/application.properties and automatically seeds sample users, workouts, goals, challenges, articles, notifications, recommendations, and settings on startup via DataInitializer.java.


  
You can override the port or JWT secret via environment variables if desired:


  
bash
export PORT=8080
export JWT_SECRET="YourCustom256BitSecretKeyHere"

  
Default Seed Credentials:


  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
Role	Name	Email	Password
Admin (ROLE_ADMIN)	System Administrator	admin@fitness.com	admin123
User (ROLE_USER)	Alex Johnson	user1@fitness.com	password123
User (ROLE_USER)	Sarah Williams	user2@fitness.com	password123
User (ROLE_USER)	Michael Chen	user3@fitness.com	password123
```
  

  
Step 2: Build & Run the Backend (Spring Boot)

  
From the project root directory:


  
bash
# Build the backend JAR (skip tests or run full test suite)
./mvnw -f backend/pom.xml clean package -DskipTests
# Run backend unit tests
./mvnw -f backend/pom.xml test
# Start the Spring Boot server (runs on http://localhost:8080)
java -jar backend/target/online-fitness-tracker-1.0.0.jar

  

  
Step 3: Install Dependencies & Run the Frontend (React + Vite)

  
In a separate terminal window:


  
bash
cd frontend
npm install
npm run dev

  
The Vite development server starts on http://localhost:3000 and automatically proxies all /api/* requests to http://localhost:8080.


  

  
<h2>🔌 Core REST API Overview</h2>

  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  
  ```
  
Endpoint Prefix	Access Level	Purpose
/api/auth/**	Public / Authenticated (/me)	Registration, JWT login, password reset, current user profile
/api/workouts/**	Authenticated (ROLE_USER / ROLE_ADMIN)	Workout CRUD, filtering, and calorie/duration tracking
/api/goals/**	Authenticated	Create, update, and track personal fitness goals
/api/challenges/**	Public (GET) / Authenticated (POST/PUT)	Browse challenges, join, update progress, and admin creation
/api/progress/**	Authenticated	Aggregated progress summaries and chart analytics
/api/recommendations/**	Authenticated	Personalized rule-based fitness recommendations
/api/content/**	Public (GET) / Authenticated / Admin	Community articles & admin approval workflow
/api/notifications/**	Authenticated	User notifications and read status updates
/api/users/**	Authenticated / Admin	Profile updates, password changes, admin user management
/api/admin/**	Admin only (ROLE_ADMIN)	Platform statistics, paginated activity logs, system settings
```
