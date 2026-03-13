# 💰 Power BI Salary Currency Formatter

A Power BI project for cleaning, transforming, and formatting salary data into proper currency types.

## 📋 Overview

Managing salary data in Power BI often comes with messy raw inputs — symbols, wrong data types, nulls, and inconsistent formatting. This project provides a clean, reusable workflow to handle all of that and produce professional, currency-formatted salary reports.

This project demonstrates how to:
- Clean raw salary data (remove symbols, fix types, handle nulls)
- Convert salary columns to the correct numeric format
- Display salaries as formatted currency in reports and dashboards
- Build reusable Power Query steps and DAX measures for HR/payroll use cases

## 🛠️ Tools Used

- Power BI Desktop
- Power Query (M Language)
- DAX (Data Analysis Expressions)

## 🔧 Key Transformations

### Power Query – Clean Salary Column
Removes currency symbols, commas, and spaces, then converts to number:
​```powerquery
= Table.TransformColumns(Source, {{"Salary", 
    each Number.FromText(Text.Remove(_, {"$","€","£",","," "})), 
    type number}})
​```

### Power Query – Handle Nulls and Blanks
Replace null or empty salary values with 0 or a default:
​```powerquery
= Table.ReplaceValue(Source, null, 0, Replacer.ReplaceValue, {"Salary"})
​```

### Power Query – Remove Negative Salaries
Filter out invalid negative values:
​```powerquery
= Table.SelectRows(Source, each [Salary] >= 0)
​```

### DAX – Format as Currency
​```DAX
Formatted Salary = FORMAT([Salary], "$#,##0.00")
​```

### DAX – Average Salary Measure
​```DAX
Avg Salary = AVERAGE(Employees[Salary])
​```

### DAX – Total Payroll
​```DAX
Total Payroll = SUM(Employees[Salary])
​```

## 📁 File Structure

​```
powerbi-salary-currency-formatter/
│
├── SalaryCurrencyFormatter.pbix   # Main Power BI file
├── data/
│   └── salaries_raw.csv           # Sample raw salary data
├── screenshots/
│   └── dashboard_preview.png      # Preview of the final report
└── README.md
​```

## 🚀 Getting Started

1. Clone this repo
   ​```bash
   git clone https://github.com/your-username/powerbi-salary-currency-formatter.git
   ​```
2. Open `SalaryCurrencyFormatter.pbix` in Power BI Desktop
3. Load your own salary data via **Transform Data**
4. Apply the Power Query cleaning steps to your salary column
5. Use the DAX measures in your visuals for formatted output

## 📊 Use Cases

- HR dashboards showing employee compensation
- Payroll summaries by department or region
- Executive reports requiring clean currency formatting
- Data cleaning pipelines for raw HR exports

## 🌍 Supported Currencies

The formatting can be adapted for any currency:

| Currency | Format String |
|----------|--------------|
| USD | `"$#,##0.00"` |
| EUR | `"€#,##0.00"` |
| GBP | `"£#,##0.00"` |
| MAD | `"MAD #,##0.00"` |

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request with improvements or additional currency formats.

## 📄 License

This project is licensed under the MIT License.
