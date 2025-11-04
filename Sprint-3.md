# Manual tests
The manual tests were divided into three main sections, each corresponding to a flow of activities that the user can perform.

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
            <td><strong>Editing and AI Query of Selected Prompts (Authenticated)</strong> : Verify the sequence of selection, individual editing, and AI query for a batch of 5 <em>prompts</em>.</td>
            <td>User <strong>IS</strong> logged in.</td>
            <td>1. Select 5 <em>prompts</em> to query the AI.<br>2. Access the editing mode.<br>3. Edit the first <em>prompt</em>.<br>4. Save changes and proceed to the next <em>prompt</em> in the batch.<br>5. Verify that the edited <em>prompt</em> is automatically sent to the AI.<br>6. Repeat for all 5 <em>prompts</em>.</td>
            <td>After selecting 5 <em>prompts</em>, the user can edit them one by one. <br> When proceeding to the next, the previous <em>prompt</em> is sent to the AI and a response is received before continuing with the editing of the next one.</td>
            <td>Once logged in, 5 <em>prompts</em> are selected, edited one by one, and when changing the <em>prompt</em> the request is sent to the AI and its response is obtained.</td>
        </tr>
        <tr>
            <td><strong>TC-4</strong></td>
            <td><strong>Dashboard Creation with Edited Prompts (Authenticated)</strong>: Verify the creation and redirection flow after editing and selecting <em>prompts</em>.</td>
            <td>User <strong>IS</strong> logged in and has completed <em>prompt</em> editing (TC-1.3).</td>
            <td>1. Go to the option to create a <em>dashboard</em>.<br>2. Assign a unique name to the <em>dashboard</em>.<br>3. Confirm the creation.</td>
            <td>The <em>dashboard</em> is successfully created. <br> The system automatically redirects to the newly created <em>dashboard</em>.</td>
            <td>After editing and querying the <em>prompts</em>, I can name and create a new <em>dashboard</em> and the system correctly redirects me to it.</td>
        </tr>
        <tr>
            <td><strong>TC-5</strong></td>
            <td><strong>Data and Diagram Consistency in Dashboard (Authenticated)</strong> : Verify the coherence of the information displayed in a specific <em>dashboard</em>.</td>
            <td>User <strong>IS</strong> logged in and is on a <em>dashboard</em> (e.g., the one created in TC-1.4).</td>
            <td>1. Observe the charts and data on the <em>dashboard</em>.<br>2. Compare the information with the selected <em>prompts</em> that compose it.</td>
            <td>The charts and data displayed are coherent and directly correlate with the content and responses of the selected <em>prompts</em>.</td>
            <td>When on a specific <em>dashboard</em>, the displayed data and charts are consistent and reflect the information from the <em>prompts</em> that comprise it.</td>
        </tr>
        <tr>
            <td><strong>TC-6</strong></td>
            <td><strong>API Dashboard for Specific Product (Unauthenticated)</strong> : Verify the access and functionality of the API <em>dashboard</em> for product data without authentication.</td>
            <td>User is <strong>NOT</strong> logged in.</td>
            <td>1. Navigate to the "current dashboard" section (API dashboard).<br>2. Verify that product information is displayed.<br>3. Verify the presence and accuracy of specific diagrams and data consumed by the API.</td>
            <td>The API <em>dashboard</em> loads without the need for login. <br> The specific product data and diagrams, sourced from an API consumption, are displayed correctly.</td>
            <td>Without the need for registration, the "current dashboard" section functions correctly, showing specific product information, data, and diagrams by consuming the API.</td>
        </tr>
    </tbody>
</table>