# Tutorial 5: Creating the Dashboard

## Learning Objectives
- Arrange visuals into a cohesive dashboard layout
- Add navigation and user experience elements
- Create a professional, easy-to-use interface
- Optimize for different viewing scenarios

## Prerequisites
- Completed Tutorials 1-4
- Multiple visualizations created
- Interactivity tested and working

## Step 1: Dashboard Design Principles

### Layout Strategy
- **F-Pattern Reading**: Most important info top-left
- **Visual Hierarchy**: Size indicates importance
- **Logical Grouping**: Related visuals together
- **White Space**: Don't overcrowd

### User Experience Goals
- **5-Second Rule**: Key insights visible immediately
- **3-Click Access**: Any detail within 3 interactions
- **Mobile-Friendly**: Works on tablets and phones

## Step 2: Creating Your Main Dashboard Page

### Page Setup
1. **Rename your page** from "Page 1" to "Asia Inflation Dashboard"
2. **Right-click the page tab** → "Page Settings"
3. **Set page size** to "16:9" (widescreen)
4. **Choose background color**: Light gray (#F5F5F5) for professional look

### Header Section
Create a dashboard header:

1. **Insert Text Box** (Insert tab → Text Box)
2. **Add title**: "Asia Inflation Analysis 2018-2022"
3. **Format**:
   - Font: Segoe UI, Bold, 24pt
   - Color: Dark blue (#1F4E79)
   - Center alignment

4. **Add subtitle text box**: "Regional trends and country-level insights"
5. **Format**: Regular, 14pt, Gray (#595959)

## Step 3: Creating Dashboard Sections

### Section 1: Key Metrics (Top Row)
Arrange your summary cards horizontally:

1. **Position the 4 cards** across the top
2. **Make them equal size**: ~200px wide each
3. **Add section header**: "Key Statistics"
4. **Cards order**:
   - Overall Average
   - Highest Inflation  
   - Lowest Inflation
   - Countries Analyzed

### Section 2: Regional Overview (Left Side)
1. **Place regional bar chart** prominently on left
2. **Size**: About 40% of page width
3. **Position**: Below key metrics
4. **Add border** for visual separation

### Section 3: Time Trends (Center)
1. **Place country trend lines** in center
2. **Size**: About 35% of page width
3. **Stack with year-by-year column chart** below it
4. **Ensure both charts align** vertically

### Section 4: Detailed Analysis (Right Side)
1. **Place performance table** on right
2. **Size**: About 25% of page width
3. **Add inflation heatmap** below table
4. **Keep table scrollable** for all countries

## Step 4: Adding Interactive Controls

### Filter Panel (Top Right)
Create a filter section:

1. **Group your slicers** together
2. **Position**: Top right corner
3. **Layout**: Vertical stack
4. **Order**:
   - Year slicer (buttons)
   - Region slicer (dropdown)
   - Country search (dropdown with search)

### Filter Panel Styling
1. **Add background box** (Insert → Shapes → Rectangle)
2. **Format**:
   - Fill: Light blue (#E7F3FF)
   - Border: Dark blue (#1F4E79)
   - Border width: 2pt
3. **Position slicers** over the background

## Step 5: Adding Navigation Elements

### Reset Filters Button
1. **Insert Button** (Insert tab → Button)
2. **Set action**: "Reset all slicers"
3. **Text**: "Clear All Filters"
4. **Style**: Outline button with blue border
5. **Position**: Below filter panel

### Key Insights Callout
1. **Insert Text Box**
2. **Add insights** like:
   - "Sri Lanka had highest inflation (25%) in 2022"
   - "Central Asia shows most volatility"
   - "Most regions peaked in 2022"
3. **Format**: Italics, smaller font
4. **Position**: Bottom left corner

## Step 6: Advanced Dashboard Features

### Bookmarks for Key Views
Create bookmarks for common analysis scenarios:

1. **Set up a view** (e.g., filter to 2022 only)
2. **Go to View tab** → "Bookmarks Pane"
3. **Click "Add"** to create bookmark
4. **Name it**: "2022 Analysis"
5. **Repeat for other views**:
   - "Pre-COVID (2018-2019)"
   - "COVID Impact (2020-2021)"
   - "High Inflation Countries"

### Bookmark Navigation
1. **Insert Buttons** for each bookmark
2. **Set button actions** to navigate to bookmarks
3. **Style consistently** with main design
4. **Group buttons** in navigation area

## Step 7: Mobile Optimization

### Create Mobile Layout
1. **Go to View tab** → "Mobile Layout"
2. **Drag visuals** to mobile canvas
3. **Prioritize**:
   - Key metrics cards
   - Regional bar chart
   - Year filter
   - Top countries table

### Mobile Design Tips
- **Larger touch targets**: Buttons at least 44px
- **Simplified views**: Fewer visuals per screen
- **Vertical scrolling**: Stack visuals vertically
- **Readable text**: Larger fonts for mobile

## Step 8: Adding Professional Polish

### Visual Consistency
1. **Standardize colors** across all visuals
2. **Align all elements** to a grid
3. **Consistent fonts** and sizes
4. **Uniform spacing** between elements

### Background and Branding
1. **Add subtle background pattern** or texture
2. **Include organization logo** if needed (Insert → Image)
3. **Footer text**: Data source, last updated date
4. **Consistent color scheme** throughout

### Chart Formatting
For each visual:
1. **Remove unnecessary borders**
2. **Consistent title formatting**
3. **Appropriate chart sizing**
4. **Clean axis labels**

## Step 9: Dashboard Testing

### Functionality Testing
Test these scenarios:
- ✅ Filter by single year
- ✅ Filter by region and year combination
- ✅ Search for specific country
- ✅ Reset all filters
- ✅ Drill down in hierarchical visuals
- ✅ Hover tooltips work correctly

### Cross-Visual Interactions
1. **Click on regional bar** → Other visuals should filter
2. **Select country in table** → Charts should highlight
3. **Use year slicer** → All visuals should update
4. **Verify no broken interactions**

### Performance Testing
- ✅ Dashboard loads quickly (under 5 seconds)
- ✅ Smooth interactions (no lag)
- ✅ Mobile version works on tablet
- ✅ All visuals render completely

## Step 10: Final Touches

### Adding Context
1. **Data source note**: "Source: Asian Development Bank inflation data"
2. **Methodology note**: "Inflation calculated as annual percentage change"
3. **Last updated**: Current date
4. **Contact info**: Your name/organization

### Help Documentation
1. **Add help icon/button**
2. **Link to tooltip text** explaining each visual
3. **Brief user guide** in text box
4. **Common questions** and answers

## Dashboard Quality Checklist

### Visual Design
- ✅ Professional, clean appearance
- ✅ Consistent colors and fonts
- ✅ Proper visual hierarchy
- ✅ Adequate white space
- ✅ Mobile-friendly layout

### Functionality
- ✅ All filters work correctly
- ✅ Cross-visual filtering functions
- ✅ Charts answer business questions
- ✅ Performance is acceptable
- ✅ No error messages or broken visuals

### Content
- ✅ Clear titles and labels
- ✅ Meaningful insights highlighted
- ✅ Data source documented
- ✅ Key findings visible immediately
- ✅ Detailed analysis available on demand

## Common Dashboard Issues

### Problem: Dashboard feels cluttered
**Solution**: Remove less important visuals, increase white space, group related elements

### Problem: Colors are inconsistent
**Solution**: Create color palette, apply systematically across all visuals

### Problem: Slow performance
**Solution**: Reduce data granularity, optimize measures, consider data model improvements

### Problem: Mobile layout doesn't work
**Solution**: Simplify mobile view, stack vertically, increase touch target sizes

## What's Next?

In **Tutorial 6**, we'll:
- Analyze the results and draw insights
- Create executive summary findings
- Prepare presentation materials
- Document recommendations

---

**Dashboard complete?** → Finish with `06_insights.md`
