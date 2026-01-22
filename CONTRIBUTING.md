# Contributing to AllSight

First off, thank you for considering contributing to AllSight! It's people like you that make AllSight such a great tool for the prediction markets community.

## Code of Conduct

By participating in this project, you are expected to uphold our code of conduct:

- Be respectful and inclusive
- Welcome newcomers and help them get started
- Focus on what is best for the community
- Show empathy towards other community members

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps to reproduce the problem**
- **Provide specific examples**
- **Describe the behavior you observed and what you expected**
- **Include screenshots if relevant**
- **Note your environment** (OS, Node version, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- **Use a clear and descriptive title**
- **Provide a detailed description of the suggested enhancement**
- **Explain why this enhancement would be useful**
- **List any similar features in other tools**

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following our coding standards
3. **Test your changes** thoroughly
4. **Update documentation** if needed
5. **Write clear commit messages**
6. **Submit a pull request** with a detailed description

#### Pull Request Process

1. Ensure all tests pass: `npm test`
2. Update the README.md with details of changes if applicable
3. Follow the existing code style and conventions
4. Add tests for new features
5. Update TypeScript types appropriately

## Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/Allsight.git
cd Allsight

# Install dependencies
npm install

# Set up environment
cp .env.example .env

# Start development servers
npm run dev
```

## Coding Standards

### TypeScript

- Use TypeScript strict mode
- Provide explicit types for function parameters and return values
- Avoid `any` types when possible
- Use meaningful variable and function names

### Code Style

- Use 2 spaces for indentation
- Use single quotes for strings
- Add semicolons at the end of statements
- Follow the existing code patterns

### Comments

- Write self-documenting code when possible
- Add comments for complex logic
- Document all public APIs
- Include JSDoc comments for exported functions

## Project Structure

Understanding the monorepo structure:

```
allsight/
├── ingestion/      # Platform data connectors
├── normalization/  # Data normalization and AI matching
├── analysis/       # Pricing and arbitrage detection
├── execution/      # Order routing
├── api/            # REST and WebSocket APIs
├── dashboard/      # Next.js frontend
└── infra/          # Infrastructure configs
```

### Working on Specific Modules

**Ingestion**: Adding new platform adapters
- Create adapter in `ingestion/adapters/`
- Follow existing adapter patterns
- Add tests for the new adapter

**Normalization**: Improving market matching
- AI features use Claude 3.5 Haiku
- Update prompts in `normalization/matcher/`
- Test with real market data

**Analysis**: Enhancing pricing or arbitrage detection
- Update algorithms in `analysis/`
- Ensure backwards compatibility
- Add performance benchmarks

**API**: Adding new endpoints
- Follow RESTful conventions
- Add authentication checks
- Document in API docs

**Dashboard**: UI improvements
- Use Next.js best practices
- Ensure responsive design
- Follow accessibility guidelines

## Testing

```bash
# Run all tests
npm test

# Run tests for specific workspace
cd ingestion && npm test

# Run with coverage
npm test -- --coverage
```

## Commit Messages

Follow conventional commits:

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting, etc.)
- `refactor:` Code refactoring
- `test:` Adding or updating tests
- `chore:` Maintenance tasks

Examples:
```
feat(ingestion): add Manifold adapter
fix(analysis): correct probability calculation
docs(readme): update installation instructions
```

## Questions?

- Open an issue with the `question` label
- Join our Discord community (coming soon)
- Email: [contributors@allsight.io](mailto:contributors@allsight.io)

## License

By contributing to AllSight, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to AllSight! 🚀
