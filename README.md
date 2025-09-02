Download Link: https://assignmentchef.com/product/SOLVED-Data-Sources-Web

<p></p>
<p>
	<b>1 Data Sources</b><b><o:p></o:p></b> 
</p>
<p>
	The data used in this study includes corporate financial data, green bond issuance data, credit risk data, and macroeconomic data. The specific data sources are as follows:
</p>
<p>
	Corporate Financial Data:<o:p></o:p>
</p>
<p>
	Capital Expenditures (CAPEX): obtained to track business investment spending using databases such Bloomberg.<o:p></o:p>
</p>
<p>
	Cash Flow: taken from company cash flow records to assess internal financing capability.<o:p></o:p>
</p>
<p>
	Total Assets, Total Liabilities, Net Profit: gathered from databases including Bloomberg to compute profitability, leverage, and company size as control factors.
</p>
<p>
	Green Activity Data:<o:p></o:p>
</p>
<p>
	Green Innovation: Calculated based on the quantity of green patents registered by companies from databases including Derwent Innovation.<o:p></o:p>
</p>
<p>
	Green Governance: Calculated using companies' ESG ratings derived from databases including Refinitiv ESG.<o:p></o:p>
</p>
<p>
	Green Bond Issuance: Drawn from Bloomberg and Thomson Reuters, a dummy variable showing whether a company issued green bonds in a certain period.
</p>
<p>
	Credit Risk Data:<o:p></o:p>
</p>
<p>
	To gauge company credit risk, credit rating data are gathered from rating companies as Moody's and S&amp;P.<o:p></o:p>
</p>
<p>
	Credit risk is represented by proxies from credit ratings or credit spreads.
</p>
<p>
	Macroeconomic Data:<o:p></o:p>
</p>
<p>
	Institutions like the World Bank and Eurostat provide macroeconomic statistics including GDP growth rate, interest rate, inflation rate, etc., which helps one to control the influence of the macroeconomic environment on company investment behavior.
</p>
<p>
	<b>2 Variable Construction </b><b><o:p></o:p></b> 
</p>
<p>
	<b>Dependent Variable: </b><b><o:p></o:p></b> 
</p>
<p>
	Investment Expenditure (Investment): Calculated by the capital expenditures (CAPEX) to total assets or new fixed asset ratios..
</p>
<p>
	<b>Core Independent Variables</b>:<o:p></o:p>
</p>
<p>
	Cash Flow (Cashflow): Measured by the ratio of operating cash flow to total assets to represent internal financing capacity.<o:p></o:p>
</p>
<p>
	Green Activities (GreenActivity): Measured by green innovation (number of green patents), green governance (ESG scores), or green bond issuance (dummy variable).<o:p></o:p>
</p>
<p>
	Credit Risk (CreditRisk): Measured by credit ratings or credit spreads to represent corporate credit risk.
</p>
<p>
	<b>Control Variables</b>:<o:p></o:p>
</p>
<p>
	Firm Size (Size): Measured by the natural logarithm of total assets.<o:p></o:p>
</p>
<p>
	Leverage (Leverage): Measured by the ratio of total liabilities to total assets.<o:p></o:p>
</p>
<p>
	Profitability (Profitability): Measured by net profit or return on assets (ROA).<o:p></o:p>
</p>
<p>
	Market Valuation (Tobin's Q): Measured by the ratio of market value to book value.
</p>
<p>
	<b>3 Econometric Methods</b><b><o:p></o:p></b> 
</p>
<p>
	This study employs a panel data regression model. The core regression equation is as follows:
</p>
<p align="center">
	<b>Investment</b><b><sub>i,t</sub></b><b>=α+β</b><b><sub>1</sub></b><b>Cashflow</b><b><sub>i,t</sub></b><b>+β</b><b><sub>2</sub></b><b>GreenActivity</b><b><sub>i,t</sub></b><b>+β</b><b><sub>3</sub></b><b>CreditRisk</b><b><sub>i,t</sub></b><b><sub><o:p></o:p></sub></b> 
</p>
<p align="center">
	<b>+β</b><b><sub>4</sub></b><b>Controls</b><b><sub>i,t</sub></b><b>+ϵ</b><b><sub>i,t</sub></b> 
</p>
<p>
	Where&nbsp;Investment<b><sub>i,t</sub></b> represents the investment expenditure of firm&nbsp;i in period&nbsp;t,&nbsp;Cashflow<b><sub>i,t</sub></b> represents cash flow,&nbsp;GreenActivity<b><sub>i,t</sub></b> represents green bond issuance,&nbsp;CreditRisk<b><sub>i,t </sub></b>represents credit risk, and&nbsp;Controls<b><sub>i,t</sub></b> represents control variables (e.g., firm size, leverage).<o:p></o:p>
</p>
<p>
	To further analyze the moderating effect of credit risk on the impact of green bonds on investment, an interaction term is introduced:
</p>
<p align="center">
	<b>Investment</b><b><sub>i,t</sub></b><b>=α+β</b><b><sub>1</sub></b><b>Cashflow</b><b><sub>i,t</sub></b><b>+β</b><b><sub>2</sub></b><b>GreenActivity</b><b><sub>i,t</sub></b><b>+β</b><b><sub>3</sub></b><b>CreditRisk</b><b><sub>i,t</sub></b><b><sub><o:p></o:p></sub></b> 
</p>
<p align="center">
	<b>+β</b><b><sub>4</sub></b><b>(GreenActivity</b><b><sub>i,t</sub></b><b>×C</b><b><span>ashFlow</span></b><b><sub>i,t</sub></b><b>)+β</b><b><sub>5</sub></b><b>Controls</b><b><sub>i,t</sub></b><b>+ϵ</b><b><sub>i,t</sub></b> 
</p>
<p>
	To further analyze the interaction effect between cash flow and green activities, an interaction term (Cashflow<sub>i,t</sub>×GreenActivity<sub>i,t</sub>) is introduced. If&nbsp;β<sub>4</sub> is significantly negative, it suggests that green activities can enhance the impact of cash flow on reducing investment-cash flow sensitivity.
</p>
<p>
	<b>4 Data Processing</b><b><o:p></o:p></b> 
</p>
<p>
	Data Cleaning: The data are cleaned to handle missing values and outliers, ensuring completeness and consistency.<o:p></o:p>
</p>
<p>
	Panel Data Construction: Corporate financial data, green bond issuance data, credit risk data, and macroeconomic data are integrated into a panel dataset.<o:p></o:p>
</p>
<p>
	Fixed Effects Model: A fixed effects model is used to control for firm-specific and time-specific effects, ensuring the robustness of the regression results.<o:p></o:p>
</p>
<p>
	Instrumental Variable (IV) Regression: If endogeneity issues are present, instrumental variable (IV) regression is employed to address them.
</p>
<p>
	<b>5 Model Validation</b><b><o:p></o:p></b> 
</p>
<p>
	To guarantee the model's precision and dependability, this document utilizes multiple methods of verification. Initially, the paper employs the Hausman test to select between a fixed and a random effect model, aiming to identify the most appropriate model. Next, this paper carries out multicollinearity test. This is done to confirm that there is no high correlation between explanatory variables. In this paper, robust standard error is also used to explain heteroscedasticity. In order to solve the possible endogeneity problem, regression of lagging variable and instrumental variable (IV) is implemented in this paper. Subsample analysis and quantile regression are used to verify the robustness of the model under different conditions.<o:p></o:p>
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com