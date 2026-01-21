# ScienceID OAuth (PKCE) Integration

## 1. Overview / Umumiy ma’lumot

UZ:
Ushbu hujjat ScienceID OAuth servisiga PKCE (Proof Key for Code Exchange) orqali integratsiya qilish tartibini
tavsiflaydi.
Bu orqali foydalanuvchi ScienceID orqali tizimga kiradi va tasdiqlangan ma’lumotlari olinadi.

EN:
This document describes how to integrate with ScienceID OAuth service using the PKCE flow.
It allows your system to authenticate users via ScienceID and retrieve verified user profile data.

BASE URL:
https://api-id.ilmiy.uz

---

## 2. Configuration Variables / Sozlamalar

UZ:
Quyidagi o‘zgaruvchilar ScienceID tomonidan sizga beriladi. Ular faqat backend tomonda saqlanishi kerak.

EN:
The following variables are provided by ScienceID and must be stored only on the backend side.

VARIABLES:

    CLIENT_ID:
        YOUR_CLIENT_ID

    CLIENT_SECRET:
        YOUR_CLIENT_SECRET

    REDIRECT_URI:
        https://your-domain.uz/auth/scienceid/callback

---

## 3. PKCE Generation / PKCE yaratish

UZ:
Har bir login urinishida yangi qiymatlar generatsiya qilinishi shart.
Bu xavfsizlikni ta’minlash uchun majburiy talab.

EN:
For every login attempt, new values must be generated.
This is mandatory for security.

REQUIRED VALUES:

    code_verifier
    code_challenge
    state

### Python Example

CODE:

    import hashlib
    import secrets
    import base64

    def generate_code_verifier():
        random_bytes = secrets.token_bytes(32)
        return base64.urlsafe_b64encode(random_bytes).decode("utf-8").rstrip("=")

    def generate_code_challenge(code_verifier):
        sha256_hash = hashlib.sha256(code_verifier.encode()).digest()
        return base64.urlsafe_b64encode(sha256_hash).decode("utf-8").rstrip("=")

    def generate_state(length=32):
        return secrets.token_urlsafe(length)[:length]

UZ:
code_verifier serverda (Redis, DB yoki session) saqlanadi.

EN:
code_verifier must be stored server-side (Redis, DB or session).

CACHE MAPPING:

    state -> code_verifier
    TTL: 5–10 minutes

---

## 4. Authorization Request / Foydalanuvchini yo‘naltirish

UZ:
Foydalanuvchi ushbu URL orqali ScienceID login sahifasiga yo‘naltiriladi.

EN:
User must be redirected to this URL to authenticate via ScienceID.

ENDPOINT:

    GET /oauth/authorize

FULL URL FORMAT:

    https://api-id.ilmiy.uz/oauth/authorize
        ?client_id=CLIENT_ID
        &redirect_uri=REDIRECT_URI
        &code_challenge=CODE_CHALLENGE
        &state=STATE

ACTION:

    Redirect user to this URL.

---

## 5. Callback Handling / Qaytish (Callback)

UZ:
Login muvaffaqiyatli bo‘lsa, ScienceID sizning redirect_uri manzilingizga qaytaradi.

EN:
After successful login, ScienceID redirects back to your redirect_uri.

CALLBACK URL:

    https://your-domain.uz/auth/scienceid/callback

EXPECTED QUERY:

    ?code=AUTHORIZE_CODE


---

## 6. Get User Profile / Foydalanuvchi ma’lumotlari

UZ:
authorize_code va code_verifier orqali foydalanuvchi ma’lumotlari olinadi.

EN:
User profile is retrieved using authorize_code and code_verifier.

ENDPOINT:

    POST /oauth/user/get/

AUTHENTICATION:

    Basic Auth

    username: CLIENT_ID
    password: CLIENT_SECRET

REQUEST BODY:

    {
        "code": "AUTHORIZE_CODE",
        "code_verifier": "CODE_VERIFIER"
    }

---

## 7. Success Response / Muvaffaqiyatli javob

RESPONSE:

    {
        "status": 200,
        "is_success": true,
        "data": {
            "id": 15,
            "science_id": "BNV-1024-1234",
            "full_name": "Abdullayev Abdulla Abdulla o‘g‘li",
            "live_status": true,
            "phone_number": "998901234567",
            "registered_at": "2024-10-19T12:36:04Z",
            "email": "user@domain.com"
        }
    }

---

## 8. Error Response / Xatolik

RESPONSE:

    {
        "status": 400,
        "is_success": false,
        "code_detail": "INVALID_VERIFICATION_CODE",
        "response_code": 4201,
        "error": "Invalid or expired code",
        "data": null
    }

UZ:
Bu xato code eskirgan yoki noto‘g‘ri bo‘lsa chiqadi.

EN:
This error occurs when the code is invalid or expired.

---

## 9. Security Requirements / Xavfsizlik talablari

UZ:
Quyidagi talablar majburiy hisoblanadi.

EN:
The following requirements are mandatory.

RULES:

    - Generate new PKCE for every request
    - Store code_verifier only server-side
    - Use HTTPS only

---
