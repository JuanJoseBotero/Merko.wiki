# 1. Manual tests
The manual tests were divided into six main sections, each corresponding to a flow of activities that the user can perform.

<table>
    <thead>
        <tr>
            <th>Test ID</th>
            <th>Objective/Description</th>
            <th>Preconditions</th>
            <th>Test Steps</th>
            <th>Expected Result</th>
            <th>Check Phrase</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>TC-1</strong></td>
            <td><strong>List Categories and Prompts (Unauthenticated)</strong>: Verify that the unauthenticated user can view categories with descriptions and the associated prompts for each.</td>
            <td>User is <strong>NOT</strong> logged in.</td>
            <td>1. Navigate to the categories section.<br>2. Verify that all categories and their descriptions are displayed.<br>3. Click on a specific category.</td>
            <td>All categories with their description are displayed. <br> Upon clicking a category, the associated <em>prompts</em> are listed.</td>
            <td>Without being logged in and entering the "categories" section, all categories and their description can be seen, and upon entering a category, the related prompts are visible.</td>
        </tr>
        <tr>
            <td><strong>TC-2</strong></td>
            <td><strong>List and Filter Prompts (Unauthenticated)</strong>: Verify that the unauthenticated user can view and filter all available <em>prompts</em>, but without the option to edit/select.</td>
            <td>User is <strong>NOT</strong> logged in.</td>
            <td>1. Navigate to the view of all <em>prompts</em>.<br>2. Use the search bar and available filters.<br>3. Attempt to select or edit a <em>prompt</em>.</td>
            <td>All <em>prompts</em> are displayed. <br> Search and filters function correctly, facilitating the location of <em>prompts</em>. <br> The option to edit or select for submission to the AI is disabled/invisible.</td>
            <td>Without logging in, the <em>prompts</em> can be correctly searched and filtered, but the system does not allow selecting or editing them for the AI.</td>
        </tr>
        <tr>
            <td><strong>TC-3</strong></td>
            <td><strong>Editing and AI Query of Selected Prompts (Authenticated)</strong>: Verify the sequence of selection, individual editing, and AI query for a batch of 5 <em>prompts</em>.</td>
            <td>User <strong>IS</strong> logged in.</td>
            <td>1. Select 5 <em>prompts</em> to query the AI.<br>2. Access the editing mode.<br>3. Edit the first <em>prompt</em>.<br>4. Save changes and proceed to the next <em>prompt</em> in the batch.<br>5. Verify that the edited <em>prompt</em> is automatically sent to the AI.<br>6. Repeat for all 5 <em>prompts</em>.</td>
            <td>After selecting 5 <em>prompts</em>, the user can edit them one by one. <br> When proceeding to the next, the previous <em>prompt</em> is sent to the AI and a response is received before continuing with the editing of the next one.</td>
            <td>Once logged in, 5 <em>prompts</em> are selected, edited one by one, and when changing the <em>prompt</em> the request is sent to the AI and its response is obtained.</td>
        </tr>
        <tr>
            <td><strong>TC-4</strong></td>
            <td><strong>Dashboard Creation with Edited Prompts (Authenticated)</strong> : Verify the creation and redirection flow after editing and selecting <em>prompts</em>.</td>
            <td>User <strong>IS</strong> logged in and has completed <em>prompt</em> editing (TC-3).</td>
            <td>1. Go to the option to create a <em>dashboard</em>.<br>2. Assign a unique name to the <em>dashboard</em>.<br>3. Confirm the creation.</td>
            <td>The <em>dashboard</em> is successfully created. <br> The system automatically redirects to the newly created <em>dashboard</em>.</td>
            <td>After editing and querying the <em>prompts</em>, I can name and create a new <em>dashboard</em> and the system correctly redirects me to it.</td>
        </tr>
        <tr>
            <td><strong>TC-5</strong></td>
            <td><strong>Data and Diagram Consistency in Dashboard (Authenticated)</strong> : Verify the coherence of the information displayed in a specific <em>dashboard</em>.</td>
            <td>User <strong>IS</strong> logged in and is on a <em>dashboard</em> (e.g., the one created in TC-4).</td>
            <td>1. Observe the charts and data on the <em>dashboard</em>.<br>2. Compare the information with the selected <em>prompts</em> that compose it.</td>
            <td>The charts and data displayed are coherent and directly correlate with the content and responses of the selected <em>prompts</em>.</td>
            <td>When on a specific <em>dashboard</em>, the displayed data and charts are consistent and reflect the information from the <em>prompts</em> that comprise it.</td>
        </tr>
        <tr>
            <td><strong>TC-6</strong></td>
            <td><strong>API Dashboard for Specific Product (Unauthenticated)</strong>: Verify the access and functionality of the API <em>dashboard</em> for product data without authentication.</td>
            <td>User is <strong>NOT</strong> logged in.</td>
            <td>1. Navigate to the "current dashboard" section (API dashboard).<br>2. Verify that product information is displayed.<br>3. Verify the presence and accuracy of specific diagrams and data consumed by the API.</td>
            <td>The API <em>dashboard</em> loads without the need for login. <br> The specific product data and diagrams, sourced from an API consumption, are displayed correctly.</td>
            <td>Without the need for registration, the "current dashboard" section functions correctly, showing specific product information, data, and diagrams by consuming the API.</td>
        </tr>
    </tbody>
</table>

# 2. Automated Software Testing
## 1. Test Automation Strategy
During the development of Merko, an automated testing strategy based on pytest was implemented. The goal was to ensure the stability of the backend (Django REST Framework) and the correct integration with external services (APIs).

The strategy was complemented by continuous manual testing on the frontend (React) to validate the dynamic data visualization in the dashboards.

### Classification of Automated Tests
The automated tests were classified according to their purpose:
* **Unit Tests:** To validate specific functions.
* **Integration Tests:** To ensure communication between components (API ↔ Backend ↔ Frontend).
* **Functional Tests:** To simulate real-world scenarios on the main endpoints.
* **Scenario Tests:** Evaluate complete user flows that combine multiple functionalities, validating that the system behaves correctly under real conditions.

### Test Case Summary

| **Test Case** | **User Story** | **Test Type** |
|---------------------|--------------------------|--------------------|
| Basic Navigation | US01: Prompts Catalog | Functional |
| Selection and Editing of a Prompt | US02: Message Parameterization | Functional |
| Successful Request to OpenAI API | US03: Analysis with AI | Integration |
| API Error Handling | US03: Analysis with AI | Integration |
| User Registration | US13: Login | Scenario |
| User Login | US13: Login | Integración |
| Integration with Google Trends | US04: Web Scraping | Unit |
| Validation of AI Output Format for Nivo Charts | US05: Visual Dashboard | Unit |


## 2. Results Achieved
* All tests were executed successfully.
* Only one bug was detected during test execution.
* Multiple complete user flows were validated, from registration/login to dashboard generation.
* Errors in external APIs were simulated to ensure a controlled response.
* Complementary manual tests were performed to evaluate visualization in React and real-time data handling.

## 3. Conclusions
* Automation with pytest allowed for the execution of complete flows and validation of the behavior of the system's multiple integrations (OpenAI, UN Comtrade, and The World Bank). Integration with Google Trends was also evaluated during testing; however, its use was discarded due to the limitations of pytrends, which did not support the volume of requests required by the project.
* Manual tests on the frontend were essential for validating the user's visual experience and the consistency of the rendered data.
* Together, this strategy provided a solid, reproducible, and scalable foundation for the project's continuous evolution.


# 3. Usability test results

## 1. General Information

| Field | Description |
| :--- | :--- |
| **Test Date** | 03/11/25 |
| **Moderator** | Samuel Villa |
| **Total Users** | 4 |
| **Test Type** | Mixed (Virtual and In-person) |
| **Average SUS Score** | 86.6 / 100 |
| **Average Confidence** | 4.5 / 5 |

---

## 2. Hypotheses Summary

| Hypothesis | Findings | Key Notes |
| :--- | :--- | :--- |
| **#1 — Navigation** | All users found it intuitive (average rating 5). | Some located "Demand Analysis" through the navigation bar, others via "Learn More". |
| **#2 — Dashboard Creation** | The process was smooth; minor limitation with 5 prompts. | Suggested adding an API loading animation. |
| **#3 — Dashboard Understanding** | Data visualization was clear and easy to interpret. | Some users had trouble locating dashboards inside the profile. |
| **#4 — Registration** | Simple and fast; average 55s. | Missing validation feedback when entering incorrect credentials. |

---

## 3. Quantitative Metrics

| Metric | Definition | U1 | U2 | U3 | U4 | Average |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Task 1 Time (s)** | Navigation efficiency | 25 | 28 | 22 | 26 | **25** |
| **Task 1 Errors** | Misclicks/confusion | 0 | 0 | 0 | 0 | **0** |
| **Task 2 Time (s)** | Dashboard creation | 320 | 270 | 310 | 290 | **298** |
| **Task 2 Errors** | Incorrect steps | 0 | 1 | 1 | 0 | **0.5** |
| **Task 3 Time (s)** | Interpretation speed | 120 | 130 | 140 | 125 | **129** |
| **Task 4 Time (s)** | Registration speed | 50 | 60 | 55 | 52 | **54** |
| **Average Confidence (1–5)** | User trust/satisfaction | 5 | 4 | 4 | 5 | **4.5** |

---

## 4. Task Completion Summary

| # | Task Description | Avg. Time (s) | Errors | Completed | Help Needed | Observations |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | Find "Demand Analysis" | 25 | 0 | ✅ | ❌ | Quick and intuitive; all <30s. |
| **2** | Create dashboard (5 prompts) | 301 | 0.4 | ✅ | ❌ | Smooth; some explored options longer. |
| **3** | Interpret dashboard data | 125 | 0.4 | ✅ | ❌ | Clear graphs; minor confusion locating the section. |
| **4** | Register and log in | 55 | 0.4 | ✅ | ❌ | Issue only with validation feedback. |

---

## 5. System Usability Scale (SUS)

| # | Statement | U1 | U2 | U3 | U4 | Average |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | I would like to use this application frequently | 5 | 4 | 5 | 4 | **4.5** |
| 2 | The application was unnecessarily complex (R) | 1 | 1 | 2 | 1 | **1.25** |
| 3 | The application was easy to use | 5 | 4 | 4 | 5 | **4.5** |
| 4 | I needed help to use it (R) | 1 | 1 | 2 | 1 | **1.25** |
| 5 | Features were well integrated | 5 | 5 | 4 | 5 | **4.75** |
| 6 | The application was inconsistent (R) | 1 | 1 | 2 | 1 | **1.25** |
| 7 | I learned to use it quickly | 5 | 5 | 4 | 4 | **4.5** |
| 8 | It was cumbersome (R) | 1 | 1 | 2 | 1 | **1.25** |
| 9 | I felt confident using it | 5 | 4 | 4 | 5 | **4.5** |
| 10 | I needed to learn many new things (R) | 1 | 2 | 2 | 1 | **1.5** |
| **SUS (0–100)** |  | **90** | **86** | **80** | **92** | **87.0** |

---

## 6. General Observations

| Category | Notes |
| :--- | :--- |
| **Strengths** | Clear interface, intuitive navigation, visually appealing dashboard, high confidence. |
| **Issues Detected** | Difficulty locating the dashboard in the profile, weak validation feedback during login, 5-prompt limit. |
| **Suggestions** | Add API data loading animation, allow more than 5 prompts, improve error/validation feedback. |

---

## 7. Overall Summary

| Criteria | Success Threshold | Result | Met? |
| :--- | :--- | :--- | :---: |
| **Task 1: Navigation** | Completed by ≥2/3 users | 5/5 completed, avg. 25s | Yes |
| **Task 2: Dashboard Creation** | Dashboard created correctly | 5/5 completed, avg. 298s | Yes |
| **Task 3: Dashboard Interpretation** | < 2 minutes | Avg. 129s | Yes |
| **Task 4: Registration** | < 1 minute, confidence ≥4 | Avg. 54s, 4.5 | Yes |
| **SUS Score** | ≥ 68 | 87 | Yes |


# 4. App deployment
The application was deployed on GCP and can be accessed via this URL: http://34.31.138.222:5173/
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/c3529a52-e892-428c-9114-d32b6695902d" />

# 5. Presentation
See the presentation [here](https://www.canva.com/design/DAG3YMzwBbk/_xEXaxdGaHQvGynCdxgkEg/edit)