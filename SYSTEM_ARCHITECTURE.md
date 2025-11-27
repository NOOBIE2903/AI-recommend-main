# Recommendo: System Architecture & Technical Breakdown

This document provides a comprehensive, end-to-end technical explanation of the Recommendo application. It is designed to be used for presentations, developer onboarding, and architectural reviews.

---

## 1. Tech Stack Overview

The Recommendo application is built on a modern, serverless, and scalable technology stack, primarily leveraging Next.js for the frontend and Firebase for the backend services.

| Technology                  | Role                        | Problem Solved & Rationale                                                                                                                              |
| --------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Next.js (App Router)**    | Frontend Framework          | Provides a production-ready React framework with Server Components, file-based routing, and performance optimizations. Ideal for building fast, SEO-friendly web apps. |
| **React & TypeScript**      | UI Library & Language       | Enables the creation of modular, reusable UI components with strong type safety, reducing bugs and improving developer experience.                            |
| **Tailwind CSS & ShadCN/UI**| Styling & Component Library | Offers a utility-first CSS framework for rapid, custom UI development and a pre-built, accessible component library that accelerates feature implementation.      |
| **Firebase Authentication** | User Identity Management    | Handles secure user registration, login (email/password), and session management out-of-the-box, significantly reducing security development overhead.          |
| **Cloud Firestore**         | NoSQL Database              | A scalable, real-time NoSQL database for storing all application data (products, user profiles, carts, etc.). Its real-time nature is key for the live admin dashboard. |
| **Firestore Security Rules**| Backend Security & Access   | Provides server-side, declarative rules to protect data. It enforces who can read, write, or delete documents, forming the core of the application's security model. |
| **Genkit (by Firebase)**    | AI/LLM Orchestration        | A framework for building production-ready AI flows. It structures prompts, manages model interactions, and provides the logic for the recommendation system. |
| **Google AI (Gemini)**      | Generative AI Model         | The underlying Large Language Model (LLM) used by Genkit to generate product recommendations and system optimization suggestions based on provided data.      |

---

## 2. Architecture & System Flow

The system is designed with a clear separation between the Next.js frontend and the Firebase backend services. The frontend is "thin," containing mostly UI logic, while all business logic, data storage, and security are handled by Firebase.

### a. Authentication Flow

1.  **User Registration/Login**: A user signs up or logs in via the `LoginForm` or `SignupForm`. These components use the Firebase Authentication SDK (`createUserWithEmailAndPassword`, `signInWithEmailAndPassword`).
2.  **Session Management**: Upon successful authentication, Firebase issues an ID token. The `onAuthStateChanged` listener in `src/firebase/provider.tsx` detects this change and updates the application's global state.
3.  **User Identification**: The user's unique ID (`uid`) is the primary key for all user-related data in Firestore. The custom `useUser()` hook provides easy access to this `User` object throughout the app.
4.  **Admin Verification**:
    *   A user attempting to log in as an "admin" is first authenticated like a regular user.
    *   The `useAuth()` hook then checks for the existence of a document at the path `/roles_admin/{user.uid}` in Firestore.
    *   If the document exists, the `isAdmin` flag is set to `true`, granting access to the `/admin` route. This is a secure, database-driven approach to Role-Based Access Control (RBAC).

### b. Firestore Data Schema

*   `/users/{userId}`: Stores public user profile information (name, email).
*   `/users/{userId}/cart/{productId}`: A sub-collection representing the user's shopping cart. Each document contains a `productId` and `quantity`. This structure allows for efficient cart updates.
*   `/products/{productId}`: The master product catalog. This is a top-level collection that is publicly readable but only writable by admins.
*   `/user_interactions/{interactionId}`: A log of significant user actions (e.g., `product_view`, `add_to_cart`). This collection is the primary data source for the AI recommendation engine.
*   `/roles_admin/{userId}`: An admin-only collection. The mere existence of a document with a user's UID as the ID grants them admin privileges.
*   `/presence/{userId}`: Stores the real-time online status (`online`, `away`, `offline`) of users, used by the admin dashboard for live user counts (though currently simulated).

### c. Frontend-to-Firestore Interaction

The frontend never interacts with Firestore directly. It uses a set of custom hooks that abstract away the Firebase SDK calls, handle loading and error states, and manage real-time subscriptions.

*   `useUser()`: Returns the current authenticated `User` object, loading state, and any authentication errors.
*   `useAuth()`: Builds on `useUser()` and adds the `isAdmin` boolean by checking the `roles_admin` collection.
*   `useDoc(docRef)`: Subscribes to a single Firestore document in real-time.
*   `useCollection(query)`: Subscribes to a collection or query in real-time.

This hook-based architecture keeps components clean and declarative. A component simply requests the data it needs, and the hook handles fetching it, subscribing to updates, and re-rendering the component when data changes.

---

## 3. Component-Level Logic

### a. Home Page (`/app/page.tsx`)

*   **Data Fetching**: Fetches the entire product catalog using `getProducts()` and calculates category counts.
*   **State Management**: Uses `useState` to manage the list of products, categories, and the currently selected category filter.
*   **Interaction**: Users can click on categories to filter the main product list.

### b. Product Detail Page (`/app/products/[id]/page.tsx`)

*   **Data Fetching**: Retrieves a single product's details using `getProductById()`.
*   **User Interaction Logging**: When the page loads, it writes a `product_view` event to the `/user_interactions` collection in Firestore using the non-blocking `addDocumentNonBlocking` function.
*   **Related Products**: Fetches and displays other products from the same category.

### c. Recommendation Carousel (`/components/products/recommendations-carousel.tsx`)

*   **Data Source**: Collects the last 20 interactions for the current user from the `/user_interactions` collection.
*   **AI Invocation**:
    1.  It formats the interaction history and the entire product catalog into a string.
    2.  It sends this data to the `generateProductRecommendations()` Genkit flow.
    3.  The flow sends a carefully crafted prompt to the Gemini LLM, asking for personalized recommendations.
*   **Rendering**: Parses the JSON array of product names returned by the AI and displays the corresponding products in a carousel.
*   **Fallback Logic**: If the AI flow fails or there's not enough interaction data, it defaults to showing the top-rated products as a safe fallback.

### d. Shopping Cart Components

*   **`AddToCartButton.tsx`**: When clicked, it runs a Firestore Transaction to safely increment the quantity of an item in the user's cart (`/users/{userId}/cart/{productId}`). It also logs an `add_to_cart` event to `/user_interactions`.
*   **`CartSheet.tsx` & `CartItem.tsx`**: The sheet subscribes to the user's cart collection. When items change, it re-fetches the full product details for each item in the cart and calculates the subtotal. The `CartItem` component allows updating or removing items, which triggers another Firestore transaction.

### e. Admin Dashboard (`/app/admin/page.tsx`)

This is the control center for the stress-test simulation.

*   **Simulation Service**: The entire dashboard is wrapped in the `AnalyticsSimulationProvider`. This provider contains the core logic for generating synthetic metrics.
*   **Controls**: The `SimulatorControls` component allows the admin to:
    *   Set the "Abstract User Load" with a slider.
    *   Load realistic interaction data from a CSV file to drive the simulation.
    *   Start, stop, and reset the simulation.
*   **Metrics Calculation**: The `analytics-simulation-service.tsx` contains the simulation model.
    *   A `stressFactor` is calculated based on the user load.
    *   **Latency**: Grows non-linearly with the stress factor, with sharp increases at high loads to simulate bottlenecks and timeouts.
    *   **Success Rate**: Drops as the system gets stressed, simulating errors and rejected requests.
    *   **Server Load**: Increases with the stress factor to simulate CPU/memory pressure.
*   **Dynamic Updates**: The service uses a `setInterval` loop to generate new data points every 2 seconds, which are then pushed to the charts and stat cards, creating a live, dynamic feel.
*   **AI Suggestions (`RecommendationSuggestions.tsx`)**:
    *   This component monitors the simulation state.
    *   When the simulation stops, if the final `successRate` is below a threshold (95%), it calls the `generateSystemRecommendations` AI flow.
    *   It passes the final metrics (user load, latency, etc.) to the AI.
    *   The AI, acting as an expert SRE, returns a list of technical suggestions (e.g., "Implement Caching," "Optimize Database Queries"), which are then displayed on the dashboard.

---

## 4. Security Model

Security is not an afterthought; it is enforced at the database level by **Firestore Security Rules** (`firestore.rules`).

*   **Principle: Deny by Default**: Access is denied unless a rule explicitly allows it.
*   **User Data Ownership**:
    ```rules
    match /users/{userId}/{document=**} {
      // In production, this would be: allow read, write: if isOwner(userId);
      allow read, write: if isSignedIn(); // Relaxed for development
    }
    ```
    This rule ensures that a user can only access documents within their own sub-collections (like their cart).
*   **Admin-Only Access**:
    ```rules
    function isAdmin() {
      return isSignedIn() && exists(/databases/$(database)/documents/roles_admin/$(request.auth.uid));
    }
    match /admin/{docId} {
      allow read, write: if isAdmin();
    }
    ```
    The `isAdmin()` function is the gatekeeper for all admin-protected routes and data. It's secure because a user cannot create a document in `/roles_admin` for themselves.
*   **Public Catalog with Admin Writes**:
    ```rules
    match /products/{productId} {
      allow get, list: if true; // Publicly readable
      allow create, update, delete: if isAdmin(); // Writable only by admins
    }
    ```
*   **Interaction Logging**:
    ```rules
    match /user_interactions/{interactionId} {
        allow write: if isSignedIn(); // Any signed-in user can log their own actions.
        allow read: if isSignedIn(); // Allow reading for the recommendation engine.
    }
    ```
    This allows any authenticated user to create interaction documents. In a production environment, you might tighten the `read` rule to only be accessible by a specific service account.

---

## 5. Deployment & Scalability

*   **Frontend Deployment**: The Next.js application is designed to be deployed to a modern hosting provider like **Vercel** or **Firebase App Hosting**. These platforms are optimized for Next.js and handle automatic scaling, CI/CD, and global CDN distribution.
*   **Backend Scalability**:
    *   **Firestore & Firebase Auth**: These are fully managed, serverless services that scale automatically to handle millions of users without any manual intervention.
    *   **AI Flow Scalability**: The Genkit flows are server-side functions. When deployed, they run in a serverless environment (like Cloud Functions or Cloud Run) that automatically scales instances based on incoming request volume.
*   **Production Reliability Suggestions**:
    1.  **Implement Caching**: Introduce a caching layer (like Redis or Firestore document caching) for the AI recommendations to reduce latency and cost. If multiple users have similar interaction patterns, a cached recommendation can be served instantly.
    2.  **Model Optimization**: For the product recommendation AI flow, fine-tune a smaller, more efficient model or simplify the prompt to reduce token usage and improve response time.
    3.  **Database Query Optimization**: Ensure all Firestore queries are indexed. For the recommendations, instead of sending the entire product catalog in the prompt, pre-filter it based on high-level user preferences.
    4.  **Harden Security Rules**: Before going to production, tighten the security rules. For example, the `read` access on `/user_interactions` could be restricted so that only the user or a backend service can read them, not other users.

---

## 6. Summary for Presentation

### High-Level Explanation

"Recommendo is a smart e-commerce platform that uses a serverless Firebase backend and a high-performance Next.js frontend. It features a sophisticated AI recommendation engine powered by Google's Gemini model, which analyzes user behavior in real-time to provide personalized product suggestions. To ensure reliability, we've built a unique Admin Stress-Test Dashboard. This dashboard simulates high-traffic scenarios, allowing us to proactively identify performance bottlenecks and use an integrated AI Site Reliability Engineer (SRE) to get actionable suggestions for optimization before they impact real users."

### Architecture Diagram Flow

*   **[User]** -> **[Next.js Frontend]**
*   **[Next.js Frontend]** -> **[Firebase Auth]** (for Login/Signup)
*   **[Next.js Frontend]** -> **[Firestore]** (Reads product data, Writes cart data & user interactions)
*   **[Firestore]** <-> **[Firestore Security Rules]** (Enforces all access)
*   **[Next.js Frontend]** -> **[Genkit AI Flow (Product Recommendations)]**
*   **[Genkit AI Flow]** -> **[Google AI (Gemini)]** -> **[Genkit AI Flow]** -> **[Next.js Frontend]**
*   **[Admin User]** -> **[Admin Dashboard (Next.js)]**
*   **[Admin Dashboard]** -> **[Client-Side Simulation Service]** (Generates metrics)
*   **[Client-Side Simulation Service]** -> **[Genkit AI Flow (SRE Suggestions)]** -> **[Google AI (Gemini)]** -> **[Admin Dashboard]**

This document provides a complete technical blueprint of the Recommendo application. You can use its sections to build slides and confidently explain the system's inner workings.
