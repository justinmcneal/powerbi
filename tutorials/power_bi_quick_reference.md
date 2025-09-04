# Power BI Quick Reference Guide

## Essential Shortcuts
- **Ctrl + N**: New report
- **Ctrl + O**: Open file
- **Ctrl + S**: Save
- **Ctrl + Z**: Undo
- **Ctrl + Y**: Redo
- **Ctrl + C/V**: Copy/Paste visuals
- **F5**: Refresh data

## Key DAX Functions for Beginners

### Basic Aggregations
```dax
SUM(Table[Column])          # Sum all values
AVERAGE(Table[Column])      # Calculate average
COUNT(Table[Column])        # Count non-blank values
MAX(Table[Column])          # Maximum value
MIN(Table[Column])          # Minimum value
```

### Time Intelligence
```dax
PREVIOUSYEAR(Table[Date])   # Previous year period
SAMEPERIODLASTYEAR()        # Same period last year
TOTALYTD(Table[Value])      # Year-to-date total
```

### Conditional Logic
```dax
IF(condition, true_value, false_value)
SWITCH(expression, value1, result1, value2, result2, default)
```

### Text Functions
```dax
CONCATENATE(text1, text2)   # Join text
LEFT(text, num_chars)       # First N characters
RIGHT(text, num_chars)      # Last N characters
```

## Visual Types Quick Guide

| Visual Type | Best For | When to Use |
|-------------|----------|-------------|
| **Line Chart** | Trends over time | Showing inflation changes by year |
| **Bar Chart** | Comparisons | Comparing regions or countries |
| **Scatter Plot** | Correlations | Inflation vs. other metrics |
| **Map** | Geographic data | Regional distributions |
| **Table** | Detailed data | Exact values and rankings |
| **Card** | Key metrics | Highlighting important numbers |
| **Slicer** | Filtering | Interactive data exploration |

## Common Troubleshooting

### Data Issues
- **Wrong data type**: Check Data Type in Modeling tab
- **Missing relationships**: Verify in Model View
- **Blank values**: Use ISBLANK() to handle

### Visual Issues
- **Chart not updating**: Check filters and data refresh
- **Legend too crowded**: Limit categories or use drill-down
- **Poor performance**: Reduce data granularity or optimize model

### DAX Errors
- **"Cannot determine single value"**: Use aggregation functions
- **Circular dependency**: Check measure references
- **Wrong context**: Understand filter context and row context

## Power BI Service vs Desktop

### Power BI Desktop
- Create and edit reports
- Advanced data modeling
- Complex DAX calculations
- Full development environment

### Power BI Service (Online)
- Share reports and dashboards
- Collaborate with teams
- Schedule data refresh
- Mobile access

## Best Practices Checklist

### Data Model
- [ ] Proper relationships established
- [ ] Correct data types assigned
- [ ] Unnecessary columns hidden
- [ ] Measures organized in separate table

### Visualizations
- [ ] Clear, descriptive titles
- [ ] Consistent color scheme
- [ ] Appropriate chart types
- [ ] Readable fonts and sizes

### Dashboard
- [ ] Logical layout and flow
- [ ] Interactive filters included
- [ ] Mobile-friendly design
- [ ] Performance tested

### Documentation
- [ ] Data sources documented
- [ ] Methodology explained
- [ ] Key insights highlighted
- [ ] User guide provided
