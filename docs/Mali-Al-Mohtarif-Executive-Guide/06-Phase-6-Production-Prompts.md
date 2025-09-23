# Mali Al-Mohtarif - Phase 6: Production & Deployment Prompts
# المرحلة السادسة: أوامر الإنتاج والنشر

## نظرة عامة على المرحلة - Phase Overview

هذه المرحلة النهائية تركز على تحضير النظام للبيئة الإنتاجية، بما يشمل تحسين الأداء، والاختبارات الشاملة، والأمان المتقدم، والنشر والتسليم النهائي.

This final phase focuses on preparing the system for production environment, including performance optimization, comprehensive testing, advanced security, and final deployment and handoff.

---

## 🚀 Prompt 6.1: Production Optimization & Performance Tuning

### السياق والمرجع - Context & Reference
Based on the performance requirements specified throughout `docs/PRD-for-System.md`, implement comprehensive production optimizations to ensure the system meets all performance criteria.

### المهمة المطلوبة - Required Task
Optimize the entire system for production deployment, including database performance, frontend optimization, caching strategies, and monitoring implementation.

### التفاصيل التقنية - Technical Details

**Performance Monitoring Setup:**
```typescript
// Performance monitoring and analytics
interface PerformanceMetrics {
  pageLoadTime: number;
  firstContentfulPaint: number;
  timeToInteractive: number;
  cumulativeLayoutShift: number;
  databaseQueryTime: number;
  apiResponseTime: number;
  memoryUsage: number;
  errorRate: number;
}

const PerformanceMonitor = {
  // Web Vitals monitoring
  measureWebVitals: () => {
    // Implement Core Web Vitals measurement
    if (typeof window !== 'undefined') {
      import('web-vitals').then(({ getCLS, getFID, getFCP, getLCP, getTTFB }) => {
        getCLS((metric) => logMetric('CLS', metric.value));
        getFID((metric) => logMetric('FID', metric.value));
        getFCP((metric) => logMetric('FCP', metric.value));
        getLCP((metric) => logMetric('LCP', metric.value));
        getTTFB((metric) => logMetric('TTFB', metric.value));
      });
    }
  },

  // Database performance monitoring
  measureDatabasePerformance: async (queryName: string, queryFn: () => Promise<any>) => {
    const startTime = performance.now();
    try {
      const result = await queryFn();
      const endTime = performance.now();
      const duration = endTime - startTime;
      
      logMetric('database_query', {
        query: queryName,
        duration,
        timestamp: new Date().toISOString()
      });
      
      return result;
    } catch (error) {
      logError('database_error', { query: queryName, error: error.message });
      throw error;
    }
  },

  // API performance monitoring
  measureApiCall: async (endpoint: string, options: RequestInit) => {
    const startTime = performance.now();
    try {
      const response = await fetch(endpoint, options);
      const endTime = performance.now();
      const duration = endTime - startTime;
      
      logMetric('api_call', {
        endpoint,
        duration,
        status: response.status,
        timestamp: new Date().toISOString()
      });
      
      return response;
    } catch (error) {
      logError('api_error', { endpoint, error: error.message });
      throw error;
    }
  }
};
```

**Database Optimization:**
```sql
-- Production database optimizations
-- Indexes for frequently queried columns
CREATE INDEX IF NOT EXISTS idx_transactions_date ON transactions(transaction_date);
CREATE INDEX IF NOT EXISTS idx_transactions_account ON transactions(account_code);
CREATE INDEX IF NOT EXISTS idx_transactions_type ON transactions(type);
CREATE INDEX IF NOT EXISTS idx_transactions_currency ON transactions(currency);
CREATE INDEX IF NOT EXISTS idx_transactions_user ON transactions(created_by);

-- Composite indexes for common query patterns
CREATE INDEX IF NOT EXISTS idx_transactions_date_type ON transactions(transaction_date, type);
CREATE INDEX IF NOT EXISTS idx_transactions_account_date ON transactions(account_code, transaction_date);

-- Chart of accounts indexes
CREATE INDEX IF NOT EXISTS idx_accounts_parent ON chart_of_accounts(parent_id);
CREATE INDEX IF NOT EXISTS idx_accounts_type ON chart_of_accounts(type);
CREATE INDEX IF NOT EXISTS idx_accounts_code ON chart_of_accounts(account_code);

-- Contractor indexes
CREATE INDEX IF NOT EXISTS idx_contractors_active ON contractors(is_active);
CREATE INDEX IF NOT EXISTS idx_contractors_specialty ON contractors(specialty);

-- Loan indexes
CREATE INDEX IF NOT EXISTS idx_loans_status ON loans(status);
CREATE INDEX IF NOT EXISTS idx_loans_due_date ON loans(due_date);
CREATE INDEX IF NOT EXISTS idx_loans_borrower ON loans(borrower_name);

-- Personal finance indexes (for admin users)
CREATE INDEX IF NOT EXISTS idx_personal_transactions_user_date ON personal_finance.transactions(user_id, transaction_date);
CREATE INDEX IF NOT EXISTS idx_personal_accounts_user ON personal_finance.accounts(user_id);

-- Analyze table statistics for query planner
ANALYZE transactions;
ANALYZE chart_of_accounts;
ANALYZE contractors;
ANALYZE loans;

-- Vacuum and reindex for optimal performance
VACUUM ANALYZE;
```

**Frontend Performance Optimization:**
```typescript
// Code splitting and lazy loading
const LazyDashboard = lazy(() => import('../pages/Dashboard'));
const LazyTransactions = lazy(() => import('../pages/Transactions'));
const LazyContractors = lazy(() => import('../pages/Contractors'));
const LazyLoans = lazy(() => import('../pages/Loans'));
const LazyReports = lazy(() => import('../pages/Reports'));
const LazyAnalytics = lazy(() => import('../pages/Analytics'));
const LazyPersonalFinance = lazy(() => import('../pages/PersonalFinance/PersonalDashboard'));

// Memoization for expensive calculations
const MemoizedDashboard = memo(() => {
  const { transactions, isLoading } = useTransactions();
  
  const dashboardMetrics = useMemo(() => {
    if (!transactions.length) return null;
    
    return {
      treasuryBalance: calculateTreasuryBalance(transactions),
      totalExpenses: calculateTotalExpenses(transactions),
      contractorSummary: calculateContractorSummary(transactions),
      loansSummary: calculateLoansSummary(transactions)
    };
  }, [transactions]);
  
  if (isLoading || !dashboardMetrics) {
    return <DashboardSkeleton />;
  }
  
  return <Dashboard metrics={dashboardMetrics} />;
});

// Virtual scrolling for large transaction lists
const VirtualizedTransactionTable: React.FC<{ transactions: Transaction[] }> = ({ 
  transactions 
}) => {
  const [filteredTransactions, setFilteredTransactions] = useState(transactions);
  
  const rowRenderer = useCallback(({ index, key, style }: any) => {
    const transaction = filteredTransactions[index];
    return (
      <div key={key} style={style} className="transaction-row">
        <TransactionRow transaction={transaction} />
      </div>
    );
  }, [filteredTransactions]);
  
  return (
    <div className="h-96">
      <AutoSizer>
        {({ height, width }) => (
          <List
            height={height}
            width={width}
            rowCount={filteredTransactions.length}
            rowHeight={60}
            rowRenderer={rowRenderer}
          />
        )}
      </AutoSizer>
    </div>
  );
};

// Debounced search optimization
const useDebounced = (value: string, delay: number) => {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
};

const OptimizedSearchBar: React.FC = () => {
  const [searchTerm, setSearchTerm] = useState('');
  const debouncedSearchTerm = useDebounced(searchTerm, 300);
  const { searchTransactions } = useTransactionSearch();

  useEffect(() => {
    if (debouncedSearchTerm) {
      searchTransactions(debouncedSearchTerm);
    }
  }, [debouncedSearchTerm, searchTransactions]);

  return (
    <input
      type="text"
      value={searchTerm}
      onChange={(e) => setSearchTerm(e.target.value)}
      placeholder="البحث في المعاملات..."
      className="input-primary"
    />
  );
};
```

**Caching Implementation:**
```typescript
// Service Worker for caching
const CACHE_NAME = 'mali-al-mohtarif-v1';
const STATIC_RESOURCES = [
  '/',
  '/static/js/bundle.js',
  '/static/css/main.css',
  '/manifest.json'
];

// Install event - cache static resources
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(STATIC_RESOURCES))
  );
});

// Fetch event - serve from cache with network fallback
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then((response) => {
        // Return cached version or fetch from network
        return response || fetch(event.request);
      })
  );
});

// Application-level caching
const CacheManager = {
  // Cache frequently accessed data
  cache: new Map(),
  
  set: (key: string, data: any, ttl: number = 300000) => { // 5 minutes default
    const expiresAt = Date.now() + ttl;
    CacheManager.cache.set(key, { data, expiresAt });
  },
  
  get: (key: string) => {
    const cached = CacheManager.cache.get(key);
    if (!cached) return null;
    
    if (Date.now() > cached.expiresAt) {
      CacheManager.cache.delete(key);
      return null;
    }
    
    return cached.data;
  },
  
  invalidate: (pattern: string) => {
    for (const key of CacheManager.cache.keys()) {
      if (key.includes(pattern)) {
        CacheManager.cache.delete(key);
      }
    }
  }
};

// Cached data hooks
const useCachedTransactions = () => {
  const [transactions, setTransactions] = useState<Transaction[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  
  useEffect(() => {
    const fetchTransactions = async () => {
      const cacheKey = 'transactions_all';
      const cached = CacheManager.get(cacheKey);
      
      if (cached) {
        setTransactions(cached);
        setIsLoading(false);
        return;
      }
      
      try {
        const data = await supabase
          .from('transactions')
          .select('*')
          .order('transaction_date', { ascending: false });
        
        if (data.data) {
          CacheManager.set(cacheKey, data.data);
          setTransactions(data.data);
        }
      } catch (error) {
        console.error('Failed to fetch transactions:', error);
      } finally {
        setIsLoading(false);
      }
    };
    
    fetchTransactions();
  }, []);
  
  return { transactions, isLoading };
};
```

### معايير القبول - Acceptance Criteria
- ✅ Page load time under 3 seconds for all major pages
- ✅ Database queries optimized with proper indexes
- ✅ Frontend code split and lazy loaded appropriately
- ✅ Virtual scrolling implemented for large lists
- ✅ Caching strategy implemented for frequently accessed data
- ✅ Performance monitoring and alerting set up
- ✅ Core Web Vitals meeting Google's recommended thresholds

### الملفات المتوقعة - Expected Files
- `src/utils/performance.ts`
- `src/components/Common/VirtualizedTable.tsx`
- `src/hooks/useCachedData.ts`
- `public/sw.js`
- `supabase/migrations/013_production_indexes.sql`

---

## 🔒 Prompt 6.2: Advanced Security & Compliance Implementation

### السياق والمرجع - Context & Reference
According to `docs/PRD-for-System.md` **Requirement 13: Security and Data Protection**, implement comprehensive security measures and compliance features for production deployment.

### المهمة المطلوبة - Required Task
Implement advanced security features including enhanced authentication, data encryption, audit logging, and compliance measures required for production financial system.

### التفاصيل التقنية - Technical Details

**Enhanced Authentication & Session Management:**
```typescript
// Advanced authentication with security enhancements
interface SecurityConfig {
  maxLoginAttempts: number;
  lockoutDuration: number; // in minutes
  sessionTimeout: number; // in minutes
  passwordPolicy: PasswordPolicy;
  twoFactorAuth: boolean;
  ipWhitelist?: string[];
}

interface PasswordPolicy {
  minLength: number;
  requireUppercase: boolean;
  requireLowercase: boolean;
  requireNumbers: boolean;
  requireSpecialChars: boolean;
  preventReuse: number; // Number of previous passwords to remember
  maxAge: number; // Password expiry in days
}

const SECURITY_CONFIG: SecurityConfig = {
  maxLoginAttempts: 5,
  lockoutDuration: 30,
  sessionTimeout: 30,
  passwordPolicy: {
    minLength: 12,
    requireUppercase: true,
    requireLowercase: true,
    requireNumbers: true,
    requireSpecialChars: true,
    preventReuse: 5,
    maxAge: 90
  },
  twoFactorAuth: true
};

// Enhanced authentication service
class AuthenticationService {
  private static instance: AuthenticationService;
  
  static getInstance(): AuthenticationService {
    if (!AuthenticationService.instance) {
      AuthenticationService.instance = new AuthenticationService();
    }
    return AuthenticationService.instance;
  }

  async authenticateUser(email: string, password: string, totpCode?: string): Promise<{
    success: boolean;
    user?: User;
    requiresTwoFactor?: boolean;
    error?: string;
  }> {
    try {
      // Check for account lockout
      const lockoutStatus = await this.checkAccountLockout(email);
      if (lockoutStatus.isLocked) {
        return {
          success: false,
          error: `Account locked. Try again in ${lockoutStatus.minutesRemaining} minutes.`
        };
      }

      // Validate credentials
      const { data, error } = await supabase.auth.signInWithPassword({
        email,
        password
      });

      if (error) {
        await this.recordFailedAttempt(email);
        return { success: false, error: error.message };
      }

      // Check if 2FA is required
      if (SECURITY_CONFIG.twoFactorAuth && data.user) {
        const requires2FA = await this.userRequires2FA(data.user.id);
        if (requires2FA && !totpCode) {
          return { success: false, requiresTwoFactor: true };
        }

        if (requires2FA && totpCode) {
          const isValidTOTP = await this.validateTOTP(data.user.id, totpCode);
          if (!isValidTOTP) {
            return { success: false, error: 'Invalid 2FA code' };
          }
        }
      }

      // Reset failed attempts on successful login
      await this.resetFailedAttempts(email);
      
      // Log successful authentication
      await this.logSecurityEvent('successful_login', {
        user_id: data.user.id,
        email: data.user.email,
        ip_address: await this.getClientIP(),
        user_agent: navigator.userAgent
      });

      return { success: true, user: data.user as User };
      
    } catch (error) {
      return { success: false, error: 'Authentication service error' };
    }
  }

  private async checkAccountLockout(email: string): Promise<{
    isLocked: boolean;
    minutesRemaining?: number;
  }> {
    const { data } = await supabase
      .from('user_security')
      .select('failed_attempts, last_failed_attempt')
      .eq('email', email)
      .single();

    if (!data || data.failed_attempts < SECURITY_CONFIG.maxLoginAttempts) {
      return { isLocked: false };
    }

    const lockoutEnd = new Date(data.last_failed_attempt);
    lockoutEnd.setMinutes(lockoutEnd.getMinutes() + SECURITY_CONFIG.lockoutDuration);

    if (new Date() < lockoutEnd) {
      const minutesRemaining = Math.ceil((lockoutEnd.getTime() - new Date().getTime()) / (1000 * 60));
      return { isLocked: true, minutesRemaining };
    }

    return { isLocked: false };
  }

  private async recordFailedAttempt(email: string): Promise<void> {
    await supabase.rpc('record_failed_login_attempt', { user_email: email });
  }

  private async resetFailedAttempts(email: string): Promise<void> {
    await supabase
      .from('user_security')
      .update({ failed_attempts: 0, last_failed_attempt: null })
      .eq('email', email);
  }
}
```

**Data Encryption & Security:**
```typescript
// Client-side encryption utilities
import CryptoJS from 'crypto-js';

class EncryptionService {
  private static readonly ENCRYPTION_KEY = process.env.REACT_APP_ENCRYPTION_KEY || '';

  static encrypt(data: string): string {
    return CryptoJS.AES.encrypt(data, this.ENCRYPTION_KEY).toString();
  }

  static decrypt(encryptedData: string): string {
    const bytes = CryptoJS.AES.decrypt(encryptedData, this.ENCRYPTION_KEY);
    return bytes.toString(CryptoJS.enc.Utf8);
  }

  // Encrypt sensitive fields before storing
  static encryptSensitiveData(data: any): any {
    const sensitiveFields = ['phone', 'email', 'address', 'bank_account'];
    const encrypted = { ...data };

    for (const field of sensitiveFields) {
      if (encrypted[field]) {
        encrypted[`${field}_encrypted`] = this.encrypt(encrypted[field]);
        delete encrypted[field]; // Remove plain text
      }
    }

    return encrypted;
  }

  // Decrypt sensitive fields after retrieving
  static decryptSensitiveData(data: any): any {
    const decrypted = { ...data };

    Object.keys(data).forEach(key => {
      if (key.endsWith('_encrypted')) {
        const originalField = key.replace('_encrypted', '');
        decrypted[originalField] = this.decrypt(data[key]);
        delete decrypted[key]; // Remove encrypted version
      }
    });

    return decrypted;
  }
}

// Secure data handling hooks
const useSecureData = () => {
  const encryptBeforeStore = useCallback((data: any) => {
    return EncryptionService.encryptSensitiveData(data);
  }, []);

  const decryptAfterRetrieve = useCallback((data: any) => {
    return EncryptionService.decryptSensitiveData(data);
  }, []);

  return { encryptBeforeStore, decryptAfterRetrieve };
};
```

**Comprehensive Audit Logging:**
```sql
-- Audit logging tables
CREATE TABLE IF NOT EXISTS audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_type TEXT NOT NULL,
  table_name TEXT,
  record_id TEXT,
  user_id UUID REFERENCES auth.users(id),
  user_email TEXT,
  action TEXT NOT NULL, -- INSERT, UPDATE, DELETE, LOGIN, etc.
  old_values JSONB,
  new_values JSONB,
  ip_address INET,
  user_agent TEXT,
  session_id TEXT,
  timestamp TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE IF NOT EXISTS security_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_type TEXT NOT NULL,
  severity TEXT NOT NULL CHECK (severity IN ('low', 'medium', 'high', 'critical')),
  description TEXT NOT NULL,
  user_id UUID REFERENCES auth.users(id),
  ip_address INET,
  additional_data JSONB,
  timestamp TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE IF NOT EXISTS data_access_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  resource_type TEXT NOT NULL,
  resource_id TEXT,
  action TEXT NOT NULL,
  query_details JSONB,
  response_size INTEGER,
  access_granted BOOLEAN NOT NULL DEFAULT true,
  timestamp TIMESTAMPTZ DEFAULT now()
);

-- Indexes for audit logs
CREATE INDEX idx_audit_logs_timestamp ON audit_logs(timestamp);
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_table ON audit_logs(table_name);
CREATE INDEX idx_security_events_severity ON security_events(severity);
CREATE INDEX idx_data_access_user_time ON data_access_logs(user_id, timestamp);

-- Enable RLS on audit tables
ALTER TABLE audit_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE security_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE data_access_logs ENABLE ROW LEVEL SECURITY;

-- Audit log policies (admin users only)
CREATE POLICY "Admin users can view all audit logs" 
ON audit_logs FOR SELECT 
TO authenticated 
USING (
  EXISTS (
    SELECT 1 FROM auth.users 
    WHERE auth.users.id = auth.uid() 
    AND auth.users.user_metadata->>'role' = 'Admin'
  )
);

-- Trigger functions for automatic audit logging
CREATE OR REPLACE FUNCTION audit_trigger_function()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO audit_logs (
    event_type,
    table_name,
    record_id,
    user_id,
    action,
    old_values,
    new_values
  ) VALUES (
    'table_change',
    TG_TABLE_NAME,
    COALESCE(NEW.id::TEXT, OLD.id::TEXT),
    auth.uid(),
    TG_OP,
    CASE WHEN TG_OP IN ('UPDATE', 'DELETE') THEN row_to_json(OLD) ELSE NULL END,
    CASE WHEN TG_OP IN ('INSERT', 'UPDATE') THEN row_to_json(NEW) ELSE NULL END
  );
  
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Apply audit triggers to critical tables
CREATE TRIGGER audit_transactions_trigger
  AFTER INSERT OR UPDATE OR DELETE ON transactions
  FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();

CREATE TRIGGER audit_contractors_trigger
  AFTER INSERT OR UPDATE OR DELETE ON contractors
  FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();

CREATE TRIGGER audit_loans_trigger
  AFTER INSERT OR UPDATE OR DELETE ON loans
  FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();
```

**GDPR/Privacy Compliance:**
```typescript
// GDPR compliance utilities
interface DataPrivacySettings {
  dataRetentionPeriod: number; // days
  anonymizationEnabled: boolean;
  consentRequired: boolean;
  rightToForget: boolean;
}

const PRIVACY_CONFIG: DataPrivacySettings = {
  dataRetentionPeriod: 2555, // 7 years for financial records
  anonymizationEnabled: true,
  consentRequired: true,
  rightToForget: true
};

class PrivacyComplianceService {
  // Data export for GDPR "Right to Data Portability"
  static async exportUserData(userId: string): Promise<any> {
    const tables = [
      'transactions',
      'contractors', 
      'loans',
      'personal_finance.transactions',
      'personal_finance.accounts'
    ];

    const userData: any = {};

    for (const table of tables) {
      const { data } = await supabase
        .from(table)
        .select('*')
        .eq('user_id', userId);
      
      userData[table] = data;
    }

    return {
      exported_at: new Date().toISOString(),
      user_id: userId,
      data: userData
    };
  }

  // Data anonymization for GDPR "Right to be Forgotten"
  static async anonymizeUserData(userId: string): Promise<void> {
    // Anonymize personal identifiable information
    const anonymizedEmail = `deleted_user_${userId}@deleted.local`;
    const anonymizedName = `Deleted User ${userId.substring(0, 8)}`;

    // Update user record
    await supabase.auth.admin.updateUserById(userId, {
      email: anonymizedEmail,
      user_metadata: {
        name: anonymizedName,
        anonymized: true,
        anonymized_at: new Date().toISOString()
      }
    });

    // Anonymize related records while preserving financial integrity
    await supabase
      .from('transactions')
      .update({ 
        created_by: userId, // Keep for audit but user is anonymized
        description: 'Transaction by anonymized user'
      })
      .eq('created_by', userId);

    // Log the anonymization
    await supabase
      .from('privacy_actions')
      .insert({
        user_id: userId,
        action: 'data_anonymization',
        timestamp: new Date().toISOString()
      });
  }

  // Automated data retention cleanup
  static async cleanupExpiredData(): Promise<void> {
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - PRIVACY_CONFIG.dataRetentionPeriod);

    // Archive old transactions instead of deleting (financial compliance)
    await supabase
      .from('transactions')
      .update({ archived: true })
      .lt('created_at', cutoffDate.toISOString());

    // Delete non-financial data past retention period
    await supabase
      .from('audit_logs')
      .delete()
      .lt('timestamp', cutoffDate.toISOString());
  }
}
```

### معايير القبول - Acceptance Criteria
- ✅ Enhanced authentication with account lockout implemented
- ✅ Two-factor authentication working properly
- ✅ Data encryption for sensitive information functional
- ✅ Comprehensive audit logging capturing all critical actions
- ✅ GDPR compliance features (data export, anonymization) working
- ✅ Security event monitoring and alerting implemented
- ✅ Password policy enforcement functional

### الملفات المتوقعة - Expected Files
- `src/services/AuthenticationService.ts`
- `src/services/EncryptionService.ts`
- `src/services/PrivacyComplianceService.ts`
- `src/components/Auth/TwoFactorAuth.tsx`
- `supabase/migrations/014_security_enhancements.sql`
- `supabase/functions/audit-logging.ts`

---

## 🧪 Prompt 6.3: Comprehensive Testing & Quality Assurance

### السياق والمرجع - Context & Reference
Following the quality assurance requirements implied throughout `docs/PRD-for-System.md`, implement a comprehensive testing strategy covering all system components and business logic.

### المهمة المطلوبة - Required Task
Create a complete testing framework including unit tests, integration tests, end-to-end tests, and automated quality checks to ensure system reliability and compliance with all PRD requirements.

### التفاصيل التقنية - Technical Details

**Testing Framework Setup:**
```typescript
// Jest configuration for comprehensive testing
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/src/setupTests.ts'],
  moduleNameMapping: {
    '^@/(.*)$': '<rootDir>/src/$1'
  },
  collectCoverageFrom: [
    'src/**/*.{js,jsx,ts,tsx}',
    '!src/**/*.d.ts',
    '!src/index.tsx',
    '!src/reportWebVitals.ts'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  }
};

// Testing utilities and setup
// src/setupTests.ts
import '@testing-library/jest-dom';
import { setupServer } from 'msw/node';
import { rest } from 'msw';

// Mock Supabase client for testing
export const mockSupabase = {
  from: jest.fn(() => ({
    select: jest.fn().mockReturnThis(),
    insert: jest.fn().mockReturnThis(),
    update: jest.fn().mockReturnThis(),
    delete: jest.fn().mockReturnThis(),
    eq: jest.fn().mockReturnThis(),
    order: jest.fn().mockReturnThis(),
    single: jest.fn().mockResolvedValue({ data: null, error: null })
  })),
  auth: {
    signInWithPassword: jest.fn(),
    signOut: jest.fn(),
    getUser: jest.fn()
  }
};

// Mock service worker for API testing
export const server = setupServer(
  rest.get('/api/transactions', (req, res, ctx) => {
    return res(
      ctx.json({
        data: [
          {
            id: '1',
            type: 'Deposit',
            amount: 1000,
            currency: 'YER',
            description: 'Test deposit'
          }
        ]
      })
    );
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

**Business Logic Tests:**
```typescript
// Treasury business logic tests
// src/utils/__tests__/treasuryLogic.test.ts
import { calculateTreasuryBalance } from '../treasuryLogic';
import { Transaction, Currency } from '../../types';

describe('Treasury Business Logic', () => {
  const mockTransactions: Transaction[] = [
    {
      id: '1',
      type: 'Deposit',
      amount: 1000,
      currency: 'YER' as Currency,
      account_code: '1100',
      date: '2024-01-01',
      description: 'Initial deposit'
    },
    {
      id: '2',
      type: 'Expense',
      amount: 500,
      currency: 'YER' as Currency,
      account_code: '2100',
      date: '2024-01-02',
      description: 'Test expense'
    },
    {
      id: '3',
      type: 'Loan',
      amount: 200,
      currency: 'YER' as Currency,
      account_code: '3100',
      date: '2024-01-03',
      description: 'Test loan'
    }
  ];

  it('should calculate actual balance from deposits only', () => {
    const balance = calculateTreasuryBalance(mockTransactions, 'YER');
    
    expect(balance.actualBalance).toBe(1000); // Only deposit affects actual balance
    expect(balance.totalDeposits).toBe(1000);
    expect(balance.totalExpenses).toBe(500);
    expect(balance.totalLoans).toBe(200);
    expect(balance.virtualBalance).toBe(300); // 1000 - 500 - 200
  });

  it('should handle multiple currencies separately', () => {
    const transactionsWithUSD: Transaction[] = [
      ...mockTransactions,
      {
        id: '4',
        type: 'Deposit',
        amount: 100,
        currency: 'USD' as Currency,
        account_code: '1100',
        date: '2024-01-04',
        description: 'USD deposit'
      }
    ];

    const yerBalance = calculateTreasuryBalance(transactionsWithUSD, 'YER');
    const usdBalance = calculateTreasuryBalance(transactionsWithUSD, 'USD');

    expect(yerBalance.actualBalance).toBe(1000);
    expect(usdBalance.actualBalance).toBe(100);
  });

  it('should return zero balances for empty transactions', () => {
    const balance = calculateTreasuryBalance([], 'YER');
    
    expect(balance.actualBalance).toBe(0);
    expect(balance.totalDeposits).toBe(0);
    expect(balance.totalExpenses).toBe(0);
    expect(balance.totalLoans).toBe(0);
    expect(balance.virtualBalance).toBe(0);
  });
});

// Daily labor posting rule tests
// src/utils/__tests__/dailyLaborRules.test.ts
import { processDailyLaborTransaction, DAILY_LABOR_MAPPING } from '../dailyLaborRules';

describe('Daily Labor Business Rules', () => {
  it('should create posted transaction for daily labor accounts', async () => {
    const dailyLaborTransaction: Transaction = {
      id: '1',
      type: 'Expense',
      account_code: '230101', // Daily labor for plumbing contractor
      amount: 500,
      currency: 'YER',
      date: '2024-01-01',
      description: 'Daily wages for plumbing crew'
    };

    const mockCreateTransaction = jest.fn();
    const result = await processDailyLaborTransaction(dailyLaborTransaction, mockCreateTransaction);

    expect(mockCreateTransaction).toHaveBeenCalledWith({
      ...dailyLaborTransaction,
      id: expect.any(String),
      account_code: '2101', // Should map to plumbing contractor account
      description: '[صرفة يومية] Daily wages for plumbing crew',
      is_posted_transaction: true,
      original_transaction_id: '1'
    });
  });

  it('should not create posted transaction for non-daily-labor accounts', async () => {
    const regularTransaction: Transaction = {
      id: '1',
      type: 'Expense',
      account_code: '2400', // Administrative expense
      amount: 500,
      currency: 'YER',
      date: '2024-01-01',
      description: 'Office supplies'
    };

    const mockCreateTransaction = jest.fn();
    await processDailyLaborTransaction(regularTransaction, mockCreateTransaction);

    expect(mockCreateTransaction).not.toHaveBeenCalled();
  });
});

// Loan management tests
// src/utils/__tests__/loanCalculations.test.ts
import { updateLoanStatus, calculateLoanAnalytics } from '../loanCalculations';
import { Loan, LoanRepayment } from '../../types';

describe('Loan Management', () => {
  const mockLoan: Loan = {
    id: '1',
    borrower_name: 'Test Borrower',
    loan_amount: 1000,
    currency: 'YER',
    date_issued: '2024-01-01',
    due_date: '2024-12-31',
    status: 'Outstanding',
    remaining_balance: 1000,
    created_at: '2024-01-01T00:00:00Z',
    created_by: 'admin'
  };

  it('should update loan status to Paid when fully repaid', async () => {
    const repayments: LoanRepayment[] = [
      {
        id: '1',
        loan_id: '1',
        amount: 1000,
        currency: 'YER',
        payment_date: '2024-06-01'
      }
    ];

    const updatedStatus = await updateLoanStatus(mockLoan, repayments);
    expect(updatedStatus.status).toBe('Paid');
    expect(updatedStatus.remaining_balance).toBe(0);
  });

  it('should update loan status to Partially_Repaid when partially repaid', async () => {
    const repayments: LoanRepayment[] = [
      {
        id: '1',
        loan_id: '1',
        amount: 500,
        currency: 'YER',
        payment_date: '2024-06-01'
      }
    ];

    const updatedStatus = await updateLoanStatus(mockLoan, repayments);
    expect(updatedStatus.status).toBe('Partially_Repaid');
    expect(updatedStatus.remaining_balance).toBe(500);
  });

  it('should mark loan as Overdue when past due date', async () => {
    const overdueLoan: Loan = {
      ...mockLoan,
      due_date: '2023-12-31' // Past due
    };

    const updatedStatus = await updateLoanStatus(overdueLoan, []);
    expect(updatedStatus.status).toBe('Overdue');
  });
});
```

**Component Tests:**
```typescript
// Dashboard component tests
// src/pages/__tests__/Dashboard.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import { Dashboard } from '../Dashboard';
import { DataContext } from '../../contexts/DataContext';
import { LanguageContext } from '../../contexts/LanguageContext';

const mockDataContextValue = {
  transactions: [],
  contractors: [],
  loans: [],
  treasuryBalance: {
    YER: { actualBalance: 1000, totalDeposits: 1000, totalExpenses: 0, totalLoans: 0, virtualBalance: 1000 },
    USD: { actualBalance: 0, totalDeposits: 0, totalExpenses: 0, totalLoans: 0, virtualBalance: 0 },
    SAR: { actualBalance: 0, totalDeposits: 0, totalExpenses: 0, totalLoans: 0, virtualBalance: 0 }
  },
  isLoading: false,
  error: null
};

const mockLanguageContextValue = {
  currentLanguage: 'ar' as const,
  switchLanguage: jest.fn(),
  t: (key: string) => key,
  dir: 'rtl' as const
};

const renderDashboard = () => {
  return render(
    <LanguageContext.Provider value={mockLanguageContextValue}>
      <DataContext.Provider value={mockDataContextValue}>
        <Dashboard />
      </DataContext.Provider>
    </LanguageContext.Provider>
  );
};

describe('Dashboard', () => {
  it('should render KPI cards with correct values', async () => {
    renderDashboard();

    await waitFor(() => {
      expect(screen.getByText('1,000')).toBeInTheDocument(); // YER balance
      expect(screen.getByText('ر.ي')).toBeInTheDocument(); // YER currency symbol
    });
  });

  it('should display loading state when data is loading', () => {
    const loadingContextValue = {
      ...mockDataContextValue,
      isLoading: true
    };

    render(
      <LanguageContext.Provider value={mockLanguageContextValue}>
        <DataContext.Provider value={loadingContextValue}>
          <Dashboard />
        </DataContext.Provider>
      </LanguageContext.Provider>
    );

    expect(screen.getByText(/loading/i)).toBeInTheDocument();
  });

  it('should handle RTL layout correctly', () => {
    renderDashboard();
    
    const dashboardElement = screen.getByRole('main');
    expect(dashboardElement).toHaveStyle('direction: rtl');
  });
});

// Transaction form tests  
// src/components/Transactions/__tests__/TransactionForm.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { TransactionForm } from '../TransactionForm';

describe('TransactionForm', () => {
  const mockOnSubmit = jest.fn();
  const mockOnCancel = jest.fn();

  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('should automatically set account to 1100 when Deposit is selected', async () => {
    render(<TransactionForm onSubmit={mockOnSubmit} onCancel={mockOnCancel} />);
    
    const depositButton = screen.getByText(/إيداع/);
    await userEvent.click(depositButton);

    const accountSelect = screen.getByDisplayValue('1100 - الصندوق/الحساب الرئيسي');
    expect(accountSelect).toBeInTheDocument();
    expect(accountSelect).toBeDisabled();
  });

  it('should allow account selection when Expense is selected', async () => {
    render(<TransactionForm onSubmit={mockOnSubmit} onCancel={mockOnCancel} />);
    
    const expenseButton = screen.getByText(/مصروف/);
    await userEvent.click(expenseButton);

    const accountSelect = screen.getByLabelText(/الحساب/);
    expect(accountSelect).not.toBeDisabled();
  });

  it('should validate required fields', async () => {
    render(<TransactionForm onSubmit={mockOnSubmit} onCancel={mockOnCancel} />);
    
    const submitButton = screen.getByText(/حفظ المعاملة/);
    await userEvent.click(submitButton);

    await waitFor(() => {
      expect(mockOnSubmit).not.toHaveBeenCalled();
      expect(screen.getByText(/مطلوب/)).toBeInTheDocument();
    });
  });
});
```

**End-to-End Tests:**
```typescript
// Cypress E2E tests
// cypress/e2e/financial-workflow.cy.ts
describe('Complete Financial Workflow', () => {
  beforeEach(() => {
    cy.login('admin@test.com', 'password123');
    cy.visit('/');
  });

  it('should complete a full financial transaction workflow', () => {
    // Navigate to transactions page
    cy.get('[data-testid="nav-transactions"]').click();
    cy.url().should('include', '/transactions');

    // Create a new deposit transaction
    cy.get('[data-testid="add-transaction-btn"]').click();
    cy.get('[data-testid="transaction-type-deposit"]').click();
    
    // Verify account is automatically set to 1100
    cy.get('[data-testid="account-select"]').should('have.value', '1100');
    cy.get('[data-testid="account-select"]').should('be.disabled');

    // Fill in transaction details
    cy.get('[data-testid="amount-input"]').type('5000');
    cy.get('[data-testid="currency-select"]').select('YER');
    cy.get('[data-testid="description-input"]').type('Test deposit from client');
    cy.get('[data-testid="date-input"]').type('2024-01-15');

    // Submit transaction
    cy.get('[data-testid="submit-transaction"]').click();

    // Verify transaction appears in list
    cy.contains('Test deposit from client').should('be.visible');
    
    // Verify treasury balance updated
    cy.visit('/dashboard');
    cy.get('[data-testid="yer-balance"]').should('contain', '5,000');
  });

  it('should enforce daily labor posting rule', () => {
    // Create daily labor transaction
    cy.visit('/transactions');
    cy.get('[data-testid="add-transaction-btn"]').click();
    cy.get('[data-testid="transaction-type-expense"]').click();
    
    // Select daily labor account
    cy.get('[data-testid="account-select"]').select('230101');
    cy.get('[data-testid="amount-input"]').type('1000');
    cy.get('[data-testid="description-input"]').type('Daily wages for plumbing crew');
    cy.get('[data-testid="submit-transaction"]').click();

    // Verify both transactions created
    cy.contains('Daily wages for plumbing crew').should('be.visible');
    cy.contains('[صرفة يومية] Daily wages for plumbing crew').should('be.visible');

    // Verify contractor balance updated
    cy.visit('/contractors');
    cy.contains('مقاول السباكة').click();
    cy.get('[data-testid="total-paid"]').should('contain', '1,000');
  });

  it('should handle loan creation and repayment workflow', () => {
    // Create loan
    cy.visit('/transactions');
    cy.get('[data-testid="add-transaction-btn"]').click();
    cy.get('[data-testid="transaction-type-loan"]').click();
    
    cy.get('[data-testid="account-select"]').select('3100');
    cy.get('[data-testid="amount-input"]').type('2000');
    cy.get('[data-testid="description-input"]').type('Employee advance - Ahmad');
    cy.get('[data-testid="submit-transaction"]').click();

    // Verify loan appears in loans page
    cy.visit('/loans');
    cy.contains('Employee advance - Ahmad').should('be.visible');
    cy.get('[data-testid="loan-status"]').should('contain', 'Outstanding');

    // Process repayment
    cy.visit('/transactions');
    cy.get('[data-testid="add-transaction-btn"]').click();
    cy.get('[data-testid="transaction-type-loan-repayment"]').click();
    
    cy.get('[data-testid="amount-input"]').type('1000');
    cy.get('[data-testid="description-input"]').type('Partial repayment - Ahmad');
    cy.get('[data-testid="submit-transaction"]').click();

    // Verify loan status updated
    cy.visit('/loans');
    cy.get('[data-testid="loan-status"]').should('contain', 'Partially Repaid');
    cy.get('[data-testid="remaining-balance"]').should('contain', '1,000');
  });
});

// Performance testing
// cypress/e2e/performance.cy.ts
describe('Performance Tests', () => {
  it('should load dashboard within performance thresholds', () => {
    cy.visit('/', {
      onBeforeLoad: (win) => {
        win.performance.mark('dashboard-start');
      }
    });

    cy.get('[data-testid="dashboard-loaded"]').should('be.visible');
    
    cy.window().then((win) => {
      win.performance.mark('dashboard-end');
      win.performance.measure('dashboard-load', 'dashboard-start', 'dashboard-end');
      
      const measure = win.performance.getEntriesByName('dashboard-load')[0];
      expect(measure.duration).to.be.lessThan(3000); // 3 second threshold
    });
  });
});
```

**Automated Quality Checks:**
```typescript
// ESLint configuration for code quality
// .eslintrc.js
module.exports = {
  extends: [
    'eslint:recommended',
    '@typescript-eslint/recommended',
    'react-app',
    'react-app/jest'
  ],
  rules: {
    'no-console': 'error',
    'no-debugger': 'error',
    '@typescript-eslint/no-unused-vars': 'error',
    '@typescript-eslint/explicit-function-return-type': 'warn',
    'react/prop-types': 'off',
    'react-hooks/exhaustive-deps': 'error'
  }
};

// Husky pre-commit hooks
// .husky/pre-commit
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

echo "🔍 Running pre-commit checks..."

# Run linting
npm run lint:check || {
  echo "❌ Linting failed. Please fix the issues above."
  exit 1
}

# Run type checking
npm run type-check || {
  echo "❌ Type checking failed. Please fix the issues above."
  exit 1
}

# Run tests
npm run test:ci || {
  echo "❌ Tests failed. Please fix the issues above."
  exit 1
}

echo "✅ All pre-commit checks passed!"

// GitHub Actions workflow
// .github/workflows/ci.yml
name: Continuous Integration

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run linting
      run: npm run lint:check
    
    - name: Run type checking
      run: npm run type-check
    
    - name: Run unit tests
      run: npm run test:coverage
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
    
    - name: Run E2E tests
      run: npm run cy:run
      env:
        CYPRESS_RECORD_KEY: ${{ secrets.CYPRESS_RECORD_KEY }}

  security:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Run security audit
      run: npm audit --audit-level high
    
    - name: Run Snyk security scan
      uses: snyk/actions/node@master
      env:
        SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

### معايير القبول - Acceptance Criteria
- ✅ Unit test coverage above 80% for all critical components
- ✅ Integration tests covering all business logic scenarios
- ✅ E2E tests covering complete user workflows
- ✅ Performance tests validating load time requirements
- ✅ Automated CI/CD pipeline with quality gates
- ✅ Security testing and vulnerability scanning
- ✅ Code quality standards enforced with linting

### الملفات المتوقعة - Expected Files
- `src/setupTests.ts`
- `src/**/__tests__/*.test.ts`
- `cypress/e2e/*.cy.ts`
- `jest.config.js`
- `.eslintrc.js`
- `.github/workflows/ci.yml`
- `package.json` (updated with test scripts)

---

## 🚀 Prompt 6.4: Final Deployment & Production Setup

### السياق والمرجع - Context & Reference
Complete the production deployment process according to all requirements specified in `docs/PRD-for-System.md`, ensuring the system is fully ready for live operation.

### المهمة المطلوبة - Required Task
Execute the final deployment to production environment with proper environment configuration, monitoring setup, backup procedures, and user documentation.

### التفاصيل التقنية - Technical Details

**Production Environment Configuration:**
```typescript
// Environment configuration
// .env.production
VITE_APP_ENV=production
VITE_APP_NAME="Mali Al-Mohtarif"
VITE_APP_VERSION=1.0.0

# Supabase Production Configuration
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_production_anon_key

# Security Configuration
VITE_APP_ENCRYPTION_KEY=your_production_encryption_key
VITE_APP_SESSION_TIMEOUT=1800000
VITE_APP_MAX_LOGIN_ATTEMPTS=5

# Feature Flags
VITE_APP_ENABLE_2FA=true
VITE_APP_ENABLE_AUDIT_LOGGING=true
VITE_APP_ENABLE_DATA_EXPORT=true

# Performance Configuration
VITE_APP_CACHE_TTL=300000
VITE_APP_MAX_FILE_SIZE=5242880
VITE_APP_VIRTUAL_LIST_THRESHOLD=100

# Production optimizations
// vite.config.production.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { VitePWA } from 'vite-plugin-pwa';
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [
          ['@babel/plugin-transform-react-jsx', { runtime: 'automatic' }]
        ]
      }
    }),
    VitePWA({
      registerType: 'autoUpdate',
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg,woff2}'],
        runtimeCaching: [
          {
            urlPattern: /^https:\/\/your-project\.supabase\.co\/.*/i,
            handler: 'CacheFirst',
            options: {
              cacheName: 'api-cache',
              expiration: {
                maxEntries: 1000,
                maxAgeSeconds: 60 * 60 * 24 // 24 hours
              }
            }
          }
        ]
      }
    }),
    visualizer({
      filename: 'dist/stats.html',
      open: true,
      gzipSize: true
    })
  ],
  build: {
    target: 'es2015',
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,
        drop_debugger: true
      }
    },
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom', 'react-router-dom'],
          supabase: ['@supabase/supabase-js'],
          charts: ['recharts'],
          ui: ['lucide-react']
        }
      }
    },
    chunkSizeWarningLimit: 1000
  },
  server: {
    headers: {
      'Content-Security-Policy': [
        "default-src 'self'",
        "script-src 'self' 'unsafe-inline' 'unsafe-eval'",
        "style-src 'self' 'unsafe-inline' fonts.googleapis.com",
        "font-src 'self' fonts.gstatic.com",
        "img-src 'self' data: https:",
        "connect-src 'self' https://your-project.supabase.co"
      ].join('; ')
    }
  }
});
```

**Production Database Setup:**
```sql
-- Production database final setup
-- Run after all migrations are applied

-- Create production-specific configurations
CREATE TABLE IF NOT EXISTS system_config (
  key TEXT PRIMARY KEY,
  value JSONB NOT NULL,
  description TEXT,
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Insert production configurations
INSERT INTO system_config (key, value, description) VALUES
('app_version', '"1.0.0"', 'Current application version'),
('maintenance_mode', 'false', 'Enable/disable maintenance mode'),
('max_file_upload_size', '5242880', 'Maximum file upload size in bytes'),
('session_timeout', '1800000', 'Session timeout in milliseconds'),
('backup_retention_days', '90', 'Number of days to retain backups'),
('audit_log_retention_days', '2555', 'Number of days to retain audit logs (7 years)'),
('allowed_currencies', '["YER", "USD", "SAR"]', 'Supported currencies'),
('default_currency', '"YER"', 'Default system currency'),
('enable_2fa', 'true', 'Enable two-factor authentication'),
('max_login_attempts', '5', 'Maximum failed login attempts before lockout'),
('lockout_duration_minutes', '30', 'Account lockout duration'),
('password_policy', '{
  "minLength": 12,
  "requireUppercase": true,
  "requireLowercase": true,
  "requireNumbers": true,
  "requireSpecialChars": true,
  "maxAge": 90
}', 'Password policy configuration');

-- Create system health monitoring
CREATE TABLE IF NOT EXISTS system_health (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  metric_name TEXT NOT NULL,
  metric_value NUMERIC NOT NULL,
  metric_unit TEXT,
  timestamp TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_system_health_timestamp ON system_health(timestamp);
CREATE INDEX idx_system_health_metric ON system_health(metric_name);

-- Create database maintenance functions
CREATE OR REPLACE FUNCTION cleanup_old_audit_logs()
RETURNS void AS $$
DECLARE
  retention_days INTEGER;
BEGIN
  SELECT (value::INTEGER) INTO retention_days 
  FROM system_config 
  WHERE key = 'audit_log_retention_days';
  
  DELETE FROM audit_logs 
  WHERE timestamp < (now() - make_interval(days => retention_days));
  
  INSERT INTO system_health (metric_name, metric_value, metric_unit)
  VALUES ('audit_logs_cleaned', ROW_COUNT(), 'records');
END;
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION update_system_statistics()
RETURNS void AS $$
BEGIN
  -- Update table statistics
  INSERT INTO system_health (metric_name, metric_value, metric_unit) VALUES
  ('total_transactions', (SELECT COUNT(*) FROM transactions), 'records'),
  ('total_contractors', (SELECT COUNT(*) FROM contractors WHERE is_active = true), 'records'),
  ('total_loans', (SELECT COUNT(*) FROM loans WHERE status != 'Paid'), 'records'),
  ('database_size', pg_database_size(current_database()), 'bytes');
END;
$$ LANGUAGE plpgsql;

-- Schedule automated maintenance (requires pg_cron extension)
-- SELECT cron.schedule('cleanup-audit-logs', '0 2 * * 0', 'SELECT cleanup_old_audit_logs();');
-- SELECT cron.schedule('update-statistics', '0 1 * * *', 'SELECT update_system_statistics();');
```

**Monitoring & Alerting Setup:**
```typescript
// Production monitoring configuration
// src/utils/monitoring.ts

interface MonitoringConfig {
  enablePerformanceMonitoring: boolean;
  enableErrorTracking: boolean;
  enableUsageAnalytics: boolean;
  alertThresholds: {
    errorRate: number;
    responseTime: number;
    memoryUsage: number;
  };
}

const MONITORING_CONFIG: MonitoringConfig = {
  enablePerformanceMonitoring: true,
  enableErrorTracking: true,
  enableUsageAnalytics: true,
  alertThresholds: {
    errorRate: 0.05, // 5%
    responseTime: 3000, // 3 seconds
    memoryUsage: 0.8 // 80%
  }
};

class ProductionMonitor {
  private static instance: ProductionMonitor;
  private metrics: Map<string, number[]> = new Map();

  static getInstance(): ProductionMonitor {
    if (!ProductionMonitor.instance) {
      ProductionMonitor.instance = new ProductionMonitor();
    }
    return ProductionMonitor.instance;
  }

  // System health check
  async performHealthCheck(): Promise<{
    status: 'healthy' | 'degraded' | 'unhealthy';
    checks: Record<string, boolean>;
    metrics: Record<string, number>;
  }> {
    const checks = {
      database: await this.checkDatabaseConnection(),
      storage: await this.checkStorageConnection(),
      authentication: await this.checkAuthService(),
      memory: this.checkMemoryUsage(),
      responseTime: this.checkAverageResponseTime()
    };

    const healthyChecks = Object.values(checks).filter(Boolean).length;
    const totalChecks = Object.keys(checks).length;
    
    let status: 'healthy' | 'degraded' | 'unhealthy';
    if (healthyChecks === totalChecks) {
      status = 'healthy';
    } else if (healthyChecks / totalChecks >= 0.7) {
      status = 'degraded';
    } else {
      status = 'unhealthy';
    }

    const metrics = {
      uptime: performance.now(),
      memoryUsage: this.getMemoryUsage(),
      activeUsers: await this.getActiveUserCount(),
      transactionCount: await this.getTodayTransactionCount()
    };

    return { status, checks, metrics };
  }

  private async checkDatabaseConnection(): Promise<boolean> {
    try {
      const { data, error } = await supabase.from('system_config').select('key').limit(1);
      return !error && data !== null;
    } catch {
      return false;
    }
  }

  private async checkStorageConnection(): Promise<boolean> {
    try {
      const { data, error } = await supabase.storage.listBuckets();
      return !error;
    } catch {
      return false;
    }
  }

  private async checkAuthService(): Promise<boolean> {
    try {
      const { data, error } = await supabase.auth.getUser();
      return error?.message !== 'Unable to validate JWT';
    } catch {
      return false;
    }
  }

  private checkMemoryUsage(): boolean {
    if ('memory' in performance) {
      const used = (performance as any).memory.usedJSHeapSize;
      const limit = (performance as any).memory.jsHeapSizeLimit;
      return (used / limit) < MONITORING_CONFIG.alertThresholds.memoryUsage;
    }
    return true; // Assume healthy if memory API not available
  }

  private checkAverageResponseTime(): boolean {
    const responseTimes = this.metrics.get('response_times') || [];
    if (responseTimes.length === 0) return true;
    
    const average = responseTimes.reduce((a, b) => a + b, 0) / responseTimes.length;
    return average < MONITORING_CONFIG.alertThresholds.responseTime;
  }

  // Alert system
  async sendAlert(severity: 'low' | 'medium' | 'high' | 'critical', message: string, details?: any): Promise<void> {
    const alert = {
      severity,
      message,
      details,
      timestamp: new Date().toISOString(),
      resolved: false
    };

    // Log to database
    await supabase.from('system_alerts').insert(alert);

    // Send email notification for high/critical alerts
    if (severity === 'high' || severity === 'critical') {
      await this.sendEmailAlert(alert);
    }
  }

  private async sendEmailAlert(alert: any): Promise<void> {
    // Integration with email service (SendGrid, etc.)
    // Implementation depends on chosen email service
  }
}

// Health check endpoint (if using Express server)
// server/routes/health.ts
import express from 'express';
import { ProductionMonitor } from '../utils/monitoring';

const router = express.Router();

router.get('/health', async (req, res) => {
  const monitor = ProductionMonitor.getInstance();
  const health = await monitor.performHealthCheck();
  
  const statusCode = {
    healthy: 200,
    degraded: 200,
    unhealthy: 503
  }[health.status];

  res.status(statusCode).json(health);
});

router.get('/metrics', async (req, res) => {
  // Return system metrics for monitoring tools
  const metrics = {
    uptime: process.uptime(),
    memory: process.memoryUsage(),
    cpu: process.cpuUsage(),
    version: process.env.npm_package_version
  };

  res.json(metrics);
});

export default router;
```

**Backup & Disaster Recovery:**
```sql
-- Automated backup procedures
CREATE OR REPLACE FUNCTION create_database_backup()
RETURNS TEXT AS $$
DECLARE
  backup_name TEXT;
  backup_path TEXT;
BEGIN
  backup_name := 'mali_backup_' || to_char(now(), 'YYYY_MM_DD_HH24_MI_SS');
  backup_path := '/backups/' || backup_name || '.sql';
  
  -- This would typically be handled by external backup service
  -- pg_dump would be run from external script
  
  INSERT INTO system_health (metric_name, metric_value, metric_unit)
  VALUES ('backup_created', 1, 'backup');
  
  RETURN backup_name;
END;
$$ LANGUAGE plpgsql;

-- Point-in-time recovery setup
-- Enable WAL archiving and continuous backup
-- This requires server-level configuration

-- Data integrity checks
CREATE OR REPLACE FUNCTION verify_data_integrity()
RETURNS TABLE (
  table_name TEXT,
  check_name TEXT,
  status TEXT,
  details TEXT
) AS $$
BEGIN
  -- Check for orphaned records
  RETURN QUERY
  SELECT 'transactions'::TEXT, 'orphaned_records'::TEXT,
         CASE WHEN COUNT(*) = 0 THEN 'PASS' ELSE 'FAIL' END::TEXT,
         'Found ' || COUNT(*)::TEXT || ' transactions with invalid account codes'
  FROM transactions t
  WHERE NOT EXISTS (
    SELECT 1 FROM chart_of_accounts c WHERE c.account_code = t.account_code
  );
  
  -- Check treasury balance consistency
  RETURN QUERY
  SELECT 'treasury'::TEXT, 'balance_consistency'::TEXT,
         CASE WHEN (
           SELECT SUM(amount) FROM transactions 
           WHERE type = 'Deposit' AND account_code = '1100' AND currency = 'YER'
         ) >= 0 THEN 'PASS' ELSE 'FAIL' END::TEXT,
         'Treasury balance verification'::TEXT;
  
  -- Check loan status consistency  
  RETURN QUERY
  SELECT 'loans'::TEXT, 'status_consistency'::TEXT,
         CASE WHEN COUNT(*) = 0 THEN 'PASS' ELSE 'FAIL' END::TEXT,
         'Found ' || COUNT(*)::TEXT || ' loans with inconsistent status'
  FROM loans l
  WHERE l.remaining_balance <= 0 AND l.status != 'Paid';
  
END;
$$ LANGUAGE plpgsql;
```

**User Documentation & Training Materials:**
```markdown
# Mali Al-Mohtarif - دليل المستخدم الشامل

## نظرة عامة على النظام
Mali Al-Mohtarif هو نظام إدارة مالية شامل مصمم خصيصاً لمشاريع التشطيبات المعمارية.

### الميزات الرئيسية:
- **إدارة الخزينة**: تتبع دقيق للأرصدة مع منطق تجاري خاص
- **إدارة المقاولين**: متابعة شاملة للمدفوعات والتقدم
- **إدارة القروض**: تتبع تلقائي لحالة القروض والسداد
- **التقارير المتقدمة**: ت reports شاملة وتحليلات مالية
- **الشؤون المالية الشخصية**: وحدة معزولة للإدارة المالية الشخصية

## دليل البدء السريع

### 1. تسجيل الدخول
- استخدم البريد الإلكتروني وكلمة المرور المقدمة
- في حالة تفعيل المصادقة الثنائية، أدخل الرمز المطلوب

### 2. لوحة المعلومات الرئيسية
- عرض أرصدة الخزينة لجميع العملات (ريال يمني، دولار، ريال سعودي)
- مؤشرات الأداء الرئيسية للمشروع
- الرسوم البيانية للمصروفات والتدفق النقدي

### 3. إدارة المعاملات المالية

#### إضافة إيداع:
1. انتقل إلى صفحة "المعاملات"
2. اضغط "معاملة جديدة"
3. اختر "إيداع" - سيتم تعيين الحساب تلقائياً إلى الخزينة الرئيسية
4. أدخل المبلغ والعملة والوصف
5. احفظ المعاملة

#### إضافة مصروف:
1. اختر "مصروف" كنوع المعاملة
2. اختر الحساب المناسب من شجرة الحسابات
3. أدخل التفاصيل المطلوبة
4. أرفق المستندات إذا لزم الأمر

### 4. إدارة المقاولين
- عرض جميع المقاولين وحالة مشاريعهم
- تتبع المدفوعات المباشرة وصرفات العمالة اليومية
- مراقبة نسب الإنجاز والأداء

### 5. إدارة القروض
- تتبع تلقائي لجميع القروض والسلف
- تحديث حالة القروض عند السداد
- تقارير شاملة عن القروض المستحقة

## الأسئلة الشائعة

### س: لماذا لا تؤثر المصروفات على رصيد الخزينة؟
ج: هذا هو المنطق التجاري الخاص بالنظام. رصيد الخزينة الفعلي يتأثر بالإيداعات فقط لضمان التطابق مع كشف الحساب البنكي الفعلي.

### س: كيف تعمل قاعدة الصرفة اليومية للعمالة؟
ج: عند تسجيل مصروف في حسابات الصرفة اليومية (230101-230106)، يقوم النظام تلقائياً بإنشاء معاملة مقابلة في حساب المقاول المناسب.

### س: كيف يمكنني الوصول للشؤون المالية الشخصية؟
ج: هذه الميزة متاحة للمدير فقط وتتطلب مصادقة إضافية لضمان العزل التام عن بيانات المشروع.

## الدعم الفني
للحصول على الدعم الفني، يرجى التواصل مع فريق الدعم أو مراجعة دليل المستخدم المفصل.
```

### معايير القبول - Acceptance Criteria
- ✅ Production environment fully configured and optimized
- ✅ Database properly indexed and optimized for production load
- ✅ Monitoring and alerting system operational
- ✅ Automated backup and recovery procedures implemented
- ✅ Security measures fully deployed and tested
- ✅ User documentation complete and accessible
- ✅ Performance meets all PRD requirements
- ✅ System ready for live operation

### الملفات المتوقعة - Expected Files
- `.env.production`
- `vite.config.production.ts`
- `src/utils/monitoring.ts`
- `supabase/migrations/015_production_setup.sql`
- `docs/user-manual.md`
- `docs/admin-guide.md`
- `docs/deployment-guide.md`

---

## 🎯 Final Project Completion Checklist

### تحقق نهائي من اكتمال المشروع - Final Project Completion Verification

قبل تسليم المشروع، تأكد من اكتمال جميع المتطلبات:

#### ✅ المتطلبات الوظيفية - Functional Requirements
- [ ] **نظام المصادقة**: تسجيل دخول، أدوار المستخدمين، أمان متقدم
- [ ] **إدارة الخزينة**: منطق الإيداعات فقط، دعم العملات المتعددة
- [ ] **شجرة الحسابات**: هيكل كامل مع قاعدة الصرفة اليومية
- [ ] **إدارة المعاملات**: نموذج ذكي، جدول متقدم، تصدير
- [ ] **إدارة المقاولين**: ملفات شاملة، تتبع الأداء، التقدم
- [ ] **إدارة القروض**: تتبع تلقائي، تحديث الحالة، تقارير
- [ ] **الشؤون المالية الشخصية**: وحدة معزولة، لوحة معلومات، أهداف
- [ ] **التقارير**: تقارير قياسية، منشئ مخصص، جدولة تلقائية
- [ ] **التحليلات المتقدمة**: توقعات، اتجاهات، تحليل مخاطر

#### ✅ المتطلبات غير الوظيفية - Non-Functional Requirements
- [ ] **الأداء**: سرعة تحميل أقل من 3 ثوان، استجابة سريعة
- [ ] **الأمان**: تشفير البيانات، سجلات المراجعة، امتثال GDPR
- [ ] **قابلية الاستخدام**: تصميم متجاوب، دعم ثنائي اللغة، إمكانية الوصول
- [ ] **الموثوقية**: نسبة تشغيل 99.9%، نسخ احتياطية، استرداد
- [ ] **قابلية التوسع**: دعم 10 مستخدمين متزامنين، 1000 معاملة يومياً

#### ✅ اختبارات شاملة - Comprehensive Testing
- [ ] **اختبارات الوحدة**: تغطية أكثر من 80% للمكونات الحرجة
- [ ] **اختبارات التكامل**: جميع سيناريوهات المنطق التجاري
- [ ] **اختبارات النهاية للنهاية**: تدفقات المستخدم الكاملة
- [ ] **اختبارات الأداء**: تحت الأحمال المتوقعة
- [ ] **اختبارات الأمان**: فحص الثغرات، اختبار الاختراق

#### ✅ التوثيق والتدريب - Documentation & Training
- [ ] **دليل المستخدم**: شامل باللغتين العربية والإنجليزية
- [ ] **دليل المدير**: إعدادات النظام، إدارة المستخدمين
- [ ] **دليل النشر**: خطوات النشر، إعدادات الإنتاج
- [ ] **وثائق API**: للتطوير المستقبلي والتكامل

#### ✅ النشر والتشغيل - Deployment & Operations
- [ ] **بيئة الإنتاج**: مُحسنة ومُعدة بالكامل
- [ ] **المراقبة**: نظام تنبيهات، فحص صحة النظام
- [ ] **النسخ الاحتياطية**: آلية تلقائية، اختبار الاسترداد
- [ ] **الدعم الفني**: قنوات الدعم، إجراءات الصيانة

### 🏆 تسليم المشروع النهائي - Final Project Handoff

المشروع جاهز للتسليم والتشغيل الحي مع:

1. **نظام مالي متكامل** يلبي جميع متطلبات PRD
2. **أمان متقدم** مع تشفير وسجلات مراجعة شاملة
3. **أداء محسن** يلبي جميع معايير السرعة والاستجابة
4. **توثيق شامل** للمستخدمين والمطورين
5. **دعم فني** مع إجراءات الصيانة والتحديث

**تهانينا! تم إكمال مشروع "Mali Al-Mohtarif" بنجاح وهو جاهز للاستخدام الإنتاجي.**

---

**ملاحظة نهائية**: هذا الدليل التنفيذي الشامل يضمن تطوير نظام "Mali Al-Mohtarif" وفقاً لجميع متطلبات وثيقة PRD مع أعلى معايير الجودة والأمان والأداء.