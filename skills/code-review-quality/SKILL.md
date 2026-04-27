---
name: code-review-quality
description: Comprehensive code quality analysis including readability, maintainability, design patterns, testing, and technical debt assessment
---

# Code Review Quality Skill

## Purpose

Perform comprehensive code quality analysis covering readability, maintainability, design patterns, testing practices, and technical debt. This skill provides holistic quality assessment beyond specific security or performance concerns.

## When to Use This Skill

- General code review requests
- Assessing overall code quality
- Reviewing refactoring opportunities
- Evaluating technical debt
- Checking adherence to best practices
- Before merging pull requests
- Onboarding code quality standards

## Quality Assessment Categories

### 1. Readability (25 points)
- Clear naming conventions
- Appropriate comments
- Consistent formatting
- Logical code organization
- Self-documenting code

### 2. Maintainability (25 points)
- Low complexity
- Single Responsibility Principle
- DRY (Don't Repeat Yourself)
- Modular design
- Easy to modify

### 3. Design Patterns (20 points)
- Appropriate pattern usage
- SOLID principles
- Separation of concerns
- Dependency injection
- Interface design

### 4. Testing (20 points)
- Test coverage
- Test quality
- Edge case handling
- Mock usage
- Test maintainability

### 5. Documentation (10 points)
- API documentation
- Inline comments
- README updates
- Change logs
- Examples

## Quality Scoring System

**Total Score: 100 points**
**Minimum Acceptable Score: 75/100**

### Score Interpretation
- 90-100: Excellent quality
- 75-89: Good quality
- 60-74: Acceptable with improvements
- Below 60: Needs significant refactoring

## Quality Analysis Workflow

1. **Assess Readability**
   - Check naming conventions
   - Review code structure
   - Evaluate comments
   - Check formatting consistency

2. **Evaluate Maintainability**
   - Measure complexity
   - Check for code duplication
   - Assess modularity
   - Review dependencies

3. **Review Design**
   - Check design patterns
   - Evaluate SOLID principles
   - Review architecture
   - Assess scalability

4. **Check Testing**
   - Review test coverage
   - Evaluate test quality
   - Check edge cases
   - Assess test maintainability

5. **Generate Quality Report**
   - Overall score
   - Detailed findings
   - Improvement recommendations
   - Refactoring priorities

## Output Format

```markdown
# Code Quality Analysis Report

## Overall Quality Score: 82/100 (Good)

### Score Breakdown
- Readability: 22/25
- Maintainability: 20/25
- Design Patterns: 16/20
- Testing: 18/20
- Documentation: 6/10

## Readability Issues

### 1. Unclear Variable Names
**Severity**: Medium
**Location**: [file:line]

**Current**:
```[language]
const x = getData();
const y = x.filter(z => z.a > 10);
```

**Suggested**:
```[language]
const users = getData();
const activeUsers = users.filter(user => user.age > 10);
```

**Reason**: Descriptive names improve code comprehension

## Maintainability Issues

### 1. Code Duplication
**Severity**: High
**Location**: [file1:line1, file2:line2]

**Current**: Duplicated logic in 3 places

**Suggested**:
```[language]
// Extract to shared function
function validateUser(user) {
  // Common validation logic
}
```

**Reason**: DRY principle - easier to maintain and update

## Design Pattern Recommendations

### 1. Consider Strategy Pattern
**Location**: [file:line]

**Current**: Large if-else chain

**Suggested**:
```[language]
const strategies = {
  type1: new Type1Strategy(),
  type2: new Type2Strategy()
};

const result = strategies[type].execute();
```

**Reason**: More maintainable and extensible

## Testing Gaps

### 1. Missing Edge Case Tests
**Severity**: High
**Location**: [test-file]

**Missing Tests**:
- Empty input handling
- Null/undefined values
- Boundary conditions
- Error scenarios

**Suggested**:
```[language]
describe('getUserById', () => {
  it('should handle null id', () => {
    expect(() => getUserById(null)).toThrow();
  });
  
  it('should handle non-existent user', () => {
    expect(getUserById(999)).toBeNull();
  });
});
```

## Documentation Improvements

### 1. Missing API Documentation
**Location**: [file:line]

**Suggested**:
```[language]
/**
 * Retrieves user by ID
 * @param {number} id - User ID
 * @returns {Promise<User>} User object
 * @throws {Error} If user not found
 */
async function getUserById(id) {
  // ...
}
```

## Positive Observations
- ✅ Excellent error handling
- ✅ Good use of TypeScript types
- ✅ Clear function separation
- ✅ Consistent code style

## Refactoring Priorities

1. **High Priority**
   - Eliminate code duplication (3 instances)
   - Add missing edge case tests
   - Improve variable naming

2. **Medium Priority**
   - Extract complex functions
   - Add API documentation
   - Consider design patterns

3. **Low Priority**
   - Minor formatting improvements
   - Additional inline comments

## Recommendations

1. Extract duplicated code into shared utilities
2. Improve test coverage to >80%
3. Add JSDoc/TSDoc comments for public APIs
4. Consider refactoring large functions (>50 lines)
5. Use more descriptive variable names
```

## Common Quality Issues

### Magic Numbers
```javascript
// ❌ Poor quality
if (status === 200) {
  // ...
}

// ✅ Good quality
const HTTP_OK = 200;
if (status === HTTP_OK) {
  // ...
}
```

### Long Functions
```javascript
// ❌ Poor quality (100+ lines)
function processOrder(order) {
  // Validate
  // Calculate
  // Update database
  // Send email
  // Log
  // ... 100 more lines
}

// ✅ Good quality
function processOrder(order) {
  validateOrder(order);
  const total = calculateTotal(order);
  updateDatabase(order, total);
  sendConfirmationEmail(order);
  logOrderProcessed(order);
}
```

### Poor Naming
```javascript
// ❌ Poor quality
function f(x) {
  return x.filter(y => y.a > 10);
}

// ✅ Good quality
function getActiveUsers(users) {
  return users.filter(user => user.age > 10);
}
```

### Missing Error Handling
```javascript
// ❌ Poor quality
async function getUser(id) {
  const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);
  return user;
}

// ✅ Good quality
async function getUser(id) {
  try {
    const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);
    if (!user) {
      throw new Error(`User ${id} not found`);
    }
    return user;
  } catch (error) {
    logger.error('Failed to get user', { id, error });
    throw error;
  }
}
```

## Quality Metrics

### Complexity Thresholds
- Cyclomatic Complexity: <10 (good), <15 (acceptable), >15 (refactor)
- Function Length: <50 lines (good), <100 (acceptable), >100 (refactor)
- File Length: <300 lines (good), <500 (acceptable), >500 (refactor)

### Test Coverage Goals
- Unit Tests: >80%
- Integration Tests: >60%
- E2E Tests: >40%

## Integration with Code Review Mode

This skill is automatically invoked when:
- User requests general code review
- No specific focus area mentioned
- User asks for quality assessment

After completion, automatically switches back to Code Review mode.