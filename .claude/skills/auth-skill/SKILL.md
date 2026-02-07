---
name: auth-skill
description: Implement secure authentication systems including signup, signin, password hashing, JWT tokens, and Better Auth integration.
---

# Authentication Skill

## Instructions

1. **User Authentication Flows**
   - User signup with email/password
   - Secure signin with validation
   - Logout and session invalidation
   - Password reset and email verification

2. **Password Security**
   - Hash passwords using bcrypt or argon2
   - Use per-user salts
   - Never store plain-text passwords
   - Enforce strong password rules

3. **Token-Based Auth**
   - Generate JWT access tokens
   - Use refresh tokens for session longevity
   - Store tokens securely (HTTP-only cookies preferred)
   - Token expiration and rotation

4. **Better Auth Integration**
   - Configure Better Auth provider
   - Plug into existing user models
   - Handle callbacks and sessions
   - Support OAuth and credentials auth

## Best Practices
- Always hash passwords before storage
- Use HTTPS-only cookies for tokens
- Keep JWT payloads minimal
- Validate all auth inputs
- Rate-limit auth endpoints
- Follow OWASP authentication guidelines

## Example Structure

```ts
// signup
const hashedPassword = await bcrypt.hash(password, 12);

await db.user.create({
  email,
  password: hashedPassword,
});
