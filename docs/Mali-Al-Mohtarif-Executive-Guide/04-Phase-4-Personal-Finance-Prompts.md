# Mali Al-Mohtarif - Phase 4: Personal Finance Module Prompts
# المرحلة الرابعة: أوامر تطوير وحدة الشؤون المالية الشخصية

## نظرة عامة على المرحلة - Phase Overview

هذه المرحلة تركز على تطوير وحدة الشؤون المالية الشخصية المعزولة تماماً عن بيانات المشروع، مع نظام مصادقة إضافي ولوحة معلومات شخصية متكاملة.

This phase focuses on developing the completely isolated personal finance module separate from project data, with additional authentication and integrated personal dashboard.

---

## 🔐 Prompt 4.1: Personal Finance Module Isolation & Security

### السياق والمرجع - Context & Reference
Based on `docs/PRD-for-System.md` **Requirement 9: Personal Finance Module (Isolated)**, implement the completely isolated personal finance system as specified in section 3.7.

### المهمة المطلوبة - Required Task
Create the complete personal finance module with total data isolation, additional authentication, and separate database tables accessible only by Admin users.

### التفاصيل التقنية - Technical Details

**Module Isolation Requirements (PRD Section 3.7.1):**
```typescript
// Personal finance data completely separated
interface PersonalFinanceModule {
  isIsolated: true;
  accessLevel: 'Admin-Only';
  additionalAuth: boolean;
  separateTables: boolean;
}

// Personal finance specific types
interface PersonalTransaction {
  id: string;
  user_id: string; // Admin user only
  type: 'Income' | 'Expense' | 'Transfer' | 'Investment';
  category: string;
  subcategory?: string;
  amount: number;
  currency: Currency;
  description: string;
  date: string;
  account_id: string;
  tags?: string[];
  is_recurring?: boolean;
  recurring_pattern?: RecurringPattern;
  created_at: string;
}

interface PersonalAccount {
  id: string;
  user_id: string;
  name: string;
  type: 'Cash' | 'Bank' | 'Investment' | 'Credit' | 'Asset' | 'Liability';
  currency: Currency;
  balance: number;
  description?: string;
  is_active: boolean;
}

interface PersonalCategory {
  id: string;
  user_id: string;
  name: string;
  type: 'Income' | 'Expense';
  parent_id?: string;
  color: string;
  icon?: string;
  budget_amount?: number;
  budget_period?: 'monthly' | 'quarterly' | 'yearly';
}
```

**Additional Security Layer:**
```typescript
// Additional authentication for personal finance access
const PersonalFinanceGuard: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const { user } = useAuth();
  const [isPersonalAuthVerified, setIsPersonalAuthVerified] = useState(false);
  const [showPersonalAuth, setShowPersonalAuth] = useState(false);

  useEffect(() => {
    // Check if user has Admin role
    if (user?.role !== 'Admin') {
      // Redirect to dashboard - only Admin can access personal finance
      window.location.href = '/dashboard';
      return;
    }

    // Check if personal finance session is active
    const personalAuthTime = localStorage.getItem('personal_finance_auth_time');
    const now = Date.now();
    
    if (!personalAuthTime || (now - parseInt(personalAuthTime) > 15 * 60 * 1000)) {
      // Personal finance session expired (15 minutes) - require re-auth
      setShowPersonalAuth(true);
    } else {
      setIsPersonalAuthVerified(true);
    }
  }, [user]);

  if (!isPersonalAuthVerified) {
    return showPersonalAuth ? (
      <PersonalFinanceAuthentication onSuccess={() => setIsPersonalAuthVerified(true)} />
    ) : (
      <div className="flex items-center justify-center h-screen">
        <div className="animate-spin w-8 h-8 border-4 border-primary border-t-transparent rounded-full"></div>
      </div>
    );
  }

  return (
    <div className="personal-finance-module">
      <div className="bg-warning/20 border border-warning p-3 mb-4 rounded-lg">
        <div className="flex items-center gap-2 text-warning text-sm">
          <Shield className="w-4 h-4" />
          <span>وحدة الشؤون المالية الشخصية - Personal Finance Module</span>
        </div>
      </div>
      {children}
    </div>
  );
};
```

**Separate Database Schema:**
```sql
-- Personal finance tables - completely isolated
CREATE SCHEMA IF NOT EXISTS personal_finance;

-- Personal accounts table
CREATE TABLE personal_finance.accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  name TEXT NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('Cash', 'Bank', 'Investment', 'Credit', 'Asset', 'Liability')),
  currency TEXT NOT NULL DEFAULT 'YER',
  balance DECIMAL(15,2) DEFAULT 0,
  description TEXT,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Personal categories table
CREATE TABLE personal_finance.categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  name TEXT NOT NULL,
  type TEXT NOT NULL CHECK (type IN ('Income', 'Expense')),
  parent_id UUID REFERENCES personal_finance.categories(id),
  color TEXT DEFAULT '#6366f1',
  icon TEXT,
  budget_amount DECIMAL(15,2),
  budget_period TEXT CHECK (budget_period IN ('monthly', 'quarterly', 'yearly')),
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Personal transactions table  
CREATE TABLE personal_finance.transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  type TEXT NOT NULL CHECK (type IN ('Income', 'Expense', 'Transfer', 'Investment')),
  category_id UUID REFERENCES personal_finance.categories(id),
  account_id UUID NOT NULL REFERENCES personal_finance.accounts(id),
  amount DECIMAL(15,2) NOT NULL,
  currency TEXT NOT NULL DEFAULT 'YER',
  description TEXT,
  transaction_date DATE NOT NULL,
  tags TEXT[],
  is_recurring BOOLEAN DEFAULT false,
  recurring_pattern JSONB,
  attachments TEXT[],
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Enable RLS for complete isolation
ALTER TABLE personal_finance.accounts ENABLE ROW LEVEL SECURITY;
ALTER TABLE personal_finance.categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE personal_finance.transactions ENABLE ROW LEVEL SECURITY;

-- RLS policies - user can only access their own data
CREATE POLICY "Users can only access their own personal accounts" 
ON personal_finance.accounts FOR ALL USING (auth.uid() = user_id);

CREATE POLICY "Users can only access their own personal categories" 
ON personal_finance.categories FOR ALL USING (auth.uid() = user_id);

CREATE POLICY "Users can only access their own personal transactions" 
ON personal_finance.transactions FOR ALL USING (auth.uid() = user_id);
```

**Context and Hooks:**
```typescript
interface PersonalFinanceContextType {
  // Accounts
  personalAccounts: PersonalAccount[];
  addPersonalAccount: (account: Omit<PersonalAccount, 'id'>) => Promise<void>;
  updatePersonalAccount: (id: string, updates: Partial<PersonalAccount>) => Promise<void>;
  
  // Categories  
  personalCategories: PersonalCategory[];
  addPersonalCategory: (category: Omit<PersonalCategory, 'id'>) => Promise<void>;
  
  // Transactions
  personalTransactions: PersonalTransaction[];
  addPersonalTransaction: (transaction: Omit<PersonalTransaction, 'id'>) => Promise<void>;
  
  // Analytics
  personalBalance: Record<Currency, number>;
  monthlyIncome: number;
  monthlyExpenses: number;
  savingsRate: number;
  
  // Settings
  personalSettings: PersonalFinanceSettings;
  updatePersonalSettings: (settings: Partial<PersonalFinanceSettings>) => Promise<void>;
  
  // State
  isLoading: boolean;
  error: string | null;
}
```

### معايير القبول - Acceptance Criteria
- ✅ Personal finance module completely isolated from project data
- ✅ Additional authentication required for access (Admin only)
- ✅ Separate database schema with proper RLS policies
- ✅ Visual distinction showing personal finance mode
- ✅ Session timeout for personal finance (15 minutes)
- ✅ Complete data separation verified through testing
- ✅ Backup processes maintain separation

### الملفات المتوقعة - Expected Files
- `src/contexts/PersonalFinanceContext.tsx`
- `src/components/PersonalFinance/PersonalFinanceGuard.tsx`
- `src/components/PersonalFinance/PersonalFinanceAuth.tsx`
- `supabase/migrations/010_personal_finance_schema.sql`

---

## 📊 Prompt 4.2: Personal Dashboard & Financial Overview

### السياق والمرجع - Context & Reference  
According to `docs/PRD-for-System.md` **Requirement 9: Personal Finance Module**, section 3.7.2, implement the personal dashboard with financial summary and analysis.

### المهمة المطلوبة - Required Task
Create the comprehensive personal finance dashboard with KPIs, charts, and financial health indicators completely separate from project data.

### التفاصيل التقنية - Technical Details

**Personal Dashboard Structure (PRD Section 3.7.2):**
```typescript
interface PersonalDashboardData {
  // Financial Summary
  currentBalances: Record<string, PersonalAccountBalance>; // by account
  totalNetWorth: number;
  monthlyIncome: number;
  monthlyExpenses: number;
  savingsRate: number;
  
  // Expense Analysis  
  expensesByCategory: ExpenseCategoryBreakdown[];
  monthlyTrends: MonthlyFinancialTrend[];
  budgetAdherence: BudgetAdherenceData[];
  
  // Goals and Progress
  financialGoals: PersonalFinancialGoal[];
  goalProgress: GoalProgressData[];
  
  // Recent Activity
  recentTransactions: PersonalTransaction[];
  upcomingBills: UpcomingPayment[];
  
  // Analytics
  spendingPatterns: SpendingPattern[];
  incomeStreams: IncomeStream[];
  financialHealthScore: number;
}

interface PersonalAccountBalance {
  account: PersonalAccount;
  currentBalance: number;
  monthlyChange: number;
  percentageChange: number;
}

interface ExpenseCategoryBreakdown {
  category: PersonalCategory;
  amount: number;
  percentage: number;
  budgetAmount?: number;
  variance?: number;
  trend: 'up' | 'down' | 'stable';
}
```

**Personal KPI Cards:**
```typescript
const PersonalKPICards: React.FC = () => {
  const { personalBalance, monthlyIncome, monthlyExpenses, savingsRate } = usePersonalFinance();
  
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
      <KPICard
        title="الرصيد الإجمالي - Total Balance"
        value={personalBalance.YER}
        currency="YER"
        trend="up"
        change={5.2}
        icon={Wallet}
      />
      
      <KPICard
        title="الدخل الشهري - Monthly Income"  
        value={monthlyIncome}
        currency="YER"
        trend="stable"
        icon={TrendingUp}
      />
      
      <KPICard
        title="المصروفات الشهرية - Monthly Expenses"
        value={monthlyExpenses}
        currency="YER"
        trend="down"
        change={-2.1}
        icon={TrendingDown}
      />
      
      <KPICard
        title="معدل الادخار - Savings Rate"
        value={savingsRate}
        suffix="%"
        trend={savingsRate > 20 ? "up" : "down"}
        icon={PiggyBank}
      />
    </div>
  );
};
```

**Personal Finance Charts:**
```typescript
// Income vs Expenses Chart
const IncomeExpenseChart: React.FC = () => {
  const { personalTransactions } = usePersonalFinance();
  
  const data = useMemo(() => {
    // Process last 12 months of data
    const months = [];
    for (let i = 11; i >= 0; i--) {
      const date = new Date();
      date.setMonth(date.getMonth() - i);
      
      const monthTransactions = personalTransactions.filter(t => {
        const tDate = new Date(t.date);
        return tDate.getMonth() === date.getMonth() && 
               tDate.getFullYear() === date.getFullYear();
      });
      
      const income = monthTransactions
        .filter(t => t.type === 'Income')
        .reduce((sum, t) => sum + t.amount, 0);
        
      const expenses = monthTransactions
        .filter(t => t.type === 'Expense')
        .reduce((sum, t) => sum + t.amount, 0);
      
      months.push({
        month: date.toLocaleString('ar', { month: 'short' }),
        income,
        expenses,
        savings: income - expenses
      });
    }
    return months;
  }, [personalTransactions]);
  
  return (
    <div className="card">
      <h3 className="heading-3 mb-4">الدخل مقابل المصروفات - Income vs Expenses</h3>
      <ResponsiveContainer width="100%" height={300}>
        <BarChart data={data}>
          <CartesianGrid strokeDasharray="3 3" />
          <XAxis dataKey="month" />
          <YAxis />
          <Tooltip />
          <Legend />
          <Bar dataKey="income" fill="var(--success)" name="الدخل" />
          <Bar dataKey="expenses" fill="var(--error)" name="المصروفات" />
          <Bar dataKey="savings" fill="var(--primary)" name="الادخار" />
        </BarChart>
      </ResponsiveContainer>
    </div>
  );
};

// Expense Category Breakdown
const ExpenseCategoryChart: React.FC = () => {
  const { personalTransactions, personalCategories } = usePersonalFinance();
  
  const expenseData = useMemo(() => {
    const currentMonth = new Date();
    const monthExpenses = personalTransactions.filter(t => {
      const tDate = new Date(t.date);
      return t.type === 'Expense' &&
             tDate.getMonth() === currentMonth.getMonth() &&
             tDate.getFullYear() === currentMonth.getFullYear();
    });
    
    const categoryTotals = monthExpenses.reduce((acc, transaction) => {
      const category = personalCategories.find(c => c.id === transaction.category_id);
      const categoryName = category?.name || 'غير محدد';
      acc[categoryName] = (acc[categoryName] || 0) + transaction.amount;
      return acc;
    }, {} as Record<string, number>);
    
    return Object.entries(categoryTotals).map(([name, value]) => ({
      name,
      value,
      percentage: ((value / monthExpenses.reduce((sum, t) => sum + t.amount, 0)) * 100).toFixed(1)
    }));
  }, [personalTransactions, personalCategories]);
  
  return (
    <div className="card">
      <h3 className="heading-3 mb-4">توزيع المصروفات - Expense Distribution</h3>
      <ResponsiveContainer width="100%" height={300}>
        <PieChart>
          <Pie
            data={expenseData}
            cx="50%"
            cy="50%"
            labelLine={false}
            label={({ name, percentage }) => `${name} (${percentage}%)`}
            outerRadius={80}
            fill="var(--primary)"
            dataKey="value"
          />
          <Tooltip />
        </PieChart>
      </ResponsiveContainer>
    </div>
  );
};
```

### معايير القبول - Acceptance Criteria
- ✅ Personal dashboard completely separate from project dashboard
- ✅ All KPI cards showing personal financial data only  
- ✅ Income vs expenses chart with historical data
- ✅ Expense category breakdown working properly
- ✅ Net worth calculation and display
- ✅ Savings rate calculation and trending
- ✅ Recent personal transactions display

### الملفات المتوقعة - Expected Files
- `src/pages/PersonalFinance/PersonalDashboard.tsx`
- `src/components/PersonalFinance/PersonalKPICards.tsx`
- `src/components/PersonalFinance/IncomeExpenseChart.tsx`
- `src/components/PersonalFinance/ExpenseCategoryChart.tsx`

---

## 💳 Prompt 4.3: Personal Transaction Management

### السياق والمرجع - Context & Reference
Based on `docs/PRD-for-System.md` **Requirement 9: Personal Finance Module**, section 3.7.3, implement personal transaction management with custom categories and recurring transactions.

### المهمة المطلوبة - Required Task  
Create the complete personal transaction management system with custom categorization, recurring transactions, and bulk import capabilities.

### التفاصيل التقنية - Technical Details

**Personal Transaction Form:**
```typescript
interface PersonalTransactionFormProps {
  transaction?: PersonalTransaction;
  onSubmit: (transaction: Omit<PersonalTransaction, 'id'>) => Promise<void>;
  onCancel: () => void;
}

const PersonalTransactionForm: React.FC<PersonalTransactionFormProps> = ({ 
  transaction, 
  onSubmit, 
  onCancel 
}) => {
  const { personalAccounts, personalCategories } = usePersonalFinance();
  const [formData, setFormData] = useState<Partial<PersonalTransaction>>({
    type: 'Expense',
    currency: 'YER',
    date: new Date().toISOString().split('T')[0],
    ...transaction
  });

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!formData.account_id || !formData.amount || !formData.description) {
      return;
    }

    await onSubmit(formData as Omit<PersonalTransaction, 'id'>);
    
    // Handle recurring transaction setup
    if (formData.is_recurring && formData.recurring_pattern) {
      await setupRecurringTransaction(formData);
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-6">
      {/* Transaction Type */}
      <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
        {['Income', 'Expense', 'Transfer', 'Investment'].map(type => (
          <button
            key={type}
            type="button"
            onClick={() => setFormData({ ...formData, type: type as any })}
            className={`p-3 rounded-lg border-2 transition-colors ${
              formData.type === type
                ? 'border-primary bg-primary/10 text-primary'
                : 'border-gray-300 hover:border-gray-400'
            }`}
          >
            {type === 'Income' && '💰 دخل'}
            {type === 'Expense' && '💸 مصروف'}
            {type === 'Transfer' && '🔄 تحويل'}
            {type === 'Investment' && '📈 استثمار'}
          </button>
        ))}
      </div>

      {/* Account Selection */}
      <div>
        <label className="block text-sm font-medium mb-2">
          الحساب - Account
        </label>
        <select
          value={formData.account_id || ''}
          onChange={(e) => setFormData({ ...formData, account_id: e.target.value })}
          className="input-primary w-full"
          required
        >
          <option value="">اختر حساب - Select Account</option>
          {personalAccounts.filter(a => a.is_active).map(account => (
            <option key={account.id} value={account.id}>
              {account.name} ({account.type}) - {account.currency}
            </option>
          ))}
        </select>
      </div>

      {/* Category Selection */}
      <div>
        <label className="block text-sm font-medium mb-2">
          التصنيف - Category
        </label>
        <select
          value={formData.category_id || ''}
          onChange={(e) => setFormData({ ...formData, category_id: e.target.value })}
          className="input-primary w-full"
        >
          <option value="">اختر تصنيف - Select Category</option>
          {personalCategories
            .filter(c => c.type === formData.type || 
              (formData.type === 'Transfer' || formData.type === 'Investment'))
            .map(category => (
            <option key={category.id} value={category.id}>
              {category.name}
            </option>
          ))}
        </select>
      </div>

      {/* Amount and Currency */}
      <div className="grid grid-cols-2 gap-4">
        <div>
          <label className="block text-sm font-medium mb-2">
            المبلغ - Amount
          </label>
          <input
            type="number"
            step="0.01"
            min="0"
            value={formData.amount || ''}
            onChange={(e) => setFormData({ ...formData, amount: parseFloat(e.target.value) })}
            className="input-primary w-full"
            required
          />
        </div>
        <div>
          <label className="block text-sm font-medium mb-2">
            العملة - Currency
          </label>
          <select
            value={formData.currency}
            onChange={(e) => setFormData({ ...formData, currency: e.target.value as Currency })}
            className="input-primary w-full"
          >
            <option value="YER">ريال يمني - YER</option>
            <option value="USD">دولار أمريكي - USD</option>
            <option value="SAR">ريال سعودي - SAR</option>
          </select>
        </div>
      </div>

      {/* Description */}
      <div>
        <label className="block text-sm font-medium mb-2">
          الوصف - Description
        </label>
        <input
          type="text"
          value={formData.description || ''}
          onChange={(e) => setFormData({ ...formData, description: e.target.value })}
          className="input-primary w-full"
          placeholder="وصف المعاملة..."
          required
        />
      </div>

      {/* Date */}
      <div>
        <label className="block text-sm font-medium mb-2">
          التاريخ - Date
        </label>
        <input
          type="date"
          value={formData.date || ''}
          onChange={(e) => setFormData({ ...formData, date: e.target.value })}
          className="input-primary w-full"
          required
        />
      </div>

      {/* Recurring Transaction */}
      <div className="flex items-center gap-3">
        <input
          type="checkbox"
          id="recurring"
          checked={formData.is_recurring || false}
          onChange={(e) => setFormData({ ...formData, is_recurring: e.target.checked })}
          className="w-4 h-4"
        />
        <label htmlFor="recurring" className="text-sm font-medium">
          معاملة متكررة - Recurring Transaction
        </label>
      </div>

      {formData.is_recurring && (
        <RecurringPatternSelector
          pattern={formData.recurring_pattern}
          onChange={(pattern) => setFormData({ ...formData, recurring_pattern: pattern })}
        />
      )}

      {/* Submit Buttons */}
      <div className="flex gap-4">
        <button type="submit" className="btn-primary flex-1">
          حفظ المعاملة - Save Transaction
        </button>
        <button type="button" onClick={onCancel} className="btn-secondary flex-1">
          إلغاء - Cancel
        </button>
      </div>
    </form>
  );
};
```

**Recurring Transaction System:**
```typescript
interface RecurringPattern {
  frequency: 'daily' | 'weekly' | 'monthly' | 'quarterly' | 'yearly';
  interval: number; // Every X frequency units
  end_date?: string;
  max_occurrences?: number;
  day_of_week?: number; // For weekly
  day_of_month?: number; // For monthly
}

const RecurringPatternSelector: React.FC<{
  pattern?: RecurringPattern;
  onChange: (pattern: RecurringPattern) => void;
}> = ({ pattern, onChange }) => {
  const [frequency, setFrequency] = useState<RecurringPattern['frequency']>(pattern?.frequency || 'monthly');
  const [interval, setInterval] = useState(pattern?.interval || 1);

  useEffect(() => {
    onChange({
      frequency,
      interval,
      ...pattern
    });
  }, [frequency, interval]);

  return (
    <div className="bg-gray-50 p-4 rounded-lg space-y-4">
      <h4 className="font-medium">نمط التكرار - Recurring Pattern</h4>
      
      <div className="grid grid-cols-2 gap-4">
        <div>
          <label className="block text-sm mb-2">التكرار - Frequency</label>
          <select
            value={frequency}
            onChange={(e) => setFrequency(e.target.value as RecurringPattern['frequency'])}
            className="input-primary w-full"
          >
            <option value="daily">يومي - Daily</option>
            <option value="weekly">أسبوعي - Weekly</option>
            <option value="monthly">شهري - Monthly</option>
            <option value="quarterly">ربع سنوي - Quarterly</option>
            <option value="yearly">سنوي - Yearly</option>
          </select>
        </div>
        
        <div>
          <label className="block text-sm mb-2">كل - Every</label>
          <input
            type="number"
            min="1"
            value={interval}
            onChange={(e) => setInterval(parseInt(e.target.value))}
            className="input-primary w-full"
          />
        </div>
      </div>
    </div>
  );
};
```

**Bulk Import System:**
```typescript
const BulkImportTransactions: React.FC = () => {
  const { addPersonalTransaction } = usePersonalFinance();
  const [isImporting, setIsImporting] = useState(false);
  const [importResults, setImportResults] = useState<{
    success: number;
    errors: string[];
  } | null>(null);

  const handleFileUpload = async (file: File) => {
    setIsImporting(true);
    try {
      const text = await file.text();
      const rows = text.split('\n').map(row => row.split(','));
      
      let successCount = 0;
      const errors: string[] = [];
      
      for (let i = 1; i < rows.length; i++) { // Skip header
        try {
          const [date, type, amount, currency, description, account, category] = rows[i];
          
          if (!date || !type || !amount || !description) {
            errors.push(`Row ${i + 1}: Missing required fields`);
            continue;
          }
          
          const transaction: Omit<PersonalTransaction, 'id'> = {
            user_id: '', // Will be set by context
            type: type as PersonalTransaction['type'],
            amount: parseFloat(amount),
            currency: currency as Currency || 'YER',
            description: description.trim(),
            date: new Date(date).toISOString().split('T')[0],
            account_id: account || '', // Should map to account names
            category_id: category || '', // Should map to category names
            created_at: new Date().toISOString()
          };
          
          await addPersonalTransaction(transaction);
          successCount++;
          
        } catch (error) {
          errors.push(`Row ${i + 1}: ${error.message}`);
        }
      }
      
      setImportResults({ success: successCount, errors });
    } catch (error) {
      setImportResults({ success: 0, errors: [error.message] });
    } finally {
      setIsImporting(false);
    }
  };

  return (
    <div className="card">
      <h3 className="heading-3 mb-4">استيراد معاملات - Import Transactions</h3>
      
      <div className="space-y-4">
        <div className="border-2 border-dashed border-gray-300 rounded-lg p-6 text-center">
          <Upload className="w-12 h-12 text-gray-400 mx-auto mb-4" />
          <p className="text-gray-600 mb-2">
            اسحب وضع ملف CSV أو انقر للاختيار
          </p>
          <input
            type="file"
            accept=".csv"
            onChange={(e) => {
              const file = e.target.files?.[0];
              if (file) handleFileUpload(file);
            }}
            className="hidden"
            id="file-upload"
          />
          <label htmlFor="file-upload" className="btn-primary cursor-pointer">
            اختيار ملف - Choose File
          </label>
        </div>

        {isImporting && (
          <div className="flex items-center gap-2 text-primary">
            <div className="animate-spin w-4 h-4 border-2 border-primary border-t-transparent rounded-full"></div>
            <span>جاري الاستيراد... - Importing...</span>
          </div>
        )}

        {importResults && (
          <div className="bg-gray-50 p-4 rounded-lg">
            <h4 className="font-medium mb-2">نتائج الاستيراد - Import Results</h4>
            <p className="text-success mb-2">
              تم استيراد {importResults.success} معاملة بنجاح
            </p>
            {importResults.errors.length > 0 && (
              <div>
                <p className="text-error font-medium mb-2">أخطاء:</p>
                <ul className="text-sm text-error space-y-1">
                  {importResults.errors.map((error, index) => (
                    <li key={index}>• {error}</li>
                  ))}
                </ul>
              </div>
            )}
          </div>
        )}
      </div>
    </div>
  );
};
```

### معايير القبول - Acceptance Criteria
- ✅ Personal transaction form with all required fields working
- ✅ Custom category selection for personal transactions
- ✅ Recurring transaction setup and processing
- ✅ Bulk import from CSV files functional  
- ✅ Transaction validation and error handling
- ✅ Multi-currency support in personal transactions
- ✅ Split transaction capability implemented

### الملفات المتوقعة - Expected Files
- `src/pages/PersonalFinance/PersonalTransactions.tsx`
- `src/components/PersonalFinance/PersonalTransactionForm.tsx`
- `src/components/PersonalFinance/RecurringPatternSelector.tsx`
- `src/components/PersonalFinance/BulkImportTransactions.tsx`

---

## 🎯 Prompt 4.4: Personal Financial Planning & Goals

### السياق والمرجع - Context & Reference
According to `docs/PRD-for-System.md` **Requirement 9: Personal Finance Module**, section 3.7.4, implement financial planning tools with budget management and goal tracking.

### المهمة المطلوبة - Required Task
Create comprehensive financial planning tools including budget management, goal tracking, and debt management for personal finances.

### التفاصيل التقنية - Technical Details

**Financial Goals System:**
```typescript
interface PersonalFinancialGoal {
  id: string;
  user_id: string;
  name: string;
  description?: string;
  goal_type: 'savings' | 'debt_reduction' | 'investment' | 'purchase' | 'emergency_fund';
  target_amount: number;
  current_amount: number;
  currency: Currency;
  target_date?: string;
  priority: 'low' | 'medium' | 'high';
  status: 'active' | 'paused' | 'completed' | 'cancelled';
  auto_contribution_amount?: number;
  auto_contribution_frequency?: 'weekly' | 'monthly';
  linked_account_id?: string;
  created_at: string;
  completed_at?: string;
}

interface GoalContribution {
  id: string;
  goal_id: string;
  amount: number;
  contribution_date: string;
  notes?: string;
  transaction_id?: string;
  is_automatic: boolean;
}

const PersonalGoalsManager: React.FC = () => {
  const [goals, setGoals] = useState<PersonalFinancialGoal[]>([]);
  const [showGoalForm, setShowGoalForm] = useState(false);

  const calculateGoalProgress = (goal: PersonalFinancialGoal) => {
    const progress = (goal.current_amount / goal.target_amount) * 100;
    const remaining = goal.target_amount - goal.current_amount;
    
    if (goal.target_date) {
      const daysRemaining = Math.ceil(
        (new Date(goal.target_date).getTime() - new Date().getTime()) / (1000 * 60 * 60 * 24)
      );
      const monthlyRequired = remaining / Math.max(1, daysRemaining / 30);
      
      return {
        percentage: Math.min(100, progress),
        remainingAmount: remaining,
        daysRemaining,
        monthlyRequired,
        isOnTrack: monthlyRequired <= (goal.auto_contribution_amount || 0)
      };
    }
    
    return {
      percentage: Math.min(100, progress),
      remainingAmount: remaining
    };
  };

  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="heading-2">الأهداف المالية - Financial Goals</h2>
        <button
          onClick={() => setShowGoalForm(true)}
          className="btn-primary flex items-center gap-2"
        >
          <Plus className="w-4 h-4" />
          هدف جديد - New Goal
        </button>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6">
        {goals.map(goal => {
          const progress = calculateGoalProgress(goal);
          
          return (
            <div key={goal.id} className="card">
              <div className="flex items-start justify-between mb-4">
                <div>
                  <h3 className="heading-4">{goal.name}</h3>
                  <p className="text-sm text-gray-400">{goal.description}</p>
                </div>
                <span className={`px-2 py-1 rounded-full text-xs ${
                  goal.priority === 'high' ? 'bg-error/20 text-error' :
                  goal.priority === 'medium' ? 'bg-warning/20 text-warning' :
                  'bg-gray-200 text-gray-600'
                }`}>
                  {goal.priority === 'high' ? 'عالي' : 
                   goal.priority === 'medium' ? 'متوسط' : 'منخفض'}
                </span>
              </div>

              <div className="mb-4">
                <div className="flex justify-between text-sm mb-2">
                  <span>التقدم - Progress</span>
                  <span>{progress.percentage.toFixed(1)}%</span>
                </div>
                <div className="w-full bg-gray-200 rounded-full h-2">
                  <div 
                    className="bg-primary h-2 rounded-full transition-all duration-300"
                    style={{ width: `${progress.percentage}%` }}
                  ></div>
                </div>
                <div className="flex justify-between text-xs text-gray-500 mt-1">
                  <span>{goal.current_amount.toLocaleString()} {goal.currency}</span>
                  <span>{goal.target_amount.toLocaleString()} {goal.currency}</span>
                </div>
              </div>

              {progress.remainingAmount > 0 && (
                <div className="text-sm space-y-1">
                  <div className="flex justify-between">
                    <span>المتبقي - Remaining:</span>
                    <span className="font-medium">
                      {progress.remainingAmount.toLocaleString()} {goal.currency}
                    </span>
                  </div>
                  
                  {progress.daysRemaining && (
                    <>
                      <div className="flex justify-between">
                        <span>الأيام المتبقية - Days Left:</span>
                        <span>{progress.daysRemaining}</span>
                      </div>
                      
                      <div className="flex justify-between">
                        <span>مطلوب شهرياً - Monthly Required:</span>
                        <span className={progress.isOnTrack ? 'text-success' : 'text-warning'}>
                          {progress.monthlyRequired.toLocaleString()} {goal.currency}
                        </span>
                      </div>
                    </>
                  )}
                </div>
              )}

              <div className="mt-4 flex gap-2">
                <button 
                  className="btn-primary flex-1 text-sm"
                  onClick={() => openContributionModal(goal)}
                >
                  إضافة مساهمة
                </button>
                <button 
                  className="btn-secondary px-3"
                  onClick={() => editGoal(goal)}
                >
                  <Edit className="w-4 h-4" />
                </button>
              </div>
            </div>
          );
        })}
      </div>

      {showGoalForm && (
        <PersonalGoalForm
          onSubmit={createGoal}
          onCancel={() => setShowGoalForm(false)}
        />
      )}
    </div>
  );
};
```

**Budget Management System:**
```typescript
interface PersonalBudget {
  id: string;
  user_id: string;
  name: string;
  period: 'weekly' | 'monthly' | 'quarterly' | 'yearly';
  start_date: string;
  end_date: string;
  currency: Currency;
  total_income_budget: number;
  total_expense_budget: number;
  categories: PersonalBudgetCategory[];
  status: 'active' | 'completed' | 'cancelled';
}

interface PersonalBudgetCategory {
  category_id: string;
  budgeted_amount: number;
  spent_amount: number;
  remaining_amount: number;
  percentage_used: number;
}

const PersonalBudgetManager: React.FC = () => {
  const { personalTransactions, personalCategories } = usePersonalFinance();
  const [currentBudget, setCurrentBudget] = useState<PersonalBudget | null>(null);

  const calculateBudgetPerformance = (budget: PersonalBudget) => {
    const budgetTransactions = personalTransactions.filter(t => {
      const tDate = new Date(t.date);
      const startDate = new Date(budget.start_date);
      const endDate = new Date(budget.end_date);
      return tDate >= startDate && tDate <= endDate;
    });

    const actualIncome = budgetTransactions
      .filter(t => t.type === 'Income')
      .reduce((sum, t) => sum + t.amount, 0);

    const actualExpenses = budgetTransactions
      .filter(t => t.type === 'Expense')
      .reduce((sum, t) => sum + t.amount, 0);

    const categoryPerformance = budget.categories.map(budgetCat => {
      const categoryTransactions = budgetTransactions.filter(t => 
        t.type === 'Expense' && t.category_id === budgetCat.category_id
      );
      
      const spent = categoryTransactions.reduce((sum, t) => sum + t.amount, 0);
      const remaining = budgetCat.budgeted_amount - spent;
      const percentage = (spent / budgetCat.budgeted_amount) * 100;

      return {
        ...budgetCat,
        spent_amount: spent,
        remaining_amount: remaining,
        percentage_used: percentage,
        status: percentage > 100 ? 'over' : percentage > 80 ? 'warning' : 'ok'
      };
    });

    return {
      income: {
        budgeted: budget.total_income_budget,
        actual: actualIncome,
        variance: actualIncome - budget.total_income_budget
      },
      expenses: {
        budgeted: budget.total_expense_budget,
        actual: actualExpenses,
        variance: actualExpenses - budget.total_expense_budget
      },
      categories: categoryPerformance,
      netBudgeted: budget.total_income_budget - budget.total_expense_budget,
      netActual: actualIncome - actualExpenses
    };
  };

  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h2 className="heading-2">إدارة الميزانية - Budget Management</h2>
        <button className="btn-primary">ميزانية جديدة - New Budget</button>
      </div>

      {currentBudget && (
        <BudgetPerformanceCard 
          budget={currentBudget}
          performance={calculateBudgetPerformance(currentBudget)}
        />
      )}
    </div>
  );
};
```

### معايير القبول - Acceptance Criteria
- ✅ Financial goals creation and tracking working
- ✅ Goal progress calculation and visualization
- ✅ Budget creation and category allocation
- ✅ Budget vs actual tracking and alerts
- ✅ Debt management and payoff planning
- ✅ Automated contribution setup for goals
- ✅ Budget performance analytics and reporting

### الملفات المتوقعة - Expected Files
- `src/pages/PersonalFinance/PersonalGoals.tsx`
- `src/pages/PersonalFinance/PersonalBudgets.tsx`
- `src/components/PersonalFinance/PersonalGoalForm.tsx`
- `src/components/PersonalFinance/BudgetManager.tsx`
- `src/components/PersonalFinance/DebtManager.tsx`
- `supabase/migrations/011_personal_goals_budgets.sql`

---

## 🔗 Phase 4 Completion Checklist

### تحقق من الإنجاز - Completion Verification

قبل الانتقال للمرحلة التالية، تأكد من:

- [ ] **Module Isolation**: Personal finance completely separated from project data
- [ ] **Additional Security**: Extra authentication layer working for Admin users
- [ ] **Personal Dashboard**: Complete with KPIs, charts, and analytics
- [ ] **Transaction Management**: Personal transactions with custom categories
- [ ] **Recurring Transactions**: Setup and automation working properly
- [ ] **Financial Goals**: Goal creation, tracking, and progress monitoring  
- [ ] **Budget Management**: Budget creation, tracking, and performance analysis
- [ ] **Data Validation**: Complete isolation verified through testing

### اختبارات المطلوبة - Required Tests

1. **Data Isolation**:
   - Verify personal data not visible in project modules
   - Test RLS policies preventing cross-data access
   - Confirm backup processes maintain separation

2. **Personal Finance Functions**:
   - Test personal transaction CRUD operations
   - Verify goal tracking and contributions
   - Test budget creation and monitoring
   - Confirm recurring transaction processing

3. **Security Tests**:
   - Test additional authentication requirement
   - Verify Admin-only access enforcement
   - Test session timeout for personal finance

4. **Performance Tests**:
   - Test with large personal transaction datasets
   - Verify chart rendering performance
   - Test bulk import functionality

### البيانات التجريبية - Test Data Requirements

Create comprehensive test data:
- Multiple personal accounts (Cash, Bank, Investment)
- Diverse transaction categories and subcategories
- Sample financial goals with different priorities
- Budget data with various categories
- Recurring transaction patterns
- Historical data for trend analysis

### الخطوة التالية - Next Step

بعد التأكد من اكتمال جميع متطلبات المرحلة الرابعة، انتقل إلى:
**`05-Phase-5-Advanced-Features-Prompts.md`**

---

**ملاحظة حاسمة**: تأكد من العزل التام للبيانات الشخصية عن بيانات المشروع - هذا متطلب أمني أساسي في النظام ولا يمكن التهاون فيه.