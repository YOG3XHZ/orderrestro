# Order Restro

Order Restro is a restaurant automation system that connects customers, waiters, the kitchen and management, from placing an order to settling the bill.

## Features

- **Digital menu:** browse dishes by category, with prices and availability.
- **Order management:** create, update and track orders by table or takeaway.
- **Kitchen display:** incoming orders appear for kitchen staff with live status.
- **Table management:** see which tables are free, occupied or reserved.
- **Billing and payments:** generate bills with taxes and discounts, and record payments.
- **Inventory:** track stock and flag items that are running low.
- **Reports:** view daily sales, popular dishes and order history.

## User roles

| Role | Can do |
|---|---|
| Admin / Manager | Manage menu, staff, inventory and reports |
| Waiter | Take orders and manage tables |
| Kitchen staff | View orders and update preparation status |
| Cashier | Generate bills and record payments |
| Customer | Browse the menu and place orders |

## Order flow

`Placed → Accepted → Preparing → Ready → Served → Paid`

## Tech stack

> Replace with your actual stack.

- **Frontend:** `<framework>`
- **Backend:** `<framework>`
- **Database:** `<database>`
- **Authentication:** `<method>`

## Getting started

### Prerequisites

- Git
- `<runtime and version>`
- `<database and version>`

### Installation

```bash
git clone https://github.com/<your-username>/order-restro.git
cd order-restro
<install command>
```

### Configuration

Create a `.env` file in the project root:

```env
PORT=3000
DATABASE_URL=<your-database-url>
JWT_SECRET=<your-secret-key>
```

Do not commit `.env` to version control.

### Run

```bash
<run command>
```

Then open `http://localhost:3000`.

## Project structure

> Adjust to match your repository.

```
order-restro/
├── client/        # Frontend
├── server/        # Backend API
├── database/      # Schema and migrations
├── .env.example
└── README.md
```

## Roadmap

- [ ] QR code table ordering
- [ ] Online payment integration
- [ ] Multi-branch support
- [ ] Sales analytics dashboard

## Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request.

## License

`<license name>`. See the `LICENSE` file for details.

## Contact

`<your name>` · `<your email>`
