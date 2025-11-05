# 1. Bussiness Plan

## 1.1. Risks and Contingencies

Yes, the main risks that could affect the implementation or success of the project have been clearly identified and grouped into three main categories:

---

### 1.1.1 Technical Risks

- **Dependence on external APIs (OpenAI, financial services):**  
  If any external API changes its pricing, terms of use, or access model, operating costs may rise or certain functionalities could become limited.  
  **Contingency:** Maintain open-source alternatives (such as Llama or Mistral) and redundant data sources for web scraping.

- **Cybersecurity and data protection:**  
  Since the system handles sensitive information, it may become a target for cyberattacks.  
  **Contingency:** Implement periodic security audits, encryption for stored and transmitted data, and real-time cloud monitoring.

- **Infrastructure scalability:**  
  A rapid increase in users could overload servers or reduce performance.  
  **Contingency:** Use cloud infrastructure (e.g., GCP or AWS) with auto-scaling and load balancing mechanisms.

---

### 1.1.2. Market Risks

- **Growing competition:**  
  The financial analytics and AI tools market is becoming increasingly competitive.  
  **Contingency:** Differentiate the platform through educational content, Spanish-language support, and personalized analytics for SMEs and students.

- **User adoption:**  
  Some users may distrust AI-generated analysis or prefer traditional methods.  
  **Contingency:** Offer live demos, free trials, and educational materials to demonstrate system accuracy and transparency.

---

### 1.1.3. Financial Risks

- **Limited initial cash flow:**  
  Early revenue may not immediately cover fixed monthly expenses.  
  **Contingency:** Seek incubators, university partnerships, and acceleration programs to support the growth phase.

- **Currency fluctuation (USD exchange rate):**  
  Some services and API costs are denominated in U.S. dollars.  
  **Contingency:** Keep a reserve in foreign currency and periodically adjust pricing to match exchange rate variations.

## 1.2 Conclusion and Viability

The financial, technical, and operational analysis demonstrates that the **Merko** project is viable in all key aspects.

---

### 1.2.1. Technical Viability

The founding team has strong experience in **full-stack development, AI, and UX design**, allowing them to build and maintain the platform internally.  
All necessary tools (Python, React, AI APIs, web scraping frameworks) are **low-cost and highly available**, ensuring long-term sustainability.

---

### 1.2.2. Economic Viability

Financial projections show that **revenues exceed expenses from the first month**, achieving profitability early on.  
The cost structure is efficient, with **recurring income and scalable operations**, leading to sustainable growth.

---

### 1.2.3. Operational Viability

The business model is based on **fully digital, automated processes**, requiring minimal staff and enabling rapid expansion.  
Integration with cloud services and APIs guarantees operational continuity and scalability for future international markets.

---

### 1.2.4. Final Conclusion

**Merko** demonstrates strong potential for success due to its solid technical foundation, early profitability, and adaptability to technological or market risks.  
With a marketing strategy focused on education and differentiation, the project is technically, economically, and operationally viable.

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
<img width="1916" height="975" alt="image" src="https://github.com/user-attachments/assets/544af956-fdde-4bbc-b178-c80bf02934dc" />

