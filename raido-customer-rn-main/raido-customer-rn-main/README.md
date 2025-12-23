# Raido Customer RN

This repository contains the source code for the Raido Customer mobile application, built with React Native.

## 1. Introduction

Raido is a next-generation ride-hailing platform. This project is the customer-facing mobile application for iOS and Android. It is built using the React Native Eon framework, focusing on a clean, scalable, and future-proof architecture.

## 2. Local Development Setup

Follow these instructions to get the project running on your local machine for development and testing purposes.

### 2.1. Prerequisites

- **Node.js:** v18 or higher. We recommend using [nvm](https://github.com/nvm-sh/nvm) to manage Node.js versions.
- **Yarn:** We use Yarn as the package manager.
- **React Native CLI:** Follow the official [React Native Environment Setup](https://reactnative.dev/docs/environment-setup) guide for your specific OS (macOS, Windows, Linux) and target platform (iOS, Android).
- **Xcode:** For running the iOS application (macOS only).
- **Android Studio:** For running the Android application.

### 2.2. Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-repo/raido_customer_rn.git
    cd raido_customer_rn
    ```

2.  **Install dependencies:**
    ```bash
    yarn install
    ```

3.  **Install iOS dependencies:**
    ```bash
    npx pod-install
    ```

### 2.3. Running the Application

1.  **Start the Metro bundler:**
    ```bash
    yarn start
    ```

2.  **Run on iOS:**
    ```bash
    yarn ios
    ```

3.  **Run on Android:**
    ```bash
    yarn android
    ```

## 3. Recommended Libraries

This project aims to use a minimal set of well-vetted libraries to ensure stability and performance. Here are the core libraries for building the ride-hailing platform:

| Category              | Library                                                                                               | Description                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| **Navigation**        | [React Navigation](https://reactnavigation.org/)                                                      | The de-facto standard for routing and navigation in React Native.           |
| **State Management**  | [Redux Toolkit](https://redux-toolkit.js.org/)                                                        | For predictable and centralized state management.                           |
| **API Communication** | [RTK Query](https://redux-toolkit.js.org/rtk-query/overview) or [Axios](https://axios-http.com/)        | For efficient data fetching, caching, and server state management.          |
| **Maps & Geolocation**| [react-native-maps](https://github.com/react-native-maps/react-native-maps)                             | For displaying maps and handling user location.                             |
| **Real-time Updates** | [Socket.IO Client](https://socket.io/docs/v4/client-installation/)                                    | For real-time communication with the backend (e.g., driver location).       |
| **UI Components**     | [React Native Paper](https://callstack.github.io/react-native-paper/)                                   | A high-quality, customizable Material Design component library.             |
| **Forms**             | [Formik](https://formik.org/) or [React Hook Form](https://react-hook-form.com/)                          | For building and validating forms.                                          |
| **Async Storage**     | [react-native-mmkv](https://github.com/mrousavy/react-native-mmkv)                                      | A fast, encrypted key-value storage library.                                |
| **Permissions**       | [react-native-permissions](https://github.com/zoontek/react-native-permissions)                       | For handling runtime permissions on iOS and Android.                        |
| **Localization**      | [i18next](https://www.i18next.com/) with [react-i18next](https://react.i18next.com/)                      | For internationalization (i18n).                                            |
| **Testing**           | [Jest](https://jestjs.io/) & [React Native Testing Library](https://testing-library.com/docs/react-native-testing-library/intro/) | For unit and component testing.                                             |

## 4. Development Principles & Best Practices

To maintain a high-quality, scalable, and maintainable codebase, we adhere to the following principles.

### 4.1. SOLID Principles

The SOLID principles are fundamental to building robust object-oriented and component-based software.

-   **S - Single Responsibility Principle (SRP):**
    -   **What it means:** A component or module should have only one reason to change.
    -   **In React Native:**
        -   **Components:** Keep components focused on presentation. A component should either be a "smart" container (handling logic, state) or a "dumb" presentational component (receiving props, rendering UI), but not both.
        -   **Hooks:** Create custom hooks to encapsulate complex logic (e.g., `useLocation`, `useSocket`).
        -   **Services:** API calls, business logic, and utility functions should be in their own modules (`src/services`, `src/utils`), not inside components.

-   **O - Open/Closed Principle (OCP):**
    -   **What it means:** Software entities should be open for extension but closed for modification.
    -   **In React Native:**
        -   Use a component-based architecture. You can extend functionality by wrapping components in Higher-Order Components (HOCs) or creating new components that compose existing ones.
        -   Leverage props like `style` and `children` to customize components without changing their source code.

-   **L - Liskov Substitution Principle (LSP):**
    -   **What it means:** Subtypes must be substitutable for their base types.
    -   **In React Native:**
        -   When creating component variations (e.g., `<PrimaryButton>`, `<SecondaryButton>`), ensure they share a common prop interface with a base `<Button>` component. This allows them to be used interchangeably.

-   **I - Interface Segregation Principle (ISP):**
    -   **What it means:** Clients should not be forced to depend on interfaces they do not use.
    -   **In React Native:**
        -   **Props:** Don't pass a single, massive `config` object to a component. Instead, pass only the specific props the component needs.
        -   **Redux/State:** Components should connect to the store and select only the state they require, not the entire state tree.

-   **D - Dependency Inversion Principle (DIP):**
    -   **What it means:** High-level modules should not depend on low-level modules. Both should depend on abstractions.
    -   **In React Native:**
        -   **Dependency Injection:** Abstract away services. For example, instead of a component directly importing and using `axios`, it could call a function from a service module (e.g., `api.bookRide()`). This service can be mocked for testing.
        -   **Custom Hooks:** Components should depend on custom hooks (abstractions) rather than directly on low-level APIs like `Geolocation.getCurrentPosition`.

### 4.2. DRY Principle (Don't Repeat Yourself)

-   **What it means:** "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system."
-   **In React Native:**
    -   **Reusable Components:** Identify repeating UI patterns and extract them into reusable components (e.g., `Button`, `Card`, `Input`).
    -   **Custom Hooks:** Encapsulate and reuse stateful logic that is shared between multiple components.
    -   **Utility Functions:** Create a `src/utils` directory for pure functions that can be used across the application (e.g., `formatDate`, `calculateDistance`).
    -   **Global Styles/Themes:** Define a theme file for colors, fonts, and spacing to ensure UI consistency and avoid duplicating style properties.

### 4.3. Folder Structure

A clean and organized folder structure is crucial for project scalability. We follow a feature-based structure:

```
raido_customer_rn/
├── src/
│   ├── api/                # API service definitions, RTK Query setup
│   ├── assets/             # Images, fonts, etc.
│   ├── components/         # Shared, reusable UI components
│   ├── config/             # Environment variables, app configuration
│   ├── constants/          # App-wide constants
│   ├── features/           # Feature-based modules
│   │   ├── auth/           # Authentication feature (login, signup)
│   │   │   ├── components/
│   │   │   ├── screens/
│   │   │   └── store/      # Redux slice for auth
│   │   └── booking/        # Ride booking feature
│   │       ├── components/
│   │       ├── screens/
│   │       ├── services/
│   │       └── store/
│   ├── hooks/              # Custom hooks
│   ├── navigation/         # Navigators and route configuration
│   ├── screens/            # General screens (e.g., Home, Settings - if not in a feature)
│   ├── store/              # Redux store configuration
│   ├── theme/              # Theming (colors, fonts, spacing)
│   └── utils/              # Utility functions
└── ...
```

This structure keeps related files together, making features easy to find, develop, and maintain.

## 5. Contributing

Please read `CONTRIBUTING.md` for details on our code of conduct and the process for submitting pull requests.