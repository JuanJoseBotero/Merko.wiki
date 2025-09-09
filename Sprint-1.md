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
- [2. Test Cases (TC)]()
- [3. Software quality](#3-software-quality)
  - [3.1 Naming conventions](#31-naming-conventions)
  - [3.2 Static code analysis](#32-static-code-analysis)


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

# 2. Test Cases (TC)

## Test Case 1: Basic navigation (US01: Prompts Catalog).
* **Given:** The user is on the Home page.
* **When:** The user clicks the Catalog button.
* **Then:** The system displays the available categories with their respective description.
* **When:** The user clicks the View Prompts button.
* **Then:** The system displays the prompts associated with that category.
### Evidence:
#### File location:
* Merko/Backend/catalog/tests/test_categories.py
* Merko/Backend/catalog/tests/test_prompts.py
#### Execution:
<img width="590" height="120" alt="test_categories" src="https://github.com/user-attachments/assets/de78ccf6-34c2-4559-8d11-b6809708f2be" />    
<img width="590" height="120" alt="test_prompts" src="https://github.com/user-attachments/assets/e58d749f-85e0-4719-93b1-c5fc75a13cca" />

### Bug:
* **Title:** Migration conflict when running tests with pytest-django.
* **Description:** When running tests with pytest, an error occurs during the test database setup phase. The traceback indicates a migration conflict in the catalog app.
* **Solution:** python manage.py makemigrations --merge
<img width="589" height="26" alt="bug" src="https://github.com/user-attachments/assets/6932fd0c-faa2-4030-8658-7007903c69bf" />


## Test Case 2: Selection and editing of a prompt (US02: Message Parameterization).
* **Given:** The user sees the list of prompts in a category.
* **When:** The user selects a prompt.
* **Then:** The system loads the prompt with its editable fields in text boxes.
* **When:** The user modifies at least one field.
* **Then:** The system reflects the changes in the state (React) without errors.

## Test Case 3: Successful request to the OpenAI API (US03: Analysis with AI).
* **Given:** The user edits a prompt.
* **When:** The user clicks Send.
* **Then:** The frontend sends the edited prompt to the backend (DRF).
* **And:** The backend sends it to the OpenAI API.
* **And:** The system receives a valid JSON response.
* **Then:** The frontend displays the structured JSON correctly.
### Evidence:
#### File location:
* Merko/Backend/analysis/tests/test_openai.py::test_send_prompt_success
#### Execution:
<img width="589" height="130" alt="test_openai_test_send_prompt_success" src="https://github.com/user-attachments/assets/fa3eba0f-a527-473f-aee7-ce098f9c3e0f" />

## Test Case 4: API error handling (US03: Analysis with AI).
* **Given:** The user edits a prompt.
* **When:** The user clicks Send.
* **And:** The OpenAI API responds with an error (e.g., token limit, invalid API key, timeout).
* **Then:** The backend returns a controlled error to the frontend.
### Evidence:
#### File location:
* Merko/Backend/analysis/tests/test_openai.py::test_send_empty_prompt
#### Execution:
<img width="589" height="130" alt="test_openai_test_send_empty_prompt" src="https://github.com/user-attachments/assets/04c3ef7f-87b8-4644-8976-4507c0bb702e" />


# 3. Software quality

## 3.1. Naming conventions

## 3.2. Static code analysis
