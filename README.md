# 💰 FinTrack – Personal Finance Tracker

A full-stack web application designed to help users manage their personal finances by tracking income, expenses, budgets, and spending patterns through an interactive dashboard.

## 🚀 Features

- **User Authentication:** Secure registration and login using JWT authentication and BCrypt password encryption.
- **Income Management:** Add, edit, delete, and categorize income transactions.
- **Expense Management:** Track expenses with categories such as Food, Rent, Shopping, and Transportation.
- **Transaction History:** View, filter, and sort financial transactions by date, category, and type.
- **Financial Dashboard:** Monitor total income, expenses, and available balance.
- **Data Visualization:** Interactive pie charts and bar charts for category-wise expenses and monthly financial trends.
- **Budget Management:** Set monthly budgets and monitor spending limits.
- **Responsive UI:** Mobile-friendly interface built with React.js and Tailwind CSS.

## 🛠️ Tech Stack

| Technology          | Purpose                    |
| ------------------- | -------------------------- |
| React.js            | Frontend development       |
| Tailwind CSS        | UI styling                 |
| Java                | Backend programming        |
| Spring Boot         | REST API development       |
| Spring Security     | Security and authorization |
| JWT                 | Authentication             |
| BCrypt              | Password encryption        |
| MongoDB             | Database                   |
| Spring Data MongoDB | Database integration       |
| Recharts            | Data visualization         |
| Axios               | API integration            |
| Git & GitHub        | Version control            |

## 📂 Project Structure

```text
FinTrack/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── services/
│   │   └── utils/
│   └── package.json
│
├── backend/
│   ├── src/main/java/
│   │   └── com/finance/tracker/
│   │       ├── controller/
│   │       ├── service/
│   │       ├── repository/
│   │       ├── model/
│   │       ├── dto/
│   │       ├── security/
│   │       └── config/
│   └── pom.xml
│
└── README.md
```

## ⚙️ Application Workflow

1. Users register and log in securely.
2. JWT authentication protects user-specific APIs.
3. Users add and manage income and expense transactions.
4. Transaction details are stored in MongoDB.
5. The dashboard calculates income, expenses, and balance.
6. Interactive charts display financial trends.
7. Users manage monthly budgets and monitor spending.

## 🔐 Security

- JWT-based authentication.
- BCrypt password encryption.
- Protected REST API endpoints.
- User-specific transaction access.
- Environment variables for sensitive configuration.

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/FinTrack.git
cd FinTrack
```

### 2. Backend Setup

- Open the backend folder in Eclipse&#x20;
- Configure MongoDB connection in `application.properties`.
- Set JWT secret using environment variables.
- Run the Spring Boot application.

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 4. Environment Configuration

Configure the required environment variables:

```env
MONGODB_URI=your_mongodb_connection
JWT_SECRET=your_secure_jwt_secret
```

Never commit actual secrets or credentials to GitHub.

## 📊 Future Enhancements

- Recurring transactions.
- CSV and PDF export.
- Monthly financial reports.
- Email budget notifications.
- Dark and light mode.
- Multi-currency support.

## 👨‍💻 Developer

**FinTrack – Personal Finance Tracker**

Developed using React.js, Java Spring Boot, and MongoDB.

