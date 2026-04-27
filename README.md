# Code Review Mode for BOB

A focused BOB mode for conducting thorough code reviews with emphasis on quality, security, and maintainability.

## Features

- 🔍 Systematic code review process
- 🎯 Focus on quality, functionality, performance, security, and maintainability
- 📝 Structured feedback with severity levels
- 💡 Constructive suggestions with code examples
- ✅ Recognition of good practices

## Installation

### Using bobmode CLI

```bash
# Install globally
bobmode install @yourusername/code-review --global

# Or install to project
bobmode install @yourusername/code-review --project ./
```

### Manual Installation

1. Copy `custom_modes.yaml` to your `.bob/` directory
2. Restart BOB or reload modes

## Usage

```bash
# Switch to code review mode
/mode code-review

# Then ask Bob to review code
Review the changes in src/app.ts

# Or review a pull request
Review PR #123 focusing on security concerns

# Or review specific aspects
Check the error handling in this function
```

## Review Focus Areas

1. **Code Quality** - Readability, naming, organization, DRY principle
2. **Functionality** - Logic correctness, edge cases, error handling
3. **Performance** - Algorithm efficiency, resource usage, bottlenecks
4. **Security** - Input sanitization, authentication, data exposure
5. **Maintainability** - Documentation, test coverage, complexity

## Example Review Output

```
## File: src/user-service.ts

### Summary
Overall code quality is good with clear structure. Found 3 issues requiring attention.

### Issues Found

**Critical**
- None

**High**
- SQL injection vulnerability in getUserById() (line 45)

**Medium**
- Magic number without explanation (line 78)
- Missing error handling in async function (line 92)

**Low**
- None

### Suggestions

1. **SQL Injection Fix** (line 45)
   Current:
   ```typescript
   const query = `SELECT * FROM users WHERE id = ${userId}`;
   ```
   
   Suggested:
   ```typescript
   const query = 'SELECT * FROM users WHERE id = ?';
   const result = await db.query(query, [userId]);
   ```

2. **Named Constant** (line 78)
   Current:
   ```typescript
   if (retries > 3)
   ```
   
   Suggested:
   ```typescript
   const MAX_RETRIES = 3;
   if (retries > MAX_RETRIES)
   ```

### Positive Observations
- Excellent use of TypeScript types
- Good separation of concerns
- Clear function naming
```

## Customization

Edit `custom_modes.yaml` to adjust:
- Review focus areas
- Communication style
- Output format
- Severity levels

## Tips for Best Results

1. **Be Specific**: "Review the authentication logic" vs "Review this file"
2. **Provide Context**: Mention what you're concerned about
3. **Iterative**: Review in chunks for complex changes
4. **Follow Up**: Ask clarifying questions about suggestions

## License

MIT