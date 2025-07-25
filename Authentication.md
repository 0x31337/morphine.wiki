# 🔐 Authentication in Morphine

Morphine provides a modern, flexible, and secure authentication system that is fully config-driven and easy to use from your application code. This page is a complete tutorial for setting up and using authentication, including local (username/password), OAuth (Google, Microsoft, GitHub, Apple), and role-based access control.

---

## 1️⃣ Configuration: `auth.php` and `roles.php`

All authentication and role logic is configured in `Application/config/auth.php` and `Application/config/roles.php`.

### Example `auth.php`:
```php
return [
    'providers' => [
        'local' => [ 'class' => '\Morphine\Base\Services\Auth\LocalProvider' ],
        'google' => [
            'class' => '\Morphine\Base\Services\Auth\GoogleProvider',
            'client_id' => 'GOOGLE_CLIENT_ID',
            'client_secret' => 'GOOGLE_CLIENT_SECRET',
            'redirect_uri' => 'https://yourapp.com/auth/oauth_callback?provider=google',
        ],
        // ... other providers ...
    ],
    'session_key' => 'auth_user',
    'user_table' => 'users', // Your users table
    'role_column' => 'role', // (optional) The column that stores the user's role
];
```

### Example `roles.php`:
```php
use Morphine\Base\Services\Auth\AuthManager;
return [
    'guest' => function() { return !AuthManager::isAuthenticated(); },
    'logged_in' => function() { return AuthManager::isAuthenticated(); },
    'superadmin' => function() { return AuthManager::Role('superadmin'); },
    // Add custom roles as needed
];
```

---

## 2️⃣ Local Authentication (Username/Password)

### Register a New User
```php
use Morphine\Base\Services\Auth\AuthManager;

$result = AuthManager::register([
    'username' => $username,
    'password' => $password,
    'email' => $email, // optional
    // 'table' => 'users', // optional, uses config default
]);

if (is_array($result) && isset($result['id'])) {
    // Registration successful, user is now logged in
} else {
    // Handle error (e.g., 'USERNAME_EXISTS', 'INVALID_INPUT')
}
```

### Login
```php
$result = AuthManager::login([
    'username' => $username,
    'password' => $password,
    // 'table' => 'users', // optional
]);

if (is_array($result) && isset($result['id'])) {
    // UserOperations successful
} else {
    // Handle error (e.g., 'INVALID_CREDENTIALS')
}
```

### Logout
```php
AuthManager::logout();
// User is now logged out
```

---

## 3️⃣ OAuth Authentication (Google, Microsoft, GitHub, Apple, ...)

### Configure Provider in `auth.php`
```php
'google' => [
    'class' => '\Morphine\Base\Services\Auth\GoogleProvider',
    'client_id' => 'GOOGLE_CLIENT_ID',
    'client_secret' => 'GOOGLE_CLIENT_SECRET',
    'redirect_uri' => 'https://yourapp.com/auth/oauth_callback?provider=google',
],
```

### Add Surfaces in `channels.php`
```php
'auth' => [
    'oauth_login' => [
        'accepted_methods' => ['GET'],
        'access_control' => ['guest'],
        'parameters' => [ 'required' => [ 'string:' => ['provider'] ] ],
        'operation' => 'AuthManager::oauthLoginRedirect'
    ],
    'oauth_callback' => [
        'accepted_methods' => ['GET'],
        'access_control' => ['guest'],
        'parameters' => [ 'required' => [ 'string:' => ['provider', 'code'] ] ],
        'operation' => 'AuthManager::oauthCallback'
    ],
],
```

### OAuth Login Flow
1. User clicks a login button:
   ```html
   <a href="/auth/oauth_login?provider=google">Login with Google</a>
   ```
2. Morphine redirects to the provider's OAuth URL.
3. After authentication, the provider redirects back to `/auth/oauth_callback?provider=google&code=...`.
4. Morphine exchanges the code for a token, fetches user info, and logs the user in.

---

## 4️⃣ Role-Based Access Control

- Roles are defined as closures in `roles.php`.
- Use roles in your surface config for access control:
  ```php
  'access_control' => ['logged_in', 'superadmin']
  ```
- Check roles in your code:
  ```php
  if (AuthManager::Role('admin')) { /* ... */ }
  $role = AuthManager::Role(); // get current user's role string or null
  ```

---

## 5️⃣ CSRF Protection

- CSRF tokens are always enforced for authentication operations.
- To use CSRF in your own forms:
  ```php
  use Morphine\Base\Services\Auth\CsrfManager;
  $csrf = CsrfManager::getToken();
  ```
  Add to your form:
  ```html
  <input type="hidden" name="csrf_token" value="<?= $csrf ?>">
  ```
- Validate in your operation:
  ```php
  CsrfManager::requireValidToken($req_data); // Exits with error if invalid
  ```

---

## 6️⃣ Other Useful Methods

- `AuthManager::isAuthenticated()` — Returns `true` if a user is logged in.
- `AuthManager::Role($role)` — Returns `true` if the current user has the given role, or returns the role string if called with no argument.
- `AuthManager::logout()` — Logs out the current user.
- `AuthManager::getUser()` — Returns the full user array from session, or `null` if not logged in.

---

## 7️⃣ Best Practices

- All authentication/session logic is handled by AuthManager and config files.
- All user data logic (fetching, updating, etc.) is up to you, in your own models and operations in `/Application`.
- Never access `$_SESSION` directly for roles or authentication.
- All user data mapping is dynamic and inline—no required user model, callbacks, or config mapping.
- CSRF is always enforced, and session fixation protection is built-in.

---

## 8️⃣ Authentication Exception Codes (What to Handle in Surfaces)

Authentication operations may return specific exception codes as strings. You should handle these in your surface's `exception` array to provide user-friendly error messages or redirects.

### 🔑 Common Exception Codes

| Code                        | Description                                                      | Applies To                |
|-----------------------------|------------------------------------------------------------------|---------------------------|
| `CSRF_TOKEN_INVALID`        | CSRF token missing or invalid                                    | All (core)               |
| `PROVIDER_NOT_FOUND`        | The requested auth provider is not configured                    | All                      |
| `MISSING_PARAMS`            | Required parameters missing (e.g., username, password, table)    | Local, OAuth             |
| `INVALID_CREDENTIALS`       | Username or password is incorrect                               | Local (login)            |
| `USERNAME_EXISTS`           | Username already exists (registration)                           | Local (register)         |
| `REGISTRATION_FAILED`       | Could not create user in database                                | Local (register)         |
| `OAUTH_CODE_MISSING`        | OAuth code parameter missing                                     | OAuth                    |
| `OAUTH_LIBRARY_NOT_INSTALLED`| Required OAuth library is not installed                          | OAuth                    |
| `OAUTH_USER_CREATE_FAILED`  | Could not create user from OAuth provider                        | OAuth                    |
| `OAUTH_IDENTITY_ERROR:...`  | Identity provider error (with message)                           | OAuth                    |
| `OAUTH_ERROR:...`           | General OAuth error (with message)                               | OAuth                    |
| `OAUTH_REGISTER_NOT_SUPPORTED`| Registration is not supported for this provider                 | OAuth                    |

#### Notes:
- Any of these codes can be mapped in your surface's `exception` array to a view or redirect.
- For codes with a colon (e.g., `OAUTH_ERROR:...`), you can match the prefix (e.g., `OAUTH_ERROR`) for generic handling.
- You may also define your own codes in custom providers or user logic.

**Example surface config:**
```php
'login' => [
    'accepted_methods' => ['POST'],
    'operation' => 'AuthManager::login',
    'exception' => [
        'INVALID_CREDENTIALS' => 'login_error',
        'CSRF_TOKEN_INVALID' => 'exception',
        'PROVIDER_NOT_FOUND' => 'exception',
    ],
    'display' => 'login',
]
```

---

## 📚 See Also
- [Security Practices](./13.-Security.md)
- [Routing and Events](./03.-Routing-and-Events.md)
- [Operations in Morphine](./08.-Operations.md)
- [Validation Rules](./11.-Validation-Rules.md)

--- 