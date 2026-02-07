---
name: backend-skill
description: Build backend services by generating routes, handling requests and responses, and connecting to databases. Use for API development.
---

# Backend Development Skill

## Instructions

1. **Route Generation**
   - Define RESTful API routes
   - Group routes by resource or feature
   - Use proper HTTP methods (GET, POST, PUT, DELETE)
   - Handle route parameters and query strings

2. **Request & Response Handling**
   - Parse request bodies and headers
   - Validate incoming data
   - Send consistent JSON responses
   - Use correct HTTP status codes

3. **Database Connectivity**
   - Connect backend services to a database
   - Use environment variables for credentials
   - Perform CRUD operations
   - Handle database errors gracefully

## Best Practices
- Keep routes simple and delegate logic to services
- Always validate user input
- Return consistent response formats
- Handle errors centrally
- Secure database credentials
- Follow REST API conventions

## Example Structure

```js
// routes/user.js
app.post("/users", async (req, res) => {
  const { email } = req.body;

  const user = await db.user.create({
    data: { email },
  });

  res.status(201).json({
    success: true,
    data: user,
  });
});
