# API Endpoints

This section provides a comprehensive list of the API endpoints available in the application, along with their descriptions.


## Auth Controller (`/auth`)

> **Note**: These endpoints need created using Controller & Service.

- `POST /auth/login`: Authenticate a user and return a JWT token.
- `POST /auth/signup`: Register a new user.
- `POST /api/auth/key`: Generate a key.
- `POST /api/auth/forgot-password`: Returns a new JWT token to reset a user's password.
- `POST /auth/refresh-token`: Refresh an existing JWT token. (TBD)
- `POST /auth/logout`: Log out and invalidate the JWT token. (TBD)
