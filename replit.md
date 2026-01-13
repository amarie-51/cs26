# Bachelor's in Computer Science Website

## Overview

This is a marketing website for a Bachelor's in Computer Science program built as a modern single-page application. The application showcases program information, faculty profiles, admissions requirements, and provides contact/application submission functionality. It uses a client-server architecture with a React frontend and Express backend, featuring a clean, professional design inspired by top-tier university programs.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Routing**: Built with React 18 using Vite as the build tool and bundler. Client-side routing is handled by Wouter, a lightweight alternative to React Router. The application follows a component-based architecture with pages organized in `client/src/pages/` (Home, About, Faculty, Admissions, Contact, NotFound).

**UI Component System**: Uses shadcn/ui components built on top of Radix UI primitives, providing accessible, customizable components. The design system is configured with Tailwind CSS using the "new-york" style variant with custom theming through CSS variables. Components support both light and dark modes through CSS variable switching.

**State Management**: Uses TanStack Query (React Query) for server state management, caching, and API interactions. Form state is managed with React Hook Form combined with Zod for schema validation. Local UI state is handled through React hooks (useState, useContext).

**Styling Approach**: Tailwind CSS with a custom configuration extending the base theme. Design follows a professional educational platform aesthetic with Inter font for headings/body and JetBrains Mono for technical elements. The system uses a spacing scale based on multiples of 4px and includes custom color schemes defined in CSS variables.

**Type Safety**: Full TypeScript implementation across both frontend and backend with shared types defined in `shared/schema.ts` using Zod schemas. Path aliases configured for clean imports (@/, @shared/, @assets/).

### Backend Architecture

**Server Framework**: Express.js server with TypeScript, configured for both development (with Vite middleware) and production builds. The server provides API endpoints and serves the static React build in production.

**API Design**: RESTful API pattern with a single POST endpoint (`/api/contact`) for contact form submissions. Request validation uses Zod schemas shared between client and server. Responses follow a consistent JSON structure with success/error states.

**Data Storage**: Currently implements in-memory storage (`MemStorage` class) for contact form submissions. The storage interface (`IStorage`) is designed to be implementation-agnostic, allowing easy migration to database-backed storage without changing the API layer.

**Request Handling**: Custom middleware for request logging with response time tracking. JSON request body parsing with raw body preservation for potential webhook integrations. Error handling with appropriate HTTP status codes (400 for validation, 500 for server errors).

### Build & Development

**Development Setup**: Vite development server with HMR (Hot Module Replacement), React Fast Refresh, and Express middleware mode. Custom error overlay and development banners for Replit environment. File system strict mode prevents access outside project directory.

**Build Process**: Dual build system - Vite builds the React client to `dist/public`, while esbuild bundles the Express server to `dist/index.js`. Client build uses ES modules with code splitting and asset optimization. Server build targets Node.js with external package bundling.

**Type Checking**: Separate TypeScript compilation check (`npm run check`) that validates types without emitting files. Incremental compilation with build info caching for faster subsequent checks.

## External Dependencies

### UI & Styling Libraries

- **Radix UI**: Comprehensive set of unstyled, accessible component primitives (accordion, dialog, dropdown, select, etc.) forming the foundation of the UI component library
- **Tailwind CSS**: Utility-first CSS framework with PostCSS for processing and Autoprefixer for vendor prefixes
- **class-variance-authority (cva)**: Type-safe variant API for building component variants with Tailwind classes
- **tailwind-merge & clsx**: Utilities for conditional class merging and conflict resolution

### Form Management

- **React Hook Form**: Performant form library with minimal re-renders
- **@hookform/resolvers**: Integration layer connecting React Hook Form with validation libraries
- **Zod**: TypeScript-first schema validation with type inference used for form validation and API contracts
- **drizzle-zod**: Generates Zod schemas from Drizzle ORM table definitions

### Data Fetching & State

- **TanStack Query (@tanstack/react-query)**: Async state management for server data with built-in caching, background refetching, and optimistic updates

### Database Configuration

- **Drizzle ORM**: Type-safe SQL query builder configured for PostgreSQL dialect
- **@neondatabase/serverless**: PostgreSQL driver for serverless/edge environments (Neon database integration)
- **drizzle-kit**: CLI tool for schema migrations and database introspection
- **connect-pg-simple**: PostgreSQL session store (prepared for session management though not currently active)

### Development Tools

- **Vite**: Next-generation frontend build tool with native ESM and fast HMR
- **@vitejs/plugin-react**: Official Vite plugin for React with Fast Refresh
- **@replit/vite-plugin-***: Replit-specific development plugins for error overlays, dev banners, and code navigation (cartographer)
- **tsx**: TypeScript execution engine for running server in development
- **esbuild**: Fast JavaScript bundler for production server builds

### Routing & Navigation

- **wouter**: Minimalist routing library (~1KB) using React hooks API, chosen over React Router for its simplicity and small bundle size

### Additional UI Features

- **cmdk**: Command palette component for keyboard-driven navigation
- **embla-carousel-react**: Lightweight carousel/slider library
- **date-fns**: Modern date utility library for date formatting and manipulation
- **lucide-react**: Icon library with tree-shakeable React components
- **react-icons**: Additional icon sets (Font Awesome, etc.)
- **input-otp**: OTP/PIN input component (prepared for potential authentication features)
- **react-day-picker**: Calendar/date picker component
- **react-resizable-panels**: Resizable panel layouts
- **recharts**: Chart library built on D3 (prepared for potential analytics dashboards)
- **vaul**: Drawer/bottom sheet component for mobile interfaces

### Asset Management

The application references generated images stored in `attached_assets/generated_images/` for hero sections, faculty profiles, and feature imagery. These assets are resolved via Vite alias configuration.