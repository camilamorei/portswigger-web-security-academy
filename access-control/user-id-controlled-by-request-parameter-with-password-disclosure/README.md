# User ID Controlled by Request Parameter with Password Disclosure (Apprentice)

Platform: PortSwigger Web Security Academy  
Category: Access Control  
Difficulty: Apprentice  
Vulnerability: Broken Access Control  
Attack type: Horizontal and vertical privilege escalation

## Summary

In this lab, I identified an access control vulnerability that allowed me to retrieve another user's account information by modifying the `id` parameter in the request.

The account page contained the current user's existing password in a masked input field. By changing the user ID to `administrator`, I was able to retrieve the administrator's password from the HTTP response.

Using the disclosed credentials, I accessed the administrator account and deleted the user `carlos`.

## Lab Objective

Retrieve the administrator's password and use it to delete the user `carlos`.

[Open the lab](https://portswigger.net/academy/labs/launch/9038df39e72961a071967a83c2472bf2edb0ef9595e6f13bd05ce1b2dce81234)

## Credentials

- Username: `wiener`
- Password: `peter`

## Step-by-step

1. I logged in using the provided credentials (`wiener:peter`).
2. I accessed the user account page.
3. I modified the `id` parameter in the URL, changing its value to `administrator`.
4. I inspected the HTTP response using Burp Suite.
5. The response contained the administrator's password in the account information.
6. I used the disclosed password to log in to the administrator account.
7. I accessed the administrative functionality and deleted the user `carlos`.

## Root Cause

The application relied on a user-controlled `id` parameter to determine which account information to retrieve.

It failed to properly enforce authorization checks, allowing an authenticated user to request another user's account data.

Additionally, the application exposed the existing password in the account page response, making it possible to retrieve credentials by manipulating the user identifier.

## Real-world Impact

This vulnerability can lead to unauthorized access to sensitive account information and administrative functionality.

Potential consequences include:

- Disclosure of user passwords.
- Account takeover.
- Unauthorized access to administrative accounts.
- Privilege escalation.
- Unauthorized deletion or modification of user accounts.

## Testing Methodology

During an authorized security assessment:

1. Identify endpoints that retrieve user-specific account information.
2. Inspect request parameters that identify the target user.
3. Modify user identifiers within the authorized testing scope.
4. Inspect the complete HTTP response using Burp Suite.
5. Check for sensitive information exposed in HTML fields, including masked password inputs.
6. Verify whether the application enforces authorization before returning account data.

## Mitigation

- Enforce server-side authorization checks for every account-related request.
- Never rely on user-controlled identifiers without verifying access permissions.
- Never store or expose plaintext passwords.
- Do not populate password fields with existing passwords.
- Require secure password verification and reset mechanisms.
- Apply least-privilege principles to administrative functionality.
- Log and monitor suspicious attempts to access other users' accounts.

## References

- [PortSwigger Web Security Academy - Access Control](https://portswigger.net/web-security/access-control)
- [PortSwigger - Lab: User ID Controlled by Request Parameter with Password Disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)
