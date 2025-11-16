# AI Assistant Guide for generative-ai-docs

**Last Updated:** November 16, 2025
**Repository:** google/generative-ai-docs
**Purpose:** Official documentation for Google's Generative AI ecosystem (ai.google.dev)

---

## Quick Reference

### Repository Overview
This repository contains the official documentation, examples, and demo applications for:
- **Gemini API** (current focus)
- **Gemma Models** (Core, Code, Recurrent, Pali variants)
- **Responsible AI** (ShieldGemma, safety guidelines)
- **PaLM API** (deprecated, migration in progress)

### Critical Context
1. **IMPORTANT:** Demos are still using deprecated PaLM API - migration to Gemini is a HIGH PRIORITY
2. All code must follow Google Style Guide
3. Notebooks must pass `nbfmt` and `nblint` checks before PR
4. Contributions require signed CLA (Contributor License Agreement)
5. No breaking changes allowed without approval

---

## 1. Repository Structure

### Directory Layout
```
generative-ai-docs/
│
├── site/en/                          # Official website content
│   ├── gemini-api/                   # Gemini API docs (PRIMARY FOCUS)
│   │   ├── docs/                     # Core documentation
│   │   ├── tutorials/                # Step-by-step guides
│   │   └── *.ipynb                   # Interactive notebooks
│   ├── gemma/                        # Gemma models documentation
│   │   ├── docs/                     # Model documentation
│   │   ├── *.ipynb                   # Model tutorials
│   │   └── [variant-specific]/       # CodeGemma, PaliGemma, etc.
│   ├── responsible/                  # Safety and responsible AI
│   │   └── docs/                     # ShieldGemma, safeguards
│   └── palm_docs/                    # DEPRECATED PaLM API docs
│
├── examples/                         # Focused code examples
│   └── gemini/
│       ├── python/
│       │   ├── docs-agent/           # ★ FLAGSHIP PROJECT - RAG system
│       │   ├── langchain/            # LangChain integration examples
│       │   ├── llamaindex/           # LlamaIndex integration
│       │   ├── vectordb_with_chroma/ # Vector DB examples
│       │   └── vectordb_with_qdrant/
│       ├── node/
│       │   ├── pipet-code-agent/     # VS Code extension
│       │   └── flutter_theme_agent/  # Flutter theme generator
│       └── javascript/               # JavaScript examples
│
├── demos/palm/web/                   # ⚠️ Full demo apps (USING PALM API - NEEDS MIGRATION)
│   ├── list-it/                      # Has maintainer: @bupd
│   ├── mood-food/                    # NEEDS MAINTAINER
│   ├── quick-prompt/                 # NEEDS MAINTAINER
│   ├── talking-character/            # NEEDS MAINTAINER
│   ├── textfx/                       # NEEDS MAINTAINER (Google Creative Lab)
│   └── travel-planner/               # NEEDS MAINTAINER
│
├── templates/                        # AI Studio notebook templates
│
├── .github/
│   ├── workflows/
│   │   ├── notebooks.yml             # ★ CRITICAL CI/CD - Format & lint checks
│   │   ├── labeler.yml               # Auto-labeling
│   │   └── stale.yml                 # Stale issue management
│   ├── ISSUE_TEMPLATE/
│   └── CODEOWNERS                    # Code ownership rules
│
├── CONTRIBUTING.md                   # ★ READ BEFORE CONTRIBUTING
├── DEMO_MAINTAINERS.md               # Demo maintenance guide
├── UPDATES.md                        # Repository status report (NEW)
├── CLAUDE.md                         # This file - AI assistant guide (NEW)
└── README.md                         # Root documentation
```

### File Type Distribution
- **Jupyter Notebooks:** 61 files (`.ipynb`) - Primary documentation format for site/
- **JavaScript:** 105 files - Demo apps and Node.js examples
- **Python:** 62 files - Docs Agent, backend scripts, examples
- **TypeScript:** 28 files - VS Code extensions
- **Markdown:** 41 files - Documentation, READMEs
- **JSON:** 48 files - Configuration, package management

---

## 2. Development Workflows

### 2.1 Working with Notebooks

**Location:** Primarily in `site/en/`

**Before Editing:**
```bash
# Install TensorFlow Docs tools
pip install -U git+https://github.com/tensorflow/docs
```

**After Creating/Editing Notebooks:**
```bash
# Format notebook
python3 -m tensorflow_docs.tools.nbfmt path/to/notebook.ipynb

# Lint website notebooks (site/en/)
python3 -m tensorflow_docs.tools.nblint \
  --styles=google,tensorflow \
  --arg=repo:google/generative-ai-docs \
  --arg=branch:main \
  --arg=base_url:https://ai.google.dev/ \
  --exclude_lint=tensorflow::button_download \
  path/to/notebook.ipynb

# Lint GitHub docs notebooks (examples/, demos/)
python3 -m tensorflow_docs.tools.nblint \
  --styles=google,tensorflow \
  --arg=repo:google/generative-ai-docs \
  --arg=branch:main \
  --exclude_lint=tensorflow::button_download \
  --exclude_lint=tensorflow::button_website \
  path/to/notebook.ipynb
```

**Notebook Standards:**
- Must include proper metadata for AI Studio
- Follow Google Style Guide for code cells
- Include clear markdown explanations
- Add proper attribution and licensing
- Website notebooks must have website buttons

**CI/CD Automation:**
- `notebooks.yml` workflow runs on PR when `.ipynb` files change
- Automatically checks formatting and linting
- **Must pass before merge**

### 2.2 Working with Docs Agent

**Location:** `examples/gemini/python/docs-agent/`

**Setup:**
```bash
cd examples/gemini/python/docs-agent

# Install Poetry if not already installed
pipx install poetry
pipx ensurepath

# Install dependencies
poetry install

# Set up Poetry environment
poetry env activate

# Install shell plugin
poetry self add poetry-plugin-shell

# Enter Poetry shell
poetry shell

# (Optional) Enable autocomplete
source scripts/autocomplete.sh
```

**Key Files:**
- `config.yaml` - Main configuration (product_name, inputs, models, db_type)
- `pyproject.toml` - Poetry dependencies
- `docs_agent/` - Core Python package
- `tasks/` - YAML task definitions for `agent runtask`
- `docs/` - Comprehensive documentation

**Common Commands (within poetry shell):**
```bash
# Process markdown into chunks
agent chunk

# Populate vector database
agent populate

# Launch chatbot web UI (port 5000)
agent chatbot [--port 5050]

# CLI help
agent helpme "Your question here" [--file path/to/file]

# Run predefined tasks
agent runtask --task TaskName

# Use external tools (NEW in v0.4.2)
agent tools "Your request here"
```

**Current Version:** 0.4.2 (as of Nov 2025)

**Key Features:**
- RAG (Retrieval Augmented Generation)
- MCP (Model Context Protocol) integration
- Multi-modal support (images, audio, video)
- Task automation via YAML
- Web UI and CLI interfaces
- Vector DB support (Chroma, Qdrant, Pinecone, Google Semantic Retriever)

**Maintainers:**
- @nickvander
- @rundong08
- @Meggin
- @kyolee415

### 2.3 Working with Demo Apps

**Location:** `demos/palm/web/`

**⚠️ CRITICAL:** All demos currently use deprecated PaLM API and need migration to Gemini API

**Typical Demo Structure:**
```
demo-name/
├── src/                    # Source code
├── public/                 # Static assets
├── app.yaml               # Production App Engine config
├── staging.yaml           # Staging config
├── dev.yaml               # Development config
├── package.json           # npm dependencies
├── vite.config.js         # Vite bundler config
└── README.md              # Setup instructions
```

**Development Workflow:**
```bash
cd demos/palm/web/demo-name

# Install dependencies
npm install

# Run development server (typically localhost:5555)
npm run dev

# Build for production
npm run build

# Deploy to App Engine
gcloud app deploy app.yaml  # Production
gcloud app deploy staging.yaml  # Staging
gcloud app deploy dev.yaml  # Development
```

**Demo Status:**
| Demo | Maintainer | Status |
|------|-----------|---------|
| list-it | @bupd | Has maintainer, needs Gemini migration |
| mood-food | None | Needs maintainer AND Gemini migration |
| quick-prompt | None | Needs maintainer AND Gemini migration |
| talking-character | None | Needs maintainer AND Gemini migration |
| textfx | None | Needs maintainer AND Gemini migration (coordinate with Google Creative Lab) |
| travel-planner | None | Needs maintainer AND Gemini migration |

**If Working on Demos:**
1. Check DEMO_MAINTAINERS.md for current status
2. Coordinate with existing maintainer if one exists
3. Document migration steps as you go
4. Test thoroughly before deployment
5. Update README with new setup instructions
6. Update environment configs

### 2.4 Working with VS Code Extensions

**Locations:**
- `examples/gemini/node/pipet-code-agent/`
- `examples/gemini/node/flutter_theme_agent/`

**Setup:**
```bash
cd examples/gemini/node/[extension-name]

# Install dependencies
npm install

# Compile TypeScript
npm run compile

# Run extension (opens new VS Code window)
# Press F5 in VS Code
```

**Key Files:**
- `package.json` - Extension manifest and dependencies
- `tsconfig.json` - TypeScript configuration
- `src/extension.ts` - Main extension entry point
- `CHANGELOG.md` - Version history
- `.vscodeignore` - Files to exclude from package

**Testing:**
1. Open extension directory in VS Code
2. Press F5 to launch Extension Development Host
3. Test extension commands in new window
4. Check Debug Console for errors

---

## 3. Code Conventions & Standards

### 3.1 General Guidelines

**Google Style Guide:**
- Python: https://google.github.io/styleguide/pyguide.html
- JavaScript/TypeScript: https://google.github.io/styleguide/tsguide.html
- Markdown: Clear, concise, accessible

**Key Principles:**
- Self-review before submitting PR
- No breaking changes without approval
- Comprehensive documentation for new features
- Follow existing patterns in the codebase
- Write tests where applicable

### 3.2 Python Conventions

**Docs Agent & Examples:**
```python
# Use type hints
def process_documents(input_path: str, output_path: str) -> bool:
    """Process documents from input to output.

    Args:
        input_path: Path to input documents.
        output_path: Path to store processed output.

    Returns:
        True if processing succeeded, False otherwise.
    """
    pass

# Use pathlib for file operations
from pathlib import Path
input_path = Path("data/input")

# Use logging, not print
import logging
logger = logging.getLogger(__name__)
logger.info("Processing started")

# Follow Google docstring format
```

**Dependency Management:**
- Use Poetry for new Python projects
- Pin major versions, allow minor/patch updates
- Keep dependencies minimal
- Document why each dependency is needed

### 3.3 JavaScript/TypeScript Conventions

**Demo Apps & Extensions:**
```javascript
// Use modern ES6+ syntax
const apiKey = process.env.GOOGLE_API_KEY;

// Use async/await over promises
async function fetchData() {
    try {
        const response = await fetch(url);
        return await response.json();
    } catch (error) {
        console.error('Fetch failed:', error);
    }
}

// Use TypeScript for type safety in extensions
interface Config {
    apiKey: string;
    modelName: string;
}

// Modular structure
export { functionName };
```

**Package Management:**
- Use npm (not yarn or pnpm) for consistency
- Lock files committed to repo
- Regular dependency updates
- Security audit before releases

### 3.4 Notebook Conventions

**Jupyter Notebooks:**
```python
# First cell: Overview and setup
"""
# Notebook Title

This notebook demonstrates [key concept].

Author: [Name]
Date: [YYYY-MM-DD]
"""

# Install dependencies in code cells
!pip install -q google-generativeai

# Import statements
import google.generativeai as genai
from pathlib import Path

# Set up authentication
import os
genai.configure(api_key=os.environ['GOOGLE_API_KEY'])

# Clear outputs before committing
# Use TensorFlow Docs nbfmt to format
```

**Metadata Requirements:**
- Title and description
- Author attribution
- Date last modified
- Links to relevant documentation
- Colab/GitHub buttons (for website notebooks)

### 3.5 Documentation Conventions

**README Files:**
```markdown
# Project Name

Brief description (1-2 sentences).

## Features

- Feature 1
- Feature 2

## Prerequisites

- Requirement 1
- Requirement 2

## Setup

Step-by-step installation instructions.

## Usage

Examples of how to use.

## Contributors

@username1, @username2
```

**Inline Comments:**
- Explain WHY, not WHAT
- Document complex algorithms
- Note any workarounds or hacks
- Reference issues/PRs where relevant

---

## 4. Testing & Quality Assurance

### 4.1 Automated Testing

**Current CI/CD Coverage:**
- ✅ Notebook formatting (`nbfmt`)
- ✅ Notebook linting (`nblint`)
- ❌ Unit tests (not implemented for most projects)
- ❌ Integration tests (not implemented)
- ❌ E2E tests (not implemented)

**Running Local Tests:**
```bash
# Notebook formatting check
python3 -m tensorflow_docs.tools.nbfmt --test path/to/notebook.ipynb

# Notebook linting
python3 -m tensorflow_docs.tools.nblint \
  --styles=google,tensorflow \
  path/to/notebook.ipynb

# Python tests (if implemented)
cd examples/gemini/python/docs-agent
poetry run pytest

# JavaScript tests (if implemented)
cd demos/palm/web/demo-name
npm test
```

### 4.2 Manual Testing

**Before Submitting PR:**
1. Test locally in clean environment
2. Verify all code runs without errors
3. Check for broken links in documentation
4. Test on multiple browsers (for web demos)
5. Verify mobile responsiveness (for web demos)
6. Check console for errors/warnings
7. Test error handling and edge cases

**Demo App Testing Checklist:**
- [ ] Install dependencies successfully
- [ ] Development server starts
- [ ] All features work as expected
- [ ] API keys properly configured
- [ ] Error messages are helpful
- [ ] Build completes without errors
- [ ] Deployment succeeds
- [ ] Production app is functional

### 4.3 Code Review Process

**Before Requesting Review:**
1. Self-review all changes
2. Run all applicable tests
3. Update documentation
4. Check for sensitive data (API keys, credentials)
5. Verify commit messages are clear
6. Link to related issues

**Review Criteria:**
- Code quality and style
- Test coverage
- Documentation completeness
- Security considerations
- Performance implications
- Breaking changes (require approval)

---

## 5. Common Tasks & Patterns

### 5.1 Adding a New Gemini API Tutorial

**Location:** `site/en/gemini-api/docs/` or `site/en/gemini-api/tutorials/`

**Steps:**
1. Create Jupyter notebook with `.ipynb` extension
2. Follow notebook conventions (see section 3.4)
3. Include working code examples
4. Test thoroughly with API key
5. Format with `nbfmt`
6. Lint with `nblint`
7. Add to appropriate index/README
8. Submit PR with clear description

**Template:**
```python
# Cell 1: Title and overview
"""
# Tutorial: [Clear, descriptive title]

This tutorial shows you how to [key learning objective].

**Learning objectives:**
- Objective 1
- Objective 2

**Prerequisites:**
- Gemini API key
- Python 3.9+
"""

# Cell 2: Setup
!pip install -q google-generativeai

# Cell 3: Imports and configuration
import google.generativeai as genai
import os

genai.configure(api_key=os.environ['GOOGLE_API_KEY'])

# Remaining cells: Tutorial content with explanations
```

### 5.2 Updating Gemma Model Documentation

**Location:** `site/en/gemma/`

**Key Areas:**
- Core model documentation (`docs/`)
- Framework-specific guides (Keras, PyTorch, JAX, etc.)
- Fine-tuning tutorials
- Deployment guides

**When Updating:**
- Ensure model names are current
- Update version numbers
- Test all code examples
- Update links to Kaggle/Hugging Face
- Coordinate with framework maintainers

### 5.3 Creating a New Example

**Location:** `examples/gemini/[language]/`

**Steps:**
1. Create dedicated directory: `examples/gemini/python/my-example/`
2. Add comprehensive README.md
3. Include requirements.txt or package.json
4. Add clear setup instructions
5. Provide working code
6. Document expected output
7. Test in clean environment
8. Add to parent README

**Example Structure:**
```
my-example/
├── README.md              # Comprehensive guide
├── requirements.txt       # Python dependencies
├── main.py               # Main script
├── config_example.yaml   # Example configuration
├── .env.example          # Example environment variables
└── docs/                 # Additional documentation
```

### 5.4 Migrating from PaLM to Gemini

**⚠️ HIGH PRIORITY TASK**

**Key Differences:**
```python
# PaLM API (OLD - DEPRECATED)
import google.generativeai as palm
palm.configure(api_key=api_key)
response = palm.generate_text(prompt="Hello")

# Gemini API (NEW - CURRENT)
import google.generativeai as genai
genai.configure(api_key=api_key)
model = genai.GenerativeModel('gemini-pro')
response = model.generate_content("Hello")
```

**Migration Checklist:**
- [ ] Update imports and package dependencies
- [ ] Replace PaLM model names with Gemini models
- [ ] Update API calls to new format
- [ ] Handle new response structure
- [ ] Update error handling
- [ ] Test all functionality
- [ ] Update documentation
- [ ] Update environment variables
- [ ] Test deployment
- [ ] Update README and setup instructions

**Recommended Gemini Models:**
- `gemini-1.5-pro` - Most capable, larger context
- `gemini-1.5-flash` - Fast, cost-effective
- `gemini-pro` - General purpose
- `text-embedding-004` - Text embeddings

**Resources:**
- Gemini API Docs: https://ai.google.dev/docs/gemini_api_overview
- Migration Guide: (Create comprehensive guide as part of migration effort)

### 5.5 Adding Dependencies

**Python Projects:**
```bash
cd examples/gemini/python/project-name

# Add dependency
poetry add package-name

# Add dev dependency
poetry add --dev package-name

# Update lock file
poetry lock

# Commit both pyproject.toml and poetry.lock
```

**JavaScript/Node Projects:**
```bash
cd demos/palm/web/demo-name

# Add dependency
npm install package-name

# Add dev dependency
npm install --save-dev package-name

# Commit both package.json and package-lock.json
```

**Security Considerations:**
- Run security audit: `npm audit` or `poetry check`
- Review package for supply chain security
- Pin versions for reproducibility
- Document why dependency is needed
- Keep dependencies minimal

---

## 6. Key Files & Configurations

### 6.1 Root Configuration Files

**`.gitignore`**
Excludes from version control:
- Python: `__pycache__/`, `*.pyc`, `.ipynb_checkpoints/`
- Node: `node_modules/`, `dist/`, `.env`
- System: `.DS_Store`, `Thumbs.db`
- Virtual environments: `venv/`, `.venv/`

**`CONTRIBUTING.md`**
Key requirements:
- Must sign CLA (Contributor License Agreement)
- Follow Google's Open Source Community Guidelines
- All PRs require review
- No commits without approval

**`CODEOWNERS`**
Defines code ownership:
- `@google/generative-ai-admin` - Main owners
- Specific teams for site/, demos/, etc.
- Auto-assigns reviewers on PRs

**`DEMO_MAINTAINERS.md`**
Demo maintenance program:
- Lists all demos
- Current maintainers
- Responsibilities (testing, updates, issues/PRs, PaLM→Gemini migration)
- How to become a maintainer

### 6.2 Docs Agent Configuration

**`config.yaml`** (in `examples/gemini/python/docs-agent/`)

Key sections:
```yaml
# Product branding
product_name: "YourProduct"

# Input sources
inputs:
  - path: "/path/to/markdown/docs"
    url_prefix: "https://your-docs-site.com"

# Model configuration
models:
  - language_model: "models/gemini-1.5-pro"
  - language_model: "models/gemini-1.5-flash"

# Vector database type
db_type: "chroma"  # or "google_semantic_retriever", "qdrant", "pinecone"

# Database-specific configs
db_configs:
  - db_type: "chroma"
    collection_name: "your_collection"

# MCP (Model Context Protocol) servers (NEW in v0.4.2)
mcp_servers:
  - server_type: "stdio"
    command: "uv"
    name: "git"
    args: ["--directory", "/path/to/mcp/server", "run", "mcp-server-git"]

# Output configuration
output_path: "./output"
vector_stores_path: "./vector_stores"

# App mode
app_mode: "full"  # or "aqa", "gemini-pro", etc.
```

### 6.3 Demo App Configurations

**`app.yaml`** (App Engine production)
```yaml
runtime: python39  # Note: Consider updating to python311 or python312
service: default

handlers:
  - url: /static
    static_dir: dist/static
    secure: always

  - url: /.*
    static_files: dist/index.html
    upload: dist/index.html
    secure: always
```

**`vite.config.js`** (Frontend build)
```javascript
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    port: 5555
  },
  build: {
    outDir: 'dist'
  }
})
```

**`package.json`** (Node.js projects)
```json
{
  "name": "demo-name",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "firebase": "^10.0.0"
  },
  "devDependencies": {
    "vite": "^5.0.0"
  }
}
```

### 6.4 GitHub Actions Workflows

**`.github/workflows/notebooks.yml`**

Triggers:
- On PR when `**.ipynb` files change
- Manual workflow dispatch

Jobs:
1. **nbfmt** - Format check for notebooks
2. **nblint** - Lint check with different rules:
   - Full lint for `site/en/**/*.ipynb`
   - Reduced lint for `examples/**/*.ipynb` and `demos/**/*.ipynb`
   - Basic lint for `templates/**/*.ipynb`

Must pass before PR can be merged.

---

## 7. Environment Setup

### 7.1 Required Environment Variables

**For All Projects:**
```bash
# Google Generative AI API key (REQUIRED)
export GOOGLE_API_KEY="your-api-key-here"

# Optional: Google Cloud credentials for AQA/Semantic Retrieval
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/credentials.json"

# Optional: Hostname for Docs Agent
export HOSTNAME="localhost"
```

**Setting Up (Linux/Mac):**
```bash
# Add to ~/.bashrc or ~/.zshrc
echo 'export GOOGLE_API_KEY="your-api-key-here"' >> ~/.bashrc
source ~/.bashrc
```

**For Demo Apps:**
```bash
# Copy example environment file
cp .env.example .env

# Edit with your values
nano .env
```

### 7.2 Development Environment

**Minimum Requirements:**
- Python 3.9+ (3.12.8 recommended for Docs Agent)
- Node.js 18+ and npm
- Git 2.x+
- Text editor (VS Code recommended)

**Recommended Tools:**
```bash
# Python package managers
pip install pipx
pipx install poetry

# Google Cloud SDK (for deployments)
# Follow: https://cloud.google.com/sdk/docs/install

# TensorFlow Docs tools (for notebooks)
pip install -U git+https://github.com/tensorflow/docs
```

**VS Code Extensions (Recommended):**
- Python (Microsoft)
- Jupyter (Microsoft)
- ESLint (for JavaScript)
- Prettier (code formatting)
- GitLens (Git integration)

### 7.3 Fresh Clone Setup

**Full Repository Setup:**
```bash
# Clone repository
git clone https://github.com/google/generative-ai-docs.git
cd generative-ai-docs

# Set up Docs Agent
cd examples/gemini/python/docs-agent
poetry install
poetry shell
cd ../../../..

# Set up a demo (example: mood-food)
cd demos/palm/web/mood-food
npm install
cd ../../../..

# Set up VS Code extension (example: pipet-code-agent)
cd examples/gemini/node/pipet-code-agent
npm install
cd ../../../..
```

**Verify Setup:**
```bash
# Check Python
python3 --version  # Should be 3.9+

# Check Node
node --version  # Should be 18+
npm --version

# Check Poetry
poetry --version

# Check API key
echo $GOOGLE_API_KEY  # Should print your key

# Check TensorFlow Docs tools
python3 -m tensorflow_docs.tools.nbfmt --help
```

---

## 8. Troubleshooting

### 8.1 Common Issues

**Issue: `agent` command not found**
```bash
# Solution: Ensure you're in poetry shell
cd examples/gemini/python/docs-agent
poetry shell
agent --help
```

**Issue: Notebook fails `nblint` check**
```bash
# Solution: Format first, then lint
python3 -m tensorflow_docs.tools.nbfmt notebook.ipynb
python3 -m tensorflow_docs.tools.nblint --styles=google,tensorflow notebook.ipynb

# Check specific error messages and fix
```

**Issue: API key not working**
```bash
# Verify key is set
echo $GOOGLE_API_KEY

# Test with curl
curl -H "Content-Type: application/json" \
     -H "x-goog-api-key: $GOOGLE_API_KEY" \
     https://generativelanguage.googleapis.com/v1beta/models

# If invalid, get new key from https://makersuite.google.com/app/apikey
```

**Issue: Demo app won't start**
```bash
# Check for port conflicts
lsof -i :5555  # Or whatever port the app uses

# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Check for missing environment variables
cat .env.example  # Compare with your .env
```

**Issue: Poetry dependencies conflict**
```bash
# Clear cache and reinstall
poetry cache clear --all pypi
rm -rf poetry.lock
poetry install
```

**Issue: GitHub Actions failing on PR**
```bash
# Run the same checks locally
git fetch origin main:main
readarray -t changed_notebooks < <(git diff --name-only main | grep '\.ipynb$')
python3 -m tensorflow_docs.tools.nbfmt --test "${changed_notebooks[@]}"
python3 -m tensorflow_docs.tools.nblint --styles=google,tensorflow "${changed_notebooks[@]}"
```

### 8.2 Getting Help

**Resources:**
1. Check existing documentation:
   - README files in each directory
   - docs/ subdirectories
   - Inline code comments

2. Search existing issues:
   - https://github.com/google/generative-ai-docs/issues
   - Filter by labels

3. Check official docs:
   - Gemini API: https://ai.google.dev/docs
   - Docs Agent: `examples/gemini/python/docs-agent/docs/`

4. File new issue:
   - Use appropriate template
   - Provide reproduction steps
   - Include error messages
   - Tag relevant maintainers

**Maintainer Contacts:**
- Docs Agent: @nickvander, @rundong08, @Meggin, @kyolee415
- Pipet Code Agent: @joefernandez, @shilpakancharla, @markmcd
- list-it Demo: @bupd
- General: @google/generative-ai-admin

---

## 9. Security & Best Practices

### 9.1 Security Considerations

**API Keys & Credentials:**
- ❌ NEVER commit API keys to repository
- ❌ NEVER hardcode credentials in source files
- ✅ Use environment variables
- ✅ Use `.env` files (add to .gitignore)
- ✅ Use Google Cloud Secret Manager for production

**Example .env Pattern:**
```bash
# .env (NEVER COMMIT)
GOOGLE_API_KEY=AIza...
FIREBASE_API_KEY=...

# .env.example (SAFE TO COMMIT)
GOOGLE_API_KEY=your-api-key-here
FIREBASE_API_KEY=your-firebase-key
```

**Checking for Secrets:**
```bash
# Before committing, search for potential secrets
git diff --cached | grep -i "api.*key"
git diff --cached | grep -i "secret"

# Use tools like git-secrets
# https://github.com/awslabs/git-secrets
```

**Dependency Security:**
```bash
# Python
poetry check
pip-audit  # Install with: pip install pip-audit

# Node.js
npm audit
npm audit fix  # Apply fixes automatically

# Review advisories before updating
```

### 9.2 Best Practices

**Code Quality:**
- Write self-documenting code
- Add comments for complex logic
- Use type hints (Python) / types (TypeScript)
- Handle errors gracefully
- Log important events
- Validate user input

**Performance:**
- Cache API responses when appropriate
- Use batch requests where possible
- Implement rate limiting
- Monitor API quota usage
- Optimize vector database queries

**Accessibility:**
- Use semantic HTML
- Add alt text to images
- Ensure keyboard navigation
- Test with screen readers
- Follow WCAG 2.1 guidelines

**Documentation:**
- Update README when adding features
- Document breaking changes
- Add inline comments for complex code
- Include examples in documentation
- Keep CHANGELOG up to date

**Git Workflow:**
- Write clear commit messages
- One logical change per commit
- Reference issues in commits
- Keep commits focused
- Squash fixup commits before merge

---

## 10. AI Assistant Guidelines

### 10.1 When Working on This Repository

**DO:**
- ✅ Read relevant README files before making changes
- ✅ Follow existing code patterns and conventions
- ✅ Run formatting and linting before suggesting changes
- ✅ Test code examples to ensure they work
- ✅ Update documentation when changing functionality
- ✅ Check for similar existing examples before creating new ones
- ✅ Respect the PaLM → Gemini migration priority
- ✅ Suggest improvements to this CLAUDE.md file

**DON'T:**
- ❌ Make breaking changes without explicit approval
- ❌ Commit without running formatters/linters
- ❌ Ignore existing conventions
- ❌ Add unnecessary dependencies
- ❌ Create duplicate examples
- ❌ Modify files without understanding their purpose
- ❌ Generate fake API keys or credentials
- ❌ Assume all demos work (many need PaLM→Gemini migration)

### 10.2 Helpful Commands Reference

**Quick Checks:**
```bash
# Check what branch you're on
git branch --show-current

# See modified files
git status

# See recent commits
git log --oneline -10

# Find files by name
find . -name "*docs-agent*" -type f

# Search for text in files
grep -r "PaLM API" --include="*.py" --include="*.js"

# Count notebooks
find . -name "*.ipynb" | wc -l
```

**File Navigation:**
```bash
# Jump to common locations
cd site/en/gemini-api/docs/          # Gemini API docs
cd examples/gemini/python/docs-agent/ # Docs Agent
cd demos/palm/web/                    # Demo apps
cd .github/workflows/                 # CI/CD configs
```

**Quick Testing:**
```bash
# Format all changed notebooks
git diff --name-only main | grep '\.ipynb$' | xargs python3 -m tensorflow_docs.tools.nbfmt

# Check Python syntax
python3 -m py_compile file.py

# Check JavaScript syntax
node --check file.js
```

### 10.3 Understanding User Intent

**When User Says:** → **They Likely Want:**
- "Add Gemini tutorial" → New notebook in `site/en/gemini-api/tutorials/`
- "Fix the docs agent" → Changes in `examples/gemini/python/docs-agent/`
- "Update demo" → Changes in `demos/palm/web/[demo-name]/`
- "Migrate from PaLM" → Replace PaLM API calls with Gemini equivalents
- "Add example" → New directory in `examples/gemini/[language]/`
- "Fix notebook lint" → Format with `nbfmt`, fix `nblint` errors

**Priority Assessment:**
- 🔴 **HIGH:** PaLM → Gemini migration, security issues, broken CI/CD
- 🟡 **MEDIUM:** New features, documentation updates, dependency updates
- 🟢 **LOW:** Typos, formatting, minor refactoring

### 10.4 Contextual Awareness

**Repository State (as of Nov 2025):**
- ⚠️ All demos use deprecated PaLM API (migration urgent)
- ⚠️ 5/6 demos lack maintainers
- ✅ Docs Agent v0.4.2 is current and actively maintained
- ✅ CI/CD works well for notebooks
- ✅ Documentation is comprehensive and well-organized
- ❌ Limited test coverage (no unit/integration tests for most projects)
- ❌ Some dependencies are outdated

**When Suggesting Changes:**
- Consider the PaLM deprecation context
- Align with Gemini API best practices
- Maintain consistency with existing examples
- Think about maintainability
- Consider impact on existing users

---

## 11. Quick Start Checklists

### 11.1 Contributing a New Notebook

```markdown
□ Create .ipynb file in appropriate site/en/ subdirectory
□ Add title, description, and metadata
□ Write clear learning objectives
□ Include setup/installation instructions
□ Add working code examples with explanations
□ Test with valid API key
□ Format: python3 -m tensorflow_docs.tools.nbfmt notebook.ipynb
□ Lint: python3 -m tensorflow_docs.tools.nblint notebook.ipynb
□ Add to relevant index/README
□ Create PR with clear description
□ Link to related issues/docs
```

### 11.2 Updating Docs Agent

```markdown
□ Read examples/gemini/python/docs-agent/README.md
□ Set up Poetry environment: poetry install && poetry shell
□ Make changes to docs_agent/ source code
□ Update config.yaml if needed
□ Update docs/ if adding features
□ Test locally: run agent commands
□ Update version in pyproject.toml if needed
□ Update CHANGELOG if it exists (check CHANGELOG in directory)
□ Create PR
□ Tag maintainers: @nickvander @rundong08 @Meggin @kyolee415
```

### 11.3 Migrating a Demo from PaLM to Gemini

```markdown
□ Read demo's README.md to understand functionality
□ Check DEMO_MAINTAINERS.md for assigned maintainer
□ Document current PaLM API usage patterns
□ Update package.json: replace PaLM SDK with Gemini SDK
□ Update import statements in source files
□ Replace palm.generate_text() with genai.GenerativeModel().generate_content()
□ Update response handling (different structure)
□ Update error handling
□ Test all features thoroughly
□ Update environment variable names/documentation
□ Update README.md with new setup instructions
□ Update app.yaml, staging.yaml, dev.yaml if needed
□ Test deployment to staging
□ Create comprehensive PR with before/after examples
□ Document migration process for others
```

### 11.4 Setting Up Development Environment

```markdown
□ Install Python 3.9+ (3.12.8 recommended)
□ Install Node.js 18+ and npm
□ Install pipx: pip install pipx
□ Install Poetry: pipx install poetry
□ Install TensorFlow Docs: pip install -U git+https://github.com/tensorflow/docs
□ Install Google Cloud SDK (if deploying)
□ Clone repository: git clone https://github.com/google/generative-ai-docs.git
□ Set GOOGLE_API_KEY environment variable
□ Set up Docs Agent: cd examples/gemini/python/docs-agent && poetry install && poetry shell
□ Test setup: agent --help
□ Install VS Code extensions (Python, Jupyter, ESLint)
□ Configure git: git config user.name / user.email
□ Sign CLA: https://cla.developers.google.com/
```

---

## 12. Additional Resources

### 12.1 Official Documentation

**Google Generative AI:**
- Main Site: https://ai.google.dev/
- Gemini API: https://ai.google.dev/docs/gemini_api_overview
- Semantic Retrieval: https://ai.google.dev/docs/semantic_retriever
- OAuth Quickstart: https://ai.google.dev/docs/oauth_quickstart
- API Key Setup: https://makersuite.google.com/app/apikey

**Gemma Models:**
- Keras: https://ai.google.dev/gemma/docs/get_started
- PyTorch: https://ai.google.dev/gemma/docs/pytorch_gemma
- JAX: https://ai.google.dev/gemma/docs/jax_gemma

### 12.2 External Tools & Frameworks

**Python:**
- Poetry: https://python-poetry.org/docs/
- LangChain: https://python.langchain.com/docs/get_started/introduction
- LlamaIndex: https://docs.llamaindex.ai/en/stable/

**Vector Databases:**
- Chroma: https://docs.trychroma.com/
- Qdrant: https://qdrant.tech/documentation/
- Pinecone: https://docs.pinecone.io/

**Frontend:**
- Vite: https://vitejs.dev/
- Firebase: https://firebase.google.com/docs

**Development Tools:**
- TensorFlow Docs: https://github.com/tensorflow/docs
- VS Code Extension API: https://code.visualstudio.com/api

### 12.3 Related Repositories

- TensorFlow Docs: https://github.com/tensorflow/docs
- Flutter Website: https://github.com/flutter/website
- Model Context Protocol: https://github.com/modelcontextprotocol/specification

### 12.4 Style Guides

- Python: https://google.github.io/styleguide/pyguide.html
- JavaScript/TypeScript: https://google.github.io/styleguide/tsguide.html
- Google Open Source: https://opensource.google/conduct/

---

## 13. Changelog

### CLAUDE.md Version History

**v1.0.0 - November 16, 2025**
- Initial creation
- Comprehensive documentation of repository structure
- Development workflows for all major components
- Code conventions and standards
- Testing guidelines
- Common tasks and patterns
- Security best practices
- AI assistant guidelines
- Quick start checklists

**Future Updates:**
- This file should be updated when:
  - Major structural changes to repository
  - New development workflows introduced
  - Significant policy changes
  - New tools or frameworks adopted
  - Migration milestones reached (especially PaLM → Gemini completion)

---

## 14. Contributing to This Guide

This CLAUDE.md file is a living document. If you find errors, omissions, or have suggestions for improvement:

1. **File an issue:** https://github.com/google/generative-ai-docs/issues
   - Label: "documentation"
   - Title: "CLAUDE.md: [your suggestion]"

2. **Submit a PR:**
   - Make changes to CLAUDE.md
   - Explain rationale in PR description
   - Tag relevant maintainers

3. **What to contribute:**
   - Corrections to outdated information
   - Additional troubleshooting tips
   - New common tasks/patterns
   - Improved explanations
   - Additional examples
   - Missing workflows or conventions

---

**Last Updated:** November 16, 2025
**Maintainer:** Repository contributors
**License:** Apache 2.0 (same as repository)

For questions or clarifications, file an issue on the repository or contact the maintainer team listed in CODEOWNERS.
