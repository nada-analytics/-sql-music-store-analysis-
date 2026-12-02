# Music Store Data Analysis with SQL

## Project Overview
This project is a complete data analysis of a digital music store database using SQLite and DB Browser for SQLite. The main goal is to extract data directly from a relational database, answer key business questions about customers, sales, and music trends, and build a clear visual dashboard to support business decisions.

---

## Dataset and Source
The data comes from the **Chinook Database** (`Chinook_Sqlite.sqlite`), a well-known open-source sample database created by Luis Rocha (`lerocha/chinook-database` on GitHub). It simulates a digital media store and contains 11 connected tables.

### Main Tables Used and How They Connect
Since the data is split across different tables, they connect through primary and foreign keys:
* **Customer** stores customer details and connects to **Employee** (via `SupportRepId`) and **Invoice** (via `CustomerId`).
* **Invoice** stores order headers, dates, and billing countries, and connects to **InvoiceLine** (via `InvoiceId`).
* **InvoiceLine** stores the individual items purchased in each order and connects to **Track** (via `TrackId`).
* **Track** stores song details, prices, and duration, and connects to **Album** (via `AlbumId`) and **Genre** (via `GenreId`).
* **Album** connects to **Artist** (via `ArtistId`).

---

## Tools Used
* **DB Browser for SQLite:** Used to explore the database structure, write queries, and export results to CSV files.
* **SQL (SQLite):** Used for data extraction, filtering, aggregation, joining tables, CTEs, and window functions.
* **Excel / Power BI:** Used to create an interactive 1-page dashboard with 4 charts and a slicer based on the exported SQL results.
* **GitHub:** Used for version control and tracking daily progress.

---

## Key SQL Concepts Explained in My Own Words

### 1. Grouping and Aggregation (`GROUP BY`)
`GROUP BY` takes rows that share the same value (such as country or year) and combines them into summary rows. By pairing it with functions like `SUM()`, `COUNT()`, and `AVG()`, I was able to calculate total revenue per country and the average invoice value per year instead of looking at individual transactions.

### 2. `INNER JOIN` vs `LEFT JOIN`
* **`INNER JOIN`** returns only the rows that have matching records in both tables. For example, I used `INNER JOIN` to connect `Customer` and `Invoice` to find the top 5 spending customers, because I only wanted customers who actually made purchases.
* **`LEFT JOIN`** returns all rows from the left table and the matching rows from the right table, showing `NULL` when there is no match. For example, I used `LEFT JOIN` from `Track` to `InvoiceLine` and filtered where `InvoiceLine.TrackId IS NULL` to find songs that were never sold.

### 3. Common Table Expressions (`CTE`)
A `CTE` (written using `WITH`) acts like a temporary named result table that exists only during a single query. It makes complex logic much easier to read and manage. For example, I used a CTE to first calculate the revenue for each country, and then in the main query, I divided each country's revenue by the total store revenue to get exact percentage shares.

### 4. Window Functions (`RANK`, `SUM() OVER`, `LAG`)
Unlike `GROUP BY`, window functions perform calculations across a set of rows while keeping each individual row visible. I used `RANK()` to find the top-spending customer inside every single country, `SUM() OVER` to track running monthly revenue, and `LAG()` to compare each month's sales directly with the previous month.

---

## Key Business Insights and Recommendations

1. **Revenue Concentration in Top Countries**
   * **Insight:** Out of 59 customers across 24 countries, total store revenue is **$2,328.60** across 412 invoices. The USA generates the highest revenue (over $523, which is roughly 22% of total sales), followed by Canada and France.
   * **Recommendation:** Focus marketing budgets and loyalty campaigns on the USA and Canada to retain high-value customers, while running targeted promotions in growing European markets.

2. **Dominance of Rock Music**
   * **Insight:** **Rock** is by far the best-selling genre, generating more than double the revenue of the second-place genre (Latin), followed by Metal and Alternative & Punk.
   * **Recommendation:** Feature Rock and Metal albums prominently on the store's homepage and create curated bundles around these popular genres.

3. **High Number of Unsold Tracks**
   * **Insight:** Out of 3,503 total tracks in the catalog, a large portion has never been purchased even once.
   * **Recommendation:** Offer discounts, free sample previews, or "buy one, get one" deals on unsold tracks to clear catalog deadweight and introduce customers to new artists.

4. **Customer Spending Behavior**
   * **Insight:** The average customer spends around **$39.47**, and top customers spend close to $50. Additionally, several customers buy across more than 3 different music genres.
   * **Recommendation:** Introduce a personalized recommendation system that suggests tracks from related genres to customers who already buy diverse music styles.

5. **Sales Support Performance**
   * **Insight:** All 59 customers are managed by only 3 Sales Support Agents, with each agent handling between 18 and 21 customers.
   * **Recommendation:** Monitor agent workloads closely as the customer base grows, and reward top-performing agents whose assigned customers generate the highest repeat purchases.

---

## Challenges and Reflections

### Hardest Query and How I Solved It
The hardest part of this project was **Window Functions**, specifically calculating the monthly growth rate using `LAG()` and finding the top-selling genre per year. At first, combining `strftime()` for dates with `OVER (ORDER BY ...)` produced confusing results. I solved it by breaking the query into small steps: I first ran a simple `GROUP BY` query on a small set of rows to verify the monthly totals, and only after those numbers were 100% accurate did I add the `LAG()` function to calculate the month-over-month percentage change.

### SQL vs. Excel for Data Analysis
Working with SQL felt very different from working in Excel:
* **In Excel**, the data is already in one place, and you can see everything visually, which is great for quick charts and small tables. However, Excel becomes slow and messy when dealing with 11 separate tables.
* **In SQL**, you have to understand how tables relate to each other and write exact logic to pull only what you need. SQL is much faster, cleaner, and easier to repeat without human error once the query is written.

