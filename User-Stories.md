## User Stories

### Landing Page
- Upon logging in, the user should see:
  - A chart of their investing history and their buying power.
  - A transaction history
  - At the top of the page, there will be a **navigation bar**:
    - A **search bar** in the center.
    - A **user icon** on the right, with a **message icon** to the right of the user icon.
    - Upon clicking the **message icon**, a modal will pop up showing all notifications.
  - On the left side, there will be a **sidebar** that includes:
    - **Watchlist**
    - **Stocks**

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
- Upon clicking on the **Watchlist** tab:
  - All saved stocks will be displayed in a similar layout to the All Stocks page.
  - Clicking on one of the stocks will open its **Stock Detail Page**.
    - The detail page is identical to the All Stocks page but includes an additional option:
      - Below the trade form, users can set a **notification** to alert them when the stock hits a specific price.
