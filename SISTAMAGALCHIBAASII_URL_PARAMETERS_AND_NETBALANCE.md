# Sistamaa To'annoo Galii fi Baasii - URL Parameters & Net Balance Guide

**Financial Dashboard System | Income & Expense Management**

---

## Table of Contents
1. [URL Parameter Handling (Gocha URLii)](#url-parameter-handling)
2. [Net Balance Calculation (Herrega Haftee Guutuu)](#net-balance-calculation)
3. [Complete Code Reference](#complete-code-reference)
4. [Real-World Examples](#real-world-examples)

---

## URL Parameter Handling

### What is a URL Parameter?

A **URL parameter** is data passed through a URL using the `?` symbol. It allows you to:
- ✅ Share data across different browser sessions
- ✅ Send financial information via link
- ✅ Pre-populate dashboards with shared data

### Example URL Structure

```
https://example.com/sistamagalchibaasii.html?sharedSnapshot=eyJwYXltZW50cyI6W3si...
                                              ↑               ↑
                                         Parameter   Base64-encoded data
                                           name      (payments + expenses)
```

**Breaking it down:**
| Part | Example | Purpose |
|------|---------|---------|
| **Domain** | `https://example.com` | Website address |
| **File** | `/sistamagalchibaasii.html` | Dashboard filename |
| **Separator** | `?` | Signals start of parameters |
| **Parameter Name** | `sharedSnapshot` | Name of the data |
| **Parameter Value** | `eyJwYXltZW50cyI6...` | Encoded financial data |

---

## How Sharing Works: Complete Flow

### **Phase 1: Sender Generates Share Link**

```javascript
// User clicks "Qoodi (Share Link)" button
function shareDashboardLink() {
    // Step 1: Collect all financial data
    const dataToShare = { 
        payments: [
            { fullName: "Caaltuu Dunfa", phoneNumber: "0922334455", amount: "2500", status: "Kaffalameera" },
            { fullName: "Obbo Insaanii", phoneNumber: "0911001122", amount: "1500", status: "Kaffalameera" }
        ],
        expenses: [
            { title: "Kiraa Waajjiraa", amount: "1200", date: "2026-07-01" }
        ]
    };
    
    // Step 2: Convert to JSON string
    // Result: '{"payments":[{...},{...}],"expenses":[{...}]}'
    const jsonStr = JSON.stringify(dataToShare);
    
    // Step 3: Encode for safe URL transmission
    // - encodeURIComponent() → handles special characters like spaces, quotes
    // - unescape() → prepares for base64
    // - btoa() → converts to base64
    const encodedData = btoa(unescape(encodeURIComponent(jsonStr)));
    // Result: 'eyJwYXltZW50cyI6W3siZnVsbE5hbWUiOiJDYWFsdHV1IER1bmZhIi...'
    
    // Step 4: Build the shareable URL
    const shareUrl = `${window.location.origin}${window.location.pathname}?sharedSnapshot=${encodedData}`;
    // Result: 'https://example.com/sistamagalchibaasii.html?sharedSnapshot=eyJwYXl...'
    
    // Step 5: Copy to clipboard
    navigator.clipboard.writeText(shareUrl).then(() => {
        alert("Liinkii daashboordii keessanii milkiin gara 'clipboard' keessanitti koppii ta'eera!");
    });
}
```

**Sender's action sequence:**
```
1. Open dashboard → 2. Click "Share" → 3. URL copied → 4. Send via email/chat → 5. Someone opens link
```

---

### **Phase 2: Receiver Opens Shared Link**

When someone opens `https://example.com/sistamagalchibaasii.html?sharedSnapshot=eyJwYXl...`:

```javascript
window.addEventListener('DOMContentLoaded', () => {
    // Step 1: Parse the query string
    // URL: ...?sharedSnapshot=eyJwYXl...
    // This extracts: { sharedSnapshot: "eyJwYXl..." }
    const urlParams = new URLSearchParams(window.location.search);
    
    // Step 2: Get the 'sharedSnapshot' parameter value
    const sharedData = urlParams.get('sharedSnapshot');  // Gets: "eyJwYXl..."
    
    // Step 3: Check if the parameter exists
    if (sharedData) {
        try {
            // Step 4: Decode from base64
            // 'eyJwYXl...' → '{"payments":[...],"expenses":[...]}'
            const decodedStr = atob(sharedData);
            
            // Step 5: Handle special characters
            const fixedStr = decodeURIComponent(escape(decodedStr));
            
            // Step 6: Parse JSON to JavaScript object
            const decoded = JSON.parse(fixedStr);
            // Result: { payments: [...], expenses: [...] }
            
            // Step 7: Validate data structure
            if (decoded.payments && decoded.expenses) {
                // Step 8: Ask for permission
                if (confirm("Ragaa liinkii kanaan isiniif qoodame argitaniittu. Sistama keessan irratti fe'uu ni barbaadduu?")) 
                {
                    // User clicked "YES"
                    
                    // Step 9: Replace local data
                    payments = decoded.payments;
                    expenses = decoded.expenses;
                    
                    // Step 10: Save to localStorage
                    localStorage.setItem('payments', JSON.stringify(payments));
                    localStorage.setItem('expenses', JSON.stringify(expenses));
                    
                    // Step 11: Clean the URL (remove ?sharedSnapshot=...)
                    window.history.replaceState({}, document.title, window.location.pathname);
                }
            }
        } catch (err) { 
            console.error(err); 
        }
    }
    
    // Step 12: Render dashboard with data
    filterAndRender();
});
```

---

## Net Balance Calculation

### What is Net Balance (Haftee Guutuu)?

**Net Balance** = **Total Income (Galii Guutuu)** − **Total Expenses (Baasii Guutuu)**

```
If Income = 2,500 ETB and Expenses = 1,200 ETB
Then Net Balance = 2,500 - 1,200 = +1,300 ETB ✅ (Surplus)

If Income = 1,000 ETB and Expenses = 1,500 ETB
Then Net Balance = 1,000 - 1,500 = -500 ETB ⚠️ (Deficit)
```

### Calculation Code

```javascript
function filterAndRender() {
    let sumIncome = 0;      // Total from all payments
    let sumExpenses = 0;    // Total from all expenses
    
    // Loop through payments
    payments.forEach((p) => {
        if (p.status === 'Kaffalameera') {  // Only count paid payments
            sumIncome += Number(p.amount);
        }
    });
    
    // Loop through expenses
    expenses.forEach((e) => {
        sumExpenses += Number(e.amount);
    });
    
    // Calculate net balance
    const netBalanceVal = sumIncome - sumExpenses;
    
    // Display total income
    document.getElementById('totalIncome').innerText = 
        sumIncome.toLocaleString() + " ETB";
    // Example: "2,500 ETB"
    
    // Display total expenses
    document.getElementById('totalExpenses').innerText = 
        sumExpenses.toLocaleString() + " ETB";
    // Example: "1,200 ETB"
    
    // Display net balance with conditional formatting
    const netBalanceEl = document.getElementById('netBalance');
    
    // Show + for positive, - for negative
    netBalanceEl.innerText = 
        (netBalanceVal >= 0 ? "+" : "") + 
        netBalanceVal.toLocaleString() + " ETB";
    // Examples: "+1,300 ETB" or "-500 ETB"
    
    // Color: Green for positive, Red for negative
    netBalanceEl.className = netBalanceVal >= 0 
        ? "mb-0 text-success fw-bold mt-1"   // Green
        : "mb-0 text-danger fw-bold mt-1";   // Red
}
```

### Display Example

```html
<!-- HTML Structure -->
<h3 class="mb-0 fw-bold mt-1" id="netBalance">+1,300 ETB</h3>
<!--                                              ↑
                                    Positive = Green
                                    Negative = Red
-->
```

---

## Complete Code Reference

### Helper Functions

```javascript
// ========== URLSearchParams API Reference ==========

// Get current URL parameters
const params = new URLSearchParams(window.location.search);
// Example URL: https://example.com/page?sharedSnapshot=abc&user=john
// Result: URLSearchParams { sharedSnapshot: "abc", user: "john" }

// Get a specific parameter
params.get('sharedSnapshot')  // Returns: "abc"
params.get('user')            // Returns: "john"
params.get('missing')         // Returns: null

// Check if parameter exists
params.has('sharedSnapshot')  // Returns: true
params.has('notThere')        // Returns: false

// Iterate all parameters
for (const [key, value] of params) {
    console.log(`${key}: ${value}`);
    // Output:
    // sharedSnapshot: abc
    // user: john
}

// ========== Base64 Encoding/Decoding ==========

// Encode to Base64
const text = '{"payments":[{"fullName":"Caaltuu"}]}';
const encoded = btoa(unescape(encodeURIComponent(text)));
// Result: "eyJwYXltZW50cyI6W3siZnVsbE5hbWUiOiJDYWFsdHV1In1dfQ=="

// Decode from Base64
const decoded = JSON.parse(decodeURIComponent(escape(atob(encoded))));
// Result: { payments: [{ fullName: "Caaltuu" }] }

// ========== Window History Manipulation ==========

// Clean URL by removing query parameters
window.history.replaceState({}, document.title, window.location.pathname);
// Changes: https://example.com/page?shared=...
// To:      https://example.com/page
```

---

## Real-World Examples

### **Example 1: Basic Share & Import**

**Scenario:** Manager (Abba Waajjiraa) shares department finances with staff

**Step 1: Manager prepares data**
```javascript
// Manager's current data
payments = [
    { fullName: "Caaltuu Dunfa", amount: "2500", status: "Kaffalameera" },
    { fullName: "Hirpo Jima", amount: "1800", status: "Kaffalameera" }
];
expenses = [
    { title: "Kiraa Waajjiraa", amount: "1200", date: "2026-07-01" }
];
// Total Income: 4,300 ETB
// Total Expenses: 1,200 ETB
// Net Balance: +3,100 ETB
```

**Step 2: Manager clicks "Share"**
```
Generated URL:
https://company.com/sistamagalchibaasii.html?sharedSnapshot=eyJwYXltZW50cyI6W3siZnVsbE5hbWUiOiJDYWFsdHV1IER1bmZhIiwiYW1vdW50IjoiMjUwMCIsInN0YXR1cyI6IkthZmZhbGFtZWVyYSJ9LHsiZnVsbE5hbWUiOiJIaXJwbyBKaW1hIiwiYW1vdW50IjoiMTgwMCIsInN0YXR1cyI6IkthZmZhbGFtZWVyYSJ9XSwiZXhwZW5zZXMiOlt7InRpdGxlIjoiS2lyYWEgV2FhamppcmFhIiwiYW1vdW50IjoiMTIwMCIsImRhdGUiOiIyMDI2LTA3LTAxIn1dfQ==
```

**Step 3: Staff member opens link**
```
✅ Confirmation dialog: "Do you want to import this financial data?"
✅ They click "OK"
✅ Their dashboard now shows:
   • Total Income: 4,300 ETB
   • Total Expenses: 1,200 ETB
   • Net Balance: +3,100 ETB
```

---

### **Example 2: URL Parameter Extraction (Technical)**

**Shared URL:**
```
https://example.com/sistamagalchibaasii.html?sharedSnapshot=eyJwYXl...
```

**JavaScript parsing:**
```javascript
// Browser receives URL with query string
console.log(window.location.search);
// Output: "?sharedSnapshot=eyJwYXl..."

// Create URLSearchParams object
const urlParams = new URLSearchParams(window.location.search);
// Now urlParams contains: { sharedSnapshot: "eyJwYXl..." }

// Extract the parameter
const encodedData = urlParams.get('sharedSnapshot');
// Result: "eyJwYXl..."

// Decode base64
const jsonStr = atob(encodedData);
// Result: '{"payments":[...],"expenses":[...]}'

// Parse JSON
const data = JSON.parse(jsonStr);
// Result: { payments: [...], expenses: [...] }
```

---

### **Example 3: Net Balance in Different Scenarios**

**Scenario A: Positive Balance (Surplus)**
```
Paid Incomes:
  • Caaltuu: 1,500 ETB
  • Hirpo: 2,000 ETB
  Total Income: 3,500 ETB

Expenses:
  • Kiraa: 1,000 ETB
  • Itti Fedhii: 500 ETB
  Total Expenses: 1,500 ETB

Net Balance = 3,500 - 1,500 = +2,000 ETB ✅ GREEN
```

**Scenario B: Negative Balance (Deficit)**
```
Paid Incomes:
  • Caaltuu: 1,000 ETB
  Total Income: 1,000 ETB

Expenses:
  • Kiraa: 1,500 ETB
  • Itti Fedhii: 800 ETB
  Total Expenses: 2,300 ETB

Net Balance = 1,000 - 2,300 = -1,300 ETB ⚠️ RED
```

**Scenario C: Balanced (Break-even)**
```
Paid Incomes: 2,000 ETB
Total Expenses: 2,000 ETB

Net Balance = 2,000 - 2,000 = 0 ETB ⚠️ YELLOW/NEUTRAL
```

---

## Data Structure Reference

### Payment Object
```javascript
{
    fullName: "Caaltuu Dunfa",        // Person's full name
    phoneNumber: "0922334455",        // Contact number
    address: "Adama",                 // Location
    amount: "2500",                   // Amount in ETB
    reason: "Ji'a Guraandhala",       // Reason for payment
    status: "Kaffalameera"            // "Kaffalameera" or "Hin Kaffalamne"
}
```

### Expense Object
```javascript
{
    title: "Kiraa Waajjiraa",         // Expense name
    amount: "1200",                   // Amount in ETB
    date: "2026-07-01"                // Date of expense
}
```

### Shared Data Structure
```javascript
{
    payments: [
        { fullName: "...", amount: "...", ... },
        { fullName: "...", amount: "...", ... }
    ],
    expenses: [
        { title: "...", amount: "...", date: "..." },
        { title: "...", amount: "...", date: "..." }
    ]
}
```

---

## Key Concepts Summary

| Concept | Definition | Example |
|---------|-----------|---------|
| **URL Parameter** | Data passed via URL query string | `?sharedSnapshot=eyJwYXl...` |
| **Base64 Encoding** | Safe encoding method for URLs | `JSON → Base64 → URL` |
| **URLSearchParams** | JavaScript API to parse query strings | `new URLSearchParams(window.location.search)` |
| **Net Balance** | Income minus Expenses | `2,500 - 1,200 = +1,300` |
| **localStorage** | Browser storage that persists data | `localStorage.setItem('payments', ...)` |
| **Confirmation Dialog** | User permission before importing data | `confirm("Import data?")` |

---

## Troubleshooting

### Issue: "Data too large to share"
**Solution:** The combined payments + expenses data exceeds URL size limits (typically 2,000-2,048 characters). Delete some old records before sharing.

### Issue: Link doesn't import data
**Solution:** 
1. Check the URL contains `?sharedSnapshot=...`
2. Click "OK" on the confirmation dialog
3. Check browser console for errors: `F12 → Console`

### Issue: Data appears but balance is wrong
**Solution:** Ensure payment status is set to "Kaffalameera" (paid). Only paid payments count toward income.

---

## File Location

This application is located at:  
`sistamagalchibaasii.html`

To use:
1. Save the HTML file
2. Open in web browser
3. Use locally or host on a web server

---

**Created by:** Bahiru Altaye  
**Language:** Oromo (Afaan Oromo) + English  
**Year:** 2026  
**Last Updated:** 2026-07-18
