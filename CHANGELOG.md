# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased] - 2026-03-06

### Added
- GitHub Actions CI/CD workflow (`.github/workflows/ci.yml`)
  - Automated testing on push and pull requests
  - Multi-version Node.js testing (18.x, 20.x)
  - Linting and formatting checks
  - Build verification
- ESLint configuration (`.eslintrc.json`)
  - Extended from react-app and recommended rules
  - React hooks plugin
  - Custom rules for warnings on console logs and prop-types
- Prettier configuration (`.prettierrc.json`)
  - Consistent code formatting across the project
  - Single quotes, semicolons, 2-space indentation
- Vitest testing framework
  - Modern, fast test runner
  - Coverage reporting with v8
  - React Testing Library integration
  - Sample test file (`App.test.js`)
- Vite build tooling
  - Fast HMR (Hot Module Replacement)
  - Optimized production builds
  - Modern ES modules support

### Changed
- **BREAKING:** Migrated from Create React App to Vite
  - Moved `public/index.html` to root `index.html`
  - Updated HTML to use Vite's script module loading
  - Added `vite.config.js` for build configuration
- **BREAKING:** Updated React from v16.8.6 to v18.2.0
  - Updated react-dom to v18.2.0
  - Maintains backward compatibility for most features
- Updated package.json scripts:
  - `npm run dev` - Start Vite dev server
  - `npm run build` - Build with Vite
  - `npm run preview` - Preview production build
  - `npm test` - Run Vitest tests
  - `npm run test:ui` - Run tests with UI
  - `npm run test:coverage` - Generate coverage report
  - `npm run lint` - Run ESLint
  - `npm run lint:fix` - Auto-fix ESLint issues
  - `npm run format` - Format with Prettier
  - `npm run format:check` - Check Prettier formatting
- Modernized README.md with updated documentation
  - New Getting Started section
  - Updated tech stack
  - Configuration files documentation
  - Development workflow guide

### Removed
- Removed react-scripts dependency (replaced with Vite)
- Removed Create React App specific configurations

### Fixed
- Updated .gitignore with modern build artifacts and editor files

## [0.1.0] - 2019 (Original Release)

### Added
- Initial Todo app implementation
- Basic CRUD operations for todos
- React 16.8.6 with hooks
- Create React App setup
