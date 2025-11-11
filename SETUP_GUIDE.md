# 🚀 Quick Setup Guide - QA Automation Assignment

## ⚡ 5-Minute Setup

### Step 1: Prerequisites Check
```bash
# Check Node.js version (requires v16+)
node --version

# Check npm version
npm --version
```

### Step 2: Install Dependencies
```bash
# Navigate to project directory
cd qa-automation-assignment

# Install all dependencies
npm install

# Install Playwright browsers
npm run install:browsers
```

### Step 3: Run Tests
```bash
# Run all tests
npm test

# Or run specific test suites
npm run test:ui      # UI tests only
npm run test:api     # API tests only  
npm run test:e2e     # E2E tests only
```

### Step 4: View Results
```bash
# Open HTML report
npm run test:report
```

## 🎯 Test Execution Commands

| Command | Description | Expected Time |
|---------|-------------|---------------|
| `npm test` | Run all 44 test cases | 5-10 minutes |
| `npm run test:smoke` | Run smoke tests only | 2-3 minutes |
| `npm run test:ui` | Run UI tests (15 cases) | 3-4 minutes |
| `npm run test:api` | Run API tests (22 cases) | 2-3 minutes |
| `npm run test:e2e` | Run E2E tests (7 cases) | 4-5 minutes |
| `npm run test:headed` | Run with visible browser | 6-12 minutes |
| `npm run test:debug` | Debug mode with inspector | Interactive |

## 📊 Expected Results

### Successful Test Run Output:
```
Running 44 tests using 4 workers

  ✓ UI Tests: 15 passed
  ✓ API Tests: 22 passed  
  ✓ E2E Tests: 7 passed

  44 passed (8m 32s)

Reports generated:
  - HTML: test-results/html-report/index.html
  - JSON: test-results/results.json
  - Screenshots: screenshots/
```

## 🔧 Troubleshooting

### Common Issues:

1. **"Browser not found" error**:
   ```bash
   npx playwright install --force
   ```

2. **Permission denied (Linux/Mac)**:
   ```bash
   sudo npm run install:deps
   ```

3. **Network timeout errors**:
   - Check internet connection
   - Increase timeout in `playwright.config.ts`

4. **Port already in use**:
   - No action needed (tests use external URLs)

## 📱 Cross-Browser Testing

```bash
# Test on specific browsers
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit

# Test on mobile devices
npx playwright test --project="Mobile Chrome"
npx playwright test --project="Mobile Safari"
```

## 🎥 Demo Commands

### For Live Demonstration:
```bash
# 1. Show project structure
tree qa-automation-assignment

# 2. Run smoke tests (quick demo)
npm run test:smoke

# 3. Run UI tests with visible browser
npm run test:ui -- --headed

# 4. Show test report
npm run test:report

# 5. Debug a specific test
npx playwright test tests/ui/todo-app.spec.ts --debug
```

## 📈 Performance Monitoring

### View Performance Metrics:
```bash
# Run with performance tracking
npm test -- --reporter=json > results.json

# Analyze results
cat results.json | grep "duration"
```

## 🐳 Docker Execution (Optional)

```bash
# Build Docker image
docker build -t qa-automation .

# Run tests in container
docker run --rm qa-automation
```

## 📋 Checklist for Assignment Submission

- [ ] All dependencies installed successfully
- [ ] All 44 tests pass
- [ ] HTML report generated
- [ ] Screenshots captured
- [ ] No critical errors in console
- [ ] Cross-browser compatibility verified
- [ ] Documentation reviewed

## 🎯 Assignment Deliverables Ready

✅ **Complete test automation framework**  
✅ **44 comprehensive test cases**  
✅ **3 major test scenarios (UI, API, E2E)**  
✅ **Professional documentation**  
✅ **Ready for GitHub upload**  
✅ **CI/CD integration ready**  

---

**⏱️ Total setup time: 5-10 minutes**  
**🚀 Ready to demonstrate professional QA automation skills!**
