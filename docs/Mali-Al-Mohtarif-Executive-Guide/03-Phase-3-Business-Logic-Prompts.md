# Mali Al-Mohtarif - Phase 3: Business Logic Implementation Prompts  
# المرحلة الثالثة: أوامر تنفيذ المنطق التجاري

## نظرة عامة على المرحلة - Phase Overview

هذه المرحلة تركز على تطبيق المنطق التجاري الخاص والقواعد المعقدة للنظام، بما يشمل منطق الخزينة الخاص، وقاعدة الصرفة اليومية للعمالة، وإدارة القروض المتقدمة.

This phase focuses on implementing the special business logic and complex rules of the system, including the special treasury logic, daily labor wage rules, and advanced loan management.

---

## 🏦 Prompt 3.1: Treasury Business Logic Implementation

### السياق والمرجع - Context & Reference
Based on `docs/PRD-for-System.md` **Requirement 2: Treasury Management with Special Business Logic**, implement the core treasury management system with the unique business rules specified in section 3.1.

### المهمة المطلوبة - Required Task
Implement the complete treasury business logic where ONLY deposits affect the actual balance, while expenses and loans are recorded for tracking purposes without affecting the main account balance.

### التفاصيل التقنية - Technical Details

**Core Business Logic (Critical PRD Requirement from section 3.1):**
```typescript
// Treasury Business Rules Implementation
interface TreasuryAccount {
  account_code: '1100'; // Main Cash Account at Al-Dhafri Bank
  balances: {
    YER: TreasuryBalance;
    USD: TreasuryBalance;
    SAR: TreasuryBalance;
  };
}

interface TreasuryBalance {
  // ONLY deposits affect actual balance (PRD requirement)
  actualBalance: number;        // Sum of deposits ONLY
  totalDeposits: number;        // All deposit transactions
  totalExpenses: number;        // For tracking only - doesn't affect balance
  totalLoans: number;          // For tracking only - doesn't affect balance
  virtualBalance: number;       // actualBalance - expenses - loans (informational)
}
```

**Treasury Calculation Functions:**
```typescript
// Core treasury calculation - CRITICAL BUSINESS LOGIC
const calculateTreasuryBalance = (
  transactions: Transaction[], 
  currency: Currency
): TreasuryBalance => {
  const deposits = transactions.filter(t => 
    t.type === 'Deposit' && 
    t.currency === currency &&
    t.account_code === '1100'
  );
  
  const expenses = transactions.filter(t => 
    t.type === 'Expense' && 
    t.currency === currency
  );
  
  const loans = transactions.filter(t => 
    t.type === 'Loan' && 
    t.currency === currency
  );
  
  const totalDeposits = deposits.reduce((sum, t) => sum + t.amount, 0);
  const totalExpenses = expenses.reduce((sum, t) => sum + t.amount, 0);
  const totalLoans = loans.reduce((sum, t) => sum + t.amount, 0);
  
  return {
    actualBalance: totalDeposits, // ONLY deposits affect balance
    totalDeposits,
    totalExpenses,
    totalLoans,
    virtualBalance: totalDeposits - totalExpenses - totalLoans
  };
};
```

**Transaction Processing Rules:**
1. **Deposit Transactions**: 
   - MUST automatically set account_code to '1100'
   - MUST increase actual balance
   - MUST support all currencies (YER, USD, SAR)

2. **Expense/Loan Transactions**:
   - MUST NOT affect main account balance
   - MUST be recorded for tracking and reporting
   - MUST support proper account categorization

**Bank Reconciliation Support:**
```typescript
interface BankReconciliation {
  bankStatementBalance: number;
  systemActualBalance: number;
  difference: number;
  reconciliationDate: string;
  currency: Currency;
  notes?: string;
}
```

### معايير القبول - Acceptance Criteria
- ✅ Treasury balance shows deposits only (core business rule)
- ✅ Expense/loan transactions recorded without affecting main balance
- ✅ Multi-currency treasury balances calculated separately
- ✅ Bank reconciliation functionality working
- ✅ Virtual balance calculated correctly for reporting
- ✅ Transaction type enforcement working properly
- ✅ All treasury calculations match PRD specifications exactly

### الملفات المتوقعة - Expected Files
- `src/utils/treasuryLogic.ts`
- `src/components/Treasury/TreasuryBalance.tsx`
- `src/components/Treasury/BankReconciliation.tsx`
- `src/hooks/useTreasuryBalance.ts`
- `supabase/functions/treasury-calculations.ts`

---

## ⚡ Prompt 3.2: Daily Labor Wages Special Business Rule (Account 2301)

### السياق والمرجع - Context & Reference  
According to `docs/PRD-for-System.md` **Requirement 4: Special Daily Labor Wages Business Rule**, implement the automatic posting system for daily labor expenses to contractor accounts as specified in section 3.5.5.

### المهمة المطلوبة - Required Task
Implement the complete daily labor wages business rule where transactions in daily labor sub-accounts (230101-230106) automatically create corresponding transactions in contractor accounts (2101-2106).

### التفاصيل التقنية - Technical Details

**Special Business Rule (PRD Section 3.5.5):**
Account 2301 (أجور العمالة اليومية) is a special sub-parent account with automatic posting rules:

```typescript
// Mapping between daily labor accounts and contractor accounts
const DAILY_LABOR_MAPPING = {
  '230101': '2101', // صرفة يومية لعمالة مقاول السباكة → مقاول السباكة
  '230102': '2102', // صرفة يومية لعمالة مقاول الكهرباء → مقاول الكهرباء  
  '230103': '2103', // صرفة يومية لعمالة مقاول الجبس والديكور → مقاول الجبس والديكور
  '230104': '2104', // صرفة يومية لعمالة مقاول الألمنيوم → مقاول الألمنيوم
  '230105': '2105', // صرفة يومية لعمالة مقاول البلاط → مقاول البلاط والرخام
  '230106': '2106', // صرفة يومية لعمالة مقاول الدهانات → مقاول الدهانات
};
```

**Automatic Posting Logic:**
```typescript
interface DailyLaborTransaction {
  originalTransaction: Transaction;
  postedTransaction: Transaction;
  relationshipId: string;
}

const processDailyLaborTransaction = async (transaction: Transaction) => {
  // Check if transaction is in daily labor account range
  if (isDailyLaborAccount(transaction.account_code)) {
    const contractorAccount = DAILY_LABOR_MAPPING[transaction.account_code];
    
    if (contractorAccount) {
      // Create corresponding transaction in contractor account
      const postedTransaction: Omit<Transaction, 'id'> = {
        ...transaction,
        account_code: contractorAccount,
        description: `[صرفة يومية] ${transaction.description}`,
        reference: `DL-${transaction.id}`, // Link to original transaction
        is_posted_transaction: true,
        original_transaction_id: transaction.id
      };
      
      // Save posted transaction
      await createTransaction(postedTransaction);
      
      // Create audit trail
      await createTransactionRelationship({
        original_id: transaction.id,
        posted_id: postedTransaction.id,
        relationship_type: 'DAILY_LABOR_POSTING'
      });
    }
  }
};
```

**Database Schema Additions:**
```sql
-- Transaction relationships for audit trail
CREATE TABLE transaction_relationships (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  original_transaction_id UUID NOT NULL REFERENCES transactions(id),
  posted_transaction_id UUID NOT NULL REFERENCES transactions(id),
  relationship_type TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Add fields to transactions table
ALTER TABLE transactions ADD COLUMN is_posted_transaction BOOLEAN DEFAULT FALSE;
ALTER TABLE transactions ADD COLUMN original_transaction_id UUID REFERENCES transactions(id);
```

**Reporting Integration:**
```typescript
// Contractor reports must include both direct and posted transactions
const getContractorTransactions = (contractorAccountCode: string) => {
  const directTransactions = getTransactionsByAccount(contractorAccountCode);
  const postedTransactions = getPostedTransactionsByAccount(contractorAccountCode);
  
  return {
    directPayments: directTransactions.filter(t => !t.is_posted_transaction),
    dailyLaborPayments: directTransactions.filter(t => t.is_posted_transaction),
    total: [...directTransactions] // Combined for total calculation
  };
};
```

### معايير القبول - Acceptance Criteria  
- ✅ Daily labor transactions (230101-230106) automatically post to contractors
- ✅ Posted transactions properly linked with audit trail  
- ✅ Original and posted transactions clearly distinguished
- ✅ Contractor reports include both direct and posted amounts
- ✅ Transaction modifications update posted transactions accordingly
- ✅ Transaction deletion removes both original and posted
- ✅ Reporting shows consolidated view without double-counting

### الملفات المتوقعة - Expected Files
- `src/utils/dailyLaborRules.ts`  
- `src/hooks/useDailyLaborPosting.ts`
- `supabase/migrations/007_daily_labor_relationships.sql`
- `supabase/functions/process-daily-labor.ts`

---

## 💳 Prompt 3.3: Advanced Loan Management System

### السياق والمرجع - Context & Reference
Following `docs/PRD-for-System.md` **Requirement 8: Loan and Advance Management**, implement the complete loan tracking system with automated status updates and repayment management.

### المهمة المطلوبة - Required Task
Create the comprehensive loan management system with automatic status tracking, repayment processing, and aging analysis as specified in the PRD.

### التفاصيل التقنية - Technical Details

**Loan Data Structure:**
```typescript
interface Loan {
  id: string;
  borrower_name: string;
  borrower_contact?: string;
  loan_amount: number;
  currency: Currency;
  date_issued: string;
  due_date?: string;
  purpose: string;
  status: 'Outstanding' | 'Partially_Repaid' | 'Paid' | 'Overdue';
  remaining_balance: number;
  interest_rate?: number;
  notes?: string;
  created_by: string;
  created_at: string;
}

interface LoanRepayment {
  id: string;
  loan_id: string;
  amount: number;
  currency: Currency;
  payment_date: string;
  payment_method?: string;
  notes?: string;
  transaction_id: string; // Link to transaction record
}
```

**Automated Loan Processing:**
```typescript
// Automatic loan creation from transactions
const processLoanTransaction = async (transaction: Transaction) => {
  if (transaction.type === 'Loan') {
    const loan: Omit<Loan, 'id'> = {
      borrower_name: transaction.description, // Extract from description
      loan_amount: transaction.amount,
      currency: transaction.currency,
      date_issued: transaction.date,
      purpose: transaction.reference || 'General loan',
      status: 'Outstanding',
      remaining_balance: transaction.amount,
      created_by: transaction.created_by,
      created_at: transaction.created_at
    };
    
    await createLoan(loan);
  }
  
  if (transaction.type === 'LoanRepayment') {
    await processLoanRepayment(transaction);
  }
};

// Automatic repayment processing
const processLoanRepayment = async (transaction: Transaction) => {
  // Find matching loan based on description/reference
  const loan = await findLoanForRepayment(transaction);
  
  if (loan) {
    // Create repayment record
    const repayment: Omit<LoanRepayment, 'id'> = {
      loan_id: loan.id,
      amount: transaction.amount,
      currency: transaction.currency,
      payment_date: transaction.date,
      notes: transaction.description,
      transaction_id: transaction.id
    };
    
    await createLoanRepayment(repayment);
    
    // Update loan status and balance
    await updateLoanAfterRepayment(loan.id, transaction.amount);
  }
};
```

**Loan Status Management:**
```typescript
const updateLoanStatus = async (loanId: string) => {
  const loan = await getLoanById(loanId);
  const repayments = await getLoanRepayments(loanId);
  
  const totalRepaid = repayments.reduce((sum, r) => sum + r.amount, 0);
  const remainingBalance = loan.loan_amount - totalRepaid;
  
  let status: Loan['status'] = 'Outstanding';
  
  if (remainingBalance <= 0) {
    status = 'Paid';
  } else if (totalRepaid > 0) {
    status = 'Partially_Repaid';
  } else if (loan.due_date && new Date(loan.due_date) < new Date()) {
    status = 'Overdue';
  }
  
  await updateLoan(loanId, {
    remaining_balance: Math.max(0, remainingBalance),
    status
  });
};
```

**Loan Analytics & Reporting:**
```typescript
interface LoanAnalytics {
  totalOutstanding: number;
  totalOverdue: number;
  totalPaid: number;
  averageLoanAmount: number;
  repaymentRate: number;
  agingAnalysis: {
    current: number;
    overdue_30: number;
    overdue_60: number;
    overdue_90plus: number;
  };
}

const generateLoanAnalytics = async (): Promise<LoanAnalytics> => {
  const loans = await getAllLoans();
  const now = new Date();
  
  return {
    totalOutstanding: loans
      .filter(l => l.status !== 'Paid')
      .reduce((sum, l) => sum + l.remaining_balance, 0),
    
    totalOverdue: loans
      .filter(l => l.status === 'Overdue')
      .reduce((sum, l) => sum + l.remaining_balance, 0),
      
    // Additional analytics calculations...
  };
};
```

### معايير القبول - Acceptance Criteria
- ✅ Loan transactions automatically create loan records  
- ✅ Repayment transactions automatically update loan status
- ✅ Loan status accurately reflects payment state
- ✅ Overdue loan detection and alerts working
- ✅ Partial repayment handling functional
- ✅ Loan aging analysis implemented
- ✅ Comprehensive loan reporting available

### الملفات المتوقعة - Expected Files
- `src/pages/Loans.tsx`
- `src/components/Loans/LoanForm.tsx`
- `src/components/Loans/LoanTable.tsx`
- `src/components/Loans/RepaymentForm.tsx`
- `src/hooks/useLoans.ts`
- `src/utils/loanCalculations.ts`
- `supabase/migrations/008_loans_system.sql`

---

## 🔄 Prompt 3.4: Multi-Currency Exchange Rate Management

### السياق والمرجع - Context & Reference
Based on the multi-currency requirements throughout `docs/PRD-for-System.md`, implement comprehensive multi-currency support with manual exchange rate management.

### المهمة المطلوبة - Required Task  
Create the complete multi-currency system supporting YER, USD, and SAR with manual exchange rate entry and historical tracking.

### التفاصيل التقنية - Technical Details

**Currency System Structure:**
```typescript
type Currency = 'YER' | 'USD' | 'SAR';

interface ExchangeRate {
  id: string;
  from_currency: Currency;
  to_currency: Currency;
  rate: number;
  effective_date: string;
  entered_by: string;
  notes?: string;
  created_at: string;
}

interface CurrencySettings {
  base_currency: Currency; // Default: YER
  supported_currencies: Currency[];
  display_formats: Record<Currency, {
    symbol: string;
    decimal_places: number;
    thousands_separator: string;
    decimal_separator: string;
  }>;
}
```

**Exchange Rate Management:**
```typescript
const DEFAULT_CURRENCY_FORMATS = {
  YER: { symbol: 'ر.ي', decimal_places: 0, thousands_separator: ',', decimal_separator: '.' },
  USD: { symbol: '$', decimal_places: 2, thousands_separator: ',', decimal_separator: '.' },
  SAR: { symbol: 'ر.س', decimal_places: 2, thousands_separator: ',', decimal_separator: '.' }
};

// Get latest exchange rate
const getLatestExchangeRate = async (from: Currency, to: Currency): Promise<number> => {
  const rate = await supabase
    .from('exchange_rates')
    .select('rate')
    .eq('from_currency', from)
    .eq('to_currency', to)
    .order('effective_date', { ascending: false })
    .limit(1);
    
  return rate.data?.[0]?.rate || 1;
};

// Convert amount between currencies
const convertCurrency = async (
  amount: number, 
  from: Currency, 
  to: Currency
): Promise<number> => {
  if (from === to) return amount;
  
  const rate = await getLatestExchangeRate(from, to);
  return amount * rate;
};
```

**Multi-Currency Treasury Calculations:**
```typescript
const calculateMultiCurrencyTreasury = async (transactions: Transaction[]) => {
  const balances: Record<Currency, TreasuryBalance> = {
    YER: { actualBalance: 0, totalDeposits: 0, totalExpenses: 0, totalLoans: 0, virtualBalance: 0 },
    USD: { actualBalance: 0, totalDeposits: 0, totalExpenses: 0, totalLoans: 0, virtualBalance: 0 },
    SAR: { actualBalance: 0, totalDeposits: 0, totalExpenses: 0, totalLoans: 0, virtualBalance: 0 }
  };
  
  // Calculate balance for each currency separately
  for (const currency of ['YER', 'USD', 'SAR'] as Currency[]) {
    balances[currency] = calculateTreasuryBalance(transactions, currency);
  }
  
  // Calculate consolidated balance in base currency (YER)
  const consolidatedBalance = {
    totalInYER: 0,
    breakdown: balances
  };
  
  for (const [currency, balance] of Object.entries(balances)) {
    if (currency !== 'YER') {
      const convertedAmount = await convertCurrency(
        balance.actualBalance, 
        currency as Currency, 
        'YER'
      );
      consolidatedBalance.totalInYER += convertedAmount;
    } else {
      consolidatedBalance.totalInYER += balance.actualBalance;
    }
  }
  
  return consolidatedBalance;
};
```

**Currency Display Components:**
```typescript
interface CurrencyDisplayProps {
  amount: number;
  currency: Currency;
  showSymbol?: boolean;
  showCode?: boolean;
}

const CurrencyDisplay: React.FC<CurrencyDisplayProps> = ({ 
  amount, 
  currency, 
  showSymbol = true, 
  showCode = false 
}) => {
  const format = DEFAULT_CURRENCY_FORMATS[currency];
  
  const formattedAmount = new Intl.NumberFormat('en-US', {
    minimumFractionDigits: format.decimal_places,
    maximumFractionDigits: format.decimal_places
  }).format(amount);
  
  return (
    <span className="currency-display">
      {showSymbol && format.symbol} {formattedAmount} {showCode && currency}
    </span>
  );
};
```

### معايير القبول - Acceptance Criteria
- ✅ Support for YER, USD, SAR throughout the system
- ✅ Manual exchange rate entry and management
- ✅ Historical exchange rate tracking
- ✅ Multi-currency treasury balances calculated separately
- ✅ Currency conversion functionality working
- ✅ Proper currency formatting and display
- ✅ Consolidated reporting in base currency

### الملفات المتوقعة - Expected Files
- `src/components/Currency/ExchangeRateManager.tsx`
- `src/components/Currency/CurrencyDisplay.tsx`
- `src/components/Currency/CurrencySelector.tsx`
- `src/hooks/useCurrency.ts`
- `src/utils/currencyUtils.ts`
- `supabase/migrations/009_exchange_rates.sql`

---

## 🔗 Phase 3 Completion Checklist

### تحقق من الإنجاز - Completion Verification

قبل الانتقال للمرحلة التالية، تأكد من:

- [ ] **Treasury Logic**: Deposits-only balance calculation working correctly
- [ ] **Daily Labor Rule**: Auto-posting from 230101-230106 to 2101-2106 working
- [ ] **Loan Management**: Automatic status updates and repayment tracking functional
- [ ] **Multi-Currency**: Full support for YER, USD, SAR with exchange rates
- [ ] **Business Rules**: All special logic implemented according to PRD
- [ ] **Audit Trails**: Complete tracking of all automated transactions
- [ ] **Integration**: All business logic integrated with existing features

### اختبارات المطلوبة - Required Tests

1. **Treasury Calculations**: 
   - Create deposit → verify actual balance increases
   - Create expense → verify actual balance unchanged
   - Verify virtual balance calculation

2. **Daily Labor Posting**:
   - Create transaction in 230101 → verify auto-post to 2101
   - Modify daily labor transaction → verify posted transaction updates
   - Delete daily labor transaction → verify posted transaction deleted

3. **Loan Lifecycle**:
   - Create loan transaction → verify loan record created
   - Create repayment → verify loan status and balance updated  
   - Test overdue loan detection

4. **Multi-Currency Operations**:
   - Enter exchange rates → verify storage and retrieval
   - Create multi-currency transactions → verify proper handling
   - Test currency conversion calculations

### البيانات التجريبية المطلوبة - Required Test Data

- Sample exchange rates for all currency pairs
- Daily labor transactions for testing auto-posting
- Loan transactions with various repayment scenarios
- Multi-currency treasury transactions

### الخطوة التالية - Next Step  

بعد التأكد من اكتمال جميع متطلبات المرحلة الثالثة، انتقل إلى:
**`04-Phase-4-Personal-Finance-Prompts.md`**

---

**تنبيه حرج**: تأكد من أن المنطق التجاري للخزينة يعمل بدقة تامة - هذا هو الأساس الذي يقوم عليه النظام بأكمله حسب وثيقة PRD.