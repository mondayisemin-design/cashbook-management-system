# Cashbook Management System - Implementation Guide

## Phase 1: Project Setup (Week 1)

### 1.1 Environment Setup

```bash
# Clone repository
git clone https://github.com/mondayisemin-design/cashbook-management-system.git
cd cashbook-management-system

# Install dependencies
cd backend && npm install
cd ../frontend && npm install

# Create environment files
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Edit .env files with your configuration
```

### 1.2 Database Setup

```bash
# Using Docker
docker-compose up -d mysql

# Or manually
mysql -u root -p < backend/migrations/init.sql

# Run migrations
cd backend
npm run migrate
npm run seed
```

### 1.3 Development Server

```bash
# Terminal 1: Backend
cd backend
npm run dev
# Runs on http://localhost:5000

# Terminal 2: Frontend
cd frontend
npm run dev
# Runs on http://localhost:5173
```

---

## Phase 2: Authentication System (Week 2)

### 2.1 Backend Authentication Implementation

#### File: `backend/src/services/auth.service.js`

```javascript
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');
const db = require('../config/database');
const { AppError } = require('../utils/error');

class AuthService {
  // User Registration
  async register(userData) {
    const { email, password, firstName, lastName } = userData;

    // Check if user exists
    const existingUser = await db.query(
      'SELECT id FROM users WHERE email = ?',
      [email]
    );

    if (existingUser.length > 0) {
      throw new AppError('Email already registered', 400);
    }

    // Hash password
    const passwordHash = await bcrypt.hash(password, 10);

    // Create user
    const result = await db.query(
      'INSERT INTO users (email, password_hash, first_name, last_name) VALUES (?, ?, ?, ?)',
      [email, passwordHash, firstName, lastName]
    );

    return { id: result.insertId, email };
  }

  // User Login
  async login(email, password) {
    const users = await db.query(
      'SELECT id, email, password_hash, first_name, last_name FROM users WHERE email = ? AND is_active = 1',
      [email]
    );

    if (users.length === 0) {
      throw new AppError('Invalid credentials', 401);
    }

    const user = users[0];
    const isPasswordValid = await bcrypt.compare(password, user.password_hash);

    if (!isPasswordValid) {
      throw new AppError('Invalid credentials', 401);
    }

    // Get user roles and permissions
    const roles = await db.query(`
      SELECT r.id, r.role_name, GROUP_CONCAT(p.permission_name) as permissions
      FROM user_roles ur
      JOIN roles r ON ur.role_id = r.id
      LEFT JOIN role_permissions rp ON r.id = rp.role_id
      LEFT JOIN permissions p ON rp.permission_id = p.id
      WHERE ur.user_id = ?
      GROUP BY r.id
    `, [user.id]);

    // Generate tokens
    const accessToken = this.generateAccessToken(user, roles);
    const refreshToken = this.generateRefreshToken(user.id);

    // Update last login
    await db.query(
      'UPDATE users SET last_login = NOW() WHERE id = ?',
      [user.id]
    );

    return {
      accessToken,
      refreshToken,
      user: {
        id: user.id,
        email: user.email,
        firstName: user.first_name,
        lastName: user.last_name,
        roles: roles.map(r => r.role_name),
        permissions: roles[0]?.permissions?.split(',') || []
      }
    };
  }

  // Generate Access Token
  generateAccessToken(user, roles) {
    return jwt.sign(
      {
        sub: user.id,
        email: user.email,
        roles: roles.map(r => r.role_name),
        permissions: roles[0]?.permissions?.split(',') || [],
        iat: Math.floor(Date.now() / 1000),
        iss: 'cashbook-api'
      },
      process.env.JWT_SECRET,
      { expiresIn: '1h' }
    );
  }

  // Generate Refresh Token
  generateRefreshToken(userId) {
    return jwt.sign(
      {
        sub: userId,
        type: 'refresh',
        iat: Math.floor(Date.now() / 1000),
        iss: 'cashbook-api'
      },
      process.env.REFRESH_TOKEN_SECRET,
      { expiresIn: '7d' }
    );
  }

  // Verify Token
  verifyAccessToken(token) {
    try {
      return jwt.verify(token, process.env.JWT_SECRET);
    } catch (error) {
      throw new AppError('Invalid or expired token', 401);
    }
  }

  // Refresh Token
  async refreshToken(refreshToken) {
    const decoded = jwt.verify(refreshToken, process.env.REFRESH_TOKEN_SECRET);
    const users = await db.query('SELECT * FROM users WHERE id = ?', [decoded.sub]);
    
    if (users.length === 0) {
      throw new AppError('User not found', 404);
    }

    const user = users[0];
    const roles = await db.query(`
      SELECT r.id, r.role_name, GROUP_CONCAT(p.permission_name) as permissions
      FROM user_roles ur
      JOIN roles r ON ur.role_id = r.id
      LEFT JOIN role_permissions rp ON r.id = rp.role_id
      LEFT JOIN permissions p ON rp.permission_id = p.id
      WHERE ur.user_id = ?
      GROUP BY r.id
    `, [user.id]);

    const newAccessToken = this.generateAccessToken(user, roles);
    return { accessToken: newAccessToken };
  }
}

module.exports = new AuthService();
```

#### File: `backend/src/controllers/auth.controller.js`

```javascript
const authService = require('../services/auth.service');
const { successResponse, errorResponse } = require('../utils/response');
const { logger } = require('../utils/logger');

class AuthController {
  async register(req, res, next) {
    try {
      const { email, password, firstName, lastName } = req.body;
      const user = await authService.register({ email, password, firstName, lastName });
      
      logger.info(`New user registered: ${email}`);
      successResponse(res, user, 'User registered successfully', 201);
    } catch (error) {
      next(error);
    }
  }

  async login(req, res, next) {
    try {
      const { email, password } = req.body;
      const result = await authService.login(email, password);

      // Set HTTP-only cookie
      res.cookie('accessToken', result.accessToken, {
        httpOnly: true,
        secure: process.env.NODE_ENV === 'production',
        sameSite: 'strict',
        maxAge: 3600000 // 1 hour
      });

      res.cookie('refreshToken', result.refreshToken, {
        httpOnly: true,
        secure: process.env.NODE_ENV === 'production',
        sameSite: 'strict',
        maxAge: 604800000 // 7 days
      });

      logger.info(`User logged in: ${email}`);
      successResponse(res, result, 'Login successful');
    } catch (error) {
      next(error);
    }
  }

  async logout(req, res, next) {
    try {
      res.clearCookie('accessToken');
      res.clearCookie('refreshToken');
      
      logger.info(`User logged out: ${req.user.email}`);
      successResponse(res, null, 'Logout successful');
    } catch (error) {
      next(error);
    }
  }

  async refreshToken(req, res, next) {
    try {
      const refreshToken = req.cookies.refreshToken || req.body.refreshToken;
      
      if (!refreshToken) {
        throw new AppError('Refresh token not provided', 401);
      }

      const result = await authService.refreshToken(refreshToken);

      res.cookie('accessToken', result.accessToken, {
        httpOnly: true,
        secure: process.env.NODE_ENV === 'production',
        sameSite: 'strict',
        maxAge: 3600000
      });

      successResponse(res, result, 'Token refreshed');
    } catch (error) {
      next(error);
    }
  }

  async getCurrentUser(req, res, next) {
    try {
      const users = await db.query(
        'SELECT id, email, first_name, last_name FROM users WHERE id = ?',
        [req.user.sub]
      );

      if (users.length === 0) {
        throw new AppError('User not found', 404);
      }

      successResponse(res, users[0], 'Current user retrieved');
    } catch (error) {
      next(error);
    }
  }
}

module.exports = new AuthController();
```

### 2.2 Frontend Authentication

#### File: `frontend/src/store/slices/authSlice.js`

```javascript
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import { authAPI } from '../../services/api';

export const loginUser = createAsyncThunk(
  'auth/loginUser',
  async (credentials, { rejectWithValue }) => {
    try {
      const response = await authAPI.login(credentials.email, credentials.password);
      localStorage.setItem('user', JSON.stringify(response.data.user));
      return response.data;
    } catch (error) {
      return rejectWithValue(error.response?.data?.error?.message);
    }
  }
);

export const logoutUser = createAsyncThunk(
  'auth/logoutUser',
  async (_, { rejectWithValue }) => {
    try {
      await authAPI.logout();
      localStorage.removeItem('user');
      return null;
    } catch (error) {
      return rejectWithValue(error.response?.data?.error?.message);
    }
  }
);

const initialState = {
  user: localStorage.getItem('user') ? JSON.parse(localStorage.getItem('user')) : null,
  token: localStorage.getItem('accessToken') || null,
  isAuthenticated: !!localStorage.getItem('accessToken'),
  loading: false,
  error: null,
};

const authSlice = createSlice({
  name: 'auth',
  initialState,
  extraReducers: (builder) => {
    builder
      .addCase(loginUser.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(loginUser.fulfilled, (state, action) => {
        state.loading = false;
        state.user = action.payload.user;
        state.token = action.payload.accessToken;
        state.isAuthenticated = true;
      })
      .addCase(loginUser.rejected, (state, action) => {
        state.loading = false;
        state.error = action.payload;
      })
      .addCase(logoutUser.fulfilled, (state) => {
        state.user = null;
        state.token = null;
        state.isAuthenticated = false;
      });
  },
});

export default authSlice.reducer;
```

---

## Phase 3: Core Features Implementation (Weeks 3-4)

### 3.1 Chart of Accounts

#### File: `backend/src/services/account.service.js`

```javascript
const db = require('../config/database');
const { AppError } = require('../utils/error');

class AccountService {
  // Create Account
  async createAccount(companyId, accountData) {
    const {
      accountCode,
      accountName,
      accountType,
      debitCredit,
      parentAccountId,
      openingBalance
    } = accountData;

    // Check for duplicate account code
    const existing = await db.query(
      'SELECT id FROM chart_of_accounts WHERE company_id = ? AND account_code = ?',
      [companyId, accountCode]
    );

    if (existing.length > 0) {
      throw new AppError('Account code already exists', 400);
    }

    const result = await db.query(`
      INSERT INTO chart_of_accounts (
        company_id, account_code, account_name, account_type,
        debit_credit, parent_account_id, opening_balance, is_active
      ) VALUES (?, ?, ?, ?, ?, ?, ?, 1)
    `, [companyId, accountCode, accountName, accountType, debitCredit, parentAccountId, openingBalance]);

    return { id: result.insertId, ...accountData };
  }

  // Get Account Tree
  async getAccountTree(companyId, filters = {}) {
    const query = `
      SELECT 
        id, account_code, account_name, account_type, 
        debit_credit, parent_account_id, opening_balance, is_header
      FROM chart_of_accounts
      WHERE company_id = ? AND is_active = 1
      ${filters.type ? 'AND account_type = ?' : ''}
      ORDER BY account_code
    `;

    const params = [companyId];
    if (filters.type) params.push(filters.type);

    const accounts = await db.query(query, params);

    // Build tree structure
    return this.buildAccountTree(accounts);
  }

  // Build Account Tree
  buildAccountTree(accounts, parentId = null) {
    return accounts
      .filter(a => a.parent_account_id === parentId)
      .map(account => ({
        ...account,
        children: this.buildAccountTree(accounts, account.id)
      }));
  }

  // Get Account Balance
  async getAccountBalance(accountId, fromDate, toDate) {
    const result = await db.query(`
      SELECT 
        SUM(CASE WHEN debit_credit = 'debit' THEN debit_amount ELSE -credit_amount END) as balance
      FROM general_ledger
      WHERE account_id = ? AND transaction_date BETWEEN ? AND ?
    `, [accountId, fromDate, toDate]);

    return result[0].balance || 0;
  }
}

module.exports = new AccountService();
```

### 3.2 Double Entry Accounting

#### File: `backend/src/services/ledger.service.js`

```javascript
const db = require('../config/database');
const { AppError } = require('../utils/error');

class LedgerService {
  // Post Journal Entry (Double Entry)
  async postJournalEntry(entry) {
    const connection = await db.beginTransaction();

    try {
      const { companyId, transactionDate, description, lines, referenceId, referenceType } = entry;

      // Verify debit equals credit
      const totalDebit = lines.reduce((sum, l) => sum + (l.debitAmount || 0), 0);
      const totalCredit = lines.reduce((sum, l) => sum + (l.creditAmount || 0), 0);

      if (Math.abs(totalDebit - totalCredit) > 0.01) {
        throw new AppError('Debit and credit amounts do not match', 400);
      }

      // Post each line to general ledger
      for (const line of lines) {
        await connection.query(`
          INSERT INTO general_ledger (
            company_id, account_id, transaction_date, document_type,
            description, debit_amount, credit_amount, reference_id,
            reference_type, created_by
          ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        `, [
          companyId,
          line.accountId,
          transactionDate,
          entry.documentType || 'JOURNAL',
          description,
          line.debitAmount || 0,
          line.creditAmount || 0,
          referenceId,
          referenceType,
          entry.createdBy
        ]);
      }

      await connection.commit();
      return { success: true, message: 'Journal entry posted successfully' };
    } catch (error) {
      await connection.rollback();
      throw error;
    }
  }

  // Get General Ledger
  async getGeneralLedger(companyId, filters = {}) {
    let query = `
      SELECT 
        gl.id, gl.account_id, gl.transaction_date, gl.document_type,
        gl.document_number, gl.description, gl.debit_amount,
        gl.credit_amount, gl.reference_type, coa.account_code,
        coa.account_name, coa.account_type
      FROM general_ledger gl
      JOIN chart_of_accounts coa ON gl.account_id = coa.id
      WHERE gl.company_id = ?
    `;

    const params = [companyId];

    if (filters.accountId) {
      query += ' AND gl.account_id = ?';
      params.push(filters.accountId);
    }

    if (filters.fromDate && filters.toDate) {
      query += ' AND gl.transaction_date BETWEEN ? AND ?';
      params.push(filters.fromDate, filters.toDate);
    }

    if (filters.documentType) {
      query += ' AND gl.document_type = ?';
      params.push(filters.documentType);
    }

    query += ' ORDER BY gl.transaction_date, gl.id';

    const ledger = await db.query(query, params);
    return ledger;
  }

  // Calculate Running Balance
  async getRunningBalance(companyId, accountId, toDate) {
    const result = await db.query(`
      SELECT 
        COALESCE(SUM(CASE WHEN debit_amount > 0 THEN debit_amount ELSE 0 END), 0) as totalDebit,
        COALESCE(SUM(CASE WHEN credit_amount > 0 THEN credit_amount ELSE 0 END), 0) as totalCredit
      FROM general_ledger
      WHERE company_id = ? AND account_id = ? AND transaction_date <= ?
    `, [companyId, accountId, toDate]);

    if (result.length === 0) return 0;

    const { totalDebit, totalCredit } = result[0];
    return totalDebit - totalCredit;
  }
}

module.exports = new LedgerService();
```

---

## Phase 4: Transaction Management (Weeks 5-6)

### 4.1 Receipts Implementation

#### File: `backend/src/services/receipt.service.js`

```javascript
const db = require('../config/database');
const ledgerService = require('./ledger.service');
const cashbookService = require('./cashbook.service');
const { AppError } = require('../utils/error');

class ReceiptService {
  // Create Receipt
  async createReceipt(companyId, receiptData) {
    const {
      cashbookId,
      receiptDate,
      receivedFrom,
      receiptAmount,
      accountId,
      description,
      createdBy
    } = receiptData;

    // Generate receipt number
    const receiptNumber = await this.generateReceiptNumber(companyId);

    const result = await db.query(`
      INSERT INTO receipts (
        company_id, cashbook_id, receipt_number, receipt_date,
        received_from, receipt_amount, account_id, description,
        status, created_by
      ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, 'draft', ?)
    `, [
      companyId, cashbookId, receiptNumber, receiptDate,
      receivedFrom, receiptAmount, accountId, description, createdBy
    ]);

    return { id: result.insertId, receiptNumber, ...receiptData };
  }

  // Approve Receipt
  async approveReceipt(receiptId, approvedBy) {
    const receipts = await db.query(
      'SELECT * FROM receipts WHERE id = ?',
      [receiptId]
    );

    if (receipts.length === 0) {
      throw new AppError('Receipt not found', 404);
    }

    const receipt = receipts[0];

    // Update receipt status
    await db.query(
      'UPDATE receipts SET status = 'approved', approved_by = ?, approved_date = NOW() WHERE id = ?',
      [approvedBy, receiptId]
    );

    // Post to general ledger
    await ledgerService.postJournalEntry({
      companyId: receipt.company_id,
      transactionDate: receipt.receipt_date,
      description: `Receipt: ${receipt.received_from}`,
      documentType: 'RECEIPT',
      documentNumber: receipt.receipt_number,
      lines: [
        {
          accountId: receipt.account_id,
          debitAmount: receipt.receipt_amount,
          creditAmount: 0
        },
        {
          accountId: await this.getCashbookAccount(receipt.cashbook_id),
          debitAmount: 0,
          creditAmount: receipt.receipt_amount
        }
      ],
      referenceId: receiptId,
      referenceType: 'RECEIPT',
      createdBy: approvedBy
    });

    // Update cashbook balance
    await cashbookService.updateBalance(receipt.cashbook_id, receipt.receipt_amount);

    return { success: true, message: 'Receipt approved' };
  }

  // Generate Receipt Number
  async generateReceiptNumber(companyId) {
    const result = await db.query(
      'SELECT COUNT(*) as count FROM receipts WHERE company_id = ? AND YEAR(receipt_date) = YEAR(NOW())',
      [companyId]
    );

    const count = result[0].count + 1;
    return `RCP-${new Date().getFullYear()}-${String(count).padStart(6, '0')}`;
  }

  // Get Cashbook Account
  async getCashbookAccount(cashbookId) {
    const result = await db.query(
      'SELECT account_id FROM cashbooks WHERE id = ?',
      [cashbookId]
    );

    return result[0].account_id;
  }
}

module.exports = new ReceiptService();
```

---

## Phase 5: Reporting System (Weeks 7-8)

### 5.1 Financial Reports

#### File: `backend/src/services/report.service.js`

```javascript
const db = require('../config/database');

class ReportService {
  // Generate General Ledger Report
  async generateGeneralLedger(companyId, filters = {}) {
    const { accountId, fromDate, toDate } = filters;

    let query = `
      SELECT 
        gl.transaction_date, gl.document_type, gl.document_number,
        gl.description, gl.debit_amount, gl.credit_amount,
        coa.account_code, coa.account_name, coa.account_type
      FROM general_ledger gl
      JOIN chart_of_accounts coa ON gl.account_id = coa.id
      WHERE gl.company_id = ?
    `;

    const params = [companyId];

    if (accountId) {
      query += ' AND gl.account_id = ?';
      params.push(accountId);
    }

    if (fromDate && toDate) {
      query += ' AND gl.transaction_date BETWEEN ? AND ?';
      params.push(fromDate, toDate);
    }

    query += ' ORDER BY gl.transaction_date, gl.id';

    const ledger = await db.query(query, params);

    // Calculate running balances
    let runningBalance = 0;
    const report = ledger.map(entry => {
      const amount = entry.debit_amount - entry.credit_amount;
      runningBalance += amount;
      return {
        ...entry,
        runningBalance
      };
    });

    return report;
  }

  // Generate Trial Balance
  async generateTrialBalance(companyId, asOfDate) {
    const query = `
      SELECT 
        coa.id, coa.account_code, coa.account_name, coa.account_type,
        COALESCE(SUM(CASE WHEN gl.debit_amount > 0 THEN gl.debit_amount ELSE 0 END), 0) as totalDebit,
        COALESCE(SUM(CASE WHEN gl.credit_amount > 0 THEN gl.credit_amount ELSE 0 END), 0) as totalCredit
      FROM chart_of_accounts coa
      LEFT JOIN general_ledger gl ON coa.id = gl.account_id 
        AND gl.company_id = ? 
        AND gl.transaction_date <= ?
      WHERE coa.company_id = ? AND coa.is_active = 1
      GROUP BY coa.id, coa.account_code, coa.account_name, coa.account_type
      HAVING totalDebit > 0 OR totalCredit > 0
      ORDER BY coa.account_code
    `;

    const balances = await db.query(query, [companyId, asOfDate, companyId]);

    let totalDebits = 0;
    let totalCredits = 0;

    const report = balances.map(balance => {
      totalDebits += balance.totalDebit;
      totalCredits += balance.totalCredit;
      return balance;
    });

    return {
      asOfDate,
      balances: report,
      totals: { totalDebits, totalCredits },
      isBalanced: Math.abs(totalDebits - totalCredits) < 0.01
    };
  }

  // Generate Income Statement
  async generateIncomeStatement(companyId, fromDate, toDate) {
    const revenues = await this.getAccountGroupTotal(companyId, 'revenue', fromDate, toDate);
    const expenses = await this.getAccountGroupTotal(companyId, 'expense', fromDate, toDate);

    const grossProfit = revenues - expenses;
    const netProfit = grossProfit; // Simplified

    return {
      period: { from: fromDate, to: toDate },
      revenues,
      expenses,
      grossProfit,
      netProfit,
      profitMargin: (netProfit / revenues * 100).toFixed(2)
    };
  }

  // Generate Balance Sheet
  async generateBalanceSheet(companyId, asOfDate) {
    const assets = await this.getAccountGroupTotal(companyId, 'asset', null, asOfDate);
    const liabilities = await this.getAccountGroupTotal(companyId, 'liability', null, asOfDate);
    const equity = await this.getAccountGroupTotal(companyId, 'equity', null, asOfDate);

    return {
      asOfDate,
      assets,
      liabilities,
      equity,
      totalLiabilitiesAndEquity: liabilities + equity,
      isBalanced: Math.abs(assets - (liabilities + equity)) < 0.01
    };
  }

  // Get Account Group Total
  async getAccountGroupTotal(companyId, accountType, fromDate = null, toDate = null) {
    let query = `
      SELECT 
        COALESCE(SUM(gl.debit_amount - gl.credit_amount), 0) as total
      FROM general_ledger gl
      JOIN chart_of_accounts coa ON gl.account_id = coa.id
      WHERE coa.company_id = ? AND coa.account_type = ?
    `;

    const params = [companyId, accountType];

    if (fromDate && toDate) {
      query += ' AND gl.transaction_date BETWEEN ? AND ?';
      params.push(fromDate, toDate);
    }

    const result = await db.query(query, params);
    return result[0].total || 0;
  }
}

module.exports = new ReportService();
```

---

## Testing Guide

### Unit Testing

#### File: `backend/tests/unit/auth.service.test.js`

```javascript
const authService = require('../../src/services/auth.service');
const db = require('../../src/config/database');

jest.mock('../../src/config/database');

describe('AuthService', () => {
  describe('register', () => {
    it('should register a new user', async () => {
      db.query.mockResolvedValueOnce([]);
      db.query.mockResolvedValueOnce({ insertId: 1 });

      const result = await authService.register({
        email: 'test@example.com',
        password: 'Password123!',
        firstName: 'Test',
        lastName: 'User'
      });

      expect(result.email).toBe('test@example.com');
    });

    it('should throw error if email already exists', async () => {
      db.query.mockResolvedValueOnce([{ id: 1 }]);

      await expect(authService.register({
        email: 'test@example.com',
        password: 'Password123!',
        firstName: 'Test',
        lastName: 'User'
      })).rejects.toThrow('Email already registered');
    });
  });
});
```

---

## Deployment Checklist

### Pre-Deployment
- [ ] All tests passing (>80% coverage)
- [ ] Code review completed
- [ ] Database migrations tested
- [ ] Environment variables configured
- [ ] SSL certificates ready
- [ ] Backup strategy defined

### Deployment Steps

```bash
# 1. Build Docker images
docker-compose build

# 2. Pull latest code
git pull origin main

# 3. Start services
docker-compose up -d

# 4. Run migrations
docker exec cashbook_backend npm run migrate

# 5. Verify health
curl http://localhost:5000/health

# 6. Run smoke tests
npm run test:smoke
```

### Post-Deployment
- [ ] Verify all services running
- [ ] Check application logs
- [ ] Monitor database performance
- [ ] Test critical workflows
- [ ] Verify backups are occurring

---

## Common Issues & Solutions

### Issue: Database connection timeout

**Solution:**
```bash
# Check MySQL service
docker ps | grep mysql

# Verify credentials in .env
cat backend/.env | grep DB_

# Restart MySQL
docker restart cashbook_mysql
```

### Issue: JWT token verification fails

**Solution:**
- Ensure JWT_SECRET is set in backend .env
- Check token expiration
- Verify token format in Authorization header

### Issue: CORS errors

**Solution:**
- Verify CLIENT_URL in backend .env matches frontend URL
- Check CORS middleware configuration
- Ensure credentials are set to true

---

## Next Steps

1. Set up CI/CD pipeline (GitHub Actions)
2. Implement caching layer (Redis)
3. Add email notifications
4. Set up monitoring and alerting
5. Create admin dashboard
6. Implement data export functionality
7. Add mobile app support

---

## Resources

- [Express.js Documentation](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [MySQL 8.0 Reference](https://dev.mysql.com/doc/)
- [JWT.io](https://jwt.io/)
- [Tailwind CSS](https://tailwindcss.com/)
