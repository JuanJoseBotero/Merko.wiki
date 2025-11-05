# 1. Plan de Negocios
# 2. Pruebas de Usabilidad
# 3. User Manual

## 1. Introduction
This system allows users to generate interactive dashboards that display visual information on various topics, using open data sources (APIs) and AI-generated analyses.
Users can obtain:
* Data-based dashboards: Showing commercial and economic information about specific products using APIs from the World Bank and UN Comtrade.
* AI-generated dashboards: Covering different thematic categories depending on the user’s interests (Import Analysis, Demand Analysis, Growth Opportunities, Customer Analysis, Competitive Analysis, Financial Analysis).

## 2. System Requirements
* Modern web browser.
* Stable internet connection.
* No additional installation required.

## 3. System Access
#### Without login:
* Allows exploring prompts by category.
* Allows generating a dashboard using API data.
#### With login:
* Allows generating dashboards using artificial intelligence.
* The dashboards created are saved to the user’s account.

## 4. Dashboard with APIs
**Step 1:** Search for a product.
* At the top of the panel, type the name of the product (e.g., Coffee).
* As you type, suggestions will appear in the format: HS Code – Product Description.
* You must select one of the options; the system does not allow free text input. This is because the HS code (Harmonized System) is the official identifier used in customs to classify international products.

**Step 2:** Generate the dashboard.    
    
Once the product is selected, the system automatically displays a dashboard with:

* Description and HS code of the product.
* Top 10 importing and exporting countries.
* Economic indicators of the main importing and exporting countries.
* Main trading partners of those countries.

**Step 3:** Interpret the results.
* The bar and pie charts allow users to observe trade patterns.
* Hovering over a country displays detailed information and exact values.
* Macroeconomic indicators help understand the stability and economic relevance of leading countries.

## 5. Dashboard with Artificial Intelligence
**Step 1:** Log in.
* The user must log in with their account or create a new one.
* This allows saving the generated dashboards in their profile.    
    
**Step 2:** Select and complete the prompts.
* The system offers a total of 29 prompts distributed across different categories.
* The user must select 5 prompts according to the type of analysis they wish to perform.
* Each prompt requests specific variables.    
    
**Step 3:** Generate and view the dashboard.
* Artificial intelligence processes the information and generates one chart per prompt, with interpreted and synthesized data.
* The user can save the result or generate new dashboards according to their interests.

## 6. System Validations
* If the user tries to generate a dashboard without selecting a valid product, the system will display an alert.
* If no data is available for the selected product or country, the message “No data available” will appear.
* If the user attempts to use the Artificial Intelligence feature without logging in, the system will prompt for authentication.
* For AI dashboards, the user must fill in all required variables requested by each prompt before generating the dashboard.
* There is an optional field where the user can provide additional information; if completed, the system will generate an extra chart based on that input.

## 7. Log out
* The user can log out from the top right corner of the interface.
* The saved dashboards will remain associated with their account for future access.

# 4. App deployment
The application was deployed on GCP and can be accessed via this URL: http://34.31.138.222:5173/
<img width="1308" height="679" alt="image" src="https://github.com/user-attachments/assets/fa2b8bc3-b923-4552-afae-f89a79c8aab5" />

