# Amazon India Sales & Operations Dashboard

**Student:** Ajay Kumar Mandal  |  **Tool used:** Excel

## 1. Project overview
Management needs clear visibility into revenue, profit margins, order returns, and regional performance across sales channels. I built an interactive Excel dashboard to track overall sales and profit, top categories and products, return/cancellation losses, and payment, fulfillment, and state performance.

## 2. Dataset
- **`[X,XXX]` rows × `[XX]` columns** (`data/Amazon_Sales_Data_India.xlsx`, unedited), covering `[Start Date]` to `[End Date]`.
- Brief: overall sales & profit trend, category & top-10 product performance, order status (returns & cancellations), and payment, fulfillment & state comparison.

## 3. Data preparation
- **Checks done:** Verified no duplicate Order IDs, checked missing values, and confirmed original date range and numeric columns (`Sales`, `Profit`, `Quantity`).
- **Fields I created:** `[e.g., Month-Year, Order Status group]` (saved in `data/cleaned_data.xlsx`).
- **Cancelled and returned orders:** `[e.g., Excluded from Net Sales/Profit, but kept in Total Orders to calculate Return Rate and Cancellation Rate.]`

## 4. KPI definitions
All KPI cards link dynamically to PivotTables in the `Analysis` sheet:
- Total Sales = `[SUM of Sales for completed orders]`
- Total Profit = `[SUM of Profit]`
- Total Orders = `[COUNT of Order ID]` | Units Sold = `[SUM of Quantity]`
- Average Order Value = $\text{Total Sales} \div \text{Total Orders}$
- Profit Margin % = $(\text{Total Profit} \div \text{Total Sales}) \times 100$
- Return Rate % = $(\text{Returned Orders} \div \text{Total Orders}) \times 100$
- Cancellation Rate % = $(\text{Cancelled Orders} \div \text{Total Orders}) \times 100$

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Total sales reached **`[₹XX.XX Cr]`** and profit reached **`[₹XX.XX Lakh]`** (**`[XX.X%]`** margin) across **`[X,XXX]`** orders and **`[X,XXX]`** units.
2. **`[Top Category]`** led category revenue at **`[XX.X%]`**, driven by top SKUs like **`[Top Product]`**.
3. Return rate was **`[X.X%]`** and cancellation rate was **`[X.X%]`**, reducing net realized profit.
4. **`[Top Payment Method]`** led transactions (**`[XX.X%]`**), **`[Top Fulfillment]`** led fulfillment (**`[XX.X%]`**), and **`[Top State]`** led regional sales (**`[₹XX.XX Lakh]`**).

## 7. Recommendations
1. **Prioritize top categories and SKUs:** Maintain stock and ad spend on **`[Top Category]`** and the top 10 products driving the highest sales and profit.
2. **Cut return and cancellation losses:** Review quality and delivery SLAs in **`[high-return category/channel]`** to reduce the **`[X.X%]`** return rate.
3. **Double down on top regions and payment channels:** Expand campaigns in **`[Top States]`** and streamline checkout for **`[Top Payment Method]`**.

## 8. How to use the dashboard
Open `dashboard/Amazon_India_Dashboard.xlsx` in Excel, go to the **`Dashboard`** tab, and use the slicers (`[list slicers, e.g., Month, Category, Order Status, Payment, State]`) to filter all KPIs and charts. Supporting tables are in **`Analysis`** and raw data in **`Source Data`**.

## 9. Limitations
No customer acquisition cost, marketing spend, or return-reason columns, so marketing ROI and root causes of returns cannot be analyzed.