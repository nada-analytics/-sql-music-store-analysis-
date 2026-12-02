# SQL Music Store Analysis

## Project Overview
This project is a 7-day data analysis of a digital music store using SQL. The goal is to extract data from a relational database, answer business questions, and visualize the results to give useful recommendations.

## Tools Used
* **SQLite & DB Browser for SQLite:** To write and run SQL queries.
* **Excel / Power BI:** To create charts and build an interactive dashboard.
* **GitHub:** To store and share the project files and queries.

## Dataset and Database Structure
The data comes from the open-source **Chinook** database (`Chinook_Sqlite.sqlite`), which represents a digital media store. The database has 11 connected tables, including:
* **Customer:** Stores customer information like names, countries, and support representatives.
* **Invoice & InvoiceLine:** Stores order headers, dates, billing countries, and individual items bought.
* **Track, Album & Artist:** Stores details about the songs, their duration, prices, albums, and artists.
* **Genre & MediaType:** Categorizes the songs by music style and file format.
* **Employee:** Stores information about the store staff, including sales support agents.

*(Note: You can view the full table relationships in the ERD image included in this repository).*

## Key SQL Concepts & Queries
All 25 queries are organized by day in the `queries.sql` file. Here is a summary of how the main SQL concepts were used in this project:

* **Data Exploration & Filtering:** Used `SELECT`, `WHERE`, `LIKE`, `DISTINCT`, `ORDER BY`, and `LIMIT` to explore the data, find unique customer countries, list the longest songs, and filter specific invoices.
* **Aggregations (`GROUP BY` & `HAVING`):** Used `COUNT`, `SUM`, and `AVG` with `GROUP BY` to calculate total store revenue ($2,328.60 across 412 invoices), monthly sales trends, and top-spending countries.
* **Joining Tables (`INNER JOIN` vs `LEFT JOIN`):** 
  * `INNER JOIN` was used to combine matching records across multiple tables, such as linking `InvoiceLine`, `Track`, `Album`, and `Artist` to find the highest-earning artists.
  * `LEFT JOIN` was used to keep all records from the main table even if there was no match in the second table. For example, joining `Track` with `InvoiceLine` and filtering for `NULL` helped find songs that have never been sold.
* **Subqueries & CTEs (`WITH`):** Used Common Table Expressions (CTEs) to make complex queries easier to read, such as calculating each country's percentage of total revenue and finding customers who spent above the average.
* **Window Functions:** Used `RANK()`, `SUM() OVER()`, and `LAG()` to rank the top customer in each country, track running monthly revenue totals, and calculate month-over-month sales growth.

## Key Insights & Recommendations
1. **Top Revenue Countries:** The USA, Canada, and France generate the largest share of total sales. **Recommendation:** Focus marketing budgets and special promotions on these top-performing markets.
2. **Most Popular Music Genres:** Rock is the best-selling genre by a wide margin, followed by Latin and Metal. **Recommendation:** Keep expanding the Rock and Latin catalogs, and create bundled playlists to boost sales in smaller genres.
3. **Unsold Inventory:** A noticeable number of tracks in the database have zero sales. **Recommendation:** Offer discounts on unsold tracks or feature them on the store's homepage to increase visibility.
4. **Customer Diversity:** Customers who buy from more than three different music genres tend to have higher total spending. **Recommendation:** Use personalized song recommendations to encourage single-genre buyers to explore new styles.
5. **Sales Team Performance:** Sales support representatives manage different numbers of customers, which directly impacts their total generated revenue. **Recommendation:** Balance customer assignments among support agents and share best practices from top performers.

## Challenges & Reflections
* **Most Challenging Query:** Writing window functions—especially using `LAG()` for monthly growth and `RANK()` to find the top customer per country—was the hardest part. Testing the queries on a small sample of rows first made it much easier to understand how the data was being grouped and ordered.
* **SQL vs. Excel:** Working in Excel is great for quick charts and small files, while SQL is much faster and more reliable for connecting multiple large tables, automating complex calculations, and avoiding manual copy-paste errors.

## Repository Files
* `queries.sql` — All SQL queries organized by day with comments.
* `ERD` — Diagram showing the relationships between the database tables.
* `CSV Files` — Exported query results used for visualization.
* `Dashboard` — The final dashboard file (`.pbix` or `.xlsx`) and a screenshot of the 4 charts and slicer.
