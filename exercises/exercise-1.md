# Exercise 1: Hello World Workflow

## 🎯 Objective

Create your first GitHub Actions workflow that prints "Hello, World!" when code is pushed to the repository.

## 📚 Background

GitHub Actions workflows are defined in YAML files stored in the `.github/workflows` directory of your repository. Each workflow consists of:
- **name**: A descriptive name for your workflow
- **on**: Events that trigger the workflow
- **jobs**: One or more jobs that run when the workflow is triggered
- **steps**: Individual tasks that run within a job

## 📝 Instructions

### Step 1: Create the Workflow Directory

Create the directory structure for GitHub Actions workflows:

```bash
mkdir -p .github/workflows
```

### Step 2: Create Your First Workflow

Create a new file `.github/workflows/hello-world.yml` with the following structure:

```yaml
name: Hello World

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  hello:
    runs-on: ubuntu-latest
    
    steps:
      - name: Print Hello World
        run: echo "Hello, World!"
```

### Step 3: Commit and Push

```bash
git add .github/workflows/hello-world.yml
git commit -m "Add hello world workflow"
git push
```

### Step 4: View Your Workflow Run

1. Go to your repository on GitHub
2. Click on the "Actions" tab
3. You should see your "Hello World" workflow running or completed
4. Click on the workflow run to see the details
5. Expand the job and steps to see the output

## 🧪 Test Your Understanding

Try these modifications to reinforce your learning:

1. **Add more steps**: Add additional steps that print your name and the current date
   ```yaml
   - name: Print your name
     run: echo "My name is [Your Name]"
   
   - name: Print date
     run: date
   ```

2. **Add a pull request trigger**: Modify the `on` section to also trigger on pull requests
   ```yaml
   on:
     push:
       branches:
         - main
     pull_request:
     workflow_dispatch:
   ```

3. **Run multiple commands**: Use the pipe `|` character to run multiple shell commands in one step
   ```yaml
   - name: Run multiple commands
     run: |
       echo "First line"
       echo "Second line"
       pwd
       ls -la
   ```

## ✅ Success Criteria

You've successfully completed this exercise when:
- [ ] Your workflow file is created in `.github/workflows/hello-world.yml`
- [ ] The workflow runs automatically when you push to the main branch
- [ ] You can manually trigger the workflow using "Run workflow" button
- [ ] The workflow logs show "Hello, World!" in the output
- [ ] You understand the basic structure of a GitHub Actions workflow

## 💡 Key Concepts Learned

- **Workflow file location**: `.github/workflows/*.yml`
- **Triggers**: `push`, `pull_request`, `workflow_dispatch`
- **Jobs**: Run on virtual machines (runners)
- **Steps**: Sequential tasks within a job
- **Shell commands**: Using `run` to execute commands

## 🔗 Next Steps

Once you've completed this exercise, move on to [Exercise 2: Multi-Job Workflow](exercise-2.md) to learn about job dependencies and parallel execution.

## 📖 Additional Resources

- [Workflow syntax documentation](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [Events that trigger workflows](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
- [GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)
