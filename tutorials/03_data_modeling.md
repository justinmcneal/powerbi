# Tutorial 3: Data Modeling and Measures

## Learning Objectives
- Create calculated measures for inflation analysis
- Build time intelligence calculations
- Set up hierarchies for drill-down analysis
- Optimize your data model

## Prerequisites
- Completed Tutorials 1 & 2
- Data imported and relationships established
- Clean data validated

## Step 1: Understanding Measures vs Columns

### What are Measures?
- **Measures** are calculations that aggregate data (Sum, Average, Count)
- **Columns** are raw data from your tables
- Measures are dynamic and change based on filters

### Why Create Measures?
For inflation analysis, we need:
- Average inflation by region
- Year-over-year changes
- Minimum and maximum values
- Trend calculations

## Step 2: Creating Basic Measures

### Average Inflation Measure
1. **Go to Report View**
2. **Right-click** on the `asia_inflation_data` table in the Fields pane
3. **Select "New Measure"**
4. **Enter this formula**:
```dax
Average Inflation = AVERAGE(asia_inflation_data[Inflation])
```
5. **Press Enter**

### Maximum Inflation Measure
Create another measure:
```dax
Max Inflation = MAX(asia_inflation_data[Inflation])
```

### Minimum Inflation Measure
```dax
Min Inflation = MIN(asia_inflation_data[Inflation])
```

### Count of Countries
```dax
Country Count = DISTINCTCOUNT(asia_inflation_data[Country Code])
```

## Step 3: Time Intelligence Measures

### Previous Year Inflation
This measure will help us compare year-over-year changes:
```dax
Previous Year Inflation = 
CALCULATE(
    AVERAGE(asia_inflation_data[Inflation]),
    PREVIOUSYEAR(asia_inflation_data[Year])
)
```

### Year-over-Year Change
```dax
YoY Change = [Average Inflation] - [Previous Year Inflation]
```

### YoY Percentage Change
```dax
YoY % Change = 
DIVIDE(
    [YoY Change],
    [Previous Year Inflation],
    0
) * 100
```

## Step 4: Creating Hierarchies

### Geographic Hierarchy
Let's create a hierarchy for drilling down from region to country:

1. **In the Fields pane**, right-click on `RegionalMember`
2. **Select "Create Hierarchy"**
3. **Name it**: "Geographic Hierarchy"
4. **Drag `Subregion`** into the hierarchy
5. **Drag `Country Name`** into the hierarchy (from country_metadata table)

Your hierarchy should look like:
- Geographic Hierarchy
  - RegionalMember
  - Subregion  
  - Country Name

### Time Hierarchy
Create a simple time hierarchy:
1. **Right-click on `Year`**
2. **Select "Create Hierarchy"**
3. **Name it**: "Time Hierarchy"

## Step 5: Advanced Measures for Analysis

### Regional Average
This measure calculates average inflation by region:
```dax
Regional Average = 
CALCULATE(
    AVERAGE(asia_inflation_data[Inflation]),
    ALLEXCEPT(asia_inflation_data, asia_inflation_data[RegionalMember])
)
```

### Inflation Volatility
Standard deviation to measure inflation stability:
```dax
Inflation Volatility = 
STDEV.P(asia_inflation_data[Inflation])
```

### Above/Below Regional Average
```dax
Above Regional Avg = 
IF(
    [Average Inflation] > [Regional Average],
    "Above Average",
    "Below Average"
)
```

## Step 6: Creating Calculated Columns

Sometimes we need calculated columns (not measures) for categorization:

### Inflation Category Column
1. **Right-click** the `asia_inflation_data` table
2. **Select "New Column"**
3. **Enter**:
```dax
Inflation Category = 
SWITCH(
    TRUE(),
    asia_inflation_data[Inflation] < 0, "Deflation",
    asia_inflation_data[Inflation] < 2, "Low",
    asia_inflation_data[Inflation] < 5, "Moderate", 
    asia_inflation_data[Inflation] < 10, "High",
    "Very High"
)
```

### Year Group Column
```dax
Year Group = 
IF(
    asia_inflation_data[Year] <= 2020,
    "Pre-2021",
    "Post-2020"
)
```

## Step 7: Optimizing Your Data Model

### Review Relationships
1. **Go to Model View**
2. **Check the relationship** between your tables
3. **Ensure it's**: Many-to-One (inflation records to country metadata)

### Set Default Summarization
For better performance:
1. **Select the Inflation column**
2. **In the Properties pane**, set Default Summarization to "Average"
3. **For Year**, set to "Don't Summarize"

### Hide Unnecessary Columns
Hide columns that users don't need to see:
1. **Right-click** on `Country Code` in the Fields pane
2. **Select "Hide in Report View"**
3. **Keep it available** for relationships but hide from users

## Step 8: Testing Your Measures

### Create a Test Visual
1. **Add a Table visual** to your canvas
2. **Add these fields**:
   - Country Name
   - Average Inflation
   - Max Inflation
   - Min Inflation
   - YoY % Change

### Validate Results
Check that:
- ✅ Numbers make sense (no inflation > 100% unless expected)
- ✅ YoY calculations work correctly
- ✅ Hierarchies expand properly
- ✅ Measures respond to filters

## Step 9: Organizing Your Model

### Create Measure Tables
For better organization:
1. **Right-click** in the Fields pane
2. **Select "New Table"**
3. **Create an empty table** for measures:
```dax
Measures = ROW("Measure", "Measure")
```

4. **Move your measures** to this table by:
   - Right-clicking each measure
   - Selecting "Move to" → "Measures"

### Organize Fields
Group related fields:
- **Geographic**: RegionalMember, Subregion, Country information
- **Time**: Year, Time Hierarchy
- **Metrics**: All inflation measures
- **Categories**: Calculated categorization columns

## Common DAX Errors and Solutions

### Error: "Cannot find table"
**Solution**: Check table name spelling exactly as it appears in your model

### Error: "A single value for column cannot be determined"
**Solution**: Use aggregation functions like AVERAGE(), SUM(), or MAX()

### Error: Division by zero
**Solution**: Use DIVIDE() function instead of "/" operator

## Quality Checks

Before moving to visualizations, verify:
- ✅ All measures calculate correctly
- ✅ No error values in calculated columns
- ✅ Hierarchies work for drill-down
- ✅ Time intelligence measures show reasonable results

## Measure Summary

You should now have these key measures:
- **Average Inflation**: Overall inflation average
- **Max/Min Inflation**: Range indicators  
- **YoY Change**: Year-over-year comparisons
- **Regional Average**: Regional benchmarks
- **Inflation Volatility**: Stability metrics

## What's Next?

In **Tutorial 4**, we'll:
- Build visualizations using our measures
- Create charts to answer business questions
- Design effective inflation trend analysis

---

**Measures ready?** → Move to `04_visualizations.md`
