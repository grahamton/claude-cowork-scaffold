Review the following for issues: $ARGUMENTS

If $ARGUMENTS is empty or refers to "staged" or "changes", run `git diff --cached` and review those.
If $ARGUMENTS is a file path or glob, read those files.

Check for:
- Logic bugs and off-by-one errors
- Unhandled edge cases or error paths
- Performance issues (N+1 queries, unnecessary re-renders, etc.)
- Security concerns (injection, auth bypass, data leakage)
- Missing or misleading variable/function names
- Anything that would fail in production that tests wouldn't catch

Format output as a concise list. Flag severity: 🔴 blocking, 🟡 should fix, 🔵 suggestion.
