# Tutorial 2: Data Import and Cleaning

## Learning Objectives
- Import CSV data in3. **Review the preview**:
   - Country Code (matches our main data)
   - Country Name (full country names)
   - RegionalMember (matches main data)
   - Population_Millions, GDP_USD_Billions, Sub_Region (additional context)ower BI
- Clean and validate inflation data
- Connect multiple data sources
- Prepare data for analysis

## Prerequisites
- Completed Tutorial 1
- Power BI Desktop open
- Sample data files ready

## Step 1: Importing Your First Dataset

### Getting the Main Inflation Data

1. **Click "Get Data"** in the Home ribbon
2. **Select "Text/CSV"** from the options
3. **Navigate** to your `data/asia_inflation_data.csv` file
4. **Click "Open"**

### Preview Your Data
Power BI will show a preview window:
- ✅ Check that column headers look correct: RegionalMember, Year, Inflation, Subregion, Country Code
- ✅ Verify data types (Year should be numbers, Inflation should be decimals)
- ✅ Look for any obvious errors or missing values

**Key Data Points to Notice**:
- **46 countries** across 5 regions
- **Missing values** in Niue data (2021-2022)
- **Extreme values**: Sri Lanka 46.4%, Lao PDR 23%
- **Negative inflation**: Several Pacific islands and some 2020 entries

5. **Click "Load"** to import the data

## Step 2: Initial Data Inspection

### Switch to Data View
1. **Click the Data View icon** (table icon) on the left sidebar
2. **Examine your data columns**:
   - `RegionalMember`: Country names (Armenia, Azerbaijan, etc.)
   - `Year`: Years from 2018-2022
   - `Inflation`: Inflation percentages (-6.6% to 46.4%)
   - `Subregion`: Geographic regions (Central Asia, East Asia, South Asia, Southeast Asia, The Pacific)
   - `Country Code`: 3-letter country codes (ARM, AZE, CHN, etc.)

### Check for Data Quality Issues
Look for:
- ❌ **Missing values** (empty cells) - Note: Niue has missing 2021-2022 data
- ❌ **Text in number columns** (like "N/A" in Inflation)
- ❌ **Inconsistent formatting** (spaces, special characters)
- ❌ **Extreme outliers** - Sri Lanka's 46.4% needs investigation, not removal

## Step 3: Data Cleaning

### Fixing Data Types
If Power BI didn't automatically detect the right data types:

1. **Select the column header** (e.g., "Year")
2. **Go to the Modeling tab**
3. **Click "Data Type"** dropdown
4. **Choose the correct type**:
   - Year: Whole Number
   - Inflation: Decimal Number
   - Country Code: Text
   - RegionalMember: Text
   - Subregion: Text

### Removing Invalid Data
For our analysis, we need to filter out any non-historical data:

1. **Click on the "Year" column**
2. **Look for any entries** that aren't standard years (like "2023 forecast")
3. **Right-click** on invalid entries
4. **Select "Remove"** or filter them out

## Step 4: Adding the Country Metadata

### Import Additional Data
1. **Go back to Report View**
2. **Click "Get Data" → "Text/CSV"**
3. **Select** `country_metadata.csv`
4. **Review the preview**:
   - Country Code (matches our main data)
   - Country Name (full country names)
   - Population, GDP, Currency (additional context)
5. **Click "Load"**

## Step 5: Creating Data Relationships

### Understanding Relationships
We need to connect our two tables using the common "Country Code" field.

### Switch to Model View
1. **Click the Model View icon** (connected circles) on the left
2. You should see two tables:
   - `asia_inflation_data`
   - `country_metadata`

### Create the Relationship
Power BI might automatically detect the relationship, but if not:

1. **Drag** the "Country Code" field from one table
2. **Drop** it on the "Country Code" field in the other table
3. A **line should appear** connecting the tables
4. **Double-click the line** to configure:
   - Cardinality: Many to One (Many inflation records to One country)
   - Cross filter direction: Single

## Step 6: Data Validation

### Verify Your Import
Let's make sure everything imported correctly:

#### Check Record Counts
1. **Go to Data View**
2. **Look at the bottom** of each table
3. **Count should match**:
   - Main data: ~230 records (46 countries × 5 years, minus some missing Niue data)
   - Country metadata: 46 records

#### Verify Data Ranges
1. **Select the Inflation column**
2. **Check the values**:
   - ✅ Should range from about -6.6% (Nauru 2020) to 46.4% (Sri Lanka 2022)
   - ❌ No values above 50% (Sri Lanka's 46.4% is real but extreme)
   - ❌ No text values
   - ❌ Check for missing values (blank cells)

#### Test the Relationship
1. **Go to Report View**
2. **Drag "Country Name"** from country_metadata to the canvas
3. **Drag "Inflation"** from asia_inflation_data below it
4. You should see a simple table with country names and inflation values

## Step 7: Data Quality Assessment

### Regional Distribution Check
Our data should include:
- **Central Asia**: Armenia, Azerbaijan, Georgia, Kazakhstan, Kyrgyz Republic, Tajikistan, Turkmenistan, Uzbekistan
- **East Asia**: Hong Kong China, Mongolia, People's Republic of China, Republic of Korea, Taipei China
- **South Asia**: Afghanistan, Bangladesh, Bhutan, India, Maldives, Nepal, Pakistan, Sri Lanka
- **Southeast Asia**: Brunei, Cambodia, Indonesia, Lao PDR, Malaysia, Myanmar, Philippines, Singapore, Thailand, Timor-Leste, Vietnam
- **The Pacific**: Cook Islands, Micronesia, Fiji, Kiribati, Marshall Islands, Nauru, Niue, Palau, Papua New Guinea, Samoa, Solomon Islands, Tonga, Tuvalu, Vanuatu

### Temporal Coverage Check
- Most countries should have data for 2018-2022
- **Exception**: Niue missing 2021-2022 data
- No gaps in years for other countries
- No future forecasts included

## Step 8: Final Data Preparation

### Create a Summary Table
Let's verify our data coverage:

1. **Create a new visual** (table)
2. **Add these fields**:
   - Subregion
   - Country Code
   - RegionalMember (country name)
3. **Count of Year** (to verify ~5 years per country, except Niue)

This should show 46 countries with mostly 5 records each (Niue will have 3).

## Common Issues and Solutions

### Problem: Can't see country names in visuals
**Solution**: Check that the relationship between tables is working. Go to Model View and verify the connection.

### Problem: Inflation values look wrong
**Solution**: Check data type is "Decimal Number" not "Text". If values imported as text, you'll need to convert them.

### Problem: Missing data for some countries
**Solution**: Verify that Country Codes match exactly between the two files (case-sensitive).

## Data Summary
After completing this tutorial, you should have:
- ✅ ~228 records of inflation data (46 countries × 5 years, minus 2 missing Niue records)
- ✅ 46 country metadata records
- ✅ Proper data types set
- ✅ Relationship established between tables
- ✅ Data validated and cleaned
- ✅ Understanding of extreme values (Sri Lanka crisis) vs normal ranges

## What's Next?

In **Tutorial 3**, we'll:
- Create calculated measures for analysis
- Build summary statistics
- Set up our data model for advanced analytics

---

**Data looking good?** → Continue to `03_data_modeling.md`
