# Exercise 4: Matrix Builds

## 🎯 Objective

Learn to use matrix strategies to test your code across multiple versions, platforms, and configurations in parallel.

## 📚 Background

Matrix builds allow you to:
- Test across multiple versions of a language or framework
- Run tests on different operating systems
- Test various configuration combinations
- Parallelize test execution for faster feedback
- Ensure compatibility across environments

## 📝 Instructions

### Step 1: Basic Matrix Strategy

Create a new file `.github/workflows/matrix-basic.yml`:

```yaml
name: Matrix Strategy - Basic

on:
  push:
    branches:
      - main
  pull_request:
  workflow_dispatch:

jobs:
  test-matrix:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [14, 16, 18, 20]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Display environment
        run: |
          echo "OS: ${{ matrix.os }}"
          echo "Node version: ${{ matrix.node-version }}"
          node --version
          npm --version
      
      - name: Run tests
        run: |
          echo "Running tests on ${{ matrix.os }} with Node ${{ matrix.node-version }}"
          echo "Tests passed!"
```

This creates **12 jobs** (3 operating systems × 4 Node versions) that run in parallel!

### Step 2: Matrix with Include/Exclude

Create `.github/workflows/matrix-advanced.yml`:

```yaml
name: Matrix Strategy - Advanced

on:
  workflow_dispatch:

jobs:
  advanced-matrix:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [16, 18, 20]
        include:
          # Add an extra job with specific configuration
          - os: ubuntu-latest
            node-version: 20
            experimental: true
        exclude:
          # Skip Windows with Node 16
          - os: windows-latest
            node-version: 16
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Display configuration
        run: |
          echo "OS: ${{ matrix.os }}"
          echo "Node: ${{ matrix.node-version }}"
          echo "Experimental: ${{ matrix.experimental }}"
      
      - name: Run experimental features
        if: matrix.experimental == true
        run: echo "Running experimental tests!"
```

### Step 3: Python Matrix Example

Create `.github/workflows/matrix-python.yml`:

```yaml
name: Matrix Strategy - Python

on:
  workflow_dispatch:

jobs:
  test-python:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        python-version: ['3.8', '3.9', '3.10', '3.11', '3.12']
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      
      - name: Display Python info
        run: |
          python --version
          pip --version
      
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          echo "Dependencies installed successfully"
      
      - name: Run tests
        run: |
          echo "Running tests with Python ${{ matrix.python-version }} on ${{ matrix.os }}"
          python -c "print('Hello from Python!')"
```

### Step 4: Matrix with Fail-Fast

Create `.github/workflows/matrix-failfast.yml`:

```yaml
name: Matrix Strategy - Fail Fast

on:
  workflow_dispatch:

jobs:
  test-with-failfast:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false  # Continue running other jobs even if one fails
      matrix:
        scenario: [scenario-a, scenario-b, scenario-c, scenario-d]
    
    steps:
      - name: Run scenario ${{ matrix.scenario }}
        run: |
          echo "Testing ${{ matrix.scenario }}"
          # Simulate scenario-b failing
          if [ "${{ matrix.scenario }}" = "scenario-b" ]; then
            echo "Scenario ${{ matrix.scenario }} failed!"
            exit 1
          fi
          echo "Scenario ${{ matrix.scenario }} passed!"
```

### Step 5: Commit and Test

```bash
git add .github/workflows/matrix-*.yml
git commit -m "Add matrix build workflows"
git push
```

## 🧪 Test Your Understanding

### Challenge 1: Multi-Dimensional Matrix

Create a workflow that tests multiple dimensions:

```yaml
name: Multi-Dimensional Matrix

on: [workflow_dispatch]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20]
        database: [postgres, mysql, mongodb]
        environment: [development, production]
    
    steps:
      - name: Display configuration
        run: |
          echo "Node: ${{ matrix.node-version }}"
          echo "Database: ${{ matrix.database }}"
          echo "Environment: ${{ matrix.environment }}"
```

This creates **18 jobs** (3 × 3 × 2)!

### Challenge 2: Dynamic Matrix from JSON

Create a matrix dynamically:

```yaml
jobs:
  generate-matrix:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.set-matrix.outputs.matrix }}
    steps:
      - id: set-matrix
        run: |
          echo 'matrix={"include":[{"os":"ubuntu-latest","node":"18"},{"os":"windows-latest","node":"20"}]}' >> $GITHUB_OUTPUT
  
  test:
    needs: generate-matrix
    strategy:
      matrix: ${{ fromJSON(needs.generate-matrix.outputs.matrix) }}
    runs-on: ${{ matrix.os }}
    steps:
      - name: Test on ${{ matrix.os }} with Node ${{ matrix.node }}
        run: echo "Testing..."
```

### Challenge 3: Matrix with Max Parallel

Limit concurrent jobs to avoid overwhelming resources:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      max-parallel: 2  # Only run 2 jobs at a time
      matrix:
        test-suite: [unit, integration, e2e, performance, security]
    
    steps:
      - name: Run ${{ matrix.test-suite }} tests
        run: |
          echo "Running ${{ matrix.test-suite }} test suite"
          sleep 10
```

### Challenge 4: Real-World Example - Package Testing

```yaml
name: Package Compatibility Test

on: [push, pull_request]

jobs:
  test-package:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        node-version: [16, 18, 20]
        package-manager: [npm, yarn, pnpm]
        exclude:
          # Exclude specific combinations that don't make sense
          - os: windows-latest
            package-manager: pnpm
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      
      - name: Setup package manager
        if: matrix.package-manager == 'pnpm'
        run: npm install -g pnpm
      
      - name: Setup package manager
        if: matrix.package-manager == 'yarn'
        run: npm install -g yarn
      
      - name: Install dependencies
        run: |
          echo "Installing with ${{ matrix.package-manager }}"
          # ${{ matrix.package-manager }} install
      
      - name: Run tests
        run: echo "Testing with ${{ matrix.package-manager }} on Node ${{ matrix.node-version }}"
```

## ✅ Success Criteria

You've successfully completed this exercise when:
- [ ] You can create a basic matrix with multiple dimensions
- [ ] You understand how `include` and `exclude` work
- [ ] You can use `fail-fast` to control job behavior
- [ ] You can limit parallel execution with `max-parallel`
- [ ] You understand the total number of jobs created by a matrix

## 💡 Key Concepts Learned

- **Matrix strategy**: Running jobs with multiple variable combinations
- **Parallel execution**: Jobs run simultaneously by default
- **Include**: Add specific configurations to the matrix
- **Exclude**: Remove specific combinations from the matrix
- **Fail-fast**: Control whether to stop all jobs when one fails
- **Max-parallel**: Limit concurrent job execution

## 🎓 Advanced Patterns

### Conditional Matrix Variables

```yaml
matrix:
  os: [ubuntu-latest, windows-latest]
  include:
    - os: ubuntu-latest
      shell: bash
    - os: windows-latest
      shell: pwsh
steps:
  - name: Run command
    shell: ${{ matrix.shell }}
    run: echo "Using ${{ matrix.shell }}"
```

### Matrix Output

```yaml
jobs:
  test:
    strategy:
      matrix:
        version: [1, 2, 3]
    outputs:
      result-${{ matrix.version }}: ${{ steps.test.outputs.result }}
```

### Calculating Matrix Size

If you have:
- 3 operating systems
- 4 Node versions
- 2 databases

Total jobs = 3 × 4 × 2 = **24 jobs**

With `exclude`, you can reduce this number.

## 🔗 Next Steps

Ready to use pre-built actions from the marketplace? Move on to [Exercise 5: Using Marketplace Actions](exercise-5.md).

## 📖 Additional Resources

- [Using a matrix strategy](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs)
- [Matrix strategy examples](https://docs.github.com/en/actions/examples/using-concurrency-expressions-and-a-test-matrix)
- [Managing complex workflows](https://docs.github.com/en/actions/using-workflows/about-workflows#creating-dependent-jobs)
