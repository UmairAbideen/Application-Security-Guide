# ⚡ Laravel 10 Application Security Guide

This project demonstrates important **Application Security techniques in Laravel 10** to protect applications from common security vulnerabilities and follow secure coding practices.

The project covers:

- CSRF Protection
- XSS Prevention
- SQL Injection Prevention
- Mass Assignment Protection
- Request Validation
- Signed URLs

Laravel provides many built-in security features that protect applications automatically when used correctly.

---

# ❓ Why Use Application Security?

Application security is useful when:

- You want to protect user data.
- You want to prevent malicious requests.
- You want to secure database operations.
- You want to validate user input.
- You want to protect sensitive application actions.
- You want to follow production-level coding practices.

Common security threats:

- Unauthorized form submissions
- JavaScript injection attacks
- Database manipulation
- Unauthorized field updates
- Invalid user input
- Tampered URLs

---

# 🧩 Security Concepts Covered

✅ CSRF Protection

✅ XSS Prevention

✅ SQL Injection Prevention

✅ Mass Assignment Protection

✅ Validation

✅ Signed URLs

---

# 1️⃣ CSRF Protection

## What is CSRF?

CSRF (Cross-Site Request Forgery) is an attack where a malicious website tricks an authenticated user into performing an unwanted action.

Example:

A user is logged into:

```
bank.com
```

A malicious website sends a hidden request:

```
Transfer Money
```

The browser sends the request using the user's existing session.

---

## Laravel CSRF Protection

Laravel automatically protects POST, PUT, PATCH, and DELETE requests using CSRF tokens.

### Example

Blade Form:

```php
<form method="POST" action="/profile">

    @csrf

    <input type="text" name="name">

    <button>
        Update
    </button>

</form>
```

Laravel generates a hidden token:

```html
<input type="hidden" name="_token">
```

During submission Laravel verifies:

```
Request Token
       +
Session Token
       =
Valid Request
```

---

## When to Use CSRF Protection?

Use CSRF protection for:

✅ Login forms

✅ Registration forms

✅ Profile updates

✅ Payments

✅ Delete operations

---

# 2️⃣ XSS Prevention

## What is XSS?

XSS (Cross-Site Scripting) happens when attackers inject malicious JavaScript into a website.

Example user input:

```html
<script>
alert('Hacked')
</script>
```

If displayed directly, the browser executes the script.

---

## Laravel XSS Protection

Blade automatically escapes output.

Safe:

```php
{{ $comment }}
```

Output:

```html
<script>alert('Hacked')</script>
```

Browser displays it as text.

---

Unsafe:

```php
{!! $comment !!}
```

This renders raw HTML.

---

## When to Use XSS Protection?

Use XSS protection for:

✅ User comments

✅ Reviews

✅ Profile information

✅ Blog content

✅ Search inputs

---

# 3️⃣ SQL Injection Prevention

## What is SQL Injection?

SQL Injection happens when attackers manipulate database queries by inserting malicious SQL commands.

Example:

Unsafe Query:

```php
$email = $request->email;

DB::statement(
"SELECT * FROM users WHERE email='$email'"
);
```

Attacker input:

```
' OR 1=1 --
```

Result:

```sql
SELECT *
FROM users
WHERE email='' OR 1=1
```

---

## Laravel SQL Injection Protection

Use Eloquent ORM:

```php
$user = User::where(
    'email',
    $request->email
)->first();
```

Laravel uses prepared statements automatically.

---

## Avoid:

```php
DB::raw()
```

with user input.

---

## When to Use SQL Injection Protection?

Use secure queries for:

✅ User search

✅ Login systems

✅ Reports

✅ Filters

✅ API requests

---

# 4️⃣ Mass Assignment Protection

## What is Mass Assignment?

Mass Assignment happens when users send additional fields that should not be modified.

Example Database:

```
users

id
name
email
password
is_admin
```

User sends:

```json
{
"name":"John",
"email":"john@test.com",
"is_admin":true
}
```

Without protection, a normal user may become an admin.

---

## Laravel Protection

Use `$fillable`:

```php
class User extends Model
{

protected $fillable = [

'name',
'email',
'password'

];

}
```

Only allowed fields can be updated.

---

Example:

```php
User::create($request->all());
```

Laravel ignores unwanted fields.

---

## When to Use Mass Assignment Protection?

Use it for:

✅ User registration

✅ Profile updates

✅ Admin panels

✅ API requests

---

# 5️⃣ Validation

## What is Validation?

Validation checks incoming data before storing or processing it.

Example:

Without validation:

```
email = hello
```

Stored in database.

---

With validation:

```php
$request->validate([

'name'=>'required',

'email'=>'required|email',

'password'=>'required|min:8'

]);
```

Invalid data is rejected.

---

## File Validation Example

```php
$request->validate([

'image'=>'required|image|max:2048'

]);
```

---

## When to Use Validation?

Use validation for:

✅ Forms

✅ APIs

✅ File uploads

✅ User registration

✅ Payments

---

# 6️⃣ Signed URLs

## What are Signed URLs?

Signed URLs are URLs with a security signature that verifies the URL has not been modified.

Normal URL:

```
example.com/download/10
```

Anyone can modify:

```
example.com/download/20
```

---

Signed URL:

```
example.com/download/10?signature=abc123
```

Laravel checks the signature before allowing access.

---

## Generate Signed URL

```php
use Illuminate\Support\Facades\URL;


$url = URL::signedRoute(

'download',

['file'=>10]

);
```

---

## Protect Route

```php
Route::get(

'/download/{file}',

function(){

})

->name('download')

->middleware('signed');
```

---

## When to Use Signed URLs?

Use Signed URLs for:

✅ Email verification

✅ Password reset links

✅ Temporary downloads

✅ Private files

✅ Secure actions

---

# ⚖️ Security Comparison

| Feature | Purpose | Protects Against |
|---|---|---|
| CSRF | Verify request source | Fake requests |
| XSS | Escape user content | JavaScript injection |
| SQL Injection | Secure database queries | Database attacks |
| Mass Assignment | Protect model fields | Unauthorized updates |
| Validation | Check input data | Invalid data |
| Signed URLs | Verify URL integrity | URL tampering |

---

# 🔥 Real World Example

## E-Commerce Application Security Flow

User submits order:

```
User Request
      |
      ▼
CSRF Token Check
      |
      ▼
Input Validation
      |
      ▼
Authorization Check
      |
      ▼
Secure Database Query
      |
      ▼
Save Data
      |
      ▼
Generate Signed URL
```

---

# 📦 Useful Laravel Commands

Clear Application Cache:

```bash
php artisan cache:clear
```

Clear Configuration Cache:

```bash
php artisan config:clear
```

Clear Route Cache:

```bash
php artisan route:clear
```

Clear All Optimizations:

```bash
php artisan optimize:clear
```

Start Development Server:

```bash
php artisan serve
```

---

# 🎯 Key Takeaway

Laravel provides powerful built-in security features, but developers must use them correctly.

This project demonstrates:

✅ Secure request handling

✅ Protection against common attacks

✅ Safe database operations

✅ Secure user input handling

✅ Production-level Laravel security practices

---

## 📷 Screenshots

Add screenshots of:

- CSRF Protected Form
- XSS Prevention Example
- Secure Database Query
- Validation Errors
- Signed URL Example

---

## 📄 License

This project is open-source and available under the **MIT License**.
