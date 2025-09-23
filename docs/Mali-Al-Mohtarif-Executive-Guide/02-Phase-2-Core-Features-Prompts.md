# Mali Al-Mohtarif - Phase 2: Core Features Development Prompts
# المرحلة الثانية: أوامر تطوير الميزات الأساسية

## نظرة عامة على المرحلة - Phase Overview

هذه المرحلة تركز على تطوير الميزات الأساسية للنظام، بما يشمل لوحة المعلومات الرئيسية، وإدارة المعاملات المالية، ونظام شجرة الحسابات.

This phase focuses on developing the core features of the system, including the main dashboard, financial transaction management, and Chart of Accounts system.

---

## 📊 Prompt 2.1: Main Dashboard & KPI Implementation

### السياق والمرجع - Context & Reference
Based on the comprehensive PRD document located at `docs/PRD-for-System.md`, specifically **Requirement 6: Dashboard and Financial Overview**, implement the complete dashboard system.

### المهمة المطلوبة - Required Task
Create the main dashboard with all KPI cards, charts, and real-time financial insights according to the PRD specifications in section 3.3.

### التفاصيل التقنية - Technical Details

**KPI Cards Required (from PRD section 3.3.1):**
1. **Currency-Specific Cards**: YER, USD, SAR showing:
   - Total Deposits (sum of all deposits)
   - Total Expenses (for tracking only)
   - Net Available Balance (Total Deposits only - special business logic)

2. **Summary Cards**:
   - Total Project Costs (multi-currency)
   - Total Outstanding Loans
   - Project Progress with completion percentage

**Charts Required (from PRD section 3.3.2):**
```typescript
// Expense Distribution - Pie Chart
interface ExpenseDistribution {
  category: string;
  amount: number;
  color: string;
  percentage: number;
}

// Cash Flow Trend - Line Chart
interface CashFlowData {
  date: string;
  deposits: number;
  expenses: number;
  currency: 'YER' | 'USD' | 'SAR';
}

// Contractor Payment Distribution - Bar Chart
interface ContractorPayments {
  contractorName: string;
  totalPaid: number;
  contractValue: number;
  percentage: number;
}
```

**Business Logic Implementation:**
- Treasury balance calculation: **Deposits ONLY** (critical PRD requirement)
- Multi-currency support with manual exchange rates
- Real-time updates when transactions occur
- Role-based data visibility

### معايير القبول - Acceptance Criteria
- ✅ All KPI cards displaying correct calculations
- ✅ Treasury balance shows deposits only (PRD business logic)
- ✅ Multi-currency support working properly
- ✅ All charts rendering with real data
- ✅ Real-time updates when data changes
- ✅ Responsive design on all devices
- ✅ Role-based data access enforced

### الملفات المتوقعة - Expected Files
- `src/pages/Dashboard.tsx`
- `src/components/Dashboard/KPICard.tsx`
- `src/components/Dashboard/ExpenseChart.tsx`
- `src/components/Dashboard/CashFlowChart.tsx`
- `src/components/Dashboard/ContractorChart.tsx`
- `src/hooks/useDashboardData.ts`

---

## 💰 Prompt 2.2: Transaction Management System

### السياق والمرجع - Context & Reference
According to `docs/PRD-for-System.md` **Requirement 5: Transaction Management and Daily Ledger**, implement the complete transaction management system with the special treasury business logic.

### المهمة المطلوبة - Required Task
Develop the comprehensive transaction management system including the smart entry form and advanced transaction table as specified in PRD section 3.4.

### التفاصيل التقنية - Technical Details

**Transaction Types (Critical PRD Business Logic):**
```typescript
type TransactionType = 'Deposit' | 'Expense' | 'Loan' | 'LoanRepayment';

interface Transaction {
  id: string;
  type: TransactionType;
  account_code: string;
  sub_account_code?: string;
  amount: number;
  currency: 'YER' | 'USD' | 'SAR';
  description: string;
  reference?: string;
  date: string;
  attachments?: string[];
  created_by: string;
  created_at: string;
}
```

**Smart Entry Form Requirements (PRD section 3.4.1):**
1. **Dynamic Behavior**:
   - When "Deposit" selected → automatically sets account to "1100" (Main Cash Account)
   - When "Expense/Loan" selected → allows account selection without affecting main balance

2. **Account Selection**:
   - Hierarchical account selection with search
   - Recently used accounts quick selection
   - Dynamic sub-account loading based on parent account

3. **Multi-Currency Support**:
   - Currency selection with exchange rate display
   - Amount conversion between currencies
   - Historical exchange rate tracking

4. **Document Management**:
   - Support JPG, PNG, PDF (5MB limit)
   - Multiple attachments (up to 5 per transaction)
   - Camera integration for mobile receipt capture

**Advanced Transaction Table (PRD section 3.4.2):**
- Universal search across all fields
- Advanced filtering (type, currency, account, date range)
- Pagination with configurable items per page
- Export capabilities (CSV, Excel, PDF)
- Inline editing for non-critical details
- Audit trail viewing

### معايير القبول - Acceptance Criteria
- ✅ Smart form working with dynamic account selection
- ✅ Treasury business logic: deposits only affect balance
- ✅ Multi-currency transactions working properly
- ✅ Document upload and management functional
- ✅ Advanced filtering and search working
- ✅ Export functionality implemented
- ✅ Real-time validation preventing invalid entries
- ✅ Audit trail maintained for all changes

### الملفات المتوقعة - Expected Files
- `src/pages/Transactions.tsx`
- `src/components/Transactions/TransactionForm.tsx`
- `src/components/Transactions/TransactionTable.tsx`
- `src/components/Transactions/TransactionFilters.tsx`
- `src/hooks/useTransactions.ts`
- `src/utils/transactionValidation.ts`

---

## 🏗️ Prompt 2.3: Chart of Accounts System

### السياق والمرجع - Context & Reference
Following `docs/PRD-for-System.md` **Requirement 3: Chart of Accounts Management**, implement the complete hierarchical Chart of Accounts system with all default data from PRD section 3.5.4.

### المهمة المطلوبة - Required Task
Create the complete Chart of Accounts management system with the exact structure and data specified in the PRD, including the tree view interface and CRUD operations.

### التفاصيل التقنية - Technical Details

**Account Structure from PRD (section 3.5.4):**
```typescript
interface ChartAccount {
  id: number;
  account_code: string;
  name: string;
  type: 'Assets' | 'Expenses' | 'Liability';
  parent_id: number | null;
  is_parent: boolean;
  default_currency?: string;
  description?: string;
  is_active: boolean;
}
```

**Default Account Data (Must match PRD exactly):**
- **1000**: الحسابات النقدية والخزينة
  - **1100**: الصندوق/الحساب الرئيسي في مصرف وشركة الظفري
- **2000**: المصروفات
  - **2100**: تكاليف المقاولين والفرق الفنية
    - 2101-2107: Individual contractor accounts
  - **2200**: تكاليف شراء المواد
    - 2201-2206: Material category accounts
  - **2300**: تكاليف ومصاريف يومية
    - **2301**: أجور العمالة اليومية (Special Business Rule Account)
      - 230101-230106: Daily labor sub-accounts
    - **2302**: المصروفات النثرية اليومية
  - **2400**: المصروفات التشغيلية والإدارية
    - 2401-2406: Administrative expense accounts
- **3000**: السلف والقروض
  - **3100**: سلف العمالة
  - **3200**: سلف اخرى

**Interface Requirements:**
1. **Tree View**: Interactive hierarchical display
2. **Search**: Quick account finding by code or name
3. **CRUD Operations**: Create, edit, delete with validation
4. **Bulk Operations**: Import/export via CSV/Excel

**Critical Business Rule for Account 2301:**
This account requires special handling as specified in PRD section 3.5.5 - any transaction in sub-accounts (230101-230106) must automatically post to corresponding contractor accounts (2101-2106).

### معايير القبول - Acceptance Criteria
- ✅ Complete account hierarchy loaded from PRD data
- ✅ Tree view interface working with expand/collapse
- ✅ Search functionality across all accounts
- ✅ CRUD operations with proper validation
- ✅ Cannot delete accounts with existing transactions
- ✅ Account 2301 special rule ready for implementation
- ✅ Bilingual support (Arabic/English names)
- ✅ Export/import functionality working

### الملفات المتوقعة - Expected Files
- `src/pages/ChartOfAccounts.tsx`
- `src/components/Accounts/AccountTree.tsx`
- `src/components/Accounts/AccountForm.tsx`
- `src/components/Accounts/AccountSearch.tsx`
- `src/hooks/useChartOfAccounts.ts`
- `src/data/defaultAccounts.ts`

---

## 📋 Prompt 2.4: Data Context & State Management

### السياق والمرجع - Context & Reference
Based on the state management requirements implied throughout `docs/PRD-for-System.md`, create a comprehensive data context system to manage all financial data across the application.

### المهمة المطلوبة - Required Task
Implement a centralized data management context that handles all financial data operations, caching, and real-time updates across the application.

### التفاصيل التقنية - Technical Details

**Data Context Requirements:**
```typescript
interface DataContextType {
  // Transactions
  transactions: Transaction[];
  addTransaction: (transaction: Omit<Transaction, 'id'>) => Promise<void>;
  updateTransaction: (id: string, updates: Partial<Transaction>) => Promise<void>;
  deleteTransaction: (id: string) => Promise<void>;
  
  // Chart of Accounts
  chartOfAccounts: ChartAccount[];
  getAccountsByParent: (parentId?: number) => ChartAccount[];
  
  // Treasury Balances (Special Business Logic)
  treasuryBalance: {
    YER: { deposits: number; expenses: number; actual: number };
    USD: { deposits: number; expenses: number; actual: number };
    SAR: { deposits: number; expenses: number; actual: number };
  };
  
  // Contractors
  contractors: Contractor[];
  getContractorPayments: (contractorId: string) => Transaction[];
  
  // Loans
  loans: Loan[];
  updateLoanStatus: (loanId: string) => Promise<void>;
  
  // Loading states
  isLoading: boolean;
  error: string | null;
}
```

**Special Treasury Calculation (Critical PRD Logic):**
```typescript
// Treasury actual balance = Sum of deposits ONLY
// This is the core business logic from PRD
const calculateTreasuryBalance = (transactions: Transaction[]) => {
  const deposits = transactions.filter(t => t.type === 'Deposit');
  const expenses = transactions.filter(t => t.type === 'Expense');
  
  return {
    actual: deposits.reduce((sum, t) => sum + t.amount, 0), // Only deposits
    totalExpenses: expenses.reduce((sum, t) => sum + t.amount, 0) // For tracking
  };
};
```

**Real-time Updates:**
- Supabase real-time subscriptions
- Optimistic updates for better UX
- Error handling and rollback mechanisms
- Offline data synchronization

### معايير القبول - Acceptance Criteria
- ✅ Centralized data management working
- ✅ Treasury balance calculated correctly (deposits only)
- ✅ Real-time updates functioning
- ✅ Optimistic updates implemented
- ✅ Error handling and recovery working
- ✅ Offline data synchronization ready
- ✅ Performance optimized for large data sets

### الملفات المتوقعة - Expected Files
- `src/contexts/DataContext.tsx`
- `src/hooks/useSupabaseRealtime.ts`
- `src/utils/treasuryCalculations.ts`
- `src/utils/dataSync.ts`

---

## 🔍 Prompt 2.5: Search & Filter System

### السياق والمرجع - Context & Reference
According to the advanced filtering and search requirements mentioned throughout `docs/PRD-for-System.md`, implement a comprehensive search and filter system.

### المهمة المطلوبة - Required Task
Create a powerful search and filtering system that works across all financial data with advanced query capabilities and real-time results.

### التفاصيل التقنية - Technical Details

**Search Capabilities Required:**
1. **Universal Search**: Search across transactions, contractors, accounts
2. **Advanced Filters**: Date ranges, amounts, currencies, types
3. **Saved Searches**: User can save frequently used filter combinations
4. **Quick Filters**: Predefined common filters
5. **Export Filtered Data**: Export search results in multiple formats

**Filter System Architecture:**
```typescript
interface FilterCriteria {
  searchText?: string;
  transactionType?: TransactionType[];
  currency?: string[];
  accountCode?: string[];
  dateRange?: {
    start: string;
    end: string;
  };
  amountRange?: {
    min: number;
    max: number;
  };
  contractors?: string[];
}

interface SavedFilter {
  id: string;
  name: string;
  criteria: FilterCriteria;
  userId: string;
  created_at: string;
}
```

**Performance Requirements:**
- Debounced search input (300ms)
- Indexed database queries
- Virtual scrolling for large result sets
- Cached filter results

### معايير القبول - Acceptance Criteria
- ✅ Universal search working across all data types
- ✅ Advanced filters functional with all criteria
- ✅ Real-time search results updating
- ✅ Saved filters working properly
- ✅ Export filtered results functional
- ✅ Performance optimized for large datasets
- ✅ Search highlighting implemented

### الملفات المتوقعة - Expected Files
- `src/components/Common/SearchBar.tsx`
- `src/components/Common/AdvancedFilters.tsx`
- `src/components/Common/SavedFilters.tsx`
- `src/hooks/useSearch.ts`
- `src/utils/searchUtils.ts`

---

## 🔗 Phase 2 Completion Checklist

### تحقق من الإنجاز - Completion Verification

قبل الانتقال للمرحلة التالية، تأكد من:

- [ ] **Main Dashboard**: All KPI cards and charts working with real data
- [ ] **Treasury Logic**: Balance calculation showing deposits only
- [ ] **Transaction Management**: Smart form and advanced table functional
- [ ] **Chart of Accounts**: Complete hierarchy with CRUD operations
- [ ] **Data Context**: Centralized state management working
- [ ] **Search & Filters**: Advanced search across all data types working
- [ ] **Multi-Currency**: All features supporting YER, USD, SAR
- [ ] **Real-time Updates**: Data refreshing automatically

### اختبارات المطلوبة - Required Tests

1. **Dashboard Accuracy**: Verify all KPI calculations match PRD logic
2. **Transaction Flow**: Test complete transaction lifecycle
3. **Account Management**: Test creating, editing, deleting accounts
4. **Multi-Currency**: Test transactions in different currencies
5. **Search Performance**: Test search with large datasets
6. **Real-time Updates**: Verify data updates across all components
7. **Role-based Access**: Ensure appropriate data visibility by role

### البيانات التجريبية - Test Data Requirements

Ensure the following test data exists:
- At least 50 sample transactions across all types
- All Chart of Accounts populated with default PRD data
- Sample contractors with payment history
- Sample loans in different statuses
- Multi-currency transactions for testing

### الخطوة التالية - Next Step

بعد التأكد من اكتمال جميع متطلبات المرحلة الثانية، انتقل إلى:
**`03-Phase-3-Business-Logic-Prompts.md`**

---

**تذكير مهم**: تأكد من أن منطق الخزينة يعمل بشكل صحيح (الإيداعات فقط تؤثر على الرصيد الفعلي) كما هو محدد في وثيقة PRD - هذا هو المنطق التجاري الأساسي للنظام.