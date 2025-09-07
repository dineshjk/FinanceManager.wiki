# 📖 User Manual - Finance Manager

Complete guide to using Finance Manager for portfolio management.

---

## 🎯 **Table of Contents**

1. [Interface Overview](#interface-overview)
2. [Company Management](#company-management)
3. [Trade Management](#trade-management)
4. [Financial Calculations](#financial-calculations)
5. [Data Management](#data-management)
6. [Keyboard Shortcuts](#keyboard-shortcuts)
7. [Advanced Features](#advanced-features)

---

## 🖥️ **Interface Overview**

### **Main Menu**
Finance Manager's main window provides access to all major functions:

- **🗄️ Create Database** - Initialize your portfolio database
- **🏢 Manage Company** - Company and stock management
- **💹 Manage Transaction** - Trade and transaction recording
- **📊 Corporate Action** - Stock splits, dividends (future feature)
- **🔧 Maintenance** - Database utilities (future feature)
- **📈 Reports** - Analysis and reporting (future feature)
- **❌ Exit** - Close the application

### **Navigation**
- **Mouse**: Click buttons directly
- **Keyboard**: Use Alt + underlined letter (e.g., Alt+C for Company)
- **Arrow Keys**: Navigate between buttons
- **Enter**: Activate highlighted button
- **Escape**: Close dialogs or exit application

---

## 🏢 **Company Management**

### **Adding Companies**

1. **Access Company Menu**
   - Click "Manage Company" or press Alt+C
   - Select "Add Company" or press Alt+A

2. **Fill Company Information**
   - **Company Name**: Full company name (e.g., "Reliance Industries Ltd")
   - **Stock Code**: Trading symbol (e.g., "RELIANCE")
   - **ISIN**: International Securities Identification Number
   - **Exchange**: Select NSE or BSE

3. **Submit**
   - Click "Submit" or press Enter
   - Confirmation message will appear

### **Updating Companies**

1. **Select "Update Company"** from Company Menu
2. **Choose company** from the list
3. **Modify details** as needed
4. **Save changes**

### **Bulk Company Entry**

For adding multiple companies efficiently:
1. **Select "Bulk Entry Company"**
2. **Use the bulk entry interface** (streamlined for multiple entries)
3. **Validate and submit** all entries

---

## 💹 **Trade Management**

### **Recording Trades**

#### **Step 1: Contract Information**
- **Contract Number**: Unique identifier for the trading session
- **Trade Date**: Date of the trade
- **Settlement Number**: Exchange settlement number
- **Settlement Date**: Settlement date
- **Number of Trades**: How many trades in this contract

#### **Step 2: Company Selection**
- **Select Company**: Choose from dropdown (with auto-completion)
- **ISIN**: Automatically populated from company data
- **Trade Type**: Select BUY or SELL

#### **Step 3: Trade Details**
- **Quantity Trade**: Total quantity being traded
- **Order Number**: Exchange order number
- **Order Date**: Date order was placed
- **Trade Number**: Exchange trade number
- **Quantity EO**: Quantity for this execution order

#### **Step 4: Financial Information**
- **Rate EO**: Price per share (automatically formatted to 2 decimals)
- **Brokerage Unit EO**: Calculated automatically
- **Net Rate EO**: Rate + brokerage
- **Net Total EO**: Quantity × Net Rate

#### **Step 5: Exchange Selection**
- **NSE** or **BSE**: Choose the exchange

### **Multiple Trades per Contract**

Finance Manager supports multiple trades within a single contract:
1. **Complete first trade** entry
2. **System prompts** for next trade
3. **Continue until** all trades entered
4. **Final calculations** performed automatically

---

## 💰 **Financial Calculations**

### **Automatic Calculations**

Finance Manager automatically calculates:

#### **Price Calculations**
- **Weighted Average Price (WAP)**: 4 decimal precision
- **Brokerage Per Share**: Rate × Brokerage percentage
- **Lot Price**: WAP × Quantity
- **Total Brokerage**: Lot Price × Brokerage rate

#### **Charges and Levies**
- **Exchange Charges (ETC)**: Different rates for NSE/BSE
- **SEBI Charges**: Securities and Exchange Board charges
- **GST**: Goods and Services Tax on brokerage and charges
- **STT**: Securities Transaction Tax
- **Stamp Duty**: State stamp duty charges
- **IGST**: Integrated GST (if applicable)
- **Sell Charges**: Additional charges for sell transactions

#### **Net Calculations**
- **BUY Transactions**: Lot Price + All Charges
- **SELL Transactions**: Lot Price - All Charges

### **Precision Formatting**

- **Rate EO**: Automatically rounds to 2 decimal places on focus-out
- **WAP**: Formats to 4 decimal places with cascading updates
- **All Financial Fields**: Appropriate decimal precision maintained

### **Cascading Updates**

When you change the Weighted Average Price:
- **Brokerage Per Share** updates automatically
- **Lot Price** recalculates
- **Lot Brokerage** adjusts
- **All dependent fields** update in real-time

---

## 🗄️ **Data Management**

### **Database Structure**

Your portfolio data is organized in these tables:
- **Stocks**: Company master data
- **Contracts**: Trading contract information
- **Transactions**: Individual trade records
- **Exchange Orders**: Detailed order information

### **Database Location**

FinanceManager/Stocks/StockData/myfolio.db




### **Backup Recommendations**

**Daily Backup**: Copy the database file
```bash
copy "Stocks\StockData\myfolio.db" "Backup\myfolio_YYYYMMDD.db"


**Weekly Backup**: Create dated copies
**Before Major Updates**: Always backup first

### **Data Integrity**

Finance Manager ensures data integrity through:
- **Validation checks** on all inputs
- **Transaction rollback** on errors
- **Foreign key constraints** in database
- **Automatic calculations** prevent manual errors

---

## ⌨️ **Keyboard Shortcuts**

### **Global Shortcuts**
- **Alt + C**: Company Management
- **Alt + T**: Transaction Management
- **Alt + D**: Create Database
- **Alt + M**: Maintenance
- **Alt + R**: Reports
- **Alt + X**: Exit Application
- **Escape**: Close current dialog/exit

### **Dialog Navigation**
- **Tab**: Move to next field
- **Shift + Tab**: Move to previous field
- **Enter**: Submit form/activate button
- **Escape**: Cancel/close dialog
- **Arrow Keys**: Navigate between buttons

### **Company Menu**
- **Alt + A**: Add Company
- **Alt + U**: Update Company
- **Alt + R**: Remove Company
- **Alt + B**: Bulk Entry
- **Alt + P**: Previous Menu

### **Trade Menu**
- **Alt + A**: Add Trade
- **Alt + R**: Remove Trade
- **Alt + U**: Update Trade
- **Alt + P**: Previous Menu







### **Section 2: Advanced Features**

```markdown
---

## 🚀 **Advanced Features**

### **Multi-Trade Contracts**

For complex trading sessions:
1. **Set "Number of Trades"** to desired count
2. **Enter first trade** completely
3. **System guides** you through remaining trades
4. **Automatic validation** ensures quantities match
5. **Final calculations** include all trades

### **Smart Form Behavior**

- **Auto-completion**: Company names with keyboard navigation
- **Field Dependencies**: Related fields update automatically
- **Validation**: Real-time input checking
- **Focus Management**: Logical tab order and focus handling

### **Error Recovery**

If something goes wrong:
- **Validation errors**: Clear messages and focus on problem field
- **Database errors**: Automatic rollback prevents data corruption
- **Calculation errors**: Graceful handling with user notification

### **Performance Tips**

- **Close unused dialogs**: Improves responsiveness
- **Regular database maintenance**: Keep performance optimal
- **Backup before bulk operations**: Safety first
- **Use keyboard shortcuts**: Faster navigation

---

## 🔧 **Configuration**

### **VS Code Integration**

If using VS Code:
- **Workspace settings** pre-configured
- **Debug configurations** available
- **Python interpreter** automatically detected
- **Extensions recommended** for development

### **Customization Options**

Current version supports:
- **Exchange selection** (NSE/BSE)
- **Brokerage rates** (configured in constants)
- **Tax rates** (configured in constants)

Future versions will include:
- **User preferences**
- **Custom brokerage rates**
- **Personalized themes**
- **Custom reports**

---

## 🆘 **Getting Help**

- **Tooltips**: Hover over fields for help
- **Validation messages**: Clear error descriptions
- **Log files**: Check `logs/stock_portfolio.log` for technical issues
- **Wiki**: Comprehensive documentation
- **GitHub Issues**: Report bugs or request features

---

## 📚 **Related Pages**

- **[Getting Started](Getting-Started)** - Installation and first steps
- **[FAQ](FAQ)** - Common questions and answers
- **[Troubleshooting](Troubleshooting)** - Problem resolution
- **[Developer Guide](Developer-Guide)** - Code and development info

---

**🎯 Master these features and you'll be managing portfolios like a pro!**







