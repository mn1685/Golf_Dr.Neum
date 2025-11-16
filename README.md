# 🚀 AutoCode AI

[![npm version](https://badge.fury.io/js/autocode-ai.svg)](https://www.npmjs.com/package/autocode-ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen)](https://nodejs.org/)

**Transform ideas into working code in minutes, not hours.**

AutoCode AI is a revolutionary automatic coding tool that bootstraps any software project incrementally by transforming README.md instructions into fully functional software using state-of-the-art AI models including Claude 3.5 Sonnet, Gemini 2.0 Flash, GPT-4o, and more.

> **Meta Achievement:** AutoCode AI was entirely bootstrapped by itself from a single prompt, demonstrating its power to create production-ready applications.

## ✨ Why AutoCode AI?

- **⚡ Rapid Prototyping:** Go from idea to MVP in 2-3 hours
- **🤖 AI-Powered Agents:** Specialized agents handle testing, DevOps, marketing, and more
- **🌍 Multi-Language Support:** Works with 11+ programming languages
- **📚 Smart Documentation:** Auto-generates docs, tests, and best practices
- **🔄 Iterative Development:** Incremental updates keep your codebase evolving
- **🎯 Zero Configuration:** No installation needed, run with npx

## 🎯 Core Features

### Code Generation & Management
-   **Automatic Code Generation:** Transform README.md into working code
-   **Incremental Building:** Add features progressively without breaking existing code
-   **Multi-File Operations:** Creates and modifies files across your entire project
-   **Smart Refactoring:** Intelligent code analysis with DRY, KISS, and SRP adherence
-   **Dependency Management:** Automatically detects and installs missing packages

### Quality & Best Practices
-   **Code Quality Checks:** Built-in linting and formatting for all supported languages
-   **Syntax Auto-Fixing:** Detects and corrects common syntax errors
-   **Code Analysis:** Identifies improvement opportunities and technical debt
-   **Best Practices:** Enforces industry-standard coding patterns

### AI-Powered Agents
-   **Tester Agent:** Generates unit and integration tests automatically
-   **DevOps Agent:** Sets up CI/CD pipelines, Docker containers, and deployment configs
-   **Marketing Agent:** Creates marketing strategies, social media content, and campaigns
-   **Business Analyst Agent:** Performs market analysis and business requirements
-   **Product Owner Agent:** Manages product backlog and feature prioritization
-   **Project Manager Agent:** Generates sprint plans and project documentation
-   **Internationalization Agent:** Handles multi-language support setup
-   **App Store Publisher Agent:** Prepares app store listings and metadata

### Developer Experience
-   **Interactive CLI:** User-friendly command-line interface with guided prompts
-   **Chat Mode:** Conversational interface for complex queries
-   **Documentation Generation:** Auto-creates comprehensive project documentation
-   **Cross-Platform:** Works on Windows, macOS, and Linux
-   **Zero Installation:** Run directly with npx, no setup required

## 📦 Installation

No installation required! AutoCode AI runs directly using npx:

```bash
npx autocode-ai
```

For repeated use, you can optionally install globally:

```bash
npm install -g autocode-ai
autocode-ai
```

## 🚀 Quick Start

### Prerequisites
- Node.js 20.0.0 or higher
- An API key from one of the supported providers:
  - [Claude API Key](https://console.anthropic.com/settings/keys) (Anthropic)
  - [Gemini API Key](https://aistudio.google.com/app/apikey) (Google)
  - [OpenAI API Key](https://platform.openai.com/api-keys) (OpenAI)

### Getting Started

1. **Set up your API key** as an environment variable:
   ```bash
   # For Claude (recommended)
   export CLAUDE_KEY=your_api_key_here

   # For Gemini
   export GEMINI_KEY=your_api_key_here

   # For OpenAI
   export OPENAI_KEY=your_api_key_here
   ```

2. **Navigate to your project folder:**
   ```bash
   cd my-awesome-project
   ```

3. **Run AutoCode AI:**
   ```bash
   npx autocode-ai
   ```

4. **Choose from the interactive menu:**
   - 📝 Brainstorm README.md - Generate and refine project ideas
   - 🔧 Generate code - Create files based on README
   - 🔍 Detect missing dependencies - Find and install packages
   - 🚀 Run code quality checks - Analyze and improve code
   - 📚 Generate documentation - Auto-create docs
   - 🔄 Optimize and refactor - Improve existing files
   - 💬 Chat interface - Ask questions and get help

### Automated Mode

For CI/CD pipelines or automated workflows:

```bash
npx autocode-ai generate <model> <api-key>
```

Example:
```bash
npx autocode-ai generate claude $CLAUDE_KEY
```

## 🔧 How It Works

AutoCode AI uses a sophisticated multi-step process to transform your ideas into production-ready code:

1. **README Analysis:** Parses your README.md to understand project requirements, architecture, and goals
2. **Project Structure Discovery:** Scans existing files to understand current codebase state
3. **AI Processing:** Sends context to your chosen AI model (Claude, Gemini, GPT-4, etc.)
4. **Code Generation:** Creates or modifies files based on AI recommendations
5. **Quality Assurance:** Runs language-specific linters and formatters
6. **Dependency Management:** Detects and installs required packages automatically
7. **Documentation:** Generates or updates documentation based on code changes

### Supported AI Models

- **Claude 3.5 Sonnet** (Anthropic) - Best for complex code generation
- **Gemini 2.0 Flash** (Google) - Fast and efficient
- **GPT-4o** (OpenAI) - Excellent for creative solutions
- **DeepSeek** - Cost-effective option
- **Grok** - Alternative provider

## 💡 Example Use Cases

### 1. Starting a New Project
```bash
# Create project directory
mkdir my-saas-app && cd my-saas-app

# Create basic README with your idea
echo "# My SaaS App\nA customer relationship management system with authentication, payments, and email notifications." > README.md

# Run AutoCode
npx autocode-ai

# Select: 1. Brainstorm README.md
# Then: 2. Generate code
```

### 2. Adding Features to Existing Projects
```bash
# Update README.md with new feature requirements
# Then run AutoCode in your project directory
npx autocode-ai

# Select: 2. Generate code
# AutoCode will incrementally add features without breaking existing code
```

### 3. Code Quality Improvements
```bash
# Analyze and improve existing codebase
npx autocode-ai

# Select: 4. Run code quality checks
# AutoCode will identify issues and suggest improvements
```

### 4. Automated Testing
```bash
# Generate comprehensive test suites
npx autocode-ai

# Use AI agents to create unit and integration tests
# Tests are generated based on your actual code structure
```

## 🎓 Requirements & Best Practices

### Technical Requirements
-   Node.js version 20.0.0 or higher
-   Git (recommended for version control)
-   Internet connection for AI API access

### Coding Standards
-   Uses async/await and ES6+ modules
-   Prefers native fetch over axios
-   Follows language-specific best practices
-   Adheres to DRY, KISS, and SRP principles

## 🏗️ Rapid MVP Development Guide

Want to build an MVP in 2-3 hours? Follow this proven workflow:

### Using the Boilerplate Template

1. **Start with a proven foundation:**
   - Clone the [AutoCode Boilerplate](https://github.com/msveshnikov/boiler-plate)
   - MERN stack with authentication, roles, payments, chat, notifications, settings, and admin panel

2. **Customize your project:**
   ```bash
   # Replace "boiler" with your project name in all files
   find . -type f -exec sed -i 's/boiler/myapp/g' {} +
   ```

3. **Define your vision:**
   - Update README.md with your project description and goals
   - Be specific but realistic about features

4. **Brainstorm & refine:**
   ```bash
   npx autocode-ai
   # Select: 1. Brainstorm README.md
   ```

5. **Generate code incrementally:**
   - Generate 5-7 files at a time to maintain quality
   - Test after each generation cycle
   - Iterate based on results

6. **Deploy early:**
   - Set up VPS with nginx and certbot for SSL
   - Use Docker for containerization
   - Configure CI/CD pipelines

### Best Practices for Fast Development

✅ **DO:**
- Keep README.md updated - it's your source of truth
- Generate code in small batches (5-7 files)
- Test frequently during generation
- Remove unrealistic goals from README
- Commit changes regularly

❌ **DON'T:**
- Generate too many files at once
- Skip the brainstorming phase
- Ignore code quality warnings
- Forget to test generated code

## 📁 Project Architecture

AutoCode AI follows a modular architecture for maximum flexibility and maintainability:

### Core Modules

| File | Purpose |
|------|---------|
| `index.js` | Main entry point and CLI orchestrator |
| `codeGenerator.js` | AI-powered code generation engine |
| `codeAnalyzer.js` | Code quality analysis and improvement suggestions |
| `fileManager.js` | File I/O operations and project structure management |
| `userInterface.js` | Interactive CLI and user interaction handling |
| `config.js` | Configuration management for multi-language support |
| `documentationGenerator.js` | Automated documentation creation |
| `licenseManager.js` | License validation and management |

### AI Model Integrations

| File | Provider |
|------|----------|
| `model.js` | Unified model interface |
| `openai.js` | OpenAI GPT integration |
| `gemini.js` | Google Gemini integration |
| `deepseek.js` | DeepSeek integration |
| `grok.js` | Grok integration |

### Specialized AI Agents

| Agent | Functionality |
|-------|--------------|
| `TesterAgent.js` | Generates unit and integration tests |
| `DevOpsAgent.js` | Creates CI/CD pipelines and Docker configs |
| `MarketingAgent.js` | Develops marketing strategies and content |
| `BusinessAnalystAgent.js` | Performs market and business analysis |
| `ProductOwnerAgent.js` | Manages product backlog and priorities |
| `ProjectManagerAgent.js` | Creates sprint plans and documentation |
| `InternationalizationAgent.js` | Sets up i18n and multi-language support |
| `AppStorePublisherAgent.js` | Prepares app store listings |

### Templates & Assets

- `landing.html` - Landing page template generator
- `docs/` - Auto-generated documentation directory
- `server/` - Express.js backend components (optional)

## 🌐 Supported Languages

AutoCode AI supports 11+ programming languages with language-specific tooling:

| Language | Extensions | Linter | Formatter | Package Manager |
|----------|-----------|--------|-----------|-----------------|
| **JavaScript/TypeScript** | `.js`, `.ts`, `.jsx`, `.tsx` | ESLint | Prettier | npm, yarn, pnpm |
| **Python** | `.py` | Pylint, Flake8 | Black | pip, poetry |
| **Java** | `.java` | Checkstyle | Google Java Format | Maven, Gradle |
| **C#** | `.cs` | Roslyn | dotnet-format | NuGet |
| **Go** | `.go` | golint | gofmt | go modules |
| **Rust** | `.rs` | Clippy | rustfmt | Cargo |
| **Ruby** | `.rb` | RuboCop | RuboCop | gem, bundler |
| **PHP** | `.php` | PHP_CodeSniffer | PHP-CS-Fixer | Composer |
| **Swift** | `.swift` | SwiftLint | swift-format | SPM, CocoaPods |
| **Kotlin** | `.kt` | ktlint | ktlint | Gradle, Maven |
| **Dart** | `.dart` | dartanalyzer | dartfmt | pub |

Each language configuration includes automatic detection, appropriate linting rules, and formatting standards.

## ❓ FAQ

### General Questions

**Q: Is AutoCode AI free to use?**
A: AutoCode AI itself is free and open-source (MIT license). You only pay for the AI API usage from your chosen provider (Claude, Gemini, OpenAI, etc.).

**Q: Which AI model should I use?**
A: We recommend Claude 3.5 Sonnet for the best code generation quality. Gemini 2.0 Flash is great for speed, and GPT-4o offers creative solutions.

**Q: Can I use AutoCode AI on existing projects?**
A: Absolutely! AutoCode AI is designed to work incrementally with existing codebases. It analyzes your current structure before making changes.

**Q: How much does API usage cost?**
A: Costs vary by provider. Claude 3.5 Sonnet costs approximately $3 per million input tokens. A typical project generation uses 10,000-50,000 tokens ($0.03-$0.15).

### Technical Questions

**Q: Does it support TypeScript?**
A: Yes! Full TypeScript support with proper type definitions and linting.

**Q: Can it generate tests?**
A: Yes, the Tester Agent automatically generates unit and integration tests based on your code structure.

**Q: Does it work offline?**
A: No, AutoCode AI requires an internet connection to communicate with AI APIs.

**Q: Can I customize the code generation?**
A: Yes, by updating your README.md with specific requirements, architecture preferences, and coding standards.

## 🐛 Troubleshooting

### Common Issues

**Problem: "Cannot find package" error**
```bash
# Solution: Install dependencies
npm install
```

**Problem: API key not recognized**
```bash
# Make sure environment variable is set correctly
echo $CLAUDE_KEY  # Should output your key

# Try exporting again
export CLAUDE_KEY=your_key_here
```

**Problem: Generated code has syntax errors**
- Run the code quality check option
- Ensure your README.md has clear, unambiguous requirements
- Try generating fewer files at once (5-7 max)

**Problem: Changes not reflecting in project**
- Check file permissions
- Verify you're in the correct directory
- Look for error messages in the console output

**Problem: Rate limiting from AI provider**
- Wait a few minutes between large generations
- Consider using a different AI model
- Check your API usage limits

## 🤝 Contributing

We welcome contributions! AutoCode AI was built by AI, but maintained by humans like you.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests and linting (`npm run lint`)
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Development Setup

```bash
git clone https://github.com/msveshnikov/autocode.git
cd autocode
npm install
npm start
```

### Areas We Need Help

- 🌍 Additional language support
- 🧪 More test coverage
- 📚 Documentation improvements
- 🐛 Bug fixes and optimizations
- 🎨 UI/UX enhancements

## 📄 License

MIT License - feel free to use AutoCode AI in your projects!

## 🌟 Show Your Support

If AutoCode AI helped you build something awesome:
- ⭐ Star the repository
- 🐦 Share on social media
- 📝 Write about your experience
- 🤝 Contribute back to the project

## 📞 Support & Community

- **Issues:** [GitHub Issues](https://github.com/msveshnikov/autocode/issues)
- **Author:** Max Sveshnikov
- **NPM:** [autocode-ai](https://www.npmjs.com/package/autocode-ai)

---

**Built with AutoCode AI** | *From idea to production in minutes, not hours.*
