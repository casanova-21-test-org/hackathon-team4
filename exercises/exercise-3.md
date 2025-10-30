# Exercise 3: Environment Variables and Secrets

## 🎯 Objective

Learn to work with environment variables, GitHub secrets, and context expressions to handle configuration and sensitive data securely.

## 📚 Background

GitHub Actions provides several ways to work with variables:
- **Environment variables**: Set at workflow, job, or step level
- **Secrets**: Encrypted values stored in repository settings
- **Default environment variables**: Automatically provided by GitHub
- **Context expressions**: Access metadata about workflow runs

## 📝 Instructions

### Step 1: Create a Workflow with Environment Variables

Create a new file `.github/workflows/env-vars.yml`:

```yaml
name: Environment Variables Demo

on:
  push:
    branches:
      - main
  workflow_dispatch:

env:
  WORKFLOW_VAR: "I am a workflow-level variable"
  APP_NAME: "My Awesome App"

jobs:
  environment-demo:
    runs-on: ubuntu-latest
    env:
      JOB_VAR: "I am a job-level variable"
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Display workflow variables
        run: |
          echo "Workflow variable: $WORKFLOW_VAR"
          echo "App name: $APP_NAME"
      
      - name: Display job variable
        run: echo "Job variable: $JOB_VAR"
      
      - name: Display step variable
        env:
          STEP_VAR: "I am a step-level variable"
        run: echo "Step variable: $STEP_VAR"
      
      - name: Display GitHub default variables
        run: |
          echo "Repository: ${{ github.repository }}"
          echo "Branch: ${{ github.ref }}"
          echo "Commit SHA: ${{ github.sha }}"
          echo "Actor: ${{ github.actor }}"
          echo "Workflow: ${{ github.workflow }}"
          echo "Run number: ${{ github.run_number }}"

  context-demo:
    runs-on: ubuntu-latest
    
    steps:
      - name: Display context information
        run: |
          echo "Event name: ${{ github.event_name }}"
          echo "Repository owner: ${{ github.repository_owner }}"
          echo "Runner OS: ${{ runner.os }}"
          echo "Runner temp directory: ${{ runner.temp }}"
```

### Step 2: Working with Secrets

**Note**: For this exercise, you'll learn about secrets conceptually. In a real scenario, you would add secrets through your repository settings.

To add a secret:
1. Go to your repository on GitHub
2. Click "Settings" → "Secrets and variables" → "Actions"
3. Click "New repository secret"
4. Add a secret named `MY_SECRET` with any value

Create `.github/workflows/secrets-demo.yml`:

```yaml
name: Secrets Demo

on:
  workflow_dispatch:

jobs:
  secrets-demo:
    runs-on: ubuntu-latest
    
    steps:
      - name: Use a secret (safely)
        env:
          MY_SECRET: ${{ secrets.MY_SECRET }}
        run: |
          if [ -z "$MY_SECRET" ]; then
            echo "Secret is not set"
          else
            echo "Secret is set (value hidden for security)"
            # Never echo the actual secret value!
            # echo "$MY_SECRET" <- DON'T DO THIS!
          fi
      
      - name: Use secret length (safe to display)
        env:
          MY_SECRET: ${{ secrets.MY_SECRET }}
        run: |
          echo "Secret length: ${#MY_SECRET}"
```

### Step 3: Advanced Variable Usage

Create `.github/workflows/advanced-vars.yml`:

```yaml
name: Advanced Variables

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deployment environment'
        required: true
        default: 'staging'
        type: choice
        options:
          - development
          - staging
          - production

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      DEPLOY_ENV: ${{ github.event.inputs.environment }}
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set environment-specific variables
        id: config
        run: |
          if [ "$DEPLOY_ENV" = "production" ]; then
            echo "api_url=https://api.prod.example.com" >> $GITHUB_OUTPUT
            echo "replica_count=3" >> $GITHUB_OUTPUT
          elif [ "$DEPLOY_ENV" = "staging" ]; then
            echo "api_url=https://api.staging.example.com" >> $GITHUB_OUTPUT
            echo "replica_count=2" >> $GITHUB_OUTPUT
          else
            echo "api_url=https://api.dev.example.com" >> $GITHUB_OUTPUT
            echo "replica_count=1" >> $GITHUB_OUTPUT
          fi
      
      - name: Display configuration
        run: |
          echo "Deploying to: $DEPLOY_ENV"
          echo "API URL: ${{ steps.config.outputs.api_url }}"
          echo "Replica count: ${{ steps.config.outputs.replica_count }}"
      
      - name: Simulate deployment
        run: |
          echo "Deploying application to $DEPLOY_ENV environment..."
          echo "Using API: ${{ steps.config.outputs.api_url }}"
          echo "Starting ${{ steps.config.outputs.replica_count }} replicas..."
```

### Step 4: Commit and Test

```bash
git add .github/workflows/env-vars.yml
git add .github/workflows/secrets-demo.yml
git add .github/workflows/advanced-vars.yml
git commit -m "Add environment variables and secrets workflows"
git push
```

## 🧪 Test Your Understanding

### Challenge 1: Create a Build Information Workflow

Create a workflow that displays comprehensive build information:

```yaml
name: Build Info

on: [push, workflow_dispatch]

env:
  BUILD_VERSION: "1.0.${{ github.run_number }}"

jobs:
  build-info:
    runs-on: ubuntu-latest
    steps:
      - name: Display build information
        run: |
          echo "=== Build Information ==="
          echo "Version: $BUILD_VERSION"
          echo "Branch: ${{ github.ref_name }}"
          echo "Commit: ${{ github.sha }}"
          echo "Author: ${{ github.actor }}"
          echo "Timestamp: $(date)"
```

### Challenge 2: Environment-Specific Deployments

Modify the advanced-vars workflow to use different secrets based on the environment:

```yaml
- name: Use environment-specific secret
  env:
    # In reality, you'd have PROD_API_KEY, STAGING_API_KEY, etc. in secrets
    API_KEY: ${{ secrets[format('{0}_API_KEY', steps.config.outputs.env_upper)] }}
  run: |
    echo "Using API key for $DEPLOY_ENV"
    # Use the API key securely
```

### Challenge 3: Dynamic Matrix from Variables

Create a workflow that uses environment variables to configure a matrix:

```yaml
jobs:
  setup:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.set-matrix.outputs.matrix }}
    steps:
      - id: set-matrix
        run: |
          echo 'matrix={"node":["14","16","18"],"os":["ubuntu-latest","windows-latest"]}' >> $GITHUB_OUTPUT
  
  test:
    needs: setup
    strategy:
      matrix: ${{ fromJSON(needs.setup.outputs.matrix) }}
    runs-on: ${{ matrix.os }}
    steps:
      - name: Test with Node ${{ matrix.node }}
        run: echo "Testing on ${{ matrix.os }} with Node ${{ matrix.node }}"
```

## ✅ Success Criteria

You've successfully completed this exercise when:
- [ ] You can set and use environment variables at different levels
- [ ] You understand how to safely use secrets in workflows
- [ ] You can access GitHub context information
- [ ] You can pass variables between steps using outputs
- [ ] You understand the security implications of handling secrets

## 💡 Key Concepts Learned

- **Variable scope**: Workflow, job, and step-level variables
- **Secrets**: Secure storage and usage of sensitive data
- **Context**: Accessing GitHub metadata and environment information
- **Step outputs**: Sharing data between steps using `GITHUB_OUTPUT`
- **Security**: Never echo or expose secret values in logs

## 🔒 Security Best Practices

1. **Never log secrets**: Don't use `echo $SECRET` or similar commands
2. **Use secrets for sensitive data**: API keys, tokens, passwords
3. **Limit secret access**: Use environment-specific secrets
4. **Mask sensitive values**: GitHub automatically masks secrets in logs
5. **Use short-lived credentials**: Prefer tokens with expiration
6. **Audit secret usage**: Review who can access secrets

## 🎓 Advanced Tips

### Using Environment Files

```yaml
- name: Set multiple outputs
  run: |
    echo "version=1.2.3" >> $GITHUB_OUTPUT
    echo "build_date=$(date)" >> $GITHUB_OUTPUT
```

### Conditional Variables

```yaml
env:
  DEBUG_MODE: ${{ github.ref == 'refs/heads/main' && 'false' || 'true' }}
```

### Default Values

```yaml
env:
  NODE_VERSION: ${{ vars.NODE_VERSION || '18' }}
```

## 🔗 Next Steps

Ready to test across multiple configurations? Move on to [Exercise 4: Matrix Builds](exercise-4.md).

## 📖 Additional Resources

- [Environment variables](https://docs.github.com/en/actions/learn-github-actions/environment-variables)
- [Using secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions)
- [Contexts](https://docs.github.com/en/actions/learn-github-actions/contexts)
- [Default environment variables](https://docs.github.com/en/actions/learn-github-actions/variables#default-environment-variables)
