# Report field guide

Visual bindings extracted from the saved Power BI layout. Repeated fields indicate separate visuals. The minimum of votes is a column aggregation.

## Executive Overview

Visual | Fields and measures
---|---
cardVisual | `Orders.Total Revenue`
cardVisual | `Orders.Total Orders`
cardVisual | `Orders.Average Order Value`
cardVisual | `Orders.Average Delivery Time`
lineChart | `DateTable.Date.Variation.Date Hierarchy.Year`, `DateTable.Date.Variation.Date Hierarchy.Month`, `Orders.Total Revenue`
donutChart | `Orders.OrderStatus`, `Orders.Total Orders`
clusteredBarChart | `Customers.FILTER_CITY`, `Orders.Total Orders`
slicer | `DateTable.Year`
slicer | `DateTable.MonthName`
slicer | `Restaurants.Cost Bucket`
clusteredBarChart | `Restaurants.name`, `Orders.Total Revenue`

## Customer & Delivery Insights

Visual | Fields and measures
---|---
slicer | `DateTable.Year`
slicer | `DateTable.MonthName`
cardVisual | `Orders.Total Customers`
cardVisual | `Orders.Repeat Customers`
cardVisual | `Orders.Order Per Customer`
cardVisual | `Orders.Repeat Customer %`
clusteredBarChart | `Customers.FILTER_CITY`, `Orders.Late Delivery %`
donutChart | `Restaurants.Rating Bucket`, `Orders.Total Orders`

## Restaurant Performance

Visual | Fields and measures
---|---
slicer | `DateTable.MonthName`
slicer | `DateTable.Year`
slicer | `Restaurants.BOOK_TABLE 2`
slicer | `Restaurants.ONLINE_ORDER 2`
cardVisual | `Orders.Total Restaurants`
cardVisual | `Orders.Revenue Per Restaurant`
cardVisual | `Orders.Average Rating`
cardVisual | `Min(Restaurants.votes)`
tableEx | `Restaurants.FILTER_NAME`, `Restaurants.Rating Bucket`, `Orders.Total Orders`, `Orders.Total Revenue`, `Orders.Average Order Value`, `Orders.Average Rating`
scatterChart | `Restaurants.COST_FOR_TWO`, `Restaurants.rate`, `Restaurants.name`

## Restaurant Tooltip

Visual | Fields and measures
---|---
cardVisual | `Restaurants.FILTER_NAME`
cardVisual | `Orders.Total Revenue`, `Orders.Total Orders`, `Orders.Average Delivery Time`, `Orders.Average Rating`
barChart | `Restaurants.Cost Bucket`, `Orders.Total Orders`

