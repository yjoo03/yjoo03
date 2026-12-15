## Hi, I'm YoungJoo Chun 👋

Data Science student at the **University of Wisconsin–Madison** (B.A., expected Dec 2027).

I build small, working tools that turn public data into answers people can use: how risky a stock portfolio really is, what the news is saying about a topic this week, who is reading which SEC filings, and what drives a county's population. Most of my projects sit where **data, finance and AI** meet.

- Interests: financial data analysis, risk modeling, applied AI
- Languages: Korean (native), English
- Contact: alexjun3351@gmail.com

### 📂 Projects

**[Portfolio Risk Analysis](https://github.com/yjoo03/portfolio-risk-analysis)** · Python, pandas, NumPy, SciPy, Matplotlib<br>
Builds mean-variance (Markowitz) portfolios from Korean and US stocks and bonds, then runs 10,000 one-year Monte Carlo scenarios to estimate loss risk (95% VaR and CVaR). Compares bootstrap resampling of real trading days with the normal-distribution assumption, and checks the optimizer against a closed-form solution with unit tests.

**[Google News Trend Summarizer](https://github.com/yjoo03/crawling_news)** · Python, Flask, Gemini API<br>
Enter a keyword and it collects recent Google News articles and asks Gemini for a trend summary plus a one-line summary per article, returned as structured JSON. Runs as a web app or a CLI, exports to Excel, and still shows the articles if the AI step fails.

**[SEC EDGAR Web Log Analysis](https://github.com/yjoo03/sec-edgar-log-analysis)** · Python, pandas, GeoPandas<br>
Joins a sample of about 175,000 EDGAR access-log requests with the filings they point to. Maps IPs to regions with binary search, parses filings with regular expressions, and shows interest by region, industry and state on graphs and maps.

**[Wisconsin Population Regression](https://github.com/yjoo03/wisconsin-population-regression)** · Python, GeoPandas, SQLite, rasterio, scikit-learn<br>
Joins county and census-tract data from GeoJSON, a SQLite database, shapefiles and a land-cover raster, then compares regression models. Housing units explain county population with R² 0.996 on the test set, while land area alone explains almost none of it.

**[Customer Purchase Prediction](https://github.com/yjoo03/customer-purchase-prediction)** · Python, pandas, scikit-learn<br>
Predicts which users will click a promotion email from their profiles and browsing logs. Engineered time-on-site features and a logistic regression pipeline reach 79.5% accuracy on 30,000 held-out users.

**[HMDA Mortgage Lending Analysis](https://github.com/yjoo03/hmda-mortgage-analysis)** · Python, Matplotlib<br>
Loads public mortgage records into Loan, Applicant and Bank classes and indexes them with a binary search tree, which finds loans by interest rate far faster than a loop.

**[Student Performance Data Website](https://github.com/yjoo03/student-performance-flask-app)** · Python, Flask, pandas, Matplotlib<br>
A Flask site with charts drawn on request, a rate-limited JSON API, a homepage A/B test and email sign-up with validation.

### 🛠 Tools

**Programming & Tools:** Python, R, SQL (SQLite), Git/GitHub, pytest, Jupyter, RStudio, Excel<br>
**Libraries & Frameworks:** pandas, NumPy, SciPy, scikit-learn, Matplotlib, GeoPandas, rasterio, tidyverse, ggplot2, Flask, Selenium<br>
**AI:** Gemini API<br>
**Methods:** statistical estimation, Monte Carlo simulation, portfolio optimization, regression, classification, A/B testing
