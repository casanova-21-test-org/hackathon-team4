# Exercise 2: Multi-Job Workflow

## 🎯 Objective

Create a workflow with multiple jobs that run in sequence and in parallel, demonstrating job dependencies and data sharing.

## 📚 Background

Workflows can contain multiple jobs that:
- Run in parallel by default
- Can be configured to run sequentially using the `needs` keyword
- Can share data using artifacts or job outputs
- Run on different operating systems or environments

## 📝 Instructions

### Step 1: Create a Multi-Job Workflow

Create a new file `.github/workflows/multi-job.yml`:

```yaml
name: Multi-Job Workflow

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      build-time: ${{ steps.time.outputs.time }}
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Get current time
        id: time
        run: echo "time=$(date +'%Y-%m-%d %H:%M:%S')" >> $GITHUB_OUTPUT
      
      - name: Display preparation message
        run: echo "Preparing the build environment..."

  build:
    runs-on: ubuntu-latest
    needs: prepare
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Display build time
        run: echo "Building at ${{ needs.prepare.outputs.build-time }}"
      
      - name: Simulate build
        run: |
          echo "Compiling source code..."
          sleep 2
          echo "Build completed successfully!"

  test:
    runs-on: ubuntu-latest
    needs: build
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Run tests
        run: |
          echo "Running unit tests..."
          sleep 1
          echo "All tests passed!"

  deploy:
    runs-on: ubuntu-latest
    needs: [build, test]
    
    steps:
      - name: Display deployment info
        run: |
          echo "Deploying application..."
          echo "Build time was: ${{ needs.prepare.outputs.build-time }}"
          echo "Deployment successful!"
```

### Step 2: Understanding the Job Flow

The workflow creates this execution flow:
```
prepare
   ↓
 build
   ↓
 test
   ↓
deploy
```

Jobs run sequentially because each job `needs` the previous one to complete.

### Step 3: Commit and Push

```bash
git add .github/workflows/multi-job.yml
git commit -m "Add multi-job workflow"
git push
```

### Step 4: View the Workflow Visualization

1. Go to the "Actions" tab in your repository
2. Click on the "Multi-Job Workflow" run
3. Observe the visual graph showing job dependencies
4. Notice how jobs run one after another

## 🧪 Test Your Understanding

### Challenge 1: Parallel Jobs

Modify the workflow to run `test` and another job called `lint` in parallel after `build`:

```yaml
  lint:
    runs-on: ubuntu-latest
    needs: build
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Run linter
        run: |
          echo "Running linter..."
          sleep 1
          echo "No linting errors found!"

  test:
    runs-on: ubuntu-latest
    needs: build
    
    steps:
      # ... existing test steps ...

  deploy:
    runs-on: ubuntu-latest
    needs: [test, lint]  # Update to wait for both jobs
    
    steps:
      # ... existing deploy steps ...
```

The new flow should look like:
```
  prepare
     ↓
   build
    ↓ ↓
test  lint
    ↘ ↙
   deploy
```

### Challenge 2: Conditional Jobs

Add a job that only runs on the main branch:

```yaml
  production-deploy:
    runs-on: ubuntu-latest
    needs: deploy
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Deploy to production
        run: echo "Deploying to production environment!"
```

### Challenge 3: Matrix with Multiple Jobs

Create a test job that runs on multiple operating systems:

```yaml
  cross-platform-test:
    runs-on: ${{ matrix.os }}
    needs: build
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    
    steps:
      - name: Test on ${{ matrix.os }}
        run: echo "Testing on ${{ matrix.os }}"
```

## ✅ Success Criteria

You've successfully completed this exercise when:
- [ ] Your workflow has at least 4 jobs with dependencies
- [ ] Jobs run in the correct sequence (prepare → build → test → deploy)
- [ ] You can see the job dependency graph in the Actions tab
- [ ] Job outputs are successfully passed between jobs
- [ ] You understand how to use `needs` to create job dependencies

## 💡 Key Concepts Learned

- **Job dependencies**: Using `needs` to control execution order
- **Job outputs**: Sharing data between jobs using `outputs`
- **Parallel execution**: Jobs without dependencies run in parallel
- **Sequential execution**: Jobs with `needs` run sequentially
- **Conditional execution**: Using `if` to control when jobs run

## 🎓 Advanced Concepts

### Job Outputs

```yaml
jobs:
  job1:
    outputs:
      my-output: ${{ steps.step1.outputs.value }}
    steps:
      - id: step1
        run: echo "value=hello" >> $GITHUB_OUTPUT

  job2:
    needs: job1
    steps:
      - run: echo "${{ needs.job1.outputs.my-output }}"
```

### Multiple Dependencies

```yaml
deploy:
  needs: [build, test, lint]  # Waits for all three jobs
```

### Job Matrix

```yaml
test:
  strategy:
    matrix:
      node: [14, 16, 18]
      os: [ubuntu-latest, windows-latest]
  runs-on: ${{ matrix.os }}
```

## 🔗 Next Steps

Ready to learn about environment variables and secrets? Move on to [Exercise 3: Environment Variables and Secrets](exercise-3.md).

## 📖 Additional Resources

- [Using jobs in workflows](https://docs.github.com/en/actions/using-jobs)
- [Defining outputs for jobs](https://docs.github.com/en/actions/using-jobs/defining-outputs-for-jobs)
- [Using conditions](https://docs.github.com/en/actions/using-jobs/using-conditions-to-control-job-execution)
