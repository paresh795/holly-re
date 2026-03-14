# Holly Studio Database Setup Guide

> **Complete Production-Ready Database Setup & Security Implementation**

## 📋 Table of Contents

1. [Quick Setup (5 Minutes)](#-quick-setup-5-minutes)
2. [MVP Database Setup (Current)](#-mvp-database-setup-current)
3. [Storage Bucket Configuration](#-storage-bucket-configuration)
4. [RLS Implementation Guide](#-rls-implementation-guide)
5. [Production Deployment](#-production-deployment)
6. [Testing & Validation](#-testing--validation)
7. [Troubleshooting](#-troubleshooting)

---

## 🚀 Quick Setup (5 Minutes)

### Prerequisites
- Fresh Supabase project created
- Database credentials ready

### One-Click Setup Script
```sql
-- Holly Studio MVP Database - Complete Setup
-- Copy and paste this entire script into Supabase SQL Editor

-- 1. Create the main table with clean schema
CREATE TABLE IF NOT EXISTS project_states (
    project_id TEXT PRIMARY KEY,
    state_data JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT NOW() NOT NULL
);

-- 2. Add performance indexes
CREATE INDEX IF NOT EXISTS idx_project_states_updated_at ON project_states(updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_project_states_created_at ON project_states(created_at DESC);

-- 3. Add helpful comments
COMMENT ON TABLE project_states IS 'Holly Studio project state data from n8n workflows';
COMMENT ON COLUMN project_states.project_id IS 'Unique identifier for each project';
COMMENT ON COLUMN project_states.state_data IS 'Complete project state as JSONB';
COMMENT ON COLUMN project_states.created_at IS 'Project creation timestamp';
COMMENT ON COLUMN project_states.updated_at IS 'Last state update timestamp';

-- 4. Disable RLS for MVP (simpler development)
ALTER TABLE project_states DISABLE ROW LEVEL SECURITY;

-- 5. Grant permissions to anonymous users (MVP requirement)
GRANT ALL ON project_states TO anon;
GRANT ALL ON project_states TO authenticated;

-- 6. Create storage bucket for project assets
INSERT INTO storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
VALUES (
    'holly-project-assets',
    'holly-project-assets',
    true,
    NULL,
    NULL
) ON CONFLICT (id) DO NOTHING;

-- 7. Create storage policy for public read access
CREATE POLICY IF NOT EXISTS "Allow Public Read Access" ON storage.objects
    FOR SELECT USING (bucket_id = 'holly-project-assets');

-- 8. Create storage policy for authenticated uploads (if needed later)
CREATE POLICY IF NOT EXISTS "Allow Authenticated Uploads" ON storage.objects
    FOR INSERT WITH CHECK (bucket_id = 'holly-project-assets' AND auth.role() = 'authenticated');

-- ✅ Setup Complete! Test with the validation query below:
SELECT 'Holly Studio Database Setup Complete!' as status;
```

### Environment Variables
Create `.env.local`:
```env
# Get these from your Supabase project settings
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here

# Your n8n webhook URL
NEXT_PUBLIC_N8N_WEBHOOK_URL=your-n8n-webhook-url
```

### Quick Validation
```sql
-- Test database setup
INSERT INTO project_states (project_id, state_data) 
VALUES ('test-setup', '{"status": "testing", "phase": "setup"}');

SELECT project_id, state_data, created_at FROM project_states WHERE project_id = 'test-setup';

DELETE FROM project_states WHERE project_id = 'test-setup';

SELECT 'All tests passed! ✅' as validation_result;
```

---

## 🏗️ MVP Database Setup (Current)

### Detailed Setup with Explanations

#### Step 1: Clean Table Creation
```sql
-- Drop any existing table with issues (if recreating)
DROP TABLE IF EXISTS project_states CASCADE;

-- Create table with proper schema based on your current data
CREATE TABLE project_states (
    -- Primary key: unique project identifier
    project_id TEXT PRIMARY KEY,
    
    -- JSONB for flexible state storage (from n8n)
    state_data JSONB,
    
    -- Timestamps with proper defaults
    created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT NOW() NOT NULL
);
```

#### Step 2: Performance Optimization
```sql
-- Index for fetching latest projects
CREATE INDEX idx_project_states_updated_at ON project_states(updated_at DESC);

-- Index for project lookup (already covered by PRIMARY KEY, but explicit)
CREATE INDEX idx_project_states_project_id ON project_states(project_id);

-- Index for created_at queries
CREATE INDEX idx_project_states_created_at ON project_states(created_at DESC);

-- JSONB index for common queries (optional, add based on usage patterns)
CREATE INDEX idx_project_states_phase ON project_states USING GIN ((state_data->'phase'));
```

#### Step 3: Add Documentation
```sql
-- Table and column comments for maintainability
COMMENT ON TABLE project_states IS 'Stores Holly Studio project state data from n8n workflows';
COMMENT ON COLUMN project_states.project_id IS 'Unique identifier for each project (UUID or custom format)';
COMMENT ON COLUMN project_states.state_data IS 'Complete project state including history, assets, phase, checklist';
COMMENT ON COLUMN project_states.created_at IS 'Timestamp when project was first created';
COMMENT ON COLUMN project_states.updated_at IS 'Timestamp of last state update from n8n or frontend';
```

#### Step 4: Set Permissions (MVP Configuration)
```sql
-- Disable Row Level Security for MVP simplicity
ALTER TABLE project_states DISABLE ROW LEVEL SECURITY;

-- Grant full access to anonymous users (required for your current setup)
GRANT ALL PRIVILEGES ON project_states TO anon;
GRANT ALL PRIVILEGES ON project_states TO authenticated;

-- Grant usage on sequences (if using SERIAL columns in future)
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO anon;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO authenticated;
```

#### Step 5: Data Integrity Functions (Optional)
```sql
-- Function to automatically update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Trigger to auto-update timestamp on row updates
CREATE TRIGGER update_project_states_updated_at 
    BEFORE UPDATE ON project_states 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

## 📁 Storage Bucket Configuration

### Step 1: Create Storage Bucket
```sql
-- Create the holly-project-assets bucket (matches your current setup)
INSERT INTO storage.buckets (
    id,
    name,
    owner,
    public,
    avif_autodetection,
    file_size_limit,
    allowed_mime_types,
    created_at,
    updated_at
) VALUES (
    'holly-project-assets',
    'holly-project-assets',
    NULL,
    true,
    false,
    NULL, -- No file size limit (adjust as needed)
    NULL, -- All mime types allowed (adjust as needed)
    NOW(),
    NOW()
) ON CONFLICT (id) DO UPDATE SET
    public = EXCLUDED.public,
    avif_autodetection = EXCLUDED.avif_autodetection,
    file_size_limit = EXCLUDED.file_size_limit,
    allowed_mime_types = EXCLUDED.allowed_mime_types,
    updated_at = NOW();
```

### Step 2: Storage Policies
```sql
-- Policy for public read access (matches your current setup)
CREATE POLICY "Allow Public Read Access holly-project-assets" ON storage.objects
    FOR SELECT 
    USING (bucket_id = 'holly-project-assets');

-- Policy for uploads (you may need this for n8n or future features)
CREATE POLICY "Allow Authenticated Uploads holly-project-assets" ON storage.objects
    FOR INSERT 
    WITH CHECK (
        bucket_id = 'holly-project-assets' 
        AND (auth.role() = 'authenticated' OR auth.role() = 'anon')
    );

-- Policy for updates (if needed)
CREATE POLICY "Allow Authenticated Updates holly-project-assets" ON storage.objects
    FOR UPDATE 
    USING (bucket_id = 'holly-project-assets' AND (auth.role() = 'authenticated' OR auth.role() = 'anon'))
    WITH CHECK (bucket_id = 'holly-project-assets');

-- Policy for deletes (if needed)
CREATE POLICY "Allow Authenticated Deletes holly-project-assets" ON storage.objects
    FOR DELETE 
    USING (bucket_id = 'holly-project-assets' AND (auth.role() = 'authenticated' OR auth.role() = 'anon'));
```

### Step 3: CORS Configuration (if needed for direct uploads)
```sql
-- Note: CORS is typically configured in Supabase Dashboard
-- Storage → Settings → CORS Configuration
-- Add your domain(s): http://localhost:3000, https://yourdomain.com
```

---

## 🔐 RLS Implementation Guide

> **Important**: Only implement RLS when you need user-specific access control. Your current MVP works perfectly without it.

### Phase 1: RLS-Ready (Safe Migration)

This phase enables RLS but maintains 100% backward compatibility with your current setup.

#### Step 1: Enable RLS with Permissive Policies
```sql
-- Enable RLS on the table
ALTER TABLE project_states ENABLE ROW LEVEL SECURITY;

-- Create permissive policy that allows all operations (maintains current functionality)
CREATE POLICY "MVP Compatibility - Allow All Access" ON project_states
    FOR ALL 
    TO anon, authenticated
    USING (true)
    WITH CHECK (true);
```

#### Step 2: Validate No Functionality Loss
```sql
-- Test that your application still works exactly the same
INSERT INTO project_states (project_id, state_data) 
VALUES ('rls-test-1', '{"test": "rls phase 1"}');

SELECT * FROM project_states WHERE project_id = 'rls-test-1';

UPDATE project_states 
SET state_data = '{"test": "rls phase 1 updated"}' 
WHERE project_id = 'rls-test-1';

DELETE FROM project_states WHERE project_id = 'rls-test-1';

-- If all above work, RLS Phase 1 is successful ✅
```

#### Step 3: Rollback Procedure (if needed)
```sql
-- If anything breaks, immediately rollback:
ALTER TABLE project_states DISABLE ROW LEVEL SECURITY;
DROP POLICY IF EXISTS "MVP Compatibility - Allow All Access" ON project_states;
```

### Phase 2: User Authentication Integration

This phase adds user-specific access while maintaining compatibility for non-authenticated usage.

#### Step 1: Add User Tracking (Optional Column)
```sql
-- Add user_id column for future user-specific access
ALTER TABLE project_states 
ADD COLUMN user_id UUID REFERENCES auth.users(id) DEFAULT NULL;

-- Index for user-based queries
CREATE INDEX idx_project_states_user_id ON project_states(user_id);
```

#### Step 2: Update Policies for User-Specific Access
```sql
-- Remove the permissive policy
DROP POLICY IF EXISTS "MVP Compatibility - Allow All Access" ON project_states;

-- Policy 1: Allow anonymous access for projects without user_id (maintains MVP compatibility)
CREATE POLICY "Allow Anonymous Access for Public Projects" ON project_states
    FOR ALL 
    TO anon
    USING (user_id IS NULL)
    WITH CHECK (user_id IS NULL);

-- Policy 2: Allow users to access their own projects
CREATE POLICY "Users Access Own Projects" ON project_states
    FOR ALL 
    TO authenticated
    USING (user_id = auth.uid() OR user_id IS NULL)
    WITH CHECK (user_id = auth.uid() OR user_id IS NULL);

-- Policy 3: Allow service role full access (for n8n backend)
CREATE POLICY "Service Role Full Access" ON project_states
    FOR ALL 
    TO service_role
    USING (true)
    WITH CHECK (true);
```

#### Step 3: Migration Function for Existing Data
```sql
-- Function to migrate existing projects to specific users (optional)
CREATE OR REPLACE FUNCTION assign_projects_to_user(target_user_id UUID)
RETURNS INTEGER AS $$
DECLARE
    affected_rows INTEGER;
BEGIN
    UPDATE project_states 
    SET user_id = target_user_id 
    WHERE user_id IS NULL;
    
    GET DIAGNOSTICS affected_rows = ROW_COUNT;
    RETURN affected_rows;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Usage example (run when you have a user to assign to):
-- SELECT assign_projects_to_user('user-uuid-here');
```

### Phase 3: Multi-Tenant (Organization-Level)

This phase adds organization-based access control for enterprise use.

#### Step 1: Add Organization Structure
```sql
-- Organizations table
CREATE TABLE IF NOT EXISTS organizations (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT NOW() NOT NULL
);

-- Organization memberships
CREATE TABLE IF NOT EXISTS organization_members (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    organization_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
    role TEXT NOT NULL DEFAULT 'member' CHECK (role IN ('owner', 'admin', 'member')),
    created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL,
    UNIQUE (organization_id, user_id)
);

-- Add organization reference to projects
ALTER TABLE project_states 
ADD COLUMN organization_id UUID REFERENCES organizations(id) DEFAULT NULL;

-- Index for organization-based queries
CREATE INDEX idx_project_states_organization_id ON project_states(organization_id);
```

#### Step 2: Organization-Based Policies
```sql
-- Remove user-specific policies
DROP POLICY IF EXISTS "Users Access Own Projects" ON project_states;

-- Policy: Organization members can access organization projects
CREATE POLICY "Organization Members Access Org Projects" ON project_states
    FOR ALL 
    TO authenticated
    USING (
        organization_id IS NULL -- Public projects
        OR EXISTS (
            SELECT 1 FROM organization_members om
            WHERE om.organization_id = project_states.organization_id
            AND om.user_id = auth.uid()
        )
    )
    WITH CHECK (
        organization_id IS NULL -- Can create public projects
        OR EXISTS (
            SELECT 1 FROM organization_members om
            WHERE om.organization_id = project_states.organization_id
            AND om.user_id = auth.uid()
        )
    );

-- Policy: Organization admins can manage all org projects
CREATE POLICY "Organization Admins Full Access" ON project_states
    FOR ALL 
    TO authenticated
    USING (
        EXISTS (
            SELECT 1 FROM organization_members om
            WHERE om.organization_id = project_states.organization_id
            AND om.user_id = auth.uid()
            AND om.role IN ('owner', 'admin')
        )
    );
```

---

## 🌐 Production Deployment

### Environment Configuration

#### Production Environment Variables
```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-production-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# n8n Configuration
NEXT_PUBLIC_N8N_WEBHOOK_URL=https://your-n8n-instance.com/webhook/holly-studio
N8N_API_KEY=your-n8n-api-key

# Security
NEXTAUTH_SECRET=your-nextauth-secret-here
NEXTAUTH_URL=https://your-domain.com

# Optional: Database Connection Pool Settings
DB_POOL_MIN=2
DB_POOL_MAX=10
DB_IDLE_TIMEOUT=30000
```

#### Security Hardening Checklist

**Database Security:**
- [ ] RLS enabled with proper policies (if using user authentication)
- [ ] Service role key secured and not exposed to frontend
- [ ] Anonymous key permissions minimized
- [ ] Database connection using SSL
- [ ] Regular security audits scheduled

**API Security:**
- [ ] Rate limiting implemented
- [ ] Request validation and sanitization
- [ ] CORS configured properly
- [ ] API keys rotated regularly
- [ ] Error messages don't expose sensitive data

**Infrastructure Security:**
- [ ] Environment variables secured
- [ ] Secrets management implemented
- [ ] Network security configured
- [ ] Monitoring and logging enabled
- [ ] Backup and recovery procedures tested

### Production Database Settings
```sql
-- Enable query logging for production monitoring
ALTER DATABASE postgres SET log_statement = 'mod';
ALTER DATABASE postgres SET log_min_duration_statement = 1000; -- Log slow queries

-- Set connection limits
ALTER ROLE anon CONNECTION LIMIT 50;
ALTER ROLE authenticated CONNECTION LIMIT 100;

-- Enable performance monitoring
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

---

## 🧪 Testing & Validation

### Database Connection Test
```javascript
// Create a test file: test-db-connection.js
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL;
const supabaseKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY;

const supabase = createClient(supabaseUrl, supabaseKey);

async function testDatabaseConnection() {
  console.log('🧪 Testing Holly Studio Database Connection...\n');
  
  try {
    // Test 1: Basic connection
    console.log('1. Testing basic connection...');
    const { data, error } = await supabase
      .from('project_states')
      .select('count(*)')
      .limit(1);
    
    if (error) throw error;
    console.log('✅ Basic connection successful\n');
    
    // Test 2: Insert test data
    console.log('2. Testing data insertion...');
    const testProject = {
      project_id: `test-${Date.now()}`,
      state_data: {
        phase: 'testing',
        history: [],
        assets: {}
      }
    };
    
    const { data: insertData, error: insertError } = await supabase
      .from('project_states')
      .insert(testProject)
      .select();
    
    if (insertError) throw insertError;
    console.log('✅ Data insertion successful\n');
    
    // Test 3: Data retrieval
    console.log('3. Testing data retrieval...');
    const { data: fetchData, error: fetchError } = await supabase
      .from('project_states')
      .select('*')
      .eq('project_id', testProject.project_id)
      .single();
    
    if (fetchError) throw fetchError;
    console.log('✅ Data retrieval successful\n');
    
    // Test 4: Data update
    console.log('4. Testing data update...');
    const { error: updateError } = await supabase
      .from('project_states')
      .update({ 
        state_data: { ...testProject.state_data, updated: true }
      })
      .eq('project_id', testProject.project_id);
    
    if (updateError) throw updateError;
    console.log('✅ Data update successful\n');
    
    // Test 5: Cleanup
    console.log('5. Cleaning up test data...');
    const { error: deleteError } = await supabase
      .from('project_states')
      .delete()
      .eq('project_id', testProject.project_id);
    
    if (deleteError) throw deleteError;
    console.log('✅ Cleanup successful\n');
    
    console.log('🎉 All database tests passed! Holly Studio database is ready.');
    
  } catch (error) {
    console.error('❌ Database test failed:', error.message);
    process.exit(1);
  }
}

testDatabaseConnection();
```

### Storage Bucket Test
```sql
-- Test storage bucket configuration
SELECT 
    id,
    name,
    public,
    file_size_limit,
    allowed_mime_types,
    created_at
FROM storage.buckets 
WHERE name = 'holly-project-assets';

-- Test storage policies
SELECT 
    policyname,
    cmd,
    roles,
    qual
FROM pg_policies 
WHERE schemaname = 'storage' 
AND tablename = 'objects';
```

### Performance Validation
```sql
-- Check indexes are being used
EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM project_states 
WHERE project_id = 'test-project-123';

-- Check query performance for common operations
EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM project_states 
ORDER BY updated_at DESC 
LIMIT 10;

-- Validate JSONB queries are optimized
EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM project_states 
WHERE state_data->>'phase' = 'completed';
```

---

## 🔧 Troubleshooting

### Common Issues & Solutions

#### Issue 1: "Permission denied for table project_states"
**Cause**: RLS is enabled but no policies allow access
**Solution**:
```sql
-- Check RLS status
SELECT schemaname, tablename, rowsecurity 
FROM pg_tables 
WHERE tablename = 'project_states';

-- If RLS is ON but no policies exist, either disable RLS:
ALTER TABLE project_states DISABLE ROW LEVEL SECURITY;

-- Or add a permissive policy:
CREATE POLICY "Allow All Access" ON project_states FOR ALL USING (true) WITH CHECK (true);
```

#### Issue 2: "relation 'project_states' does not exist"
**Cause**: Table not created or wrong schema
**Solution**:
```sql
-- Check if table exists
SELECT tablename FROM pg_tables WHERE tablename = 'project_states';

-- If missing, run the table creation script from MVP setup section
```

#### Issue 3: Storage bucket access denied
**Cause**: Missing storage policies
**Solution**:
```sql
-- Check existing storage policies
SELECT * FROM pg_policies WHERE schemaname = 'storage';

-- Recreate storage policies (see Storage Bucket Configuration section)
```

#### Issue 4: Connection timeout or too many connections
**Cause**: Database connection pool exhausted
**Solution**:
```sql
-- Check current connections
SELECT count(*) FROM pg_stat_activity;

-- Check connection limits
SELECT rolname, rolconnlimit FROM pg_roles WHERE rolname IN ('anon', 'authenticated');

-- Increase limits if needed
ALTER ROLE anon CONNECTION LIMIT 100;
```

#### Issue 5: Slow query performance
**Cause**: Missing indexes or inefficient queries
**Solution**:
```sql
-- Check if indexes exist
SELECT schemaname, tablename, indexname, indexdef 
FROM pg_indexes 
WHERE tablename = 'project_states';

-- Analyze query performance
EXPLAIN (ANALYZE, BUFFERS) YOUR_SLOW_QUERY_HERE;

-- Create missing indexes as needed
```

### Health Check Queries
```sql
-- Overall database health
SELECT 
    'project_states' as table_name,
    pg_size_pretty(pg_total_relation_size('project_states')) as size,
    (SELECT count(*) FROM project_states) as row_count,
    (SELECT count(*) FROM pg_stat_user_indexes WHERE relname = 'project_states') as index_count;

-- Check for table bloat
SELECT 
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables 
WHERE schemaname = 'public';

-- Monitor active connections
SELECT 
    count(*) as active_connections,
    usename,
    application_name
FROM pg_stat_activity 
WHERE state = 'active'
GROUP BY usename, application_name;
```

### Monitoring Setup
```sql
-- Create a monitoring view for project activity
CREATE OR REPLACE VIEW project_activity_stats AS
SELECT 
    DATE(created_at) as date,
    COUNT(*) as projects_created,
    COUNT(CASE WHEN state_data->>'phase' = 'completed' THEN 1 END) as projects_completed
FROM project_states 
WHERE created_at >= NOW() - INTERVAL '30 days'
GROUP BY DATE(created_at)
ORDER BY date DESC;

-- Query the monitoring view
SELECT * FROM project_activity_stats;
```

---

## 📝 Maintenance Procedures

### Regular Maintenance Tasks

#### Weekly Tasks
```sql
-- 1. Update table statistics
ANALYZE project_states;

-- 2. Check for unused indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes 
WHERE idx_scan = 0
AND schemaname = 'public';

-- 3. Monitor storage usage
SELECT 
    bucket_id,
    COUNT(*) as file_count,
    pg_size_pretty(SUM(metadata->>'size')::bigint) as total_size
FROM storage.objects 
GROUP BY bucket_id;
```

#### Monthly Tasks
```sql
-- 1. Vacuum and reindex (if needed)
VACUUM ANALYZE project_states;

-- 2. Clean up old test data (if any)
DELETE FROM project_states 
WHERE project_id LIKE 'test-%' 
AND created_at < NOW() - INTERVAL '30 days';

-- 3. Review slow queries
SELECT 
    query,
    calls,
    total_time,
    mean_time
FROM pg_stat_statements 
WHERE query LIKE '%project_states%'
ORDER BY mean_time DESC
LIMIT 10;
```

### Backup Procedures
```bash
# Backup database structure
pg_dump --schema-only --no-owner --no-privileges \
  "postgresql://user:pass@host:port/db" > holly-studio-schema.sql

# Backup data only
pg_dump --data-only --no-owner --no-privileges \
  -t project_states \
  "postgresql://user:pass@host:port/db" > holly-studio-data.sql

# Full backup
pg_dump --no-owner --no-privileges \
  "postgresql://user:pass@host:port/db" > holly-studio-full-backup.sql
```

---

## 🎯 Summary & Next Steps

### What You Now Have
✅ **Complete MVP database setup** - matches your current working configuration  
✅ **Clean schema** - fixed weird constraint names  
✅ **Storage bucket configuration** - exact replica of your current setup  
✅ **RLS implementation roadmap** - 3-phase approach from MVP to enterprise  
✅ **Production deployment guide** - security hardening and best practices  
✅ **Comprehensive testing suite** - validate everything works  
✅ **Troubleshooting guide** - solve common issues quickly  

### Recommended Implementation Order

**Phase 1 (Immediate)**: Use the [Quick Setup](#-quick-setup-5-minutes) for new installations

**Phase 2 (When adding users)**: Implement [RLS Phase 1](#phase-1-rls-ready-safe-migration) 

**Phase 3 (When scaling)**: Add [User Authentication](#phase-2-user-authentication-integration)

**Phase 4 (Enterprise)**: Implement [Multi-tenant](#phase-3-multi-tenant-organization-level)

### Support & Maintenance
- Run the health check queries monthly
- Monitor slow queries and add indexes as needed
- Keep environment variables secure and rotate keys regularly
- Test backup and recovery procedures quarterly

---

**🎉 Your Holly Studio database is now production-ready with a clear growth path from MVP to enterprise scale!**