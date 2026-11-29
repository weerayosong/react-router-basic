# Lab 3: Build It — Step-by-Step Guide (React Router & Data Fetching)

This guide walks through building the **Session 3: Routing, Forms & Data Fetching** Lab 3 application from scratch. The objective is to create a List and Detail view (`/users` and `/users/:id`) that fetches live user data from the JSONPlaceholder public REST API (`https://jsonplaceholder.typicode.com/users`).

## Target Project Structure

```text
lab3-users/
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   └── pages/
│       ├── Users.jsx
│       └── UserDetail.jsx
└── package.json
```

---

## Step 1: Initialize the Project with Vite and Install React Router

Run the following commands in your terminal to scaffold a new React application, install `react-router-dom`, and start the development server:

```bash
# 1. Scaffold a new React project using Vite
npm create vite@latest lab3-users -- --template react

# 2. Navigate into the project directory
cd lab3-users

# 3. Install base project dependencies
npm install

# 4. Install React Router v6 for client-side routing
npm install react-router-dom

# 5. Start the local development server (default: http://localhost:5173)
npm run dev
```

Open `http://localhost:5173` in your browser to verify that the starter application runs without errors.

---

## Step 2: Enable Client-Side Routing (`src/main.jsx`)

Open `src/main.jsx` and wrap the root `<App />` component with `<BrowserRouter>`. All React Router components and hooks (`<Routes>`, `<Link>`, `useParams`, `useNavigate`) must operate inside a Router context.

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App.jsx';
import './index.css';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    {/* Wrap the entire application in BrowserRouter to enable SPA navigation */}
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

---

## Step 3: Build the Users List Page (`src/pages/Users.jsx`)

Create a `src/pages` directory and add `src/pages/Users.jsx`. This component fetches the list of users on mount, manages `loading` and `error` states, validates HTTP status codes via `res.ok`, and renders each user as a client-side `<Link>`.

```jsx
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';

export default function Users() {
  // Initialize state for fetched data, loading indicator, and error messages
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Cleanup flag to prevent updating state if the component unmounts mid-request
    let active = true;

    // Declare an inner async function because the useEffect callback itself cannot be async
    async function loadUsers() {
      try {
        const res = await fetch('https://jsonplaceholder.typicode.com/users');

        // fetch() does not reject on 4xx/5xx responses; validate res.ok explicitly
        if (!res.ok) {
          throw new Error(`HTTP ${res.status}`);
        }

        const data = await res.json();
        if (active) {
          setUsers(data);
        }
      } catch (err) {
        if (active) {
          setError(err.message);
        }
      } finally {
        // Ensure the loading state is cleared whether the request succeeds or fails
        if (active) {
          setLoading(false);
        }
      }
    }

    loadUsers();

    // Cleanup function executed when the component unmounts
    return () => {
      active = false;
    };
  }, []); // Empty dependency array ensures the effect runs once on component mount

  // Handle Loading and Error UX states before rendering the list
  if (loading) return <p>Loading...</p>;
  if (error) return <p style={{ color: 'red' }}>Error: {error}</p>;

  return (
    <div>
      <h2>Users · {users.length} found</h2>
      <ul>
        {users.map((user) => (
          // Provide a unique key prop for each rendered list item
          <li key={user.id}>
            {/* Use <Link> instead of <a> to navigate without triggering a full page reload */}
            <Link to={`/users/${user.id}`}>{user.name}</Link>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Step 4: Build the User Detail Page (`src/pages/UserDetail.jsx`)

Create `src/pages/UserDetail.jsx`. This component reads the dynamic `:id` parameter from the URL using `useParams()`, fetches the corresponding user record whenever `id` changes, and provides a programmatic Back button via `useNavigate(-1)`.

```jsx
import { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';

export default function UserDetail() {
  // Extract the dynamic ":id" segment from the current URL (e.g., /users/1 -> id = "1")
  const { id } = useParams();

  // Retrieve the navigate function for programmatic navigation
  const navigate = useNavigate();

  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    // Cleanup flag prevents race conditions if the user switches IDs rapidly
    let active = true;

    // Reset loading and error states before starting a new request for the updated ID
    setLoading(true);
    setError(null);

    async function loadUser() {
      try {
        const res = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);

        if (!res.ok) {
          throw new Error(`HTTP ${res.status}`);
        }

        const data = await res.json();
        if (active) {
          setUser(data);
        }
      } catch (err) {
        if (active) {
          setError(err.message);
        }
      } finally {
        if (active) {
          setLoading(false);
        }
      }
    }

    loadUser();

    // Mark the previous request as stale when "id" changes or the component unmounts
    return () => {
      active = false;
    };
  }, [id]); // Re-run the effect whenever the URL parameter "id" changes

  if (loading) return <p>Loading...</p>;
  if (error) return <p style={{ color: 'red' }}>Error: {error}</p>;
  if (!user) return <p>User not found.</p>;

  return (
    <div>
      <h2>{user.name}</h2>
      <p>
        <strong>Email:</strong> {user.email}
      </p>
      <p>
        <strong>Phone:</strong> {user.phone}
      </p>

      {/* Navigate one step backward in the browser history stack */}
      <button type="button" onClick={() => navigate(-1)}>
        Back
      </button>
    </div>
  );
}
```

---

## Step 5: Configure Application Routes (`src/App.jsx`)

Update `src/App.jsx` to declare the application routes, redirect the root path (`/`) to `/users`, and define a catch-all 404 route (`path="*"`) at the bottom.

```jsx
import { Routes, Route, Navigate } from 'react-router-dom';
import Users from './pages/Users';
import UserDetail from './pages/UserDetail';

export default function App() {
  return (
    <div style={{ padding: '24px', fontFamily: 'sans-serif' }}>
      <Routes>
        {/* Redirect the root path "/" to "/users" and replace the history entry */}
        <Route path="/" element={<Navigate to="/users" replace />} />

        {/* List page route */}
        <Route path="/users" element={<Users />} />

        {/* Dynamic detail page route using the ":id" URL parameter */}
        <Route path="/users/:id" element={<UserDetail />} />

        {/* Catch-all 404 route — must always be placed last */}
        <Route path="*" element={<h2>404 — Page Not Found</h2>} />
      </Routes>
    </div>
  );
}
```

---

## Step 6: Verification Checklist

Open `http://localhost:5173` in your browser and verify each requirement:

- [ ] The `/users` list page loads and displays all 10 users.
- [ ] A `Loading...` indicator is visible before the API response arrives.
- [ ] Clicking a user name navigates to `/users/:id` without reloading the page.
- [ ] The detail page displays the matching `name`, `email`, and `phone` for the selected `id`.
- [ ] Clicking the **Back** button returns to the `/users` list page.
- [ ] Opening browser DevTools (`F12`) under the **Network** tab shows `GET /users` (`200`) and `GET /users/1` (`200`).

---

## Stretch Goals (Optional Challenges)

Once the core requirements pass, extend the application with the following enhancements:

| # | Challenge | Implementation Summary |
| :--- | :--- | :--- |
| 1 | Search Filter | Add a search input to filter the user list and persist the query string in the URL with `useSearchParams()`. |
| 2 | Custom `useFetch` Hook | Extract the shared `data`, `loading`, and `error` fetching logic into a reusable `src/hooks/useFetch.js` hook. |
| 3 | Error & Retry Action | Display a clear error message with a **Retry** button to re-trigger the request on failure. |
| 4 | Shared Navbar Layout | Create a parent `<Layout />` route with a persistent navigation bar and an `<Outlet />` for child routes. |
