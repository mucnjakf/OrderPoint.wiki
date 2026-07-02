## Pull request strategy

### Branch model
- `main`
- `feature/*`

### Pull request rules
- At least **1 reviewer** required
- CI build must run:
  - on PR creation
  - on every push to the PR branch
- No direct pushes to `main`
- Description is required

### Pull request naming convention
Use clear, conventional titles such as:
- `feat: add customer order creation`
- `fix: prevent ordering inactive items`
- `refactor: simplify order status handling`

### Pull request description template
```
### Changes
- change 1
- change 2
```

### Commit naming convention
- Commit messages should be short and descriptive