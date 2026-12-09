# Documentation: `frontend/src/App.jsx`

### 🎯 Purpose & Scope
The `App.jsx` file serves as the root routing component for the frontend application. It composes the user interface by configuring React Router to map URL paths to their corresponding page components. This file solves the problem of centralized navigation setup, ensuring a single source of truth for route definitions and enabling lazy-loading and deep-linking capabilities across the dashboard, graph view, and analytics pages.

### 🏗️ Architecture & Component Design
- **Design Pattern**: React Router v6 (`<BrowserRouter>`, `<Routes>`, `<Route>`) functional component pattern. No class components; pure functional with JSX.
- **Interacting Components**: Imports and renders `Dashboard`, `GraphView`, and `Analytics` as route elements. The router acts as the glue between URL state and page rendering.
- **Module Structure**: Single default export `App`. Imports CSS for global styling (`./App.css`). Designed to be standalone but expects the three child pages to exist at the same path depth.

### 📦 Key Functions / Classes
| Name | Type |