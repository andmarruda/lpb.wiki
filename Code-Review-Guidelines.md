# Code Review Guidelines

## Purpose

This document establishes code review standards that ensure code quality, knowledge sharing, and team alignment. These guidelines reflect industry best practices and technical leadership experience.

## Review Philosophy

### Core Values

1. **Respectful**: Focus on code, not people
2. **Constructive**: Suggest improvements, don't just criticize
3. **Educational**: Share knowledge and context
4. **Efficient**: Timely reviews (< 24 hours)
5. **Thorough**: Balance speed with quality

### Goals

- **Quality**: Catch bugs before production
- **Consistency**: Maintain code standards
- **Knowledge Transfer**: Share expertise across team
- **Mentorship**: Grow junior developers
- **Documentation**: Code explains itself

## Review Process

### 1. Before Submitting

**Author Checklist**:
```
□ Tests pass locally
□ Code follows style guide
□ No debugging code (console.log, dd(), etc.)
□ Documentation updated
□ Meaningful commit messages
□ Small, focused changes (< 400 lines)
□ Self-review completed
```

### 2. Review Stages

```
┌─────────────────────────────────────┐
│  Stage 1: Automated Checks          │
│  • CI/CD pipeline                   │
│  • Static analysis                  │
│  • Test suite                       │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  Stage 2: Human Review              │
│  • Code quality                     │
│  • Architecture alignment           │
│  • Best practices                   │
└────────────┬────────────────────────┘
             ↓
┌─────────────────────────────────────┐
│  Stage 3: Approval & Merge          │
│  • All comments addressed           │
│  • Required approvals obtained      │
│  • Merge strategy executed          │
└─────────────────────────────────────┘
```

### 3. Review Priorities

```
P0 (Blocking):
  • Security vulnerabilities
  • Data corruption risks
  • Breaking changes
  • Performance regressions

P1 (Important):
  • Incorrect business logic
  • Poor error handling
  • Maintainability concerns
  • Missing tests

P2 (Nice to have):
  • Code style inconsistencies
  • Minor optimizations
  • Documentation improvements
  • Naming suggestions
```

## What to Review

### 1. Correctness

**Questions to Ask**:
- Does the code do what it's supposed to do?
- Are edge cases handled?
- Is error handling appropriate?
- Are there potential null pointer issues?

**Example**:
```php
// ❌ Bad: No null check
public function getPageTitle(string $id): string
{
    return $this->repository->find($id)['title'];
    // Crash if page doesn't exist
}

// ✓ Good: Proper error handling
public function getPageTitle(string $id): ?string
{
    $page = $this->repository->find($id);
    return $page['title'] ?? null;
}
```

### 2. Design and Architecture

**Questions to Ask**:
- Does this fit our architecture?
- Are SOLID principles followed?
- Is this the right abstraction level?
- Will this scale?

**Example**:
```php
// ❌ Bad: Tight coupling
class PageController
{
    public function index()
    {
        $pages = DB::table('pages')->get(); // Direct DB access
        return view('pages.index', ['pages' => $pages]);
    }
}

// ✓ Good: Proper layering
class PageController
{
    public function __construct(
        private PageRepositoryInterface $repository
    ) {}

    public function index()
    {
        $pages = $this->repository->all();
        return view('pages.index', ['pages' => $pages]);
    }
}
```

### 3. Testing

**Questions to Ask**:
- Are there tests for new functionality?
- Do tests cover edge cases?
- Are tests maintainable?
- Is test coverage adequate?

**Example**:
```php
// ❌ Bad: Incomplete test
public function test_create_page(): void
{
    $page = $this->repository->create(['title' => 'Test']);
    $this->assertNotNull($page);
    // Missing: verify fields, persistence, etc.
}

// ✓ Good: Comprehensive test
public function test_create_page_persists_all_fields(): void
{
    $data = [
        'title' => 'Test Page',
        'slug' => 'test-page',
        'status' => 'draft'
    ];

    $page = $this->repository->create($data);

    $this->assertIsArray($page);
    $this->assertArrayHasKey('id', $page);
    $this->assertEquals('Test Page', $page['title']);

    // Verify persistence
    $found = $this->repository->find($page['id']);
    $this->assertEquals($data['title'], $found['title']);
}
```

### 4. Security

**Red Flags**:
- SQL injection vulnerabilities
- XSS vulnerabilities
- Unvalidated user input
- Exposed secrets or credentials
- Missing authentication/authorization

**Example**:
```php
// ❌ Critical: SQL Injection
public function search(Request $request): array
{
    $query = $request->input('q');
    return DB::select("SELECT * FROM pages WHERE title LIKE '%{$query}%'");
}

// ✓ Good: Parameterized query
public function search(Request $request): array
{
    $query = $request->input('q');
    return DB::select(
        "SELECT * FROM pages WHERE title LIKE ?",
        ["%{$query}%"]
    );
}

// ✓ Better: Use ORM
public function search(Request $request): Collection
{
    $query = $request->validated('q');
    return Page::where('title', 'like', "%{$query}%")->get();
}
```

### 5. Performance

**Considerations**:
- N+1 query problems
- Unnecessary database calls
- Memory leaks
- Algorithm complexity

**Example**:
```php
// ❌ Bad: N+1 query problem
public function getPagesWithWidgets(): Collection
{
    $pages = Page::all(); // Query 1

    foreach ($pages as $page) {
        $page->widgets; // Query for each page (N queries)
    }

    return $pages;
}

// ✓ Good: Eager loading
public function getPagesWithWidgets(): Collection
{
    return Page::with('widgets')->get(); // Single query with join
}
```

### 6. Maintainability

**Questions to Ask**:
- Is the code self-documenting?
- Are naming conventions followed?
- Is complexity reasonable?
- Are comments necessary and helpful?

**Example**:
```php
// ❌ Bad: Unclear, needs comments
public function p($id) // Process?
{
    $d = $this->r->f($id); // What is r? What is f?
    if ($d) {
        // Magic numbers
        if ($d['s'] == 1) {
            return $this->d($d);
        }
    }
    return null;
}

// ✓ Good: Self-documenting
public function publishPage(string $pageId): ?array
{
    $page = $this->repository->find($pageId);

    if ($page === null) {
        return null;
    }

    if ($page['status'] === PageStatus::DRAFT) {
        return $this->publishDraft($page);
    }

    return null;
}
```

## Comment Guidelines

### Comment Format

```
[Priority] [Category]: Specific, actionable feedback

Examples:
[P0] [Security]: This allows SQL injection. Use parameterized queries.
[P1] [Logic]: Edge case: what happens if $page is null?
[P2] [Style]: Consider renaming `$d` to `$data` for clarity.
[Nit] [Formatting]: Extra blank line here.
[Question]: Why did you choose approach X over Y?
[Praise]: Excellent error handling!
```

### Comment Examples

**❌ Poor Comments**:
```
"This is wrong."
"Why did you do it this way?"
"This won't work."
```

**✓ Good Comments**:
```
"[P1] [Logic]: This will throw an error if $page is null.
Consider adding a null check or using optional chaining."

"[P2] [Performance]: This causes an N+1 query.
Consider eager loading: Page::with('widgets')->get()"

"[Question]: Have you considered using a factory pattern here?
It might simplify testing. Thoughts?"

"[Praise]: Great use of the repository pattern!
This makes the code much more testable."
```

## Review Anti-Patterns

### ❌ Avoid

1. **Bike-shedding**: Arguing over trivial details
2. **Style wars**: Enforcing personal preferences
3. **Perfectionism**: Blocking for minor issues
4. **Pile-on**: Multiple reviewers repeating same feedback
5. **Ghost approvals**: Approving without reading
6. **Gatekeeping**: Blocking to show dominance

### ✓ Instead

1. **Focus on high-impact issues** first
2. **Use automated tools** for style
3. **Distinguish between blocking and non-blocking** issues
4. **Coordinate reviews** to avoid redundancy
5. **Thorough but timely** reviews
6. **Collaborative mindset**: we're on the same team

## Response Guidelines

### For Authors

**Receiving Feedback**:
```
✓ Thank reviewers for their time
✓ Ask questions if unclear
✓ Explain decisions when needed
✓ Be open to better approaches
✗ Take feedback personally
✗ Dismiss concerns without discussion
✗ Make changes without understanding why
```

**Responding to Comments**:
```php
// Example response
"Good catch! I've added the null check in commit abc123.

For the performance concern about N+1 queries,
I actually benchmarked both approaches and
eager loading is slower in this specific case because
we're only displaying 10 pages and 90% have no widgets.

Here's the benchmark data: [link]

What do you think about this trade-off?"
```

### For Reviewers

**Giving Feedback**:
```
✓ Be specific and actionable
✓ Explain the "why"
✓ Suggest alternatives
✓ Acknowledge good work
✗ Be vague or general
✗ Just point out problems
✗ Only criticize
```

## Size Guidelines

### Optimal PR Size

```
Ideal:      < 200 lines changed
Acceptable: 200-400 lines
Large:      400-800 lines (needs justification)
Too Large:  > 800 lines (split into smaller PRs)
```

### Handling Large Changes

**Strategy**:
1. **Split** into multiple PRs
2. **Incremental** approach
3. **Architecture PR** first, then implementation
4. **Feature flags** for gradual rollout

## Review SLA

### Response Times

```
Priority  | First Review | Final Approval
----------|--------------|---------------
Critical  | 2 hours      | 4 hours
High      | 4 hours      | 1 day
Normal    | 1 day        | 2 days
Low       | 2 days       | 1 week
```

### Reviewer Responsibilities

- Review assigned PRs within SLA
- Provide constructive feedback
- Follow up on requested changes
- Approve or request changes clearly
- Be available for questions

## Metrics and Improvement

### Track These Metrics

```
• Average review time
• Number of review iterations
• Bugs caught in review vs. production
• Review comment types (security, logic, style)
• Time to merge after approval
```

### Regular Retrospectives

**Questions**:
1. Are reviews too slow?
2. Are we catching bugs?
3. Is feedback constructive?
4. Are junior devs learning?
5. What can we improve?

## Tools and Automation

### Automated Checks

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks

on: [pull_request]

jobs:
  code-quality:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2

      - name: PHP CodeSniffer
        run: vendor/bin/phpcs

      - name: PHPStan
        run: vendor/bin/phpstan analyse

      - name: Tests
        run: vendor/bin/phpunit

      - name: Security Check
        run: composer audit
```

### Review Tools

- **GitHub/GitLab**: Built-in review features
- **PHP CS Fixer**: Automatic style fixes
- **PHPStan**: Static analysis
- **SonarQube**: Code quality analysis
- **CodeClimate**: Maintainability scores

## Examples from LPB Project

### Excellent PR Example

```
Title: Add MongoDB support to PageRepository

Description:
This PR implements MongoDB support for the Page entity,
following our database abstraction architecture.

Changes:
• Created MongoPageRepository implementing PageRepositoryInterface
• Added MongoDB-specific model with embedded widgets
• Implemented all contract methods
• Added 25 unit tests
• Added 9 integration tests with Docker MongoDB
• Updated documentation

Testing:
✓ All 46 MongoDB tests passing
✓ All 36 SQL tests still passing
✓ Manual testing with real MongoDB instance
✓ Performance benchmarks included

Breaking Changes: None

Migration Guide: See ARCHITECTURE.md section 3.2
```

**Review Comments**:
```
Reviewer 1: "[Praise] Excellent test coverage! Love the
separation of unit and integration tests."

Reviewer 2: "[P2] [Docs]: Consider adding a code example
in ARCHITECTURE.md showing how to switch between SQL and MongoDB."

Author: "Great suggestion! Added in commit xyz789."

Reviewer 1: "LGTM! ✓"
Reviewer 2: "Approved! ✓"
```

## Conclusion

Code reviews are a critical quality gate and learning opportunity. These guidelines ensure:

1. **High-quality code** reaches production
2. **Knowledge sharing** across the team
3. **Consistent standards** are maintained
4. **Continuous improvement** in skills
5. **Collaborative culture** thrives

Remember: **We review code, not people. The goal is collective excellence.**

---

**Author**: Anderson Arruda
**Last Updated**: December 2026
**Version**: 1.0.0
**Status**: Active Standard
