# uAgent Marketplace Management

This repository implements a **Marketplace Management system** using four agents:

- **`User` Agent** – Interface for the user. Allows selecting between:  
  - Requesting the best product offer (`BOA` agent)  
  - Performing Market Basket Analysis (`MBA` agent)  
  - Handling invoice-related tasks (`IVM` agent`)  

- **`BOA` (Best Offer Analysis) Agent** – Receives a product name from the `User` agent, calculates the best offer considering discounts, and returns the lowest effective price.  

- **`MBA` (Market Basket Analysis) Agent** – Receives minimum support, confidence, and lift values from the `User` agent, processes `Groceries_dataset.csv`, and returns Apriori association rules with support, confidence, and lift metrics.  

- **`IVM` (Invoice and Mailing) Agent** – Manages invoice-related operations such as creating new invoices, retrieving all invoices, or fetching invoices by ID. Interacts with:  
  - **Invoice API:** `invoice-api1.p.rapidapi.com`  
  - **Mail API:** `send-mail-serverless.p.rapidapi.com`  
  to generate and send invoices via email.  

---

## Getting Started

### Step 1: Obtain API Keys

**Invoice API**  
1. Visit [Invoice API on RapidAPI](https://rapidapi.com/streamifyworld/api/invoice-api1)  
2. Sign up if you don’t have an account  
3. Subscribe to the API (free tier available)  
4. Copy your `x-rapidapi-key` from the headers  

**Mail API**  
1. Visit [Send Mail Serverless API on RapidAPI](https://rapidapi.com/firebese-firebese-default/api/send-mail-serverless)  
2. Sign up if needed  
3. Subscribe to the API (free tier available)  
4. Copy your `x-rapidapi-key` from the headers  

---

### Step 2: Configure API Keys and File Paths

1. **Set API Keys:**  
   - Open the agent scripts and replace `INVOICE_API_KEY` and `MAIL_API_KEY` with your keys.  

2. **Set File Paths:**  
   - Ensure CSV file paths (e.g., `MARKET_BASKET_CSV_PATH`, `COMPILED_CSV_PATH`) are correctly set.  

3. **Verify Agent Endpoints:**  
   - Ensure endpoints for `BOA`, `MBA`, `IVM`, and `User` agents match your configuration.  

---

### Step 3: Run the Project

**Agents**  
```bash
cd AgentsFinal
python Agentcode.py
```

## Flask Frontend Project
1. Install Requirements.txt
2. Run boa_agent.py, mba_agent.py and ivm_agent.py before running App.py