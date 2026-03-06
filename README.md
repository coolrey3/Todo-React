# Todo App - React

A simple and elegant Todo application built with React.

## 🚀 Recent Updates (March 2026)

This project has been modernized with the following improvements:

- ⚡️ **Migrated from Create React App to Vite** for faster builds and better DX
- 🔄 **Updated React 16 → React 18** for latest features and performance
- 🧪 **Added Vitest** testing framework (ready for test implementation)
- ✅ **GitHub Actions CI/CD** workflow for automated testing and linting
- 🎨 **ESLint + Prettier** configuration for consistent code quality
- 📦 **Modern tooling** with up-to-date dependencies

## 📋 Available Scripts

### Development

```bash
npm run dev
```
Runs the app in development mode with Vite's fast HMR.  
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Testing

```bash
npm test              # Run tests in watch mode
npm run test:ui       # Run tests with Vitest UI
npm run test:coverage # Generate coverage report
```

### Linting & Formatting

```bash
npm run lint          # Check code with ESLint
npm run lint:fix      # Auto-fix ESLint issues
npm run format        # Format code with Prettier
npm run format:check  # Check if code is formatted
```

### Production Build

```bash
npm run build         # Build for production
npm run preview       # Preview production build locally
```

## 🛠️ Tech Stack

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Vitest** - Unit testing framework
- **Testing Library** - React component testing
- **ESLint** - Code linting
- **Prettier** - Code formatting

## 📁 Project Structure

```
Todo-React/
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI/CD
├── public/
│   ├── favicon.ico
│   └── manifest.json
├── src/
│   ├── AddToDo/
│   │   └── addTodo.js
│   ├── ToDoItem/
│   │   └── todoItem.js
│   ├── ToDoList/
│   │   └── todoList.js
│   ├── App.js
│   ├── index.js
│   └── setupTests.js       # Test configuration
├── .eslintrc.json          # ESLint configuration
├── .prettierrc.json        # Prettier configuration
├── vite.config.js          # Vite build configuration
├── vitest.config.js        # Vitest test configuration
├── index.html              # Entry HTML file
└── package.json
```

## 🚀 Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Run tests:**
   ```bash
   npm test
   ```

## 🔧 Configuration Files

- **`.eslintrc.json`** - ESLint rules extending react-app config
- **`.prettierrc.json`** - Prettier formatting rules
- **`vite.config.js`** - Vite bundler configuration
- **`vitest.config.js`** - Vitest testing configuration

## 📝 Development Workflow

1. Make your changes
2. Run `npm run lint:fix` to auto-fix linting issues
3. Run `npm run format` to format code
4. Run `npm test` to ensure tests pass
5. Run `npm run build` to verify production build

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📜 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

Originally bootstrapped with [Create React App](https://github.com/facebook/create-react-app).  
Modernized with [Vite](https://vitejs.dev/) for improved performance and developer experience.
