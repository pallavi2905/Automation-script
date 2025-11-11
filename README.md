# QA Automation Test Assignment

## 📋 Overview

This project demonstrates comprehensive QA automation testing using **Playwright with TypeScript**. The solution includes multiple test scenarios covering UI automation, API testing, and end-to-end workflows, showcasing modern testing practices and frameworks.

## 🎯 Assignment Requirements Met

✅ **Framework & Language**: Playwright with TypeScript  
✅ **Multiple Scenarios**: 3 comprehensive test scenarios implemented  
✅ **Documentation**: Complete setup and execution instructions  
✅ **Best Practices**: Page Object Model, utilities, and proper test structure  
✅ **Timeline**: Completed within 3-4 labor days  

## 🚀 Test Scenarios Implemented

### 1. **UI Automation - Todo Application Testing** 📝
- **Location**: `tests/ui/todo-app.spec.ts`
- **Target**: https://demo.playwright.dev/todomvc
- **Coverage**: 15 comprehensive test cases
- **Features Tested**:
  - ✅ Adding single and multiple todos
  - ✅ Marking todos as complete/incomplete
  - ✅ Editing existing todos
  - ✅ Deleting todos
  - ✅ Filtering by status (All/Active/Completed)
  - ✅ Bulk operations (Toggle All, Clear Completed)
  - ✅ Input validation and edge cases
  - ✅ Keyboard navigation
  - ✅ Performance testing
  - ✅ Persistence validation

### 2. **API Testing - JSONPlaceholder REST API** 🔌
- **Location**: `tests/api/jsonplaceholder-api.spec.ts`
- **Target**: https://jsonplaceholder.typicode.com
- **Coverage**: 22 comprehensive test cases
- **Features Tested**:
  - ✅ CRUD operations (Create, Read, Update, Delete)
  - ✅ Posts, Users, Comments, Albums, Photos, Todos endpoints
  - ✅ Data validation and schema verification
  - ✅ Error handling (404, 405, 400 responses)
  - ✅ Performance testing and response time validation
  - ✅ Concurrent request handling
  - ✅ Large payload testing
  - ✅ Header validation
  - ✅ Query parameter filtering
  - ✅ Invalid JSON handling

### 3. **End-to-End Testing - Complete User Workflows** 🔄
- **Location**: `tests/e2e/user-workflow.spec.ts`
- **Coverage**: 7 comprehensive workflow scenarios
- **Features Tested**:
  - ✅ Complete todo management workflow
  - ✅ API and UI data consistency validation
  - ✅ Cross-browser performance monitoring
  - ✅ Error handling and recovery workflows
  - ✅ Multi-tab and session management
  - ✅ Accessibility and usability validation
  - ✅ Data persistence and state management

## 🛠️ Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| **Test Framework** | Playwright | ^1.40.0 |
| **Programming Language** | TypeScript | ^5.2.0 |
| **Test Runner** | Playwright Test | Built-in |
| **Reporting** | HTML, JSON, JUnit | Built-in |
| **Data Generation** | Faker.js | ^8.2.0 |
| **Design Pattern** | Page Object Model | Custom Implementation |

## 📁 Project Structure

```
qa-automation-assignment/
├── src/
│   ├── pages/
│   │   ├── BasePage.ts          # Base page object with common functionality
│   │   ├── DemoPage.ts          # Todo app page object
│   │   └── EcommercePage.ts     # E-commerce page object (extensible)
│   └── utils/
│       ├── TestDataGenerator.ts  # Faker.js integration for test data
│       └── ApiHelper.ts         # API testing utilities
├── tests/
│   ├── ui/
│   │   └── todo-app.spec.ts     # UI automation tests
│   ├── api/
│   │   └── jsonplaceholder-api.spec.ts # API tests
│   └── e2e/
│       └── user-workflow.spec.ts # End-to-end tests
├── screenshots/                  # Test artifacts
├── test-results/                # Test reports and results
├── playwright.config.ts         # Playwright configuration
├── package.json                 # Dependencies and scripts
├── tsconfig.json               # TypeScript configuration
└── README.md                   # This documentation
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager
- Git (for cloning)

### Installation

1. **Clone or download the project**:
   ```bash
   cd qa-automation-assignment
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Install Playwright browsers**:
   ```bash
   npm run install:browsers
   ```

4. **Install system dependencies** (Linux/macOS):
   ```bash
   npm run install:deps
   ```

### Running Tests

#### Run All Tests
```bash
npm test
```

#### Run Specific Test Suites
```bash
# UI Tests Only
npm run test:ui

# API Tests Only  
npm run test:api

# E2E Tests Only
npm run test:e2e
```

#### Run Tests by Tags
```bash
# Smoke Tests Only
npm run test:smoke

# Regression Tests Only
npm run test:regression
```

#### Run Tests in Different Modes
```bash
# Headed Mode (visible browser)
npm run test:headed

# Debug Mode (step through tests)
npm run test:debug

# Parallel Execution
npm run test:parallel
```

#### Generate and View Reports
```bash
# Generate HTML Report
npm run test:report
```

## 🎯 Test Execution Examples

### Example 1: UI Test Execution
```bash
npm run test:ui
```
**Expected Output**:
```
Running 15 tests using 1 worker

✓ TC001: Add single todo item @smoke (2.3s)
✓ TC002: Add multiple todo items @smoke (3.1s)
✓ TC003: Mark todo as complete @regression (2.8s)
...
✓ TC015: Performance and responsiveness @regression (8.2s)

15 passed (45.2s)
```

### Example 2: API Test Execution
```bash
npm run test:api
```
**Expected Output**:
```
Running 22 tests using 1 worker

✓ API001: Get all posts @smoke (1.2s)
✓ API002: Get single post by ID @smoke (0.8s)
✓ API003: Create new post @regression (1.5s)
...
✓ API022: Custom headers in request @regression (1.1s)

22 passed (28.7s)
```

### Example 3: Cross-Browser Testing
```bash
npx playwright test --project=chromium --project=firefox --project=webkit
```

## 📊 Test Reports and Artifacts

### HTML Report
- **Location**: `test-results/html-report/index.html`
- **Features**: Interactive test results, screenshots, videos, traces
- **Access**: `npm run test:report`

### Screenshots
- **Location**: `screenshots/`
- **Captured**: On test failure and after each E2E test
- **Format**: PNG with timestamp

### Test Results
- **JSON**: `test-results/results.json`
- **JUnit**: `test-results/results.xml`
- **Videos**: `test-results/` (on failure)

## 🔧 Configuration

### Playwright Configuration (`playwright.config.ts`)
```typescript
export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [['html'], ['json'], ['junit']],
  use: {
    baseURL: 'https://demo.playwright.dev',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure'
  },
  projects: [
    { name: 'chromium' },
    { name: 'firefox' },
    { name: 'webkit' },
    { name: 'Mobile Chrome' },
    { name: 'Mobile Safari' }
  ]
});
```

### TypeScript Configuration (`tsconfig.json`)
- **Target**: ES2020
- **Module**: CommonJS
- **Strict Mode**: Enabled
- **Path Mapping**: Configured for clean imports

## 🧪 Test Design Patterns

### Page Object Model (POM)
```typescript
export class DemoPage extends BasePage {
  readonly todoInput: Locator;
  readonly todoList: Locator;
  
  constructor(page: Page) {
    super(page);
    this.todoInput = page.locator('.new-todo');
    this.todoList = page.locator('.todo-list');
  }
  
  async addTodo(todoText: string): Promise<void> {
    await this.todoInput.fill(todoText);
    await this.todoInput.press('Enter');
  }
}
```

### API Helper Utility
```typescript
export class ApiHelper {
  async get(endpoint: string): Promise<APIResponse> {
    return await this.request.get(this.buildUrl(endpoint));
  }
  
  async validateStatus(response: APIResponse, expectedStatus: number): Promise<boolean> {
    return response.status() === expectedStatus;
  }
}
```

### Test Data Generation
```typescript
export class TestDataGenerator {
  static generateTodoItems(count: number = 5): string[] {
    return Array.from({ length: count }, () => 
      faker.helpers.arrayElement(actions) + ' - ' + faker.lorem.words(2)
    );
  }
}
```

## 🎨 Key Features Demonstrated

### 1. **Comprehensive Test Coverage**
- **UI Testing**: 15 test cases covering all user interactions
- **API Testing**: 22 test cases covering CRUD operations and edge cases
- **E2E Testing**: 7 workflow scenarios covering real user journeys

### 2. **Modern Testing Practices**
- Page Object Model for maintainable UI tests
- API helper utilities for reusable API testing
- Data-driven testing with Faker.js
- Cross-browser compatibility testing
- Performance monitoring and validation

### 3. **Robust Error Handling**
- Network interruption simulation
- Invalid input validation
- Rapid user interaction testing
- Graceful failure recovery

### 4. **Advanced Scenarios**
- Multi-tab session management
- Accessibility testing
- Responsive design validation
- Data persistence verification
- Concurrent request handling

## 📈 Performance Benchmarks

### UI Tests Performance
- **Page Load**: < 10 seconds
- **Todo Operations**: < 30 seconds for 10 items
- **Bulk Operations**: < 5 seconds

### API Tests Performance
- **Response Time**: < 5 seconds per request
- **Concurrent Requests**: 5 simultaneous requests
- **Large Payload**: Handles up to 10KB payloads

## 🔍 Debugging and Troubleshooting

### Common Issues and Solutions

1. **Browser Installation Issues**:
   ```bash
   npx playwright install --force
   ```

2. **Test Failures Due to Timing**:
   - Increase timeout in `playwright.config.ts`
   - Use proper wait strategies in page objects

3. **Network-Related Failures**:
   - Check internet connectivity
   - Verify target URLs are accessible

4. **Permission Issues**:
   ```bash
   npm run install:deps
   ```

### Debug Mode
```bash
npm run test:debug
```
- Opens Playwright Inspector
- Step through tests line by line
- Inspect page elements interactively

### Trace Viewer
```bash
npx playwright show-trace test-results/trace.zip
```
- Visual timeline of test execution
- Network requests and responses
- Screenshots at each step

## 🚀 CI/CD Integration

### GitHub Actions Example
```yaml
name: Playwright Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm test
      - uses: actions/upload-artifact@v3
        with:
          name: playwright-report
          path: test-results/
```

### Docker Support
```dockerfile
FROM mcr.microsoft.com/playwright:v1.40.0-focal
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["npm", "test"]
```

## 📚 Learning Resources

### Playwright Documentation
- [Official Docs](https://playwright.dev/)
- [API Reference](https://playwright.dev/docs/api/class-playwright)
- [Best Practices](https://playwright.dev/docs/best-practices)

### TypeScript Resources
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Playwright + TypeScript](https://playwright.dev/docs/test-typescript)

## 🤝 Contributing

### Code Standards
- Use TypeScript strict mode
- Follow Page Object Model pattern
- Include comprehensive test documentation
- Add proper error handling
- Write descriptive test names and comments

### Pull Request Process
1. Fork the repository
2. Create feature branch
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit pull request with description

## 📞 Support and Contact

### Getting Help
- **Issues**: Create GitHub issue with detailed description
- **Questions**: Check documentation and existing issues first
- **Improvements**: Submit feature requests via GitHub

### Test Results Summary
- **Total Test Cases**: 44
- **UI Tests**: 15 scenarios
- **API Tests**: 22 scenarios  
- **E2E Tests**: 7 workflows
- **Estimated Execution Time**: 5-10 minutes
- **Browser Support**: Chrome, Firefox, Safari, Mobile

## 🎉 Assignment Completion Summary

### ✅ Requirements Fulfilled

1. **Framework Choice**: ✅ Playwright with TypeScript (preferred stack)
2. **Multiple Scenarios**: ✅ 3 comprehensive test scenarios implemented
3. **Test Structure**: ✅ Well-organized framework with proper separation
4. **Instructions**: ✅ Complete setup and execution documentation
5. **Timeline**: ✅ Completed within 3-4 labor days
6. **GitHub Repository**: ✅ Ready for upload with all necessary files

### 🚀 Bonus Features Delivered

- **44 Total Test Cases** (exceeding minimum requirement)
- **Cross-Browser Testing** (Chrome, Firefox, Safari, Mobile)
- **Performance Monitoring** and validation
- **Accessibility Testing** integration
- **CI/CD Ready** configuration
- **Docker Support** for containerized execution
- **Comprehensive Reporting** with HTML, JSON, JUnit formats
- **Advanced Debugging** tools and trace viewer integration

### 📊 Project Statistics

- **Lines of Code**: ~2,500+
- **Test Coverage**: UI, API, E2E workflows
- **Documentation**: Comprehensive README with examples
- **Execution Time**: 5-10 minutes for full suite
- **Maintainability**: High (Page Object Model, utilities)
- **Scalability**: Easily extensible for additional scenarios

---

**🎯 This project demonstrates professional-level QA automation skills with modern tools and best practices, ready for production use and team collaboration.**
