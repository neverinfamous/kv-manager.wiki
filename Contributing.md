# Contributing

Become a part of the KV Manager revolution! This guide outlines how you can contribute to shaping the future of edge-native key-value management. Your expertise and enhancements are highly valued.

## Welcome!

Thank you for your interest in contributing to KV Manager! This project welcomes contributions from the community.

## Ways to Contribute

### Report Bugs

Found a bug? Help us improve!

**Before reporting:**

- Check [existing issues](https://github.com/neverinfamous/kv-manager/issues)
- Verify it's reproducible
- Gather relevant information

**Create an issue:**

1. Go to [GitHub Issues](https://github.com/neverinfamous/kv-manager/issues/new)
2. Choose "Bug Report" template
3. Fill in all sections:
   - Description
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Screenshots (if applicable)
   - Environment (OS, browser, Node version)

**Example:**

```
**Description**
Export operation fails for namespaces with >10,000 keys

**Steps to Reproduce**
1. Navigate to namespace with 15,000 keys
2. Click Export button
3. Select JSON format
4. Click Start Export

**Expected Behavior**
Export completes successfully

**Actual Behavior**
Job fails with "Memory exceeded" error

**Environment**
- Browser: Chrome <Version>
- OS: <Your OS>
- KV Manager: <Version>
```

### Suggest Features

Have an idea for improvement?

**Create a feature request:**

1. Go to [GitHub Issues](https://github.com/neverinfamous/kv-manager/issues/new)
2. Choose "Feature Request" template
3. Describe:
   - Problem you're solving
   - Proposed solution
   - Alternatives considered
   - Additional context

**Example:**

```
**Problem**
No way to schedule automatic backups

**Proposed Solution**
Add cron-style scheduling for R2 backups:
- Daily/weekly/monthly options
- Configurable retention policy
- Email notifications on success/failure

**Alternatives**
- Use external cron with API
- Manual backups (current solution)

**Additional Context**
This would help teams maintain consistent backup schedules
```

### Improve Documentation

Documentation improvements are always welcome!

**Areas to improve:**

- Fix typos or unclear explanations
- Add examples
- Improve API documentation
- Add troubleshooting tips
- Translate to other languages

**How to contribute:**

1. Edit wiki pages directly (if you have access)
2. Or create issue with suggested changes
3. Or submit PR with documentation updates

### Submit Code

Ready to code? Great!

**Types of contributions:**

- Bug fixes
- New features
- Performance improvements
- UI/UX enhancements
- Test coverage
- Code refactoring

## Development Setup

### Prerequisites

- Node.js 18+
- npm or yarn
- Wrangler CLI
- Git
- Code editor (VS Code recommended)

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/kv-manager.git
cd kv-manager
```

3. Add upstream remote:

```bash
git remote add upstream https://github.com/neverinfamous/kv-manager.git
```

### Install Dependencies

```bash
npm install
```

### Setup Development Environment

1. Copy environment file:

```bash
cp .env.example .env
```

2. Initialize D1 database:

```bash
npx wrangler d1 execute kv-manager-metadata-dev --local --file=worker/schema.sql
```

3. (Optional) Create R2 bucket:

```bash
npx wrangler r2 bucket create kv-manager-backups-dev
```

### Run Development Servers

**Terminal 1 - Frontend:**

```bash
npm run dev
```

**Terminal 2 - Worker:**

```bash
npx wrangler dev --config wrangler.dev.toml --local
```

**Access:**

- Frontend: http://localhost:5173
- Worker: http://localhost:8787

### Verify Setup

1. Open http://localhost:5173
2. You should see mock namespaces (auth bypassed for localhost)
3. Test basic operations (browse keys, create key, etc.)

## Development Workflow

### Create a Branch

```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
```

**Branch naming:**

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation
- `refactor/` - Code refactoring
- `test/` - Test additions

### Make Changes

**Follow code style:**

- TypeScript for all code
- ESLint and Prettier configured
- Run linter before commit

**Code quality:**

```bash
# Run linter
npm run lint

# Fix auto-fixable issues
npm run lint:fix

# Format code
npm run format
```

**Test your changes:**

- Manual testing in browser
- Test different scenarios
- Verify no console errors
- Test in Chrome and Firefox

### Commit Changes

**Commit message format:**

```
type(scope): Short description

Longer description if needed.
Explain what changed and why.

Fixes #123
```

**Types:**

- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `style` - Formatting, no code change
- `refactor` - Code refactoring
- `test` - Adding tests
- `chore` - Maintenance tasks

**Examples:**

```bash
git commit -m "feat(export): add NDJSON format support

Adds support for exporting namespaces in NDJSON format
for better streaming performance with large datasets.

Closes #45"
```

```bash
git commit -m "fix(auth): handle expired JWT tokens correctly

Previously, expired tokens caused unhandled errors.
Now shows user-friendly message and redirects to login.

Fixes #67"
```

### Push Changes

```bash
git push origin feature/your-feature-name
```

### Create Pull Request

1. Go to your fork on GitHub
2. Click "Pull Request" button
3. Select your feature branch
4. Fill in PR template:
   - Description of changes
   - Related issues
   - Testing performed
   - Screenshots (if UI changes)
   - Checklist items

**PR template:**

```markdown
## Description

Brief description of what this PR does

## Related Issues

Fixes #123
Related to #456

## Changes Made

- Added NDJSON export support
- Updated UI to show format selection
- Added tests for NDJSON parsing

## Testing

- [x] Tested manually in Chrome
- [x] Tested manually in Firefox
- [x] No console errors
- [x] Linter passes

## Screenshots

(if applicable)

## Checklist

- [x] Code follows project style
- [x] Self-review completed
- [x] Documentation updated
- [x] No breaking changes
```

## Code Style Guide

### TypeScript

**Use TypeScript everywhere:**

```typescript
// ✅ Good
interface Key {
  name: string;
  value: string;
  ttl?: number;
}

function createKey(key: Key): Promise<void> {
  // ...
}

// ❌ Bad
function createKey(key: any) {
  // ...
}
```

**Prefer explicit types:**

```typescript
// ✅ Good
const keys: Key[] = [];

// ❌ Avoid
const keys = [];
```

### React Components

**Functional components with hooks:**

```typescript
// ✅ Good
export function KeyList({ namespaceId }: Props) {
  const [keys, setKeys] = useState<Key[]>([]);

  useEffect(() => {
    fetchKeys();
  }, [namespaceId]);

  return <div>...</div>;
}

// ❌ Avoid class components
export class KeyList extends React.Component {
  // ...
}
```

**Props interface:**

```typescript
interface Props {
  namespaceId: string;
  onKeySelect?: (key: Key) => void;
}

export function KeyList({ namespaceId, onKeySelect }: Props) {
  // ...
}
```

### Naming Conventions

**Files:**

- `PascalCase.tsx` - React components
- `camelCase.ts` - Utilities, hooks
- `kebab-case.ts` - Route handlers

**Variables:**

- `camelCase` - Variables and functions
- `PascalCase` - Components and types
- `UPPER_CASE` - Constants

**Examples:**

```typescript
// Constants
const MAX_KEY_SIZE = 512;

// Variables
const keyCount = 100;

// Functions
function fetchKeys() {}

// Components
function KeyList() {}

// Interfaces
interface KeyMetadata {}
```

### Comments

**Use JSDoc for functions:**

```typescript
/**
 * Fetches keys from a namespace with pagination
 * @param namespaceId - The namespace ID
 * @param cursor - Optional pagination cursor
 * @returns Promise resolving to key list
 */
async function fetchKeys(
  namespaceId: string,
  cursor?: string,
): Promise<KeyList> {
  // ...
}
```

**Inline comments for complex logic:**

```typescript
// Calculate percentage, avoiding division by zero
const percentage = totalKeys > 0 ? (processed / totalKeys) * 100 : 0;
```

## Testing

### Manual Testing

**Test checklist:**

- [ ] Feature works as intended
- [ ] No console errors
- [ ] No network errors
- [ ] Works in Chrome
- [ ] Works in Firefox
- [ ] Responsive design (mobile/tablet/desktop)
- [ ] Accessibility (keyboard navigation, screen readers)

### Testing Different Scenarios

**Test edge cases:**

- Empty state (no namespaces, no keys)
- Large datasets (>10,000 keys)
- Error conditions (network failures, invalid data)
- Long key names/values
- Special characters in keys

### Performance Testing

**Check performance:**

- Large list rendering
- Bulk operation speed
- Search performance
- Memory usage

## Pull Request Review

### What Reviewers Look For

**Code quality:**

- Follows style guide
- Well-structured and readable
- No unnecessary complexity
- Proper error handling

**Functionality:**

- Works as described
- No regressions
- Edge cases handled
- Good user experience

**Documentation:**

- Code comments where needed
- README updated if needed
- API documentation updated

### Addressing Feedback

**Respond to comments:**

- Be open to suggestions
- Ask questions if unclear
- Make requested changes
- Push additional commits

**Update PR:**

```bash
# Make changes based on feedback
git add .
git commit -m "fix: address review comments"
git push origin feature/your-feature-name
```

**Request re-review:**

- Comment "Ready for re-review"
- Address all comments
- Resolve conversations

## Merging

### After Approval

**Maintainer will:**

1. Approve PR
2. Squash and merge (clean history)
3. Delete branch
4. Close related issues

**Your PR is merged! 🎉**

- Your contribution is in main branch
- Will be included in next release
- Thank you for contributing!

## Community Guidelines

### Code of Conduct

We follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

**Be:**

- Respectful
- Professional
- Constructive
- Inclusive

**Don't:**

- Harass or discriminate
- Use inappropriate language
- Troll or spam
- Share private information

### Communication

**Where to ask questions:**

- [GitHub Discussions](https://github.com/neverinfamous/kv-manager/discussions) - General questions
- [GitHub Issues](https://github.com/neverinfamous/kv-manager/issues) - Bugs and features
- Email (admin@adamic.tech) - Private concerns

**Response time:**

- Issues: Within 48 hours
- Pull requests: Within 1 week
- Questions: Within 24-48 hours

## Recognition

### Contributors

All contributors are recognized:

- Listed in README
- Mentioned in release notes
- GitHub contributor badge

### Significant Contributions

Major contributions may result in:

- Maintainer status
- Direct commit access
- Recognition in project documentation

## Resources

### Documentation

- **[[User Guide]]** - How to use KV Manager
- **[[Architecture]]** - System design
- **[[API Reference]]** - API documentation
- **[[Database Schema]]** - Database structure

### External Resources

- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Tailwind CSS](https://tailwindcss.com/)

## Questions?

Need help getting started?

- Open a [GitHub Discussion](https://github.com/neverinfamous/kv-manager/discussions)
- Email: admin@adamic.tech

Thank you for contributing to KV Manager! 🙏

## Next Steps

- **[[Architecture]]** - Understand the codebase
- **[[API Reference]]** - API documentation
- **[[Troubleshooting]]** - Common development issues
- **[[Security Best Practices]]** - Security considerations
