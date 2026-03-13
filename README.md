# 💰 Power BI Salary Currency Formatter

A Power BI project for cleaning, transforming, and formatting salary data into proper currency types.

## 📋 Overview

This project demonstrates how to:
- Clean raw salary data (remove symbols, fix types, handle nulls)
- Convert salary columns to the correct numeric format
- Display salaries as formatted currency in reports and dashboards

## 🛠️ Tools Used

- Power BI Desktop
- Power Query (M Language)
- DAX

## 🔧 Key Transformations

### Power Query – Clean Salary Column
removes currency symbols, commas, and spaces, then converts to number:
​```powerquery
= Table.TransformColumns(Source, {{"Salary", 
    each Number.FromText(Text.Remove(_, {"$","€","£",","," "})), 
    type number}})
​```

### DAX – Format as Currency
​```DAX
Formatted Salary = FORMAT([Salary], "$#,##0.00")
​```

## 📁 File Structure
