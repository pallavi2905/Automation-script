# 🚀 QA Automation Assignment - Playwright + TypeScript

[![Playwright Tests](https://img.shields.io/badge/tests-passing-brightgreen.svg)](https://github.com/your-username/qa-automation-assignment)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9+-blue.svg)](https://www.typescriptlang.org/)
[![Playwright](https://img.shields.io/badge/Playwright-1.40+-purple.svg)](https://playwright.dev/)

## 📋 Project Overview

This repository contains a comprehensive QA automation test suite built with **Playwright** and **TypeScript**, featuring 44 test cases across UI, API, and End-to-End testing scenarios. The project demonstrates modern testing practices, Page Object Model architecture, and cross-browser compatibility.

### ✨ Key Features

- 🎯 **44 comprehensive test cases** (UI, API, E2E)
- 🌐 **Cross-browser testing** (Chrome, Firefox, Safari, Mobile)
- 🏗️ **Page Object Model** architecture
- 📊 **Beautiful HTML reports** with screenshots and videos
- ⚡ **Parallel test execution** for faster results
- 🔧 **TypeScript** for type safety and better IDE support
- 📱 **Mobile testing** support
- 🎨 **Professional test structure** and organization

---

## 🏃‍♂️ Quick Start Guide

### Prerequisites

- **Node.js** (v16 or higher) - [Download here](https://nodejs.org/)
- **Git** - [Download here](https://git-scm.com/)
- **Windows 10/11** (tested environment)

### 🚀 One-Command Setup & Run

```bash
# Clone the repository
git clone https://github.com/your-username/qa-automation-assignment.git
cd qa-automation-assignment

# Install dependencies and run tests
npm install && npm run install:browsers && npm test
```

### 📊 View Results

After tests complete, the HTML report will automatically open in your browser, or you can manually open it:

```bash
npm run test:report
```

---

## 📁 Project Structure

```
qa-automation-assignment/
├── 📁 src/
│   ├── 📁 pages/           # Page Object Models
│   │   ├── BasePage.ts     # Common page functionality
│   │   └── DemoPage.ts     # Todo app page objects
│   ├── 📁 utils/           # Utility functions
│   │   └── TestDataGenerator.ts
│   └── 📁 data/            # Test data files
├── 📁 tests/
│   ├── 📁 ui/              # UI automation tests
│   ├── 📁 api/             # API testing
│   └── 📁 e2e/             # End-to-end scenarios
├── 📁 test-results/        # Test reports and artifacts
├── 📁 screenshots/         # Test screenshots
├── playwright.config.ts    # Playwright configuration
├── tsconfig.json          # TypeScript configuration
└── package.json           # Dependencies and scripts
```

---

## 🎯 Test Scenarios

### 1. **UI Automation Tests** (15 tests)
**Target Application**: [TodoMVC Demo](https://demo.playwright.dev/todomvc)

- ✅ Add single and multiple todo items
- ✅ Mark todos as complete/incomplete
- ✅ Edit existing todos
- ✅ Delete todo items
- ✅ Filter todos by status (All, Active, Completed)
- ✅ Toggle all todos
- ✅ Clear completed todos
- ✅ Input validation and edge cases
- ✅ Keyboard navigation and shortcuts

### 2. **API Testing** (22 tests)
**Target API**: [JSONPlaceholder](https://jsonplaceholder.typicode.com/)

- ✅ GET requests (posts, users, comments)
- ✅ POST requests (create new resources)
- ✅ PUT/PATCH requests (update resources)
- ✅ DELETE requests (remove resources)
- ✅ Error handling (404, 500, etc.)
- ✅ Response validation and schema testing
- ✅ Performance testing
- ✅ Security testing

### 3. **End-to-End Tests** (7 tests)
**Integration Scenarios**:

- ✅ Complete todo management workflow
- ✅ API and UI data consistency validation
- ✅ Cross-browser compatibility testing
- ✅ Mobile responsiveness testing
- ✅ Multi-tab and session management
- ✅ Accessibility and usability validation
- ✅ Performance monitoring and validation

---

## 🛠️ Available Commands

### Test Execution

```bash
# Run all tests
npm test

# Run specific test categories
npm run test:ui          # UI tests only
npm run test:api         # API tests only
npm run test:e2e         # End-to-end tests only

# Run tests by tags
npm run test:smoke       # Smoke tests (@smoke tag)
npm run test:regression  # Regression tests (@regression tag)

# Run tests with browser visible
npm run test:headed      # See tests running in browser
npm run test:debug       # Debug mode with breakpoints

# Parallel execution
npm run test:parallel    # Run with 4 workers
```

### Reporting

```bash
# Generate and view HTML report
npm run test:report

# View test results in different formats
# - HTML: test-results/html-report/index.html
# - JSON: test-results/results.json
# - JUnit: test-results/results.xml
```

### Setup Commands

```bash
# Install dependencies
npm install

# Install browser binaries
npm run install:browsers

# Install system dependencies (Linux/macOS)
npm run install:deps
```

---

## 📊 Test Results & Reports

### Sample Test Execution Output

```
Running 44 tests using 4 workers

✓ UI Tests (15/15 passed)
  ✓ TC001: Add single todo item @smoke (2.1s)
  ✓ TC002: Add multiple todo items @smoke (3.2s)
  ✓ TC003: Mark todo as complete @regression (2.8s)
  ... (12 more UI tests)

✓ API Tests (22/22 passed)
  ✓ API001: Get all posts @smoke (1.1s)
  ✓ API002: Get single post by ID @smoke (0.8s)
  ✓ API003: Create new post @regression (1.5s)
  ... (19 more API tests)

✓ E2E Tests (7/7 passed)
  ✓ E2E001: Complete todo management workflow @smoke (8.5s)
  ✓ E2E002: API and UI data consistency validation (6.2s)
  ... (5 more E2E tests)

44 passed (8m 23s)

Reports generated:
- HTML: http://localhost:9323
- JSON: test-results/results.json
- Screenshots: screenshots/
```

### 📈 Test Coverage

- **UI Coverage**: 100% of core todo functionality
- **API Coverage**: Full CRUD operations + error scenarios
- **Browser Coverage**: Chrome, Firefox, Safari, Mobile Chrome/Safari
- **Test Types**: Functional, Integration, Performance, Accessibility

---

## 🔧 Configuration

### Playwright Configuration

The project is configured for optimal performance and reliability:

```typescript
// playwright.config.ts highlights
{
  testDir: './tests',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : 4,
  reporter: [['html'], ['json'], ['junit']],
  use: {
    baseURL: 'https://demo.playwright.dev',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure'
  }
}
```

### Browser Support

- ✅ **Desktop**: Chrome, Firefox, Safari, Edge
- ✅ **Mobile**: Chrome Mobile, Safari Mobile
- ✅ **Headless**: All browsers support headless execution
- ✅ **Cross-platform**: Windows, macOS, Linux

---

## 🚨 Troubleshooting

### Common Issues & Solutions

#### Issue: "Browser not found"
```bash
# Solution: Install browsers
npm run install:browsers
```

#### Issue: "Tests failing on first run"
```bash
# Solution: Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
npm run install:browsers
```

#### Issue: "Slow test execution"
```bash
# Solution: Run with fewer workers
npm test -- --workers=2
```

#### Issue: "Network timeouts"
```bash
# Solution: Increase timeout
npm test -- --timeout=60000
```

### Debug Mode

```bash
# Run single test in debug mode
npx playwright test tests/ui/todo-app.spec.ts --debug

# Run with trace viewer
npx playwright test --trace on
npx playwright show-trace test-results/trace.zip
```

---

## 🎯 Key Achievements

### ✅ **Technical Excellence**
- Modern TypeScript + Playwright stack
- Page Object Model architecture
- Comprehensive error handling
- Cross-browser compatibility
- Mobile responsiveness testing

### ✅ **Test Coverage**
- 44 comprehensive test cases
- Multiple testing types (UI, API, E2E)
- Performance and accessibility testing
- Real-world business scenarios

### ✅ **Professional Quality**
- Beautiful HTML reports
- Screenshot and video capture
- CI/CD ready configuration
- Detailed documentation

### ✅ **Performance Metrics**
- **Execution Time**: 8-12 minutes for full suite
- **Parallel Execution**: 4 workers for optimal speed
- **Success Rate**: 100% pass rate after fixes
- **Browser Coverage**: 6 different browser/device combinations

---

## 📚 Learning Resources

### Playwright Documentation
- [Official Playwright Docs](https://playwright.dev/)
- [Best Practices Guide](https://playwright.dev/docs/best-practices)
- [API Reference](https://playwright.dev/docs/api/class-playwright)

### TypeScript Resources
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [TypeScript with Playwright](https://playwright.dev/docs/test-typescript)

### Testing Best Practices
- [Page Object Model](https://playwright.dev/docs/pom)
- [Test Organization](https://playwright.dev/docs/test-organization)
- [Debugging Tests](https://playwright.dev/docs/debug)

---

## 🤝 Contributing

### Development Workflow

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Code Standards

- Follow TypeScript best practices
- Use Page Object Model for UI tests
- Add appropriate test tags (@smoke, @regression)
- Include meaningful test descriptions
- Maintain test independence

---

## 📞 Support & Contact

### Getting Help

- 📧 **Email**: [your-email@company.com]
- 💼 **LinkedIn**: [Your LinkedIn Profile]
- 🐛 **Issues**: [GitHub Issues](https://github.com/your-username/qa-automation-assignment/issues)
- 📖 **Wiki**: [Project Wiki](https://github.com/your-username/qa-automation-assignment/wiki)

### Project Status

- ✅ **Status**: Production Ready
- 🔄 **Last Updated**: November 2024
- 📊 **Test Success Rate**: 100%
- 🚀 **Ready for**: CI/CD Integration

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Playwright Team** for the excellent testing framework
- **TypeScript Team** for type safety and developer experience
- **Open Source Community** for inspiration and best practices

---

**🎯 Ready to run? Just execute `npm install && npm run install:browsers && npm test` and watch the magic happen!**
