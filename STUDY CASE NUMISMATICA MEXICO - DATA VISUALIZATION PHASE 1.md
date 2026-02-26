## **Phase 1: Context and Data Understanding**

### **1. Project Data and Presentation**
- **Project Title:** Data Visualization Case: "Numismática México".
**Executive Summary:** This project leverages historical marketplace data to optimize Numismática México’s commercial strategy for the critical year-end season (November and December).  Transforming raw data into interactive Power BI dashboards, the business will give us a better view of revenue peaks and product performance. The primary goal is to provide the Marketing Director with a data-driven recommendation to maximize sales during the highest income months of the year.

**The "NM" Differentiator:** Unlike standard reporting, this analysis creates a dynamic link between advertising spend and geographic logistics. It allows the business to isolate the real ROI of publicity campaigns while simultaneously identifying delivery bottlenecks by state, ensuring a superior customer experience during peak demand.

---

### **2. Project Benefits**

Implementing this analytics project will provide three high-value strategic advantages to Numismática México:

- **Evidence-Based Decision Making:** Moves the strategy from "intuition" to "certainty" by identifying exactly which days and products drive the most revenue.
- **Operational Efficiency:** By calculating average delivery times per day and state, the company can optimize its choice of carriers (e.g., DHL, FedEx, 99minutos) to reduce shipping delays.
- **Marketing Precision:** The ability to compare "Sales with Publicity" vs. "Sales without Publicity" ensures that the advertising budget is only allocated to products and regions that demonstrate a high conversion rate.

### **3. Business Indicators (KPIs)**

To answer the business needs, the following table defines our focus:

| **KPI**                   | **Question to Answer**                                                | **Data Type / Fields**                                    |
| ------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------- |
| **Revenue Peak Analysis** | Which specific days in Nov/Dec generate the highest income?           | Date (`Fecha Venta`), Numeric (`Total MXN`)               |
| **Sales Volume (Units)**  | How many physical units are being moved per product?                  | String (`IDproducto`), Numeric (`Unidades`)               |
| **Ad Conversion Rate**    | What percentage of total sales is directly attributed to advertising? | Category (`Ventas por publicidad`), Numeric (`Total MXN`) |
| **Logistics Performance** | What is the average time elapsed from sale to delivery?               | Date (`Fecha Venta`, `Fecha Entrega`)                     |
| **Market Concentration**  | Which Mexican states represent the highest demand?                    | String (`Estado`), Numeric (`Total MXN`)                  |