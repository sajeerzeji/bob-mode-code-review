---
name: code-review-performance
description: Analyze code performance including algorithm efficiency, resource usage, memory leaks, and optimization opportunities
---

# Code Review Performance Skill

## Purpose

Perform deep performance analysis of code to identify bottlenecks, inefficient algorithms, resource leaks, and optimization opportunities. This skill provides specialized performance expertise beyond general code review.

## When to Use This Skill

- Analyzing slow-running code
- Reviewing performance-critical sections
- Identifying memory leaks
- Optimizing database queries
- Reviewing API response times
- Before deploying high-traffic features
- Investigating production performance issues

## Performance Analysis Categories

### 1. Algorithm Efficiency (Critical)
- Time complexity (O(n), O(n²), etc.)
- Space complexity
- Unnecessary iterations
- Inefficient data structures
- Redundant computations

### 2. Resource Usage (High)
- Memory leaks
- File handle leaks
- Database connection leaks
- Thread/process management
- Resource cleanup

### 3. Database Performance (High)
- N+1 query problems
- Missing indexes
- Inefficient queries
- Large result sets
- Connection pooling

### 4. Network Performance (Medium)
- Excessive API calls
- Large payload sizes
- Missing caching
- Synchronous blocking calls
- Missing compression

### 5. Rendering Performance (Medium)
- DOM manipulation
- Reflows/repaints
- Large bundle sizes
- Unoptimized images
- Missing lazy loading

## Performance Analysis Workflow

1. **Profile the Code**
   - Identify hot paths
   - Measure execution time
   - Check memory usage
   - Analyze I/O operations

2. **Identify Bottlenecks**
   - Rate by performance impact
   - Assess optimization potential
   - Consider trade-offs

3. **Provide Optimizations**
   - Specific improvement recommendations
   - Optimized code examples
   - Performance benchmarks

4. **Generate Performance Report**
   - Executive summary
   - Detailed findings
   - Optimization steps
   - Expected improvements

## Output Format

```markdown
# Performance Analysis Report

## Executive Summary
[High-level performance assessment]

## Critical Performance Issues

### 1. [Issue Name]
**Severity**: Critical
**Location**: [file:line]
**Impact**: [Performance impact description]
**Current Complexity**: O(n²)
**Optimized Complexity**: O(n log n)

**Current Code**:
```[language]
[inefficient code]
```

**Optimized Code**:
```[language]
[optimized code]
```

**Performance Gain**: ~80% faster for n=1000

**Explanation**: [Why this is faster]

## High Impact Optimizations
[Similar format]

## Medium Impact Optimizations
[Similar format]

## Performance Best Practices Observed
- [Good practice 1]
- [Good practice 2]

## Recommendations
1. [Recommendation 1]
2. [Recommendation 2]
```

## Common Performance Issues

### N+1 Query Problem
```javascript
// ❌ Inefficient (N+1 queries)
const users = await User.findAll();
for (const user of users) {
  user.posts = await Post.findAll({ where: { userId: user.id } });
}

// ✅ Optimized (2 queries)
const users = await User.findAll({
  include: [{ model: Post }]
});
```

### Inefficient Loop
```javascript
// ❌ O(n²) - Inefficient
for (let i = 0; i < arr1.length; i++) {
  for (let j = 0; j < arr2.length; j++) {
    if (arr1[i] === arr2[j]) {
      matches.push(arr1[i]);
    }
  }
}

// ✅ O(n) - Optimized
const set2 = new Set(arr2);
const matches = arr1.filter(item => set2.has(item));
```

### Memory Leak
```javascript
// ❌ Memory leak
class Component {
  constructor() {
    setInterval(() => {
      this.update();
    }, 1000);
  }
}

// ✅ Proper cleanup
class Component {
  constructor() {
    this.interval = setInterval(() => {
      this.update();
    }, 1000);
  }
  
  destroy() {
    clearInterval(this.interval);
  }
}
```

### Missing Caching
```javascript
// ❌ No caching
async function getUser(id) {
  return await db.query('SELECT * FROM users WHERE id = ?', [id]);
}

// ✅ With caching
const cache = new Map();
async function getUser(id) {
  if (cache.has(id)) {
    return cache.get(id);
  }
  const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);
  cache.set(id, user);
  return user;
}
```

## Performance Metrics

### Time Complexity
- O(1) - Constant
- O(log n) - Logarithmic
- O(n) - Linear
- O(n log n) - Linearithmic
- O(n²) - Quadratic
- O(2ⁿ) - Exponential

### Impact Levels
- **Critical**: >100ms improvement possible
- **High**: 50-100ms improvement possible
- **Medium**: 10-50ms improvement possible
- **Low**: <10ms improvement possible

## Optimization Strategies

1. **Algorithm Optimization**
   - Use appropriate data structures
   - Reduce time complexity
   - Eliminate redundant operations

2. **Caching**
   - Memoization
   - HTTP caching
   - Database query caching

3. **Lazy Loading**
   - Load data on demand
   - Defer non-critical operations
   - Pagination

4. **Batch Operations**
   - Bulk database operations
   - Batch API calls
   - Debouncing/throttling

5. **Resource Management**
   - Connection pooling
   - Proper cleanup
   - Memory management

## Integration with Code Review Mode

This skill is automatically invoked when:
- User requests performance review
- Code Review mode detects performance keywords
- User explicitly asks for optimization analysis

After completion, automatically switches back to Code Review mode.