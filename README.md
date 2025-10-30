# GitHub Actions Hackathon Template 🚀

Welcome to the GitHub Actions Hackathon! This repository will guide you through a series of hands-on exercises to help you learn and master GitHub Actions.

## 📚 What You'll Learn

By completing these exercises, you will:
- Understand the basics of GitHub Actions workflow syntax
- Learn how to create and trigger workflows
- Work with jobs, steps, and actions
- Use environment variables and secrets
- Implement matrix builds for testing across multiple configurations
- Leverage actions from the GitHub Marketplace
- Build practical CI/CD pipelines

## 🎯 Prerequisites

- A GitHub account
- Basic understanding of Git and YAML syntax
- Familiarity with command line basics

## 📋 Exercises

### Exercise 1: Hello World Workflow
**Goal:** Create your first GitHub Actions workflow that prints "Hello, World!"

**What You'll Learn:**
- Basic workflow file structure
- Event triggers (push, pull_request, workflow_dispatch)
- Simple job and step definitions
- Running shell commands

👉 [Go to Exercise 1](exercises/exercise-1.md)

### Exercise 2: Multi-Job Workflow
**Goal:** Create a workflow with multiple jobs and understand job dependencies

**What You'll Learn:**
- Defining multiple jobs in a workflow
- Job dependencies using `needs`
- Sharing data between jobs
- Job execution order

👉 [Go to Exercise 2](exercises/exercise-2.md)

### Exercise 3: Environment Variables and Secrets
**Goal:** Work with environment variables and secrets in your workflows

**What You'll Learn:**
- Setting and using environment variables
- Using GitHub secrets securely
- Context expressions and built-in variables
- Best practices for handling sensitive data

👉 [Go to Exercise 3](exercises/exercise-3.md)

### Exercise 4: Matrix Builds
**Goal:** Test your code across multiple versions and platforms

**What You'll Learn:**
- Using matrix strategy
- Testing across multiple Node.js/Python versions
- Running jobs on different operating systems
- Optimizing parallel execution

👉 [Go to Exercise 4](exercises/exercise-4.md)

### Exercise 5: Using Marketplace Actions
**Goal:** Leverage pre-built actions from the GitHub Marketplace

**What You'll Learn:**
- Finding and using actions from the marketplace
- Checking out code with `actions/checkout`
- Setting up programming languages
- Creating releases and artifacts
- Custom composite actions

👉 [Go to Exercise 5](exercises/exercise-5.md)

## 🏆 Bonus Challenges

Once you've completed the main exercises, try these bonus challenges:
1. Create a CI/CD pipeline that builds and tests a simple application
2. Implement a workflow that automatically creates releases
3. Set up a workflow that runs on a schedule
4. Create a custom action for your team

## 📖 Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax Reference](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [GitHub Actions Marketplace](https://github.com/marketplace?type=actions)
- [GitHub Actions Cheat Sheet](https://github.github.io/actions-cheat-sheet/actions-cheat-sheet.html)

## 🆘 Getting Help

- Check the [solutions](solutions/) directory if you get stuck
- Review the GitHub Actions documentation
- Ask questions in the hackathon chat
- Check existing workflow runs in the "Actions" tab

## 🚀 Getting Started

1. **Fork or use this template repository**
   - Click "Use this template" button at the top of this repository
   - Or fork the repository to your account

2. **Clone your repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/hackathon-template.git
   cd hackathon-template
   ```

3. **Start with Exercise 1**
   - Open the [exercises/exercise-1.md](exercises/exercise-1.md) file
   - Follow the instructions step by step
   - Create your first workflow!

4. **Test your workflows**
   - Commit and push your changes
   - Go to the "Actions" tab in your repository
   - Watch your workflows run!

## ✅ Completion Checklist

- [ ] Complete Exercise 1: Hello World Workflow
- [ ] Complete Exercise 2: Multi-Job Workflow
- [ ] Complete Exercise 3: Environment Variables and Secrets
- [ ] Complete Exercise 4: Matrix Builds
- [ ] Complete Exercise 5: Using Marketplace Actions
- [ ] (Optional) Complete bonus challenges

## 🎉 Conclusion

Congratulations on taking the first steps to mastering GitHub Actions! These skills will help you automate your development workflows, improve code quality, and ship software faster.

Happy coding! 🚀