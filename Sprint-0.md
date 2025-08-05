Table of Contents
=
- [1. Project Overview](#1-project-overview)
   - [1.1 Description of the problem and its software solution](#11-description-of-the-problem-and-its-software-solution)
      - [1.1.1 Problem](#111-problem)
      - [1.1.2 Solution](#112-solution)
   - [1.2 Work Team](#12-work-team)
   - [1.3 Target Audience and Context](#13-target-audience-and-context)
   - [1.4 Process of Interaction](#14-process-of-interaction)
   - [1.5 Glossary](#15-glossary)

- [2. Needs Assessment](#2-needs-assessment)
   - [2.1 Functional requirements](#21-functional-requirements)
      - [2.1.1 Requirements](#211-requirements)
      - [2.1.2 Work Evidence](#212-work-evidence)
   - [2.2 Background Check](#22-background-check)

- [3. User Story Mapping and Product Backlog](#3-user-story-mapping-and-product-backlog)
   - [3.1 Story Mapping](#31-story-mapping)
   - [3.2 Backlog](#32-backlog)
   - [3.3 Sprint 1 planning](#33-sprint-1-planning)

- [4. Arquitectural Design](#4-arquitectural-design)
   - [4.1 Scope](#41-scope)
   - [4.2 System Dimensions and Nonfunctional Requirements](#42-system-dimensions-and-nonfunctional-requirements)
   - [4.3 Domain Model](#43-domain-model)
   - [4.4 Description of the Components](#44-description-of-the-components)
   - [4.5 Components Diagram](#45-components-diagram)

- [5. Interfaces Design](#5-interfaces-design)
   - [5.1 Prototype](#51-prototype)
   - [5.2 Prototype Testing](#52-prototype-testing)

- [6. Presentation](#6-presentation)

# 1. Project Overview
## 1.1. Description of the problem and its software solution
### 1.1.1. Problem
One of the main challenges in conducting market analysis is the significant amount of time it takes due to the overwhelming volume of data and its decentralization. Information is often scattered across multiple sources, such as news outlets, social media, financial reports, and market databases, which makes it difficult to gather and process efficiently. As a result, analysts spend more time collecting and organizing data than generating insights, delaying strategic decision-making and reducing overall agility in responding to market changes.

### 1.1.2. Solution
Our solution is an application that streamlines market analysis through the use of AI-powered prompt templates. Users can select and customize these templates to fit their specific needs, allowing the system to automatically gather, process, and analyze relevant market data within the platform. By centralizing and simplifying this process, the application drastically reduces the time and effort required for research. The results are presented in a clear and dynamic dashboard, giving users fast, actionable insights without the need to manually search through decentralized sources.

## 1.2. Work Team
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Roles</th>
            <th>Email</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Juan José Botero García</td>
            <td>Developer - Product Designer - Tester</td>
            <td>jjboterog@eafit.edu.co - juanjosebg2@gmail.com</td>
        </tr>
        <tr>
            <td>Samuel Villa Valencia</td>
            <td>Developer - Analyst/Scrum Master</td>
            <td>svillav4@eafit.edu.co - svillavalencia17@gmail.com</td>
        </tr>
        <tr>
            <td>Darieth Farid Sánchez Velásquez</td>
            <td>Developer - UX</td>
            <td>dfsanchezv@eafit.edu.co - darieth.s.v@gmail.com</td>
        </tr>
        <tr>
            <td>Valentina Benitez Zapata</td>
            <td>Developer - Arquitect</td>
            <td>vbenitezz@eafit.edu.co</td>
        </tr>
    </tbody>
</table>

## 1.3. Target Audience and Context

## 1.4. Process of Interaction

## 1.5. Glossary
<table>
    <tr>
        <th>TERM</th>
        <th>DEFINITION</th>
    </tr>
    <tr>
        <td>API</td>
        <td>Application Programming Interface: Protocol with a set of rules, used to communicate applications among each other.</td>
    </tr>
    <tr>
        <td>Prompt Template</td>
        <td>Pre-designed prompt structure that guides the user in providing only the key information needed for the AI to perform a specific market analysis</td>
    </tr>
    <tr>
        <td>LLM</td>
        <td>Large Language Model: Area of the artificial intelligence trained to understand and generate human language.</td>
    </tr>
    <tr>
        <td>Market analysis</td>
        <td>The process of studying a specific market within an industry to understand its dynamics, including customer needs, market trends, size, growth potential, competition, and other key factors.</td>
    </tr>
    <tr>
        <td>Objective</td>
        <td>Specific and measurable goal that an user aims to achieve.</td>
    </tr>
    <tr>
        <td>Prompt</td>
        <td>The request sent to the LLM composed by specific information provided by the user.</td>
    </tr>
    <tr>
        <td>Dashboards</td>
        <td>Visual interfaces that display key data and metrics in a clear, organized, and interactive format. In the context of market analysis, dashboards present the results of research and AI-driven insights.</td>
    </tr>
    <tr>
        <td>Commercial area</td>
        <td>Responsible for managing all activities related to the sale of products or services, developing market strategies, and maintaining customer relationships.</td>
    </tr>
</table>

# 2. Needs Assessment
## 2.1 Functional requirements

### 2.1.1 Requirements
| UID  | Requirement Description                                                                                                                                            |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FR01 | If the user wants to access the catalog of prompts the system must display at least 5 predefined prompts that are fully customizable and easy to navigate. |
| FR02 | If the user wants to configure a prompt the system must allow the user to edit parameters such as geography, customer type, sector,  among others, so that the analysis fits the needs of their business. |
| FR03 | If the user selects and configures a prompt the system must allow the AI agent to generate a structured and precise analysis that is clear and understandable. |
| FR04 | If the user wants to complement analyses the system could allow the AI to gather external information via web scraping from reliable sources to integrate it in the dashboard. |
| FR05 | If the user wants to see the results, the system must display a visual dashboard that includes graphs, tables, balance sheets, and projections after processing the analysis to facilitate interpretation. |
| FR06 | If the user wants to preview an instruction before executing it, the system could display a dynamically updated preview with a clear button to confirm and send it to the AI agent. |
| FR07 | |
| FR08 | |
| FR09 | |
| FR10 | |
| FR11 | |
| FR12 | |
| FR13 | |
| FR14 | |
| FR15 | |

### 2.1.2 Work Evidence
- Meeting with the stakeholder to define the overall scope and objectives of the project, with the permission of everyone present at the meeting, we shared the video as evidence. [Meeting Here](https://eafit-my.sharepoint.com/:v:/g/personal/svillav4_eafit_edu_co/EYuWEFumlwRClnNdrnIQTNgB--e2s4IF3aZ-gQhZANu1pg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=F5kd7g)
- The requirements were obtained collectively based on discussions with stakeholders, as evidenced by the several meetings held for this process [here]().

## 2.2 Background Check 

# 3. User Story Mapping and Product Backlog
## 3.1 Story Mapping

## 3.2 Backlog

## 3.3 Sprint 1 planning

# 4. Architectural Design

## 4.1. Scope

## 4.2. System Dimensions and Nonfunctional Requirements

## 4.3. Domain Model

## 4.4. Description of the Components

## 4.5. Components Diagram

# 5. Interfaces Design

## 5.1. Prototype

## 5.2. Prototype testing

# 6. Presentation