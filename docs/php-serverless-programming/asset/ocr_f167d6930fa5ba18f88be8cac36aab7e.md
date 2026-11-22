```
// Generate a token
$token = JWT::encode($data, $key, 'HS256');

// Verify and decode a token
$decoded = JWT::decode($token, $key, ['HS256']);
...
```

# 2. Input Validation

Prevent SQL injection and other common security vulnerabilities by thoroughly validating and sanitizing user inputs. Libraries like `filter_var` in PHP can help with this:

```
'''php
$user_input = $_POST['user_input'];
if (filter_var($user_input, FILTER_VALIDATE_EMAIL)) {
    // Valid email address
} else {
    // Invalid input
}
...
```

# 3. Environment Variables