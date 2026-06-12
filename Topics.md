React all concepts
------------------

Group 1: React Fundamentals (1–50)
----------------------------------
React Introduction
Why React
SPA Architecture
Declarative UI
Imperative vs Declarative Programming
JSX
JSX Expressions
JSX Attributes
JSX Fragments
React.createElement
Virtual DOM
Real DOM
DOM Diffing
Reconciliation
Fiber Architecture Overview
Render Phase
Commit Phase
Concurrent Rendering
Time Slicing
Scheduler
Priority Lanes
Automatic Batching
flushSync
Strict Mode
React Elements
React Nodes
Components
Functional Components
Class Components
Component Tree
Props
Props Drilling
State
State Updates
One-way Data Flow
Parent-Child Communication
Child-to-Parent Communication
Component Lifecycle
Mounting
Updating
Unmounting
Children Prop
Fragments
Keys
Conditional Rendering
List Rendering
Component Composition
Lifting State Up
Reusable Components
Component Identity

Group 2: React Internals (51–100)
---------------------------------
React Fiber
Fiber Node Structure
Fiber Tree
Alternate Fiber Tree
Current Tree
Work-In-Progress Tree
React Work Loop
Units of Work
Render Interruption
Cooperative Scheduling
Priority Scheduling
Lane Model
Update Queue
State Update Queue
Update Priorities
Batching Internals
React Scheduler Internals
Event Priority
Commit Root Process
Layout Effects Execution
Passive Effects Execution
React Reconciliation Algorithm
Key-based Reconciliation
Child Reconciliation
Placement Effects
Update Effects
Deletion Effects
React DOM Renderer
Host Components
Host Config
Custom Renderers
React Native Renderer Concept
Synthetic Event System
Event Delegation Internals
Event Propagation in React
Synthetic Event Lifecycle
Legacy Event Pooling
React Ref Internals
Forward Ref Internals
React Context Internals
Context Propagation
Hook Dispatcher
Hook Linked List
Hook State Storage
Dependency Tracking
Bailout Mechanism
Memoization Internals
React DevTools Architecture
Error Recovery Mechanism
React Compiler Fundamentals

Group 3: Components & Composition Patterns (101–150)
----------------------------------------------------
Presentational Components
Container Components
Smart Components
Dumb Components
Controlled Components
Uncontrolled Components
Compound Components
Advanced Compound Components
Higher Order Components (HOC)
HOC Composition
Render Props Pattern
Function as Child Pattern
Provider Pattern
State Reducer Pattern
Controlled State Pattern
Headless Components
Slot Pattern
Factory Components
Polymorphic Components
Layout Components
Wrapper Components
Shared Components
Feature Components
Domain Components
Reusable UI Components
Component API Design
Component Contracts
Composition over Inheritance
Dependency Injection Pattern
Custom Renderers Pattern
React.cloneElement
React.Children API
React.isValidElement
React Portals Introduction
Dynamic Component Rendering
Conditional Component Rendering
Recursive Components
Lazy Loaded Components
Error Boundary Components
Fallback Components
Skeleton Components
Loading Components
Modal Components
Toast Components
Context-based Components
Controlled Modal Pattern
Wizard Components
Multi-Step Components
Design System Components
Component Library Architecture

Group 4: React Hooks (151–200)
------------------------------
Hooks Overview
Rules of Hooks
Hook Call Order
Hook Lifecycle
useState
State Initialization
Lazy State Initialization
Functional State Updates
Multiple State Variables
State Object Management
useEffect
Effect Lifecycle
Cleanup Functions
Dependency Array
Effect Synchronization
Effect Timing
Stale Closures
Race Conditions in Effects
Abortable Effects
Event Handlers vs Effects
useLayoutEffect
useInsertionEffect
useRef
DOM References
Mutable References
useImperativeHandle
ForwardRef with Hooks
useMemo
Memoization Strategies
Memoization Costs
useCallback
Stable References
useContext
Context Consumption Patterns
useReducer
Reducer Patterns
Lazy Reducer Initialization
useDebugValue
useId
Custom Hooks
Hook Composition
useTransition
startTransition
useDeferredValue
useSyncExternalStore
External Store Subscriptions
useOptimistic
useActionState
useEffectEvent
use() Hook

Group 5: Advanced Hooks & Custom Hook Patterns (201–230)
--------------------------------------------------------
Hook State Queue Internals
Hook Dispatcher Internals
Hook Dependency Analysis
Custom Hook Architecture
Reusable Hook Design
Hook Separation of Concerns
Async Hooks
Promise-based Hooks
Debounce Hook
Throttle Hook
Local Storage Hook
Session Storage Hook
IndexedDB Hook
Previous Value Hook
Toggle Hook
Counter Hook
Click Outside Hook
Media Query Hook
Window Size Hook
Scroll Position Hook
Infinite Scroll Hook
Intersection Observer Hook
Resize Observer Hook
Network Status Hook
Geolocation Hook
WebSocket Hook
Event Listener Hook
Polling Hook
Data Fetching Hook
Hook Testing Strategies

Group 6: State Management (231–300)
-----------------------------------
React State & Context
Local State Management
Shared State Management
Global State Management
Context API
Context Provider
Context Consumer
Nested Contexts
Context Splitting
Context Performance Optimization
Memoized Providers
Context Selector Pattern
Context Re-render Problems
Context Architecture Patterns
Provider Composition
Dependency Injection with Context
Redux Fundamentals
Redux Principles
Single Source of Truth
Immutable State
Pure Reducers
Store
Actions
Action Creators
Reducers
Root Reducer
Dispatch
Subscribe
Middleware
Redux DevTools
Redux Data Flow
State Normalization
Redux Toolkit
Redux Toolkit Overview
configureStore
createSlice
Slice Architecture
Immer
Immutable Updates with Immer
createAsyncThunk
Async State Management
createEntityAdapter
Entity Normalization
Listener Middleware
Custom Middleware
Redux Selectors
Memoized Selectors
Reselect
Selector Optimization
RTK Query
RTK Query Overview
API Slice Creation
Query Endpoints
Mutation Endpoints
Query Hooks
Mutation Hooks
Cache Management
Cache Tags
Cache Invalidation
Polling
Prefetching
Optimistic Updates
Streaming Updates
RTK Query Error Handling
Alternative State Libraries
Zustand
Zustand Middleware
MobX
MobX Observables
Recoil
Jotai
XState
Finite State Machines
Actor Model
Event-Driven State Management

Group 7: Events & Forms (301–350)
---------------------------------
React Events
Synthetic Events
Event Delegation
Event Bubbling
Event Capturing
Prevent Default
Stop Propagation
Event Target vs Current Target
Mouse Events
Keyboard Events
Focus Events
Pointer Events
Touch Events
Clipboard Events
Drag Events
Custom Event Handling
Event Handler Optimization
Event Binding Strategies
Passive Event Listeners
Event Propagation in React
Accessibility and Events
Forms
Controlled Inputs
Uncontrolled Inputs
Form Submission
FormData API
Form State Management
Form Validation
Client-side Validation
Server-side Validation
Field-level Validation
Form-level Validation
Yup Validation
Zod Validation
React Hook Form
Controller Component
useFieldArray
Formik
Dynamic Forms
Nested Forms
Wizard Forms
Multi-Step Forms
Debounced Validation
Async Validation
Password Validation
Date Validation
File Uploads
Image Upload Preview
Drag-and-Drop Uploads
Form Performance Optimization
Form Accessibility
Form Testing

Group 8: Data Fetching & APIs (351–400)
---------------------------------------
HTTP & REST
Fetch API
Axios
HTTP Protocol Basics
HTTP Methods
HTTP Status Codes
Request Headers
Response Headers
Content Types
CORS
REST API Design Basics
Authentication & Authorization
Authentication Concepts
Authorization Concepts
Session Authentication
Cookie Authentication
JWT Authentication
Access Tokens
Refresh Tokens
Token Rotation
OAuth 2.0
OpenID Connect
GraphQL
GraphQL Fundamentals
GraphQL Queries
GraphQL Mutations
GraphQL Subscriptions
Apollo Client
Apollo Cache
Relay
Urql
Modern Data Fetching
TanStack Query Fundamentals
Query Keys
Query Cache
Mutations
Background Refetching
Infinite Queries
Pagination
Optimistic Updates
Query Invalidation
SWR Fundamentals
Real-Time Applications
WebSockets
Socket.IO Concepts
Server-Sent Events (SSE)
Real-Time Data Synchronization
Chat Application Data Flow
Live Dashboard Updates
Request Cancellation
AbortController
Retry Logic
Offline Sync
Conflict Resolution Strategies
Data Fetching Error Handling

Group 9: Routing (401–440)
--------------------------
Client-Side Routing
React Router Fundamentals
BrowserRouter
HashRouter
MemoryRouter
Routes Component
Route Component
Route Matching
Route Ranking
Link Component
NavLink Component
Programmatic Navigation
useNavigate
useLocation
useParams
useSearchParams
Dynamic Routes
Route Parameters
Query Parameters
Nested Routes
Layout Routes
Index Routes
Outlet Component
Route Loaders
Route Actions
Data Routers
Deferred Data Loading
useLoaderData
useActionData
Error Routes
Route Error Boundaries
Protected Routes
Authentication Guards
Authorization Guards
Lazy Routes
Route-Based Code Splitting
Navigation Blocking
Scroll Restoration
Breadcrumb Navigation
TanStack Router

Group 10: Performance Optimization (441–500)
--------------------------------------------
Rendering Performance
React.memo
Custom Comparison Functions
Memoization Strategies
useMemo
useCallback
Stable References
Preventing Unnecessary Re-renders
Re-render Analysis
Component Profiling
Rendering Costs
Concurrent React
Concurrent Rendering
Time Slicing
Scheduler Priorities
startTransition
useTransition
useDeferredValue
Interruptible Rendering
Background Rendering
Concurrent UI Patterns
Suspense Performance
Code Splitting & Bundles
React.lazy
Suspense
Code Splitting
Dynamic Imports
Bundle Splitting
Route-Level Splitting
Component-Level Splitting
Tree Shaking
Dead Code Elimination
Bundle Analysis
Large Data Rendering
List Virtualization
Windowing
react-window
react-virtualized
Infinite Scrolling Performance
Large Table Optimization
Lazy Rendering
Incremental Rendering
Pagination Optimization
Data Grid Performance
Context & State Performance
Context Optimization
Context Splitting
Memoized Context Values
Selector Pattern
Redux Selector Optimization
Reselect
RTK Query Caching Performance
Zustand Performance Patterns
State Normalization Performance
Cache Optimization
Advanced Performance
React Profiler
Profiler API
Flamegraph Analysis
Memory Leak Detection
Memory Profiling
Web Vitals
Interaction Tracing
Resource Preloading
Resource Prefetching
React Compiler & Automatic Optimization

Group 11: Accessibility (501–550)
---------------------------------
Web Accessibility Fundamentals
WCAG Overview
POUR Principles
Semantic HTML
Landmark Elements
Accessible Headings
Accessible Forms
Accessible Labels
Fieldset and Legend
ARIA Fundamentals
ARIA Roles
ARIA States
ARIA Properties
Accessible Buttons
Accessible Links
Accessible Images
Alternative Text (alt)
Decorative Images
Keyboard Accessibility
Keyboard Navigation
Focus Management
Focus Trapping
Focus Indicators
Tab Order
Skip Navigation Links
Screen Readers
Live Regions
Announcements for Dynamic Content
Accessible Tables
Accessible Modals
Accessible Dialogs
Accessible Menus
Accessible Tabs
Accessible Accordions
Accessible Tooltips
Accessible Dropdowns
Accessible Toast Notifications
Accessible Drag and Drop
Color Contrast
Color Blindness Considerations
Reduced Motion Preferences
Accessible Error Messages
Form Accessibility Testing
Accessibility Auditing
axe-core
Lighthouse Accessibility
Accessibility Testing Library
Inclusive Design Principles
Internationalization Accessibility Considerations
Enterprise Accessibility Strategy

Group 12: Testing (551–600)
---------------------------
Testing Fundamentals
Testing Pyramid
Testing Strategy
Test-Driven Development (TDD)
Behavior-Driven Development (BDD)
Unit Testing Fundamentals
Integration Testing Fundamentals
End-to-End Testing Fundamentals
Test Doubles
Mocks
Stubs
Spies
Fixtures
Test Isolation
Arrange-Act-Assert Pattern
Testing Best Practices
Jest / Vitest
Jest Fundamentals
Jest Matchers
Jest Mock Functions
Jest Timers
Jest Snapshots
Vitest Fundamentals
Vitest Mocking
Vitest Coverage Reports
React Testing Library
React Testing Library Fundamentals
Query APIs
User Events
Fire Events
Testing Components
Testing Props
Testing State Changes
Testing Context Providers
Testing Redux Components
Testing RTK Query Components
Testing Async Components
Testing Forms
Testing Accessibility
Testing Error Boundaries
Testing Suspense Components
Testing Custom Hooks
Testing Portals
API & Integration Testing
Mock Service Worker (MSW)
API Mocking Strategies
Network Interception
Contract Testing
Integration Testing Patterns
E2E Testing
Cypress Fundamentals
Playwright Fundamentals
Visual Regression Testing
Cross-Browser Testing
Enterprise Testing Architecture

Group 13: TypeScript + React (601–630)
--------------------------------------
TypeScript Fundamentals
Type Inference
Primitive Types
Object Types
Interfaces
Type Aliases
Union Types
Intersection Types
Literal Types
Enums
Generics
Generic Functions
Generic Components
Generic Hooks
Utility Types
Partial
Required
Pick
Omit
Record
Type Guards
Discriminated Unions
Conditional Types
Mapped Types
React Props Typing
State Typing
Event Typing
Context Typing
Redux Toolkit Typing
RTK Query Typing

Group 14: Enterprise React Architecture & Ecosystem (631–650)
--------------------------------------------------------------
Architecture
Feature-Based Architecture
Domain-Driven Frontend Design
Atomic Design
Design Systems
Component Libraries
Monorepo Architecture
Micro Frontends
Module Federation
Shared UI Packages
Clean Architecture for Frontend
Security
XSS Prevention
CSRF Protection
Content Security Policy (CSP)
Secure Token Storage
OWASP Frontend Risks
Tooling & Build Systems
Vite
Webpack
Babel
ESLint & Prettier
CI/CD for React Applications

Group 15: CSS & UI Engineering(651–700)
---------------------------------------
CSS Cascade
Specificity
CSS Variables
CSS Layers
Flexbox
CSS Grid
Container Queries
Media Queries
Responsive Design
Mobile First Design
BEM
SMACSS
ITCSS
CSS Architecture
CSS Modules
Styled Components
Emotion
Tailwind CSS
Tailwind Configuration
Design Tokens
Theme Systems
Dark Mode
Typography Systems
Fluid Typography
CSS Animations
Keyframes
Transitions
Transformations
Framer Motion
React Spring
GSAP
SVG Animations
Lottie Animations
Responsive Images
Art Direction
CSS Performance
Critical CSS
CSS Containment
Shadow DOM
Web Components
Headless UI
Radix UI
Material UI
Chakra UI
Ant Design
shadcn/ui
Storybook
Design System Documentation
Component Theming
UI Consistency Principles

Group 16: Browser APIs(701-750)
----------------------------------
Browser Rendering Pipeline
Critical Rendering Path
DOM API
BOM API
Local Storage
Session Storage
IndexedDB
Cache API
Service Workers
Web Workers
Shared Workers
Broadcast Channel API
Notification API
Push API
Clipboard API
Fullscreen API
History API
URL API
Geolocation API
File API
Drag and Drop API
Intersection Observer
Resize Observer
Mutation Observer
Performance Observer
Performance API
Navigation Timing API
Web Animations API
Streams API
Fetch Streams
WebRTC
MediaDevices API
Camera Access
Microphone Access
Screen Sharing API
Permissions API
Wake Lock API
Beacon API
Background Sync API
Payment Request API
Credential Management API
Web Share API
Web Crypto API
Compression Streams API
File System Access API
Storage Manager API
Network Information API
Device Memory API
Battery API
Browser Compatibility Strategies

Group 17: Build Tools & Bundlers(751 -800)
------------------------------------------
Module Systems
ES Modules
CommonJS
Bundling Concepts
Webpack Fundamentals
Webpack Loaders
Webpack Plugins
Code Splitting
Tree Shaking
Dynamic Imports
Module Federation
Vite Internals
Rollup
ESBuild
SWC
Turbopack
Babel Fundamentals
Babel Plugins
Babel Presets
Source Maps
Environment Variables
Asset Optimization
Bundle Analysis
Chunk Optimization
CDN Strategies
HTTP Caching
Compression Strategies
Gzip
Brotli
Build Pipelines
Monorepos
Nx
Turborepo
Workspace Management
Package Publishing
Semantic Versioning
npm Internals
pnpm
Yarn
Lock Files
Dependency Resolution
Package Security
Build Performance Optimization
CI Build Optimization
Docker for Frontend
Nginx Deployment
Static Hosting
CloudFront Concepts
Edge Deployment
Build Observability

Group 18: Progressive Web Apps(801-850)
---------------------------------------
PWA Fundamentals
Web App Manifest
Installable Apps
Service Worker Lifecycle
Cache First Strategy
Network First Strategy
Stale While Revalidate
Workbox
Offline First Architecture
Offline Sync
Push Notifications
Background Sync
Periodic Sync
PWA Performance
PWA Security
Lighthouse PWA Audits
App Shell Architecture
Runtime Caching
Pre-Caching
Resource Versioning
Cache Invalidation
Offline Forms
Offline Payments Concepts
Offline Search Concepts
IndexedDB Integration
Storage Quotas
Background Fetch
Push Subscription Management
Install Prompts
Web Push Protocol
Cross Browser PWA Support
PWA Analytics
Mobile PWA UX
Desktop PWA UX
App Updates Strategy
Service Worker Debugging
PWA Monitoring
Progressive Enhancement
Graceful Degradation
Offline Error Recovery
Resource Prioritization
Asset Caching
Data Caching
Network Resilience
Web Performance Metrics
Core Web Vitals
PWA Accessibility
PWA SEO Considerations
Enterprise PWA Architecture
Large Scale PWA Design

Group 19: Frontend System Design(851–900)
---------------------------------------
Frontend System Design Fundamentals
Scalability Principles
Availability Concepts
Reliability Concepts
Performance Budgets
Large Component Libraries
Multi Tenant UI Design
E-commerce Architecture
Dashboard Architecture
CRM Frontend Design
ERP Frontend Design
Chat Application Design
Real-Time Collaboration Design
Search System Design
Notification System Design
Feed System Design
Infinite Scroll Design
Virtualized List Design
Pagination Design
Caching Architecture
Offline Architecture
Authentication Architecture
Authorization Architecture
RBAC Design
ABAC Design
Feature Flag Architecture
Analytics Architecture
Event Tracking Design
A/B Testing Architecture
Observability Design
Error Monitoring Design
Logging Architecture
Micro Frontend Architecture
Shared Component Platform
Design System Platform
Internationalization Architecture
Localization Architecture
Multi Region Deployment Concepts
CDN Design
Edge Computing Concepts
Frontend Security Architecture
Frontend Data Layer Design
API Gateway Concepts
BFF (Backend for Frontend)
Domain Driven Frontend Design
Frontend Clean Architecture
Enterprise Frontend Governance
Technical Debt Management
Architecture Decision Records
Staff Engineer Frontend Architecture