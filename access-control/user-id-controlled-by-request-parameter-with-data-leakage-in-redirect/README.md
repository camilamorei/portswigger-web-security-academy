# User ID Controlled by Request Parameter with Data Leakage in Redirect (Apprentice)

Platform: PortSwigger Web Security Academy  
Category: Access Control  
Difficulty: Apprentice  
Vulnerability: IDOR (Insecure Direct Object Reference)  
Attack type: Horizontal privilege escalation

## Summary

In this lab, I identified an access control vulnerability that exposed sensitive information in the body of an HTTP redirect response.

The application used a user-controlled `id` parameter to retrieve account information. By modifying this parameter, I was able to access Carlos's account data.

Although the server redirected the request to the home page, the response body still contained Carlos's API key.

## Lab Objective

Obtain Carlos's API key and submit it as the lab solution.

[Open the lab](https://portswigger.net/academy/labs/launch/114de45758e410d7a7458144d568a9c3b78a4be3a14daf61d4e552610739359d)

## Credentials

- Username: `wiener`
- Password: `peter`

## Step-by-step

1. I logged in using the provided credentials (`wiener:peter`).
2. I accessed the account page and inspected the request used to retrieve account information.
3. I sent the request to Burp Suite Repeater.
4. I modified the `id` parameter, changing its value from `wiener` to `carlos`.
5. I sent the modified request and inspected the server response.
6. Although the server returned a redirect to the home page, the response body contained Carlos's API key.
7. I extracted the API key and submitted it as the lab solution.

## Root Cause

The application relied on a user-controlled request parameter to identify which account information should be retrieved.

The server failed to properly enforce authorization checks before processing the request.

Additionally, sensitive account information was included in the body of a redirect response, allowing the information to be retrieved even though the browser was redirected elsewhere.

## Real-world Impact

This vulnerability can expose sensitive information even when the application appears to deny access or redirect the user.

Potential consequences include:

- Exposure of API keys and authentication credentials.
- Unauthorized access to other users' account information.
- Horizontal privilege escalation.
- Further account compromise through leaked credentials.

## Testing Methodology

During an authorized security assessment:

1. Identify requests that retrieve user-specific account information.
2. Inspect parameters that determine which user's data is returned.
3. Send the request to Burp Suite Repeater.
4. Modify the user identifier using accounts within the authorized testing scope.
5. Inspect the complete HTTP response, including headers and response body.
6. Check whether sensitive information is exposed despite redirects or error responses.

## Mitigation

- Enforce server-side authorization checks for every request.
- Verify that authenticated users can only access resources they are authorized to view.
- Never include sensitive information in redirect response bodies.
- Ensure that redirect responses do not expose data from unauthorized resources.
- Apply access control consistently across all application endpoints.
- Test complete HTTP responses, including redirect responses, during security assessments.
