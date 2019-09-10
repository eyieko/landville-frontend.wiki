# New Folder structure for LandVille
-----------------------------------------
Four modules that make up the whole app each having components
### The main app module
This is carrying all the required code necessary for the app and components that are accessed without logging in [no need for logging in] for example the home page component.

### The authentication module
This is containing components to do with accessing a token [no need for logging in] for example the login component

### The features module
This is containing components that require a user to be logged in [have to be logged in]. theses are all the components that the user accesses only if he or she is logged in.

### The shared module
This is containing components that are shared across the application, for example, reusable components, the navbar component, the footer component etc [no need for logging in]
- Those that require authentication and shared (insert location)
- Those that require authentication and not shared (features components)
- Those that do not need authentication but are not shared across (app components)
- Those that do not need authentication but are shared across (shared components)

### AuthGuard and NoAuthGuard
These will be used once... most especially in the app module...
Placed in the app routing module where it is called on specific modules that require authentication and those that do not
- Interceptors are placed at a higher level and called from there.
- services also placed at a higher level in the app component to be easily accessed
- helpers folder to contain any JS code that carries mild functionality in the app but used in certain components and also holds mock data and test data.

### Folder Structure
```
src
  - app
    - components
      - home
      - Properties
      - Property-details
      - Terms
    - guards
    - helpers
    - interceptors
      - error
      - jwt
    - models
    - modules
      - authentication
        - components
        - authentication.module.ts
      - features
        - components
        - features.modules.ts
      - shared
        - components
        - shared.module.ts
    - pipes
    - services
    - app.module.ts
```


