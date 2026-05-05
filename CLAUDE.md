# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands
- **Build**: `npm run build`
- **Lint**: `npm run lint`
- **Run Tests**: `npm test`
- **Run a Single Test**: `npm test -- <test name>` (Replace `<test name>` with the actual test name)

## Architecture
- **High-level Structure**: The application is built using TypeScript and follows a modular architecture. Each feature is encapsulated in its own module within the `src` directory, ensuring scalability and maintainability. Common components are found in the `components` directory, whereas application-specific logic resides in folders such as `actions`, `hooks`, and `lib`.
- **Routing**: Routes are primarily handled within the `src/app` directory, with each route corresponding to a specific page or view in the application.
- **State Management**: The application uses the context API for state management, with contexts defined in the `lib/contexts` directory. This allows for centralized state management across the application.

## Notes
- Ensure to review and update this file as the project evolves for the most consistent development experience.