# ❓ Frequently Asked Questions (FAQ)

Quick answers to common questions about Finance Manager.

---

## 📋 **Table of Contents**

1. [General Questions](#general-questions)
2. [Installation & Setup](#installation--setup)
3. [Using the Application](#using-the-application)
4. [Financial Calculations](#financial-calculations)
5. [Data Management](#data-management)
6. [Troubleshooting](#troubleshooting)
7. [Development & Customization](#development--customization)

---

## 🎯 **General Questions**

### **Q: What is Finance Manager?**
**A:** Finance Manager is a desktop application for managing stock portfolios. It helps you track investments, record trades, calculate costs, and manage your portfolio with professional-grade precision.

### **Q: Who should use Finance Manager?**
**A:** Perfect for:
- Individual investors managing personal portfolios
- Portfolio managers handling client investments
- Financial professionals needing precise calculations
- Students learning portfolio management
- Anyone wanting professional stock tracking

### **Q: Is Finance Manager free?**
**A:** Yes! Finance Manager is open-source software released under the MIT License. You can use, modify, and distribute it freely.

### **Q: What platforms does it support?**
**A:** Currently optimized for **Windows 10/11**. It's built with Python and Tkinter, so it may work on other platforms with some modifications.

### **Q: Do I need internet connection?**
**A:** No! Finance Manager works completely offline. All data is stored locally in an SQLite database on your computer.

---

## 🔧 **Installation & Setup**

### **Q: What do I need to install Finance Manager?**
**A:** You need:
- Windows 10 or later
- Python 3.8 or higher
- 4GB RAM minimum (8GB recommended)
- 100MB free disk space

### **Q: How do I install Python?**
**A:** Download from [python.org](https://python.org/downloads/). During installation, make sure to check "Add Python to PATH".

### **Q: The installation failed. What should I do?**
**A:** Check these common issues:
1. Python not in PATH - reinstall Python with PATH option
2. Virtual environment issues - delete `.venv` folder and recreate
3. Permission issues - run command prompt as administrator
4. Antivirus blocking - temporarily disable and retry

### **Q: Can I use VS Code?**
**A:** Yes! Finance Manager includes complete VS Code configuration. Just open the `.code-workspace` file and install recommended extensions.

### **Q: Where is my data stored?**
**A:** Your portfolio data is stored in `FinanceManager/Stocks/StockData/myfolio.db`. This SQLite database contains all your companies, trades, and transactions.

---

## 💹 **Using the Application**

### **Q: How do I start using Finance Manager?**
**A:** Follow these steps:
1. Run the application
2. Click "Create Database" (first time only)
3. Add companies using "Manage Company"
4. Record trades using "Manage Transaction"

### **Q: Can I add the same company multiple times?**
**A:** No, each company should be added only once. Use "Update Company" to modify existing company information.

### **Q: What's the difference between Contract, Transaction, and Exchange Order?**
**A:**
- **Contract**: A trading session (can contain multiple trades)
- **Transaction**: Individual trade within a contract
- **Exchange Order**: Detailed order information for each trade

### **Q: Can I record multiple trades in one contract?**
**A:** Yes! Set "Number of Trades" to the desired count, and Finance Manager will guide you through entering each trade.

### **Q: How do I delete a trade?**
**A:** Use "Manage Transaction" → "Remove Trade". Select the trade you want to delete from the list.

---

## 💰 **Financial Calculations**

### **Q: How accurate are the financial calculations?**
**A:** Very accurate! Finance Manager uses:
- 2 decimal precision for Rate EO
- 4 decimal precision for Weighted Average Price
- Professional-grade calculation algorithms
- Automatic rounding and formatting

### **Q: What charges are included in calculations?**
**A:** All major charges:
- Brokerage
- Exchange charges (ETC) - different for NSE/BSE
- SEBI charges
- GST on brokerage and charges
- Securities Transaction Tax (STT)
- Stamp duty
- IGST (if applicable)
- Sell charges (for sell transactions)

### **Q: Can I customize brokerage rates?**
**A:** Currently, brokerage rates are configured in the code constants. Future versions will include user-customizable rates.

### **Q: Why do calculations change when I modify WAP?**
**A:** Finance Manager uses cascading calculations. When you change the Weighted Average Price, it automatically updates:
- Brokerage Per Share
- Lot Price
- Lot Brokerage
- All dependent financial fields

### **Q: How is net amount calculated?**
**A:**
- **BUY**: Net Amount = Lot Price + All Charges
- **SELL**: Net Amount = Lot Price - All Charges

---

## 🗄️ **Data Management**

### **Q: How do I backup my data?**
**A:** Copy the database file:

copy "Stocks\StockData\myfolio.db" 
"your_backup_location\myfolio_backup.db"

Do this regularly, especially before major updates.

### **Q: How do I restore from backup?**
**A:** Replace the current database with your backup:
1. Close Finance Manager
2. Copy your backup file over the current `myfolio.db`
3. Restart Finance Manager

### **Q: Can I export data to Excel/CSV?**
**A:** Not in the current version, but this feature is planned for future releases.

### **Q: My database is corrupted. What can I do?**
**A:** Try these steps:
1. Restore from your latest backup
2. Use SQLite repair tools
3. Create a new database and re-enter data
4. Contact support through GitHub issues

---

## 🔧 **Troubleshooting**

### **Q: The application won't start. What should I do?**
**A:** Check these common issues:
1. Python installation - run `python --version`
2. Dependencies - run `pip install -r requirements.txt`
3. Working directory - ensure you're in the FinanceManager folder
4. Virtual environment - activate with `.venv\Scripts\activate`

### **Q: I get a "Module not found" error.**
**A:** This usually means:
1. Virtual environment not activated
2. Dependencies not installed
3. Python path issues
Solution: Activate virtual environment and reinstall requirements.

### **Q: Calculations seem wrong. What could be the issue?**
**A:** Verify:
1. All input values are correct
2. Exchange selection (NSE vs BSE affects charges)
3. Trade type (BUY vs SELL)
4. Check the logs in `logs/stock_portfolio.log`

### **Q: The interface is slow or unresponsive.**
**A:** Try:
1. Close unnecessary dialog windows
2. Restart the application
3. Check system resources (RAM, CPU)
4. Restart your computer if needed

---

## 👨‍💻 **Development & Customization**

### **Q: Can I modify the source code?**
**A:** Absolutely! Finance Manager is open-source. Fork the repository, make changes, and contribute back if you'd like.

### **Q: How do I add new features?**
**A:** See the [Developer Guide](Developer-Guide) for detailed information about the code structure and development setup.

### **Q: Can I change the brokerage rates?**
**A:** Currently, edit the constants in `config/globals.py`. Future versions will have user-configurable rates.

### **Q: How do I report bugs or request features?**
**A:** Use GitHub Issues:
- **Bug reports**: [Create bug report](https://github.com/dineshjk/FinanceManager/issues/new?template=bug_report.md)
- **Feature requests**: [Request feature](https://github.com/dineshjk/FinanceManager/issues/new?template=feature_request.md)

---

## 🆘 **Still Need Help?**

If your question isn't answered here:

1. **Check other Wiki pages**:
   - [Getting Started](Getting-Started) - Installation and setup
   - [User Manual](User-Manual) - Detailed usage guide
   - [Troubleshooting](Troubleshooting) - Problem resolution

2. **Search existing issues** on [GitHub](https://github.com/dineshjk/FinanceManager/issues)

3. **Create a new issue** with detailed information about your problem

4. **Check the logs** in `logs/stock_portfolio.log` for technical details

---

**💡 Tip: Bookmark this page for quick reference!**

