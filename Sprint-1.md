Table of Contents
=
- [1. Business Plan](#1-business-plan)
  - [1.1 Executive Abstract](#11-executive-abstract)
    - [1.1.1 Business Description](#111-business-description)
    - [1.1.2 Founders / Management team](#112-founders--management-team)
    - [1.1.3 Product / Services](#113-product--services)
    - [1.1.4 Target Market](#114-target-market)
    - [1.1.5 Competitors](#115-competitors)
    - [1.1.6 Short and Large Term Objectives](#116-short-and-large-term-objectives)
  - [1.2 a](#12-a)
- [2. ]()
- [3. Software quality](#3-software-quality)
  - [3.1 Naming conventions](#31-naming-conventions)
  - [3.2 Static code analysis](#32-static-code-analysis)
  - [3.3 Branching Strategy in Merko](#33-branching-strategy-in-merko)

# 1. Business Plan
## 1.1 Executive Abstract

### 1.1.1. Business Description
Our project consists of an AI-powered web platform that allows companies, consultants, and freelancers to perform market analysis quickly, easily, and visually. The value proposition focuses on automating market research using predefined prompt templates, where the user enters partial information and the system generates a structured analysis accompanied by interactive graphics. The problem we solve is the lack of accessibility and speed in market analysis: currently, these tasks require advanced knowledge or expensive and complex tools.

### 1.1.2. Founders / Management team
The team, consisting of four developers, has experience in different areas:
- Developing modern web applications using advanced technologies such as React.
- Integrating and using artificial intelligence APIs (e.g., OpenAI).
- Web scraping techniques for obtaining and processing market data.
- Managing technology projects focused on innovative digital solutions.

The skills are complementary, combining technical expertise, user experience design, and strategic market orientation.

### 1.1.3. Product / Services

The main service is the AI-powered market analysis platform, which includes:

- Predefined analysis templates: Import Analysis, Demand Analysis, Growth Opportunities, Customer Analysis, Competitive Analysis, Financial Analysis.
- Visualization of results using bar, pie, and line charts integrated into an intuitive interface with Material UI and others libraries.
- Flexible customization for different industries and company sizes.

The innovation lies in its simplicity and speed of use, users do not need technical knowledge to obtain useful insights, which sets it apart from traditional Business Intelligence tools.

### 1.1.4. Target Market

The target market is mainly composed of:

- Entrepreneurs and startups that need to validate business ideas quickly and economically.
- Small and medium-sized enterprises (SMEs) that require accessible information to make strategic decisions without relying on external consultants.
- Marketing and consulting agencies looking for an agile tool to complement their services.
- Big companies and corporations that can use the platform as an internal support tool, allowing their teams to obtain quick, visual analyses before conducting more in-depth research or large-scale projects.

**Strengths:** accessibility, ease of use, low cost compared to traditional tools.

**Weaknesses:** compared to large-scale solutions (e.g., SEMrush, Power BI), the initial scope is more limited, although it offers greater agility and customization.

### 1.1.5. Competitors

The main competitors are:

- Market analysis tools (SEMrush, Statista, Nielsen).
- BI platforms and dashboards (Power BI, Tableau).
- Traditional market consulting firms.

Differentiation is achieved through:

- AI with specific templates that simplify the process.
- Affordable cost.
- Immediate and visual results without a technical learning curve.

### 1.1.6. Short and Large Term Objectives

Short term (6-12 months):
- Launch a minimum viable version with 5–6 types of analysis.
- Attract first beta customers (SMEs and freelancers).
- Adjust the platform based on user feedback.

Long term (2-5 years):
- Expand the range of analyses with predictive models.
- Scale the platform regionally and internationally.
- Position ourself as a leader in agile market analysis with AI.

# 3. Software quality

## 3.1. Naming conventions

For **Django (Backend)**, the official PEP8 style guide was used. To ensure consistency, we integrated:

- **flake8**: static-level tool that detects style errors and possible bugs.  
- **black**: a strict code formatter that applies automatic corrections, focusing on aesthetics and consistency rather than error detection.

**References:**
- [PEP8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)  
- [Django Coding Style](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/)  
- [Black – Python code formatter](https://pypi.org/project/black/)

---

For **Frontend (React + TypeScript)**, the tools used were:

- **ESLint**: static-level tool that enforces coding standards and best practices.  
- **Prettier**: opinionated code formatter, ensuring consistent style across the codebase.  

These are standard tools widely adopted in the TypeScript + React ecosystem, which justifies their selection.

**References:**
- [Prettier Documentation](https://prettier.io/docs/)  
- [TypeScript ESLint – Getting Started](https://typescript-eslint.io/getting-started/)

---

## 3.2. Static code analysis

### Static analysis tools:

- **flake8** was chosen for its ability to detect style issues and potential bugs.  
- **ESLint** to ensure code quality and style.  

### Formatter tools:

- **black** was chosen for its strict automatic formatting, which saves time during code reviews.  
- **prettier** to ensure code quality and style.  

| Tool        | Type        | Detects Errors                           | Applies Automatic Fixes                  | Level    |
| ----------- | ----------- | ---------------------------------------- | ---------------------------------------- | -------- |
| **flake8**  | Linter      | Yes (variables, imports, syntax, style)  | No (only warns)                          | Static   |
| **black**   | Formatter   | No (does not analyze logic)              | Yes (rewrites code to Black style)       | Aesthetic|
| **ESLint**  | Linter      | Yes (syntax, unused vars, best practices)| No (warns, but can be combined w/ fixes) | Static   |
| **Prettier**| Formatter   | No (does not check logic or syntax)      | Yes (rewrites code to consistent style)  | Aesthetic|


Additionally, **pre-commit** hooks were set up so that every commit is automatically checked and formatted, guaranteeing that the project always follows established standards.
**References:**
- [pre-commit Documentation](https://pre-commit.com/)

To use these tools follow the steps:
1. Install dependencies

```bash
pip install -r requirements.txt
``` 

2. Configure .flake8 file
```bash
[flake8]
max-line-length = 88
extend-ignore = E203, W503
```

3. Configure .pre-commit-config.yaml file
```bash
repos:
  - repo: https://github.com/psf/black
    rev: 25.1.0
    hooks:
      - id: black
        language_version: python3

  - repo: https://github.com/pycqa/flake8
    rev: 7.1.0
    hooks:
      - id: flake8
```

4. Install and enable pre-commit
```bash
pip install pre-commit
pre-commit install
```

5. Install dependencies (Front)
```bash
npm install
```

6. Configure eslint.config.js file
```bash
import js from "@eslint/js";
import globals from "globals";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";
import tseslint from "typescript-eslint";
import prettier from "eslint-plugin-prettier";
import configPrettier from "eslint-config-prettier";
import { globalIgnores } from "eslint/config";

export default tseslint.config([
  globalIgnores(["dist"]),
  {
    files: ["**/*.{ts,tsx}"],
    extends: [
      js.configs.recommended,
      tseslint.configs.recommended,
      reactHooks.configs["recommended-latest"],
      reactRefresh.configs.vite,
      configPrettier,
    ],
    plugins: {
      prettier,
    },
    rules: {
      "prettier/prettier": "warn",
    },
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
    },
  },
]);

```

7. Test every tool
```bash
flake8 .
black .
npx eslint .
npx prettier --check .
npx prettier --write .
```

## 3.3. Branching Strategy in Merko

Instead of using heavy strategies like **GitFlow**, the team adopted a lightweight and agile approach.  
Each new feature, fix, or task is developed in a **short-lived branch**, with a prefix indicating the type of work.

**Main prefixes:**

- `feat/` → new functionalities  
  _Example: `feat/message_parameterization`_

- `refactor/` → restructuring or improving existing code without changing behavior  
  _Example: `refactor/api_calls`_

- `style/` → formatting changes, variable renaming, indentation, or CSS tweaks that do not affect logic  
  _Example: `style/navbar_css`_

- `chore/` → maintenance tasks (dependencies, configs, CI/CD, scripts)  
  _Example: `chore/software_quality_tools`_

This approach keeps the workflow simple, avoids large and complex branches, and facilitates faster integration into the main codebase.

---