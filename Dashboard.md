# Frontend Development Overview

The project utilizes Python Dash, a web application framework, to develop an interactive dashboard tailored to MFLG's branding and user interface requirements. Dash Bootstrap Components (dbc) are employed to create a user-friendly navigation bar, facilitating seamless navigation between different sections of the application. Dash, built on top of Flask, Plotly.js, and React.js, simplifies the development process, enabling the creation of rich, web-based dashboards using only Python code. This choice was made because Dash allows for easy incorporation of HTML and CSS, empowering us to customize the dashboard while maintaining interactivity and functionality.

# KPI Dashboard Visualisations

## SQL Query

```sql

```

## Occupancy Rates

### Monthly Ridership

I chose a line graph to show the monthly average ridership over time for its clarity and precision in presenting historical data. By including a dropdown feature, users can select multiple years within one graph, enhancing clarity. The solid line represents the average ridership, while dotted lines in various colors show data for individual years, allowing direct comparison and trend identification.

![Screenshot (214).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/39c2678e-2edb-4205-b10e-4e5af5598f4d/b092813e-ac01-4a53-a8f1-89fe5868f981.png)

### Hourly Ridership

The histogram visualization of the data enables stakeholders to observe the distribution of ridership across different hours, offering valuable insights into visitor behaviour and daily patterns.

![Screenshot (215).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/2cf43d65-1270-4104-9bc1-4c6a9f036347/8b543bfb-6af8-4185-9251-cc9b214f8e24.png)

## Nationality of Riders

The choice of a bar chart for displaying the top 5 nationalities of ridership was made for its ability to clearly present categorical data, allowing easy comparison between different nationalities. This data is crucial as it provides insights into the demographic makeup of our visitors, aiding in tailoring services and marketing efforts to better meet their needs. Overall, the bar chart facilitates quick comprehension, enabling stakeholders to make informed decisions based on a comprehensive understanding of our ridership demographics.

![Screenshot (216).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/e8b65013-c824-478c-98d3-9f6a087407d2/32e3a835-fa42-412c-8441-5c2121303cda.png)

## Competitors Prices

Utilizing a stripped box plot with a slider for dynamic price range filtering, the visualization highlights variability in ticket prices within attractions and aids in comparing average price ranges. This analysis helps identify outliers and assesses competitors' pricing strategies against our own, facilitating informed decisions to remain competitive in the tourism market. Key features include strip chart formatting for clarity, line annotations for context, and a slider for focused price range selection in the dashboard. Additionally, data points are color-coded by attraction for visual coherence.

![Screenshot_5.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/0a302b72-1d1a-4a54-a9fc-79b8a93aaf22/Screenshot_5.jpg)

## Tourism Data

### Visitor Arrivals

The visualization depicts the volume of tourist arrivals across months, with a focus on the period from 2008 to 2024. Line plots are used to display continuous variables effectively, making them suitable for demonstrating seasonal trends in visitor numbers. The x-axis indicates the months, while the y-axis represents the average number of visitors. It helps identify peak tourist seasons, providing valuable information for strategic decision-making for SkyHelix. 

![Screenshot 2024-04-23 at 11.20.44 PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/8bf0d55d-e55a-46cd-ad78-fdb414be9ca2/Screenshot_2024-04-23_at_11.20.44_PM.png)

### Visitors Age Group

Demographic breakdowns of tourists by age group are explored for the years 2021 to 2024. Stacked bar plots are employed to compare multiple categories (e.g., youth and adult) across different years while also showing overall trends at a glance. The y-axis represents the years, while the x-axis denotes the average proportions of age groups. This analysis provides insights into shifting demographics and preferences among visitors to Singapore.

![Screenshot 2024-04-23 at 11.20.53 PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/03fb87b5-57b3-4568-b9e5-92102f1e3a1e/7468d98d-9b52-43d4-b47c-7a9bbd6cd55a.png)

### Visitors by Country

Further analysis explores the distribution of visitor arrivals across various countries and years. In this case, a strip plot is used because it excels at displaying individual data points, providing a detailed view of trends over time. Color encoding is also utilized to enhance clarity and help identify countries on the plot. The x-axis represents the years, while the y-axis denotes the volume of visitor arrivals.

![Screenshot 2024-04-23 at 11.18.29 PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/a29c8c8a-dd13-4d55-8eb7-01004567ae31/Screenshot_2024-04-23_at_11.18.29_PM.png)

## Revenue

Revenue data is obtained from MFLG for the SkyHelix attraction. From the revenue data, we can observe the trends of revenue gained across the years, and also across both B2C (Business to Customer) and OTC (Over The Counter) sales. For the dashboard component of company revenue focusing on the SkyHelix attraction, we incorporated the following elements.

A line graph is suitable for this purpose because it allows us to clearly see the trend of revenue over time. It helps in identifying patterns, such as whether revenue is increasing, decreasing, or remaining relatively stable over the years. 

![Screenshot 2024-04-23 at 11.01.33 PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/aade1425-4b95-4054-9012-b973b6b74a78/Screenshot_2024-04-23_at_11.01.33_PM.png)

![Screenshot 2024-04-23 at 11.16.43 PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/01e4b904-e1a5-4edd-b48a-dee1528bdeda/74328f7f-e692-4a91-b09c-99b38d8505fe/Screenshot_2024-04-23_at_11.16.43_PM.png)

**Dropdown**

For the graph showing revenue source, the user can use the dropdown to select between B2C   and OTC sales, or to observe the total across both categories.

For the segment on year, the user can use the dropdown to select the year to view and therefore compare across different years.