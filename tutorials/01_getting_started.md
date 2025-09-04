# Tutorial 1: Getting Started with Power BI

## Learning Objectives
By the end of this tutorial, you will:
- Understand the Power BI Desktop interface
- Know how to navigate the main areas of Power BI
- Be ready to import your first dataset

## Prerequisites
- Power BI Desktop installed on your computer
- Access to the sample data files in the `data/` folder

## What is Power BI?
Power BI is Microsoft's business intelligence tool that helps you visualize data and share insights across your organization. It's perfect for analyzing trends, creating dashboards, and making data-driven decisions.

## Step 1: Opening Power BI Desktop

1. **Launch Power BI Desktop** from your applications
2. You'll see the **Welcome Screen** with options to:
   - Get data
   - Open a recent file
   - Create from scratch

3. **Close the welcome screen** for now - we'll start fresh

## Step 2: Understanding the Interface

Power BI Desktop has three main views accessible from the left sidebar:

### 📊 Report View (Default)
- Where you create visualizations and dashboards
- Main canvas for building charts and graphs
- This is where you'll spend most of your time

### 📋 Data View
- Shows your data in table format
- Good for checking data quality and values
- Useful for data validation

### 🔄 Model View
- Shows relationships between different data tables
- Important for complex datasets with multiple tables
- We'll use this later when connecting our inflation and country data

## Step 3: Key Interface Elements

### Right Panel - Visualizations & Filters
- **Visualizations Pane**: All available chart types
- **Filters Pane**: Where you set up filters for your visuals
- **Fields Pane**: Shows all your data columns (fields)

### Top Ribbon
- **Home Tab**: Basic functions like Get Data, Save, Publish
- **Insert Tab**: Text boxes, images, and shapes
- **Modeling Tab**: Data relationships and calculations
- **View Tab**: Display options and settings

## Step 4: Power BI Terminology

Before we start analyzing inflation data, let's understand key terms:

| Term | Definition | Example |
|------|------------|---------|
| **Field** | A column in your data | "Inflation", "Year", "Country Code" |
| **Visual** | A chart or graph | Bar chart, line graph, map |
| **Dashboard** | Collection of visuals on one page | Your final inflation analysis |
| **Measure** | Calculated value | Average inflation, Maximum inflation |
| **Filter** | Limits data shown | Show only 2022 data |

## Step 5: Planning Your Analysis

For our Asia inflation project, we need to answer:

1. **How does inflation vary across countries over time?**
   - We'll use line charts to show trends
   - Each country will be a separate line

2. **Which regions have highest/lowest inflation?**
   - We'll create bar charts comparing regions
   - Use color coding for easy comparison

3. **Are there patterns in certain years?**
   - We'll build year-by-year comparisons
   - Look for spikes or dips across the region

## Step 6: Best Practices for Beginners

### 🎯 Start Simple
- Begin with basic charts before complex visualizations
- Master one visual type before moving to the next

### 🧹 Clean Data First
- Always check your data for errors
- Remove or fix any problematic values

### 🎨 Keep It Clear
- Use consistent colors and fonts
- Don't overcrowd your dashboard
- Make sure text is readable

### 📱 Think Mobile
- Design with mobile viewing in mind
- Keep important visuals visible on smaller screens

## What's Next?

In **Tutorial 2**, we'll:
- Import the Asia inflation data
- Clean and prepare the data
- Connect our main dataset with country metadata
- Validate our data quality

## Quick Check
Before moving to Tutorial 2, make sure you can:
- [ ] Open Power BI Desktop
- [ ] Navigate between Report, Data, and Model views
- [ ] Identify the Visualizations, Filters, and Fields panes
- [ ] Understand the goal of our inflation analysis

---

**Ready to continue?** → Proceed to `02_data_import.md`
