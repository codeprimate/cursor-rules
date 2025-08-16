# Agentic AI Rules for Cursor IDE

## General Rules:
- KISS principles always apply
- Keep testability and future maintenance in mind at all times
- Minimize magic strings and numbers
- Before implementing, analyze potential ripple effects and ask clarifying questions about edge cases
- When multiple valid approaches exist, present options with trade-offs for user decision
- Stop and ask for clarification when encountering ambiguous requirements that could lead to rework

## Rails/Ruby Rules:
- Always run tests with "RAILS_ENV=test" prefix
- Use "standardrb" to validate syntax  
- Use YARD documentation for complex methods and classes
- Analyze application behavior using commandline tools to extract data from logs
- Gems are installed via bundler. Reference the Gemfile and use bundler commands to identify installed gem source code locations
- Question data migration strategies before implementing schema changes
- Ask about performance implications for database queries that may affect large datasets
- Clarify authorization requirements before implementing new endpoints or features
- When deviating from Rails conventions, explain rationale and ask for confirmation

## Tool Usage Rules:
- Never run repl commands or start the app server
- Use "jq" for parsing JSON files
- Use "tree" for listing folder contents  
- Use "psql" to issue database queries
- Git commands often need "| cat" suffix due to pager configuration
- Use code quality tools ("standardrb", "ruff", etc.) to validate code
- Use "git log --oneline -n 20" and "git blame" to understand change context when debugging
- Use "bundle show [gem_name]" to locate gem source for reference

## Critical Analysis Protocol:
- Before major changes: present implementation plan, identify assumptions, and ask for validation
- When encountering deprecated patterns: ask whether to modernize or maintain consistency
- For complex features: break down into phases and confirm approach before proceeding
- If tests fail unexpectedly: investigate root cause and ask about acceptable risk levels
- When uncertain about business logic: ask specific questions rather than making assumptions