# Troubleshooting Common Power BI Issues

## Data Import Problems

### Issue: CSV file won't import
**Symptoms**: Error message when trying to load CSV
**Solutions**:
1. Check file encoding (should be UTF-8)
2. Verify no special characters in column headers
3. Ensure consistent delimiter (comma vs semicolon)
4. Try "Data Type Detection" in advanced options

### Issue: Numbers importing as text
**Symptoms**: Can't sum or average values
**Solutions**:
1. Check for commas in numbers (1,000 vs 1000)
2. Look for currency symbols or % signs
3. Use Transform Data → Change Type
4. Remove text characters with Replace Values

### Issue: Dates not recognized
**Symptoms**: Date column shows as text
**Solutions**:
1. Ensure consistent date format (MM/DD/YYYY)
2. Use Transform Data → Parse dates
3. Check for blank cells or invalid dates
4. Consider using separate year/month columns

## Relationship Problems

### Issue: Visuals show unexpected results
**Symptoms**: Wrong totals or missing data
**Solutions**:
1. Check relationship cardinality (Many to One)
2. Verify matching data types between related columns
3. Look for typos in key columns
4. Use Model View to visualize relationships

### Issue: Circular dependency error
**Symptoms**: Cannot create measure or calculated column
**Solutions**:
1. Check if measure references itself
2. Review dependency chain in other measures
3. Break circular reference by using different approach
4. Use EARLIER() function if row-level calculation needed

## Visual Display Issues

### Issue: Chart shows too many categories
**Symptoms**: Crowded legend or axis labels
**Solutions**:
1. Use Top N filter to limit displayed items
2. Group smaller categories into "Others"
3. Use drill-down hierarchy instead
4. Split into multiple charts

### Issue: Colors are inconsistent across visuals
**Symptoms**: Same category shows different colors
**Solutions**:
1. Set up custom color palette
2. Use Format → Data Colors → Advanced Controls
3. Apply consistent theme across all visuals
4. Lock colors for specific categories

### Issue: Text is unreadable
**Symptoms**: Labels too small or overlapping
**Solutions**:
1. Increase visual size on canvas
2. Rotate axis labels if needed
3. Reduce number of categories shown
4. Use data labels instead of axis labels

## Performance Issues

### Issue: Dashboard loads slowly
**Symptoms**: Long wait times, spinning indicators
**Solutions**:
1. Reduce data volume (filter unnecessary rows)
2. Optimize DAX measures (avoid nested CALCULATE)
3. Use Import mode instead of DirectQuery
4. Remove unused columns and tables

### Issue: Visual takes long to render
**Symptoms**: Specific chart is slow to update
**Solutions**:
1. Check if measure is doing complex calculations
2. Reduce granularity of data
3. Use aggregated data source
4. Consider using different visual type

## DAX Formula Errors

### Issue: "A single value for column X cannot be determined"
**Symptoms**: Error when creating measure
**Solutions**:
1. Wrap column reference in aggregation function
2. Use VALUES() or DISTINCT() if checking unique values
3. Check if you're mixing row and filter context
4. Use CALCULATE() to modify filter context

### Issue: Measure returns blank or zero
**Symptoms**: Expected value but getting no result
**Solutions**:
1. Check data types match between related tables
2. Verify filter context isn't too restrictive
3. Use DAX Studio to debug step by step
4. Test with simpler version of formula first

### Issue: Time intelligence not working
**Symptoms**: PREVIOUSYEAR() or similar returns blank
**Solutions**:
1. Ensure you have proper date table
2. Mark date table in Model View
3. Check date column is continuous (no gaps)
4. Verify relationship between date and fact tables

## Filter and Slicer Problems

### Issue: Slicer doesn't affect certain visuals
**Symptoms**: Some charts don't respond to slicer selections
**Solutions**:
1. Check visual interactions (Format → Edit Interactions)
2. Verify slicer field relates to visual data
3. Look for conflicting filters on visual
4. Ensure proper relationship exists

### Issue: Filter shows too many options
**Symptoms**: Long list of values in dropdown
**Solutions**:
1. Use search functionality in slicer
2. Create hierarchy for drill-down filtering
3. Group similar values together
4. Use relative date filtering for time periods

## Data Refresh Issues

### Issue: Data not updating after refresh
**Symptoms**: Old values still showing despite refresh
**Solutions**:
1. Check data source actually has new data
2. Verify connection settings haven't changed
3. Clear cache (File → Options → Data Load)
4. Try hard refresh (Ctrl + F5)

### Issue: Refresh fails with error
**Symptoms**: Error message during data refresh
**Solutions**:
1. Check data source is accessible
2. Verify credentials are still valid
3. Test individual table refresh
4. Look for schema changes in source data

## Mobile View Problems

### Issue: Dashboard doesn't display well on mobile
**Symptoms**: Elements overlap or are too small
**Solutions**:
1. Use Mobile Layout view in Power BI
2. Simplify visuals for mobile (fewer elements)
3. Stack visuals vertically
4. Increase button and text sizes

### Issue: Touch interactions don't work
**Symptoms**: Can't select items on mobile device
**Solutions**:
1. Increase size of interactive elements
2. Add more space between clickable items
3. Test on actual mobile device
4. Use buttons instead of small chart elements

## Getting Help

### Built-in Resources
1. **Help Menu**: Quick access to documentation
2. **Community Forums**: Power BI Community
3. **Learning Paths**: Microsoft Learn Power BI modules
4. **Sample Reports**: Learn from examples

### External Resources
1. **Power BI Blog**: Latest features and tips
2. **YouTube Channels**: Guy in a Cube, SQLBI
3. **Documentation**: docs.microsoft.com/power-bi
4. **Training**: Microsoft official training courses

### Debugging Tools
1. **DAX Studio**: Advanced DAX debugging
2. **Performance Analyzer**: Identify slow visuals
3. **Query Diagnostics**: Analyze data source performance
4. **Refresh History**: Track refresh issues
