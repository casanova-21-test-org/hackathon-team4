# Contributing to the GitHub Actions Hackathon

Thank you for participating in the GitHub Actions Hackathon! This guide will help you get the most out of the exercises.

## 🚀 Getting Started

1. **Fork or use this template**
   - Click the "Use this template" button at the top of the repository
   - Or fork the repository to your own account

2. **Clone your repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/hackathon-template.git
   cd hackathon-template
   ```

3. **Create a working branch (optional)**
   ```bash
   git checkout -b my-actions-learning
   ```

## 📝 Working Through Exercises

### Exercise Structure

Each exercise includes:
- **Objective**: What you'll build
- **Background**: Concepts you'll learn
- **Instructions**: Step-by-step guide
- **Challenges**: Extra practice opportunities
- **Success Criteria**: How to know you're done

### Recommended Workflow

1. **Read the exercise thoroughly** before starting
2. **Try to complete it on your own** first
3. **Experiment and break things** - that's how you learn!
4. **Check the solution** only if you're stuck
5. **Compare your solution** with the provided one
6. **Try the challenges** to deepen understanding

## 🧪 Testing Your Workflows

### View Workflow Runs

1. Go to your repository on GitHub
2. Click the "Actions" tab
3. Select the workflow you want to view
4. Click on a specific run to see details

### Debugging Failed Workflows

If a workflow fails:
1. Click on the failed job
2. Expand the failed step
3. Read the error message carefully
4. Check the logs for details
5. Fix the issue and push again

### Manual Triggering

For workflows with `workflow_dispatch`:
1. Go to the "Actions" tab
2. Select the workflow
3. Click "Run workflow"
4. Fill in any required inputs
5. Click "Run workflow"

## 💡 Tips for Success

### General Tips

- **Start simple**: Get basic examples working before adding complexity
- **Use YAML validators**: Ensure your YAML syntax is correct
- **Read error messages**: They usually tell you exactly what's wrong
- **Check indentation**: YAML is whitespace-sensitive
- **Test incrementally**: Make small changes and test frequently

### Common Pitfalls

1. **Incorrect indentation**: Use 2 spaces, not tabs
2. **Missing `uses` or `run`**: Every step needs one or the other
3. **Wrong event triggers**: Workflow won't run if the event doesn't match
4. **Syntax errors**: A single misplaced character can break everything
5. **Case sensitivity**: `ubuntu-latest` not `Ubuntu-Latest`

### Best Practices

- ✅ Use descriptive names for workflows and jobs
- ✅ Add comments to explain complex logic
- ✅ Use secrets for sensitive data
- ✅ Pin action versions for reproducibility
- ✅ Test workflows before sharing with others
- ✅ Keep workflows focused and modular

## 🤝 Getting Help

### Resources

1. **Check the solutions** in the `solutions/` directory
2. **Read the documentation** linked in each exercise
3. **Search GitHub Discussions** for similar issues
4. **Ask in the hackathon chat** - we're here to help!

### Before Asking for Help

Please try these steps first:
1. Read the error message carefully
2. Check your YAML syntax and indentation
3. Look at the solution for similar patterns
4. Search the GitHub Actions documentation

### When Asking for Help

Include:
- Which exercise you're working on
- What you're trying to accomplish
- The error message you're seeing
- Link to your workflow run (if possible)

## 📚 Additional Learning

### After Completing the Exercises

- Build a real CI/CD pipeline for a personal project
- Explore the GitHub Marketplace for more actions
- Read other people's workflows for inspiration
- Consider creating your own custom actions
- Share what you've learned with others!

### Advanced Topics to Explore

- Reusable workflows
- Custom actions (JavaScript, Docker, Composite)
- Self-hosted runners
- Advanced security features
- Workflow optimization strategies

## 🎉 Sharing Your Success

We'd love to hear about your progress! Consider:
- Sharing your completed workflows
- Writing about what you learned
- Helping others in the hackathon
- Contributing improvements to this template

## 📄 License

This template is provided for educational purposes. Feel free to use and modify it for your own learning and projects.

---

Happy learning! 🚀 Remember, the goal is to understand concepts, not just complete exercises.
