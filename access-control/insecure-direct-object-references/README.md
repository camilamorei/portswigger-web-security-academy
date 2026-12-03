# Insecure Direct Object References (IDOR) - Chat Transcripts

Platform: PortSwigger Web Security Academy  
Category: Access Control  
Difficulty: Apprentice  
Vulnerability: IDOR (Insecure Direct Object Reference)

## Summary

In this lab, I identified an IDOR vulnerability in the way the application stored and retrieved live chat transcripts.

The application saved chat logs as text files on the server and exposed them through static URLs. The transcript filenames contained incremental numbers, making it possible to access other transcripts by modifying the filename.

One of the transcripts contained Carlos's password. I used the discovered credentials to log in to his account and complete the lab.

## Vulnerability category

Broken Access Control - Insecure Direct Object Reference (IDOR).

IDOR occurs when an application exposes direct references to internal resources without properly verifying whether the requester is authorized to access them.

In this case, chat transcripts were accessible through predictable static file paths without adequate access restrictions.

## Lab objective

Find Carlos's password in a chat transcript and use it to log in to his account.

[Open the lab](https://portswigger.net/academy/labs/launch/bf6b2f755e63ba10eefdb6633048fc5cf8e4c1d5f386a756fd8e4b6864d70857?referrer=%2fweb-security%2faccess-control%2flab-insecure-direct-object-references)

## Step-by-step

1. I opened the `Live chat` tab in the application.
2. I sent a message and selected `View transcript`.
3. I inspected the URL and noticed that transcripts were stored as text files with incrementing numerical filenames.
4. I changed the filename to `1.txt` and accessed the corresponding URL.
5. I inspected the transcript and found Carlos's password.
6. I returned to the main lab page and opened the login form.
7. I logged in using Carlos's username and the password found in the transcript.
8. The application accepted the credentials and the lab was successfully completed.

## Root cause

The application stored chat transcripts in the server's filesystem and exposed them through static URLs.

The filenames followed a predictable numerical pattern. Since access to these files was not properly restricted, users could modify the filename and retrieve transcripts belonging to other users.

The application relied on obscurity instead of enforcing proper authorization checks.

## Real-world impact

Exposing private chat transcripts can disclose sensitive information exchanged between users and support staff.

Depending on their contents, attackers may obtain:

- Account passwords and authentication information.
- Personal and confidential information.
- Internal support conversations.
- Session details or other sensitive data.
- Information that could enable further account compromise.

Disclosed credentials may also lead to unauthorized access to user accounts.

## Testing methodology

During an authorized security assessment:

1. Identify application features that generate or retrieve files.
2. Inspect URLs and parameters used to access those resources.
3. Look for predictable identifiers or sequential filenames.
4. Test whether resource references can be modified within the authorized scope.
5. Verify whether the server checks authorization before returning the requested resource.
6. Document the evidence and report the vulnerability.

## Mitigation

- Enforce server-side authorization checks for every request.
- Verify that users are authorized to access the requested transcripts.
- Avoid exposing sensitive files through publicly accessible static paths.
- Store private files outside the public web root.
- Use authenticated application endpoints to serve sensitive resources.
- Use unpredictable identifiers where appropriate, without treating them as a replacement for authorization.
- Avoid storing passwords, tokens, or other secrets in chat transcripts.
