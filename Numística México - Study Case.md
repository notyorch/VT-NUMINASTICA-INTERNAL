
**Academic Details**
- **Institution**: Universidad Politécnica de Yucatán
- **Major:** University Tecnician in Data Science
- **Group and grade:** 4th Quadimester, Group A
- **Subject:** Visualization Tools
**Made by:**
- Jorge Enrique Vargas Pech
- Jose Luis Rejón Quintal
- William Emmanuel Fernández Castillo
- Saúl Ruiz Peña
---
**Numismática Mexico** is a company specializing in offering numismatic products through a marketplace platform. 
## Business needs
The Marketing Director of NM (Numismática Mexico) is preparing the commercial strategy for the end-of-year events, which are the events that generate the most revenue for the company. Therefore, based on historical sales data, he is particularly interested in obtaining answers to the following questions, considering only the months of November and December:

- Which days of the month have been the most relevant in terms of
revenue?
- Which products have had the highest sales (Top Ten)?
- Geographically, show sales by state.
- Average delivery times, by day.

It also requires the ability to analyze data dynamically, so it requests a control panel that allows it to view by date ranges:

- KPIs for: Sales, Number of Units Sold, Sales through Advertising,
Sales without Advertising, and Total Sales.
- Visualization showing sales with and without advertising
per day.
- Sales by product
- Sales by state

It also requires that the Sales by product and Sales by state visualizations be filtered based on the day selected from the visualization of sales with and without advertising.

## Data
The IT team at NM has provided you with some data sources. The data has been
prepared and transformed in advance. It is clear that there is a lot of potential for the analysis that has been requested.

Currently, data is available related to:
- Sales behavior
- Product catalogs
- Geolocation of customers who place orders
- The data set is in xlxs format
- The data is in English

## Data Dictionary

| Name                     | Description         | Values        |
| ------------------------ | ------------------- | ------------- |
| IDproducto               | Each product SKU    | Variable      |
| Título de la publicación | Product Description | String values |

| Name                     | Description                                                         | Values                                                       |
| ------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------ |
| IDVenta                  | Sell transaction ID                                                 | Variable                                                     |
| Título de la publicación | Product description                                                 | String                                                       |
| Canal Venta              | Which way to deliver?                                               | Mercado Libre<br>Mercado Shop                                |
| Transportista            | Which provider transports the product                               | 99minutos<br>DHL<br>FedEx<br>Mercado Envíos<br>Paquetexpress |
| Ventas por publicidad    | It indicates if the sell has been done through a marketing campaign | Yes<br>No                                                    |
| Código postal            | Postal Code of the product destination                              | Numeric values                                               |
| Estado                   | Product´s destination state                                         | String values                                                |
| Municipio                | Product´s destination municipality                                  | Numeric values                                               |
| Fecha venta              | Sell date                                                           | Date value                                                   |
| Fecha camino             | Date that indicates that the product´s on the way                   | Date value                                                   |
| Fecha entrega            | Product´s delivering date                                           |                                                              |

## Data Diccionary

| Name                       | Description                                           | Values                                              |
| -------------------------- | ----------------------------------------------------- | ------------------------------------------------ |
| Cargo por venta e impuesto | Marketplace comission                                 | Numeric                                             |
| Costo de envío             | Product´s delivering cost                             | Numer                                               |
| Ingresos por productos     | Income for each product delivered                     | Nu                                                  |
| Precio unitario            | Unit price of each product at delivering confirmation |                                                     |
| Unidades                   | Product units                                                                                               |
| TOTAL (MXN)                | Total amount of the deliver        Income for product<br>Comission for sale and tax le and  ission  Charge  |
## Challenge development
The working team has recommended dividing this initiative into four stages that will focus on the technological and strategic tasks that will ensure the generation of value for Numismática Mexico.

| PHASE 1                                           | PHASE 2            | PHASE 3          | PHASE 4                                                       |
| ------------------------------------------------- | ------------------ | ---------------- | ----------------------------------------------------------- |
| Problem context and statement, understanding data | Data visualization | Dashboard desi Define a strategy for the case, based on data storytelling. n  .  |

---

# PHASE 1: Problem context, understanding data
### Previous Activities:
- Identify the context of numismatics and e-commerce.
- Understand the requirements of the project business.
- Learn about and explore the data.
### Activities to be delivered
- Project details: A brief header with the name of the project.
- Presentation of objectives and idea: In four or five lines, it should help to understand what the project is about. Highlight the idea that makes it different and the basic objective it pursues.
- Project benefits: Highlight the benefits that implementing the analytics project will bring to the business, achieving a strategy based on data.
- Define business indicators: Create a table containing the following points:
	- Identify KPIs.
	- Questions answered by the types of analysis.
	- Types of data that can be analyzed (provided data can be included).

DOCUMENT: [[STUDY CASE NUMISMATICA MEXICO - DATA VISUALIZATION PHASE 1]]
