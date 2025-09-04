# Tutorial 4: Building Visualizations

## Learning Objectives
- Create effective charts for inflation analysis
- Answer key business questions with visuals
- Design for clarity and impact
- Use filters and slicers effectively

## Prerequisites
- Completed Tutorials 1-3
- Measures and hierarchies created
- Data model optimized

## Step 1: Planning Your Visualizations

### Business Questions Recap
We need visuals to answer:
1. **How does inflation vary across countries over time?**
2. **Which regions have highest/lowest inflation?**
3. **Are there patterns in certain years?**

### Visual Strategy
- **Line Charts**: For trends over time
- **Bar Charts**: For regional comparisons  
- **Maps**: For geographic patterns
- **Cards**: For key metrics
- **Tables**: For detailed data

## Step 2: Creating Time Trend Analysis

### Multi-Line Chart for Country Trends
This answers: "How does inflation vary across countries over time?"

1. **Add a Line Chart** to your canvas
2. **Configure the visual**:
   - **X-Axis**: Year
   - **Legend**: Country Name  
   - **Values**: Average Inflation
3. **Format the chart**:
   - Title: "Inflation Trends by Country (2018-2022)"
   - Enable data labels for key points
   - Use distinct colors for each line

### Regional Trend Lines
Create a second line chart:
1. **Add another Line Chart**
2. **Configure**:
   - **X-Axis**: Year
   - **Legend**: RegionalMember
   - **Values**: Average Inflation
3. **Title**: "Regional Inflation Trends"

## Step 3: Regional Comparison Charts

### Bar Chart for Regional Averages
This answers: "Which regions have highest/lowest inflation?"

1. **Add a Clustered Bar Chart**
2. **Configure**:
   - **Axis**: RegionalMember
   - **Values**: Average Inflation
3. **Sort** by Average Inflation (descending)
4. **Format**:
   - Title: "Average Inflation by Region (2018-2022)"
   - Color by region for easy identification
   - Show data labels

### Year-by-Year Regional Comparison
1. **Add a Clustered Column Chart**
2. **Configure**:
   - **Axis**: RegionalMember
   - **Legend**: Year
   - **Values**: Average Inflation
3. **Title**: "Regional Inflation by Year"

## Step 4: Pattern Recognition Visuals

### Heatmap for Year-Country Analysis
This answers: "Are there patterns in certain years?"

1. **Add a Matrix visual**
2. **Configure**:
   - **Rows**: Country Name
   - **Columns**: Year
   - **Values**: Average Inflation
3. **Format as heatmap**:
   - Go to Cell Elements → Background Color
   - Set color scale: Red (high) to Green (low)
   - Title: "Inflation Heatmap: Countries vs Years"

### Scatter Plot for Volatility Analysis
1. **Add a Scatter Chart**
2. **Configure**:
   - **X-Axis**: Average Inflation
   - **Y-Axis**: Inflation Volatility
   - **Legend**: RegionalMember
   - **Size**: Population (from country metadata)
3. **Title**: "Inflation vs Volatility by Region"

## Step 5: Key Metrics Dashboard Cards

### Summary Cards
Create cards for key statistics:

1. **Add a Card visual**
2. **Set to**: Max Inflation
3. **Title**: "Highest Inflation"

4. **Add another Card**
5. **Set to**: Min Inflation  
6. **Title**: "Lowest Inflation"

7. **Add a third Card**
8. **Set to**: Country Count
9. **Title**: "Countries Analyzed"

10. **Add a fourth Card**
11. **Set to**: Average Inflation
12. **Title**: "Overall Average"

## Step 6: Interactive Filters and Slicers

### Year Slicer
1. **Add a Slicer visual**
2. **Add field**: Year
3. **Format as buttons** for easy selection
4. **Title**: "Select Year(s)"

### Region Slicer
1. **Add another Slicer**
2. **Add field**: RegionalMember
3. **Format as dropdown** to save space
4. **Title**: "Filter by Region"

### Country Search
1. **Add a Slicer**
2. **Add field**: Country Name
3. **Enable search** in slicer settings
4. **Title**: "Search Countries"

## Step 7: Geographic Visualization

### Map Visual (if available)
1. **Add a Map visual**
2. **Configure**:
   - **Location**: Country Name
   - **Size**: Average Inflation
   - **Color**: Inflation Category (from calculated column)
3. **Title**: "Global Inflation Map"

*Note: Map visuals require internet connection and proper geocoding*

## Step 8: Detailed Analysis Tables

### Top/Bottom Performers Table
1. **Add a Table visual**
2. **Configure fields**:
   - Country Name
   - RegionalMember
   - Average Inflation
   - Max Inflation
   - YoY % Change
3. **Sort by Average Inflation** (descending)
4. **Title**: "Country Performance Summary"

### Year-over-Year Analysis
1. **Add another Table**
2. **Configure**:
   - Year
   - Country Name
   - Average Inflation
   - YoY % Change
3. **Add conditional formatting**:
   - Green for positive YoY growth
   - Red for negative YoY change

## Step 9: Formatting Best Practices

### Consistent Color Scheme
- **East Asia**: Blue tones
- **Southeast Asia**: Green tones  
- **South Asia**: Orange tones
- **Central Asia**: Purple tones

### Typography
- **Titles**: Bold, 14pt
- **Axis labels**: Regular, 10pt
- **Data labels**: When needed, 9pt

### Layout Principles
- **Group related visuals** together
- **Align visuals** for clean appearance
- **Leave white space** for readability
- **Size visuals** appropriately for content

## Step 10: Testing Interactivity

### Cross-Filtering Validation
1. **Click on a region** in the bar chart
2. **Verify other visuals** filter accordingly
3. **Check that slicers** work as expected
4. **Test drill-down** on hierarchical visuals

### Filter Combinations
Test common scenarios:
- Select specific year + region
- Compare 2020 vs 2022 (pandemic impact)
- Focus on high-inflation countries

## Common Visualization Issues

### Problem: Lines overlap in line chart
**Solution**: Adjust line thickness, use different line styles, or separate into multiple charts

### Problem: Too many countries in legend
**Solution**: Use color by region instead, or create separate chart for top N countries

### Problem: Data labels overlap
**Solution**: Reduce font size, rotate labels, or turn off labels for some visuals

### Problem: Map doesn't recognize countries
**Solution**: Ensure country names match Power BI's geocoding database, or use country codes

## Quality Checklist

Before finalizing, ensure:
- ✅ All visuals have clear, descriptive titles
- ✅ Axes are properly labeled
- ✅ Colors are meaningful and consistent
- ✅ Data labels appear where helpful
- ✅ Filters work correctly
- ✅ Charts answer the business questions

## Visual Summary

You should now have these key visuals:
1. **Country trend lines** (time series)
2. **Regional bar chart** (comparison)  
3. **Year-by-year columns** (patterns)
4. **Inflation heatmap** (pattern recognition)
5. **Summary cards** (key metrics)
6. **Interactive slicers** (filtering)
7. **Performance tables** (detailed analysis)

## What's Next?

In **Tutorial 5**, we'll:
- Arrange visuals into a cohesive dashboard
- Add navigation and user experience elements
- Optimize for different screen sizes
- Create a professional-looking final product

---

**Visuals complete?** → Continue to `05_dashboard.md`
