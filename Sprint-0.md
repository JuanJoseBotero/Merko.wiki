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
      - [2.1.2 Documentation](#212-documentation)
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
   - [4.6 Architecture type](#46-architecture-type)
   - [4.7 Architecture Diagram](#47-architecture-diagram)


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

### 1. Usuario Cliente / Analista de Mercado
**Perfil:** Profesionales, emprendedores o empresas que necesitan entender el mercado, tendencias y competencia.

**Objetivo:** Obtener información precisa y procesada para tomar decisiones estratégicas.

**Interacción:**

- Selección y personalización de plantillas de prompts.

- Visualización de resultados en dashboards.

### 2. Administrador del Sistema
**Perfil:** Encargado técnico o de soporte de la plataforma.

**Objetivo:** Gestionar usuarios, plantillas, permisos y rendimiento del sistema.

**Interacción:**

- Alta, baja y modificación de cuentas.

- Configuración de integraciones y fuentes de datos.

- Monitoreo del funcionamiento.

### 3. Desarrollador / Equipo Técnico
**Perfil:** Equipo de desarrollo de la plataforma.

**Objetivo:** Mejorar, actualizar y mantener la aplicación.

**Interacción:**

- Implementación de nuevas funciones.

- Optimización de integraciones con APIs externas.

- Mantenimiento de servidores y seguridad.

### Sistemas de Software que Interactuarán
- **Front-end Web:** React (interfaz gráfica para el usuario).

- **Back-end:** Django y Django REST framework (procesamiento de solicitudes, manejo de lógica y APIs).

- **Base de Datos:** MySQL (almacenamiento de datos de usuario y configuraciones).

- **APIs de IA:** OpenAI API u otro proveedor LLM para análisis de mercado.


### Hardware que Interactuará
- **Servidor en la Nube AWS:** Aloja backend, base de datos y procesamiento.

- **Computador del Usuario:** Dispositivo de escritorio o portátil con navegador web.

- **Dispositivos Móviles:** versión responsive del sitio.

- **Servidores de APIs Externas:** Proveen datos de mercado en tiempo real.

## 1.4. Process of Interaction
<img width="1121" height="520" alt="DiagramasP2-Diagrama de Flujo drawio" src="https://github.com/user-attachments/assets/40c4033a-2ed1-4f10-8ccf-04d249abdfd5" />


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
| FR04 | If the user wants to complement analyses the system should allow the AI to gather external information via web scraping from reliable sources to integrate it in the dashboard. |
| FR05 | If the user wants to see the results, the system must display a visual dashboard that includes graphs, tables, balance sheets, and projections after processing the analysis to facilitate interpretation. |
| FR06 | If the user wants to preview an instruction before executing it, the system could display a dynamically updated preview with a clear button to confirm and send it to the AI agent. |
| FR07 | If the user wants an import and supply chain analysis the AI must evaluate imports, distributors, product categories, and volumes to display results on the dashboard. |
| FR08 | If the user wants a demand analysis the AI must forecast demand dynamics, identify risks and growth levers to show projections on the dashboard. |
| FR09 | If the user wants a growth opportunity analysis the AI must identify, prioritize, and rank opportunities to display insights visually on the dashboard. |
| FR10 | If the user wants a customer analysis the AI must perform segmentation, churn modeling, and provide value propositions with results displayed on the dashboard. |
| FR11 | If the user wants a competitive analysis the AI must gather competitor insights, financial overviews, and market opportunities to show them in the dashboard. |
| FR12 | If the user wants a financial analysis the AI must process financial data, predict risks and trends, and present the results in the dashboard with comparative visual formats. |
| FR13 | If the user wants to log in the system could provide account creation and login forms, validate credentials, maintain sessions, and allow logout from the home page. |
| FR14 | If the user wants to save analyses the system could allow saving them in the dashboard after login, display them in a list, and provide the option to delete them. |

### 2.1.2 Documentation
- **Initial Requirements Definition:** One of the main sessions to define the overall scope and functionalities of the project took place during a meeting with the stakeholder on **July 31st**. With the permission of all attendees, the video of this meeting was recorded and shared as evidence. [Meeting Here](https://eafit-my.sharepoint.com/:v:/g/personal/svillav4_eafit_edu_co/EYuWEFumlwRClnNdrnIQTNgB--e2s4IF3aZ-gQhZANu1pg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=F5kd7g)
- **Prioritization Technique:** The MoSCoW method was used to prioritize requirements (Must have, Should have, Could have, Won’t have). Additionally, complementary techniques such as User Story Mapping and Acceptance Criteria Workshops were applied to ensure clarity and alignment.
- **Team Involvement:** The requirements gathering process involved the entire project team, ensuring that multiple perspectives and expertise were considered, some screenshots for evidence [here]().
- **Refinement Process:** After the initial stakeholder meeting, additional sessions were held between the team to refine and detail the requirements further, focusing on feasibility and alignment with business objectives.

## 2.2 Background Check 

### 1. Tableau
- **Access URL:** [https://www.tableau.com](https://www.tableau.com)  
- **Description:** Displays interactive dashboards with clean and highly customizable visualizations. It is specialized in visual and interactive analysis, offering an intuitive drag-and-drop interface and pre-designed dashboards.  
- **Differentiator:**  Does NOT include web scraping to complement its analysis and licenses are very expensive and mainly designed for enterprise-level clients. 

---

### 2. Qlik Sense
- **Access URL:** [https://www.qlik.com/us](https://www.qlik.com/us)  
- **Description:** AI-powered analytics and robust data integration solutions tailored to meet the evolving needs of enterprise organizations.  
- **Differentiator:** Does NOT include web scraping capabilities. 

---

### 3. Dovetail
- **Access URL:** [https://dovetail.com/](https://dovetail.com/)  
- **Description:** AI-native software and agents that instantly turn every customer interaction into insights that drive action.  
- **Differentiator:** Does NOT include web scraping features and business model is subscription-based (monthly plans). 


# 3. User Story Mapping and Product Backlog
## 3.1 Story Mapping
![User story mapping Merko](https://github.com/user-attachments/assets/14c6deba-3551-4f85-b151-d7901c3c8d73)

- See the board in [Miro](https://miro.com/app/live-embed/uXjVJWlM1R8=/?embedMode=view_only_without_ui&moveToViewport=-1330%2C-1369%2C2772%2C1965&embedId=21382539855)
## 3.2 Backlog
- See backlog [here](https://github.com/users/JuanJoseBotero/projects/2/views/1)

## 3.3 Sprint 1 planning

---

## User Story: US01 - Prompts Catalog
**Description:**  
As a sales employee, I want to access a catalog of configurable prompts to analyze opportunities for growth and increased sales.

### Tasks
- Create database structure for predefined prompts  
- Implement prompt configuration UI  
- Display at least 5 predefined prompts  
- Add preview functionality for each prompt  
- Ensure navigation is visual and user-friendly  

### Acceptance Criteria
- The system must display at least 5 predefined prompts that are fully configurable.  
- Users must be able to view the overview of each prompt before selecting it.  
- The interface must be visual and easy to navigate.  

### Effort Estimation: **LOW**  

### Responsible: **Juan Jose Botero** 

---

## User Story: US02 - Message Parameterization
**Description:**  
As a user, I want to configure the parameters of each message so that the analysis adapts to the needs of my business.

### Tasks
- Design input form for parameters (geography, customer type, sector, etc.)  
- Implement dynamic text updates while configuring  
- Display message preview during parameterization  
- Add optional section for additional information  

### Acceptance Criteria
- The system must display variables that the user can edit (geography, customer type, sector, among others).  
- The message text must be dynamically updated while being configured.  
- The system must display the message while it is being parameterized.  
- The system must display a section where the user can optionally add additional information.  

### Effort Estimation: **MEDIUM**

### Responsible: **Samuel Villa**

---

## User Story: US03 - Analysis with AI
**Description:**  
As a user, I want the AI agent to generate an analysis based on my selected and parameterized prompts.

### Tasks
- Connect AI agent with parameterized prompts  
- Ensure structured and accurate results  
- Format results for commercial readability  
- Test AI output for different prompt configurations  

### Acceptance Criteria
- The AI agent must return a structured and accurate analysis for each prompt.  
- The result must be clear, accurate, and understandable for the commercial area.  

### Effort Estimation: **HIGH**

### Responsible: **Darieth Sanchez**

---

## User Story: US07 - Import and Supply Chain Analysis Prompt
**Description:**  
As a user, I want the AI to perform an import and supply chain analysis to better understand market dynamics and distributors.

### Tasks
- Collect and preprocess import data  
- Implement AI analysis for packaging, containers, and categories  
- Identify importers and volumes  
- Analyze distributor dynamics (relationships, customer mix, etc.)  
- Display detailed results with charts on the dashboard  

### Acceptance Criteria
- The AI must analyze the dynamics of glass imports, packaging type, containers, and product categories.  
- The system must identify who is importing and the associated volumes.  
- The AI must analyze distributor dynamics (relationships, customer mix, segments, and imports vs. local production).  
- The analysis must determine whether distributor customers are potential customers for the user.  
- The results must include granular information (competitors, customers, capacity, location, color, work family).  
- The results must be displayed on the dashboard using appropriate graphs.  

### Effort Estimation: **LOW**

### Responsible: **Darieth Sanchez**

---

## User Story: US08 - Demand Analysis and Forecasting Prompt
**Description:**  
As a user, I want AI to perform demand analysis and forecasting to improve the accuracy of business planning.

### Tasks
- Gather demand-related data  
- Train predictive models for demand forecasting  
- Identify positive trends and risks  
- Generate long-term demand projections  
- Display forecast results with charts on the dashboard  

### Acceptance Criteria
- AI must analyze demand dynamics to support forecasting.  
- The system must predict positive trends and potential risks, not just growth.  
- AI must run predictive models to identify growth levers.  
- The analysis must include long-term demand projections.  
- Results must be displayed on the dashboard using appropriate graphs.  

### Effort Estimation: **LOW**

### Responsible: **Valentina Benitez**

---

## User Story: US09 - Growth Opportunity Analysis Prompt
**Description:**  
As a user, I want AI to identify and prioritize growth opportunities to support strategic decision-making.

### Tasks
- Collect business intelligence data  
- Implement ranking algorithm for growth opportunities  
- Generate insights on new products, customers, or categories  
- Display results with clear indicators on the dashboard  

### Acceptance Criteria
- AI must prioritize and rank growth opportunities based on the data collected.  
- The system must generate insights into the development of new products, customers, or categories.  
- The AI must identify sources of market intelligence using analytical models.  
- The results must be displayed with clear visual indicators on the dashboard.  

### Effort Estimation: **LOW**

### Responsible **Juan Jose Botero**

---

## User Story: NFUS16 - Testability
**Description:**  
As a stakeholder, I want the application to have different types of tests to ensure its proper functioning and quality.

### Tasks
- Implement unit tests for each module  
- Create integration tests (prompts → AI → dashboard)  
- Set up functional tests for main user flows  
- Document test results and coverage  

### Acceptance Criteria
- Unit tests must be implemented for each module of the application, ensuring that individual functions perform as expected.  
- Integration tests must be performed to validate that the modules interact correctly with each other (prompts → AI → dashboard).  
- Functional tests must be performed to ensure that user flows meet the requirements established.  

### Effort Estimation: **MEDIUM**

### Responsible: **Valentina Benitez**

---

# 4. Architectural Design

## 4.1. Scope

The proposed system is based on the creation of a market agent with a certain level of customization, thanks to prompts with variable words. Its main objective is to collect information on specific topics through AI queries, trend applications such as Google Trends, or techniques such as web scraping. The system must deliver this information processed and represented in statistical diagrams to guide experts in their decision-making.

**Features included in this Scope**

- Creation of dashboards: Users will be able to create different types of dashboards based on the classification of the prompts chosen to collect information.

- Custom prompts: Users can edit certain keywords to gather specific information on the required topic, as well as add extra information to get a better response from the agent.

- Processed data: In order to make the data more readable for decision-making based on expert criteria, it will be represented using different diagrams in a clear and concise manner.

- Dashboard history: Users can view and save data from the dashboards to keep track of and gain insight into how the market changes over time.

**System Boundaries:**

- Dependence on access to information: The system will be heavily dependent on public information accessible through the technologies that will be used, so the result may vary from what is expected.

**Minimiun Viable Producto (MVP):**
The MVP of the project will consist of a web platform that allows users to enter keywords into prompt templates to obtain a basic market analysis. This initial version will include a simple interface that will send the keyword to the backend. The backend will consult Google Trends to obtain trend data and use an artificial intelligence API to generate a summary of the topic. The results will be displayed clearly on the frontend, allowing the user to better interpret the data.

## 4.2. System Dimensions and Nonfunctional Requirements

**System Dimension:** The MVP version of the system will be designed to handle up to 5 simultaneous users. It is expected to receive between 1 and 5 requests per second, each generating responses with average response times of 2 to 4 seconds. These requests involve calls to external APIs such as Google Trends or AI, so moderate latency will be accepted.

**Nonfunctional Requirements:**

**User-Friendly:** The system must have an intuitive and user-friendly interface. Navigation must be simple, clear, and consistent throughout the site, allowing users to access any module in a maximum of four clicks.

**Acceptance criteria:**
- The interface must have intuitive and accessible buttons.
- All system navigation must require a maximum of 4 clicks to access any module or section.
- The visual design must be consistent throughout the application: same color palette, uniform fonts, and consistent button styles.
- There must be a clear navigation system, with a main menu visible in all views.
- All messages (error, confirmation, and help) must be written in an understandable way and in the main language of the application.

**System testability:** The system must allow for the implementation of different types of tests (unit, integration, and functional) that guarantee the correct functioning of its components and the overall quality of the software.

**Acceptance criteria:**
- Unit tests must be implemented for each module of the system, verifying the expected behavior of individual functions.
- Integration tests must be performed to validate the correct interaction between system modules (e.g., flow prompts → AI → dashboard).
- Functional tests must be performed to ensure that user flows meet the requirements defined in the user stories.


**System maintainability:** The system must be easily maintainable, allowing future developers to understand and modify the code without difficulty.

**Acceptance criteria:**
- The source code must be clearly documented, using descriptive variable and function names, as well as comments where necessary.
- The system architecture must be modularized, facilitating its understanding and modification.
- All dependencies and external libraries must be declared and versioned in a file such as requirements.txt or package.json.
- The repository must include a README file with clear instructions for installing, using, testing, and deploying the system.

**System extensibility:** The system must be easily extensible, allowing the incorporation of new functionalities, prompts, or modules without compromising stability or requiring significant rewriting of existing code.

**Acceptance criteria:**
- The system architecture must be modularized, facilitating the addition of new components such as prompts, filters, or dashboards.
- A decoupled design must be used, allowing for the modification or expansion of functionalities without altering the core of the system.
- The application must have clear technical documentation so that new developers can understand and incorporate changes without difficulty.

**System security:** The system must guarantee security in communication and data handling, protecting both the user and the integrity of the system against common threats.

**Acceptance criteria:**
- All communications between the frontend, backend, and external APIs must be carried out using the HTTPS protocol, ensuring the encryption of transmitted data.
- User input must be properly validated and sanitized, avoiding vulnerabilities such as code injection (SQL injection, XSS, etc.).

**fault tolerance:** The system must be able to continue functioning stably in the event of external service failures.

**Acceptance criteria:**
- The system must implement fault tolerance mechanisms so that if an external API fails (e.g., Google Trends or AI), the backend does not stop or generate fatal errors; it must deliver a friendly error message or use a fallback if possible.

## 4.3. Domain Model:
<img width="1185" height="914" alt="image" src="https://github.com/user-attachments/assets/c45ae907-63cd-4186-babc-2470cb4bdfee" />


## 4.4. Description of the Components:

**Components of the Presentation Layer:**

* **prompt_selector**: Select one of the available prompts.
* **prompt_editor**: Edit the variable fields of the selected prompt.
* **api_service**: HTTPS connection with Django.
* **dashboard**: Display the "opportunities" to the Sales Department.

**Components of the Logic Layer:**

* **controller**: Receive and respond to HTTPS requests.
* **search_orchestrator**: Orchestrate external services.
* **opportunity_analyzer**: Analyze information and extract opportunities.
* **manager**: Encapsulate data access (ORM).

**Components of the Persistence Layer:**
More details in the Domain Model.

**Components of the Data Access Layer:**
External services.

## 4.5. Components Diagram:

<img width="1200" height="420" alt="Diagrama de Componentes" src="https://github.com/user-attachments/assets/0ca2c888-650c-42a1-ba77-c07a08bd5c66" />

## 4.6. Architecture type:

The architecture is based on a layered architecture (4 layers) that are distributed and connected as follows:

- 1. Presentation layer (Frontend) = Technologies such as React, Typescript, and Tailwind would be used, connected to the logic layer

- 2. Logic layer (Backend): where Django REST would be used to connect to information sources and process it, connected to the persistence layer 

- 3. Persistence layer (Database): We would use dbsqlite3 provided by Django, which stores information from the data access layer and the logic layer, as well as providing responses to the logic layer

- 4. Data access layer: Where we would use everything that can provide us with information, such as APIs with AI, web scraping, or the Google Trends API, connected to the persistence layer

## 4.7. Architecture Diagram:
<img width="761" height="441" alt="Arquitectura por Capas" src="https://github.com/user-attachments/assets/7e4f13e8-39cb-4ccf-8b2e-15cf99a01d40" />

# 5. Interfaces Design

## 5.1. Prototype
### Home
<img width="896" height="582" alt="MacBook Air - 1" src="https://github.com/user-attachments/assets/bcb5809c-cdbd-4d8a-9f79-760bbabb043a" />

### Prompts selection section
<img width="896" height="582" alt="MacBook Air - 2" src="https://github.com/user-attachments/assets/929d2ad0-7d21-46f1-ac5f-7ab8c1ae25ab" />

### Prompt variable selection section
<img width="896" height="582" alt="MacBook Air - 3" src="https://github.com/user-attachments/assets/890d28e0-3b32-49ee-974e-3d033bbb85f6" />

### Dashboard section
<img width="896" height="582" alt="MacBook Air - 4" src="https://github.com/user-attachments/assets/d7cd5415-4384-4e74-bdb7-e93855be54ba" />

## 5.2. Prototype testing
https://github.com/user-attachments/assets/e64212ad-6c7b-4ae3-bcb9-b2084f0f9412

# 6. Presentation
- See the presentation [here](https://www.canva.com/design/DAGvP5o0CXI/HS8gbfz9aHUwN3mzVDuViw/edit?utm_content=DAGvP5o0CXI&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)