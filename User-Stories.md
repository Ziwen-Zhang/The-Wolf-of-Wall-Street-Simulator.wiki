## User Stories

### Landing Page
- Upon logging in, the user should see:
  - A chart of their investing history and their buying power.
  - A transaction history
  - At the top of the page, there will be a **navigation bar**:
    - A **search bar** in the center.
    - A **user icon** on the right, with a **message icon** to the left of the user icon.
    - Upon clicking the **message icon**, a modal will pop up showing all notifications.
  - On the left of the message icon, there will be **Watchlist** and **Stocks** icon

---

### Stocks
- Upon clicking on the **Stocks** tab:
  - A list of all stock names and their prices will be displayed on the left side.
  - Clicking on a stock will open the **Stock Detail Page**.
- The **Stock Detail Page** will include:
  - A **live chart** showing the price history.
  - Below the chart, there will be a section with detailed information about the stock, including:
    - A description.
    - Price per share.
    - Current user's number of shares held.
    - Transaction history.
    - User's total earnings from this stock.
  - On the right side of the detail page:
    - A **form** for buying/selling stocks, which requires:
      - Number of shares.
      - Buy/Sell selection.
      - An optional **limit price** (to make the trade when the price hits the desired value).
    - An **Add to Watchlist** button next to the stock's name to add or remove the stock from the watchlist.

---

### Watchlist
- Upon clicking on the **Watchlist** icon:
  - All saved stocks will be displayed in a list of rows.
  - each row will include
    - current price
    - Highest price Today
    - Lowest price Today
    - Your number of shares(if the user has)
    - your price when purchased
    - Total worth
    - Total Earning
  - Clicking on one of the stocks will open its **Stock Detail Page**.
    - The detail page is identical to the All Stocks page but includes a Watchlist inicator above the Stock names on the left sidebar
