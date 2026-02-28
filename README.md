# Bank of Ghana - Digital Banking Platform

A modern, responsive digital banking website for the Bank of Ghana with a complete business account management system.

## Features

✨ **Key Features:**
- 🔐 Secure Login Page with authentication
- 📊 Interactive Dashboard with account overview
- 💳 Account Management (Business Account)
- 📈 Transaction History with detailed records
- ⚙️ Settings and Account Information
- 📱 Responsive Design (Desktop & Mobile)
- 💾 Local Storage for data persistence

## Default Business Account

**Account Name:** National Lottery Authority
**Username:** NLA590win
**Password:** Apex2026!
**Account Number:** NG-NLA-590-2026
**Account Type:** Business Account
**Initial Balance:** GHS 1,000,000
**Currency:** Ghana Cedis (GHS)

## Technology Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Storage:** Browser LocalStorage
- **Design:** Responsive Grid Layout
- **Color Scheme:** Gold & Navy (Bank of Ghana brand colors)

## Project Structure

```
bank-of-ghana-website/
├── index.html           # Main HTML file
├── css/
│   └── style.css       # Complete styling
├── js/
│   └── app.js          # Application logic
├── package.json        # Project metadata
└── README.md          # This file
```

## Getting Started

### Installation

1. Clone the repository:
```bash
git clone https://github.com/wantedbossdc-wq/bank-of-ghana-website.git
cd bank-of-ghana-website
```

2. Open in browser:
```bash
# Simply open index.html in your browser
# Or use a local server like Python's http.server:
python -m http.server 8000
# Then navigate to http://localhost:8000
```

## Usage

### Login
1. Open the website in your browser
2. Enter the default credentials:
   - **Username:** NLA590win
   - **Password:** Apex2026!
3. Click "Sign In"

### Dashboard Features
Once logged in, you can:
- **View Balance:** See the account balance on the dashboard
- **Check Transactions:** View complete transaction history
- **Account Details:** See account information and type
- **Navigation:** Switch between Dashboard, Accounts, Transactions, and Settings
- **Logout:** Safely logout from the account

## Transaction History

The National Lottery Authority account includes sample transactions:

1. **Initial Fund Transfer** - GHS 500,000 (Credit) - 2026-02-25
2. **Lottery Ticket Purchase** - GHS 50,000 (Debit) - 2026-02-26
3. **Prize Distribution Payment** - GHS 150,000 (Debit) - 2026-02-27
4. **Operating Fund Deposit** - GHS 700,000 (Pending) - 2026-02-28

## Features Breakdown

### 🔐 Authentication
- Username and password validation
- Secure session management using LocalStorage
- Error handling for invalid credentials
- "Remember Me" checkbox option
- Forgot Password link (placeholder)

### 📊 Dashboard
- Welcome greeting with user profile
- Quick view of account balance
- Account type information
- Total transaction count
- Recent transaction history table

### 💳 Account Management
- View all account details
- Display account number
- Show account balance
- Account type information
- Currency details

### 📈 Transaction History
- Chronological transaction listing
- Transaction type (Credit/Debit)
- Transaction descriptions
- Reference numbers
- Transaction status (Completed/Pending)
- Color-coded transactions for easy identification

### ⚙️ Settings
- Account information display
- User preferences area
- Account credentials summary

## Styling Highlights

### Color Scheme
- **Primary:** Gold (#d4af37) - Bank of Ghana official color
- **Secondary:** Navy (#1a1a2e) - Professional banking color
- **Accent:** Dark Blue (#16213e)
- **Success:** Green (#4caf50) - For credits
- **Error:** Red (#f44336) - For debits

### Responsive Design
- Mobile-first approach
- Flexible grid layouts
- Touch-friendly interface
- Optimized for all screen sizes

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Data Persistence

All data is stored in the browser's LocalStorage:
- Account credentials
- Transaction history
- User session information

**Note:** Data will persist across browser sessions but will be lost if browser data is cleared.

## Future Enhancements

- 💬 Add funds functionality
- 💸 Money transfer feature
- 📱 Mobile app version
- 📊 Advanced analytics
- 🔔 Notifications system
- 🔐 Two-factor authentication
- 📄 Account statements export
- 💳 Multiple account support

## Security Notes

⚠️ **Important:** This is a demonstration project. For production use:
- Implement backend API authentication
- Use encrypted connections (HTTPS)
- Store passwords securely (hashed and salted)
- Implement proper session management
- Use JWT or similar token-based auth
- Add CSRF protection
- Implement rate limiting

## Contributing

Feel free to fork, modify, and improve this project!

## License

MIT License - Feel free to use this project for personal and commercial purposes.

## Contact

**Developer:** wantedbossdc-wq
**Repository:** https://github.com/wantedbossdc-wq/bank-of-ghana-website

---

**Built with ❤️ for Bank of Ghana