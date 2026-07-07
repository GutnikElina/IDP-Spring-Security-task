# Spring Security

This repository contains learning tasks and examples focused on securing Java applications using Spring Security.

## Implemented Features
- **Security Configuration**: A central Spring Security configuration (`SecurityConfig`) to define security constraints and filters.
- **API Key Authentication**: Custom authentication mechanism implemented via HTTP Headers or request parameters.
  - `ApiKeyAuthenticationFilter`: Intercepts requests to extract the API key.
  - `ApiKeyAuthenticationToken`: Represents the authentication token during the security context lifecycle.
  - `ApiKeyAuthenticationProvider`: Validates the provided API key against configured credentials.
