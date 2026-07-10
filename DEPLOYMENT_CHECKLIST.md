# Deployment Checklist - VeLabel ERP

## Pre-Deployment Checklist

### Security Configuration

- [ ] **Configure Edge Function Secrets**
  - Go to Supabase Dashboard > Edge Functions > Secrets
  - Add `BULKSMSBD_API_KEY` with your SMS provider API key
  - Add `BULKSMSBD_SENDER_ID` with your approved sender ID

- [ ] **Create Initial Admin User**
  1. Sign up through the application UI
  2. Copy the user ID from Supabase Dashboard > Authentication > Users
  3. Run in SQL Editor:
  ```sql
  INSERT INTO user_profiles (user_id, role, department, is_active)
  VALUES ('<user-id>', 'admin', 'administration', true);
  ```

- [ ] **Verify RLS Policies**
  ```sql
  -- Check all tables have RLS enabled
  SELECT tablename, rowsecurity FROM pg_tables 
  WHERE schemaname = 'public' AND rowsecurity = false;
  
  -- Should return 0 rows
  ```

### Environment Variables

- [ ] **Verify `.env` file contains only public values:**
  - `VITE_SUPABASE_URL` - Your Supabase project URL
  - `VITE_SUPABASE_ANON_KEY` - Your Supabase anon key (safe to expose)

- [ ] **Verify sensitive values are NOT in `.env`:**
  - NO `VITE_BULKSMSBD_API_KEY`
  - NO `VITE_BULKSMSBD_SENDER_ID`
  - NO service role keys
  - NO database passwords

### Database

- [ ] **Run all migrations**
  - All migrations in `supabase/migrations/` should be applied
  - Check via Supabase Dashboard > Database > Migrations

- [ ] **Verify helper functions exist:**
  ```sql
  SELECT proname FROM pg_proc WHERE proname IN ('is_admin', 'is_manager_or_above', 'get_user_role');
  ```

### Application Build

- [ ] **Build passes without errors:**
  ```bash
  npm run build
  ```

- [ ] **TypeScript compilation clean:**
  ```bash
  npm run typecheck
  ```

- [ ] **Tests pass:**
  ```bash
  npm run test
  ```

## Deployment Steps

### 1. Build Application
```bash
npm run build
```

### 2. Deploy Edge Functions
Edge Functions are already deployed via MCP. Verify:
- `send-sms` function exists
- `get-sms-balance` function exists

### 3. Deploy Frontend
- Deploy to Vercel, Netlify, or your hosting platform
- Ensure SPA routing is configured (see `vercel.json`)

### 4. Post-Deployment Verification

- [ ] **Test authentication flow**
  - Sign up new user (should have no permissions)
  - Sign in with admin account
  - Verify admin can see all pages

- [ ] **Test SMS functionality**
  - Go to Settings > SMS
  - Send a test SMS
  - Verify SMS log appears

- [ ] **Test permission restrictions**
  - Create a test user with 'cashier' role
  - Verify cashier cannot access:
    - Finances page
    - Settings page
    - Reports page
  - Verify cashier CAN access:
    - POS page
    - Orders page (view/create)

- [ ] **Test RLS policies**
  - Try to create an expense category as non-manager
  - Should be denied
  - Try to delete a product as non-admin
  - Should be denied

## Rollback Plan

If issues are found:

1. **Frontend Issues**
   - Redeploy previous build
   - Check build logs for errors

2. **Database Issues**
   - RLS policies can be temporarily loosened:
   ```sql
   -- Emergency: Allow all authenticated users full access
   -- NOT RECOMMENDED FOR PRODUCTION
   CREATE POLICY "emergency_access" ON <table> FOR ALL 
   TO authenticated USING (true) WITH CHECK (true);
   ```

3. **SMS Issues**
   - Check Edge Function logs
   - Verify secrets are set
   - Test SMS API directly with provider

## Monitoring

### Health Checks

- [ ] Application loads without errors
- [ ] Authentication works (sign in/out)
- [ ] Database queries complete within acceptable time
- [ ] SMS sending works (if configured)

### Log Review

- [ ] Check Supabase logs for errors
- [ ] Check Edge Function logs for SMS issues
- [ ] Check browser console for unhandled errors

## Security Maintenance

### Weekly
- Review new user signups
- Check failed authentication attempts
- Monitor SMS usage for anomalies

### Monthly
- Review user roles and permissions
- Check for API key expiration
- Update npm dependencies

### Quarterly
- Full security audit
- Review RLS policies
- Rotate secrets if compromised

## Support Contacts

- Database: Supabase Dashboard > Support
- SMS Provider: Contact your SMS provider for API issues
- Application: Check GitHub issues or contact development team
