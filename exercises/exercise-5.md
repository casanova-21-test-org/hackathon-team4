# Exercise 5: Using Marketplace Actions

## 🎯 Objective

Learn to discover, use, and combine pre-built actions from the GitHub Marketplace to create powerful workflows without reinventing the wheel.

## 📚 Background

The GitHub Marketplace contains thousands of pre-built actions that:
- Perform common tasks (checkout code, setup languages, deploy)
- Integrate with third-party services
- Automate complex workflows
- Save time and reduce errors
- Are maintained by the community and verified publishers

## 📝 Instructions

### Step 1: Essential Marketplace Actions

Create a new file `.github/workflows/marketplace-basics.yml`:

```yaml
name: Marketplace Actions - Basics

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  use-marketplace-actions:
    runs-on: ubuntu-latest
    
    steps:
      # 1. Checkout code - Most common action
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Fetch all history for all branches and tags
      
      # 2. Setup programming language
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      # 3. Cache dependencies
      - name: Cache node modules
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-
      
      # 4. Upload artifacts
      - name: Create a file
        run: echo "Hello from GitHub Actions!" > output.txt
      
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: my-artifact
          path: output.txt
          retention-days: 5

  download-artifact:
    runs-on: ubuntu-latest
    needs: use-marketplace-actions
    
    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: my-artifact
      
      - name: Display artifact content
        run: cat output.txt
```

### Step 2: Language Setup Actions

Create `.github/workflows/language-setup.yml`:

```yaml
name: Language Setup Actions

on: [workflow_dispatch]

jobs:
  setup-node:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Verify Node.js
        run: |
          node --version
          npm --version

  setup-python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Verify Python
        run: |
          python --version
          pip --version

  setup-java:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
      
      - name: Verify Java
        run: |
          java -version
          javac -version

  setup-go:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.21'
      
      - name: Verify Go
        run: go version
```

### Step 3: Third-Party Integration Actions

Create `.github/workflows/integrations.yml`:

```yaml
name: Third-Party Integrations

on:
  workflow_dispatch:

jobs:
  slack-notification:
    runs-on: ubuntu-latest
    steps:
      - name: Send Slack notification (demo)
        run: |
          echo "In a real scenario, you would use:"
          echo "uses: slackapi/slack-github-action@v1"
          echo "This requires a SLACK_WEBHOOK_URL secret"

  github-script:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Use GitHub Script
        uses: actions/github-script@v7
        with:
          script: |
            const repo = context.repo.repo;
            const owner = context.repo.owner;
            console.log(`Repository: ${owner}/${repo}`);
            console.log(`Run number: ${context.runNumber}`);
            
            // Example: Get repository information
            const repoInfo = await github.rest.repos.get({
              owner,
              repo
            });
            console.log(`Stars: ${repoInfo.data.stargazers_count}`);

  create-issue:
    runs-on: ubuntu-latest
    if: false  # Set to true to actually create issues
    steps:
      - name: Create an issue
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: 'Test issue from Actions',
              body: 'This issue was created by GitHub Actions!'
            });
```

### Step 4: Advanced Workflow with Multiple Actions

Create `.github/workflows/ci-pipeline.yml`:

```yaml
name: Complete CI Pipeline

on:
  push:
    branches:
      - main
  pull_request:
  workflow_dispatch:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Setup Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
      
      - name: Install dependencies
        run: echo "npm install would run here"
      
      - name: Run linter
        run: echo "npm run lint would run here"
      
      - name: Run tests
        run: echo "npm test would run here"
      
      - name: Generate test coverage
        run: |
          mkdir -p coverage
          echo "Test coverage: 95%" > coverage/summary.txt
      
      - name: Upload coverage reports
        uses: actions/upload-artifact@v4
        with:
          name: coverage-${{ matrix.node-version }}
          path: coverage/

  build:
    runs-on: ubuntu-latest
    needs: test
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      
      - name: Build application
        run: |
          mkdir -p dist
          echo "Built application" > dist/app.js
      
      - name: Upload build artifacts
        uses: actions/upload-artifact@v4
        with:
          name: build-artifacts
          path: dist/

  summary:
    runs-on: ubuntu-latest
    needs: [test, build]
    if: always()
    
    steps:
      - name: Job Summary
        uses: actions/github-script@v7
        with:
          script: |
            core.summary
              .addHeading('CI Pipeline Results')
              .addTable([
                [{data: 'Job', header: true}, {data: 'Status', header: true}],
                ['Test', '${{ needs.test.result }}'],
                ['Build', '${{ needs.build.result }}']
              ])
              .write();
```

### Step 5: Commit and Test

```bash
git add .github/workflows/marketplace-*.yml
git add .github/workflows/language-setup.yml
git add .github/workflows/integrations.yml
git add .github/workflows/ci-pipeline.yml
git commit -m "Add marketplace actions workflows"
git push
```

## 🧪 Test Your Understanding

### Challenge 1: Find and Use a New Action

1. Go to [GitHub Marketplace](https://github.com/marketplace?type=actions)
2. Search for an interesting action
3. Integrate it into a workflow
4. Share what you learned!

Example actions to explore:
- `peter-evans/create-pull-request` - Create PRs automatically
- `peaceiris/actions-gh-pages` - Deploy to GitHub Pages
- `docker/build-push-action` - Build and push Docker images
- `codecov/codecov-action` - Upload code coverage

### Challenge 2: Create a Release Workflow

```yaml
name: Create Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Create Release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          draft: false
          prerelease: false
```

### Challenge 3: Docker Build and Push

```yaml
name: Docker Build

on: [workflow_dispatch]

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Build Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: false
          tags: myapp:latest
```

### Challenge 4: Composite Action

Create your own composite action in `.github/actions/setup-env/action.yml`:

```yaml
name: 'Setup Environment'
description: 'Setup Node.js and install dependencies'
inputs:
  node-version:
    description: 'Node.js version'
    required: true
    default: '20'

runs:
  using: 'composite'
  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
    
    - name: Install dependencies
      shell: bash
      run: echo "Installing dependencies..."
```

Use it in a workflow:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: ./.github/actions/setup-env
    with:
      node-version: '18'
```

## ✅ Success Criteria

You've successfully completed this exercise when:
- [ ] You can use actions from the GitHub Marketplace
- [ ] You understand action versioning (@v4, @main, @sha)
- [ ] You can configure actions with inputs
- [ ] You can chain multiple actions together
- [ ] You can create and use composite actions

## 💡 Key Concepts Learned

- **Action syntax**: `uses: owner/repo@version`
- **Action inputs**: Configure actions with `with:`
- **Common actions**: checkout, setup-*, cache, upload/download-artifact
- **Action versioning**: Using tags, branches, or SHAs
- **Composite actions**: Creating reusable action combinations

## 🎓 Most Commonly Used Actions

1. **actions/checkout@v4** - Check out repository code
2. **actions/setup-node@v4** - Setup Node.js
3. **actions/setup-python@v5** - Setup Python
4. **actions/cache@v4** - Cache dependencies
5. **actions/upload-artifact@v4** - Upload artifacts
6. **actions/download-artifact@v4** - Download artifacts
7. **actions/github-script@v7** - Run JavaScript with GitHub API
8. **docker/build-push-action@v5** - Build and push Docker images

## 🔒 Security Best Practices

1. **Pin to specific versions**: Use `@v4` or `@sha` instead of `@main`
2. **Review action source code**: Especially for third-party actions
3. **Use verified creators**: Look for verified badges
4. **Limit permissions**: Use least-privilege GITHUB_TOKEN permissions
5. **Audit dependencies**: Regularly review and update actions

## 🔗 Next Steps

Congratulations! You've completed all five exercises. Now you can:
- Build your own CI/CD pipelines
- Automate repetitive tasks
- Integrate with external services
- Create custom actions for your team

Check out the [bonus challenges](../README.md#-bonus-challenges) in the main README!

## 📖 Additional Resources

- [GitHub Marketplace](https://github.com/marketplace?type=actions)
- [Creating actions](https://docs.github.com/en/actions/creating-actions)
- [Publishing actions](https://docs.github.com/en/actions/creating-actions/publishing-actions-in-github-marketplace)
- [Action versioning](https://docs.github.com/en/actions/creating-actions/about-custom-actions#using-release-management-for-actions)
