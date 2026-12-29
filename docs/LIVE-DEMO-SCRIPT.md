# UNTOLD live demonstration script

Use fictional content and dedicated test accounts only. Do not use production credentials or personal stories.

## Preparation

1. Start the backend and MySQL using the documented local setup.
2. Start the frontend using the documented Vite command.
3. Create two normal test accounts and one moderator account through the trusted provisioning process.
4. Confirm the moderator signs out and back in after role provisioning so the role is loaded into the session.
5. Prepare a fictional story that contains no real names, contact details or sensitive personal information.
6. Keep the browser developer console and network panel available for explaining requests, but never display passwords, cookies, CSRF tokens or secrets.

## Demonstration sequence

### 1. Product introduction
Explain the central idea: “Every story has a place.” Describe the four pillars and clarify that some module cards are future experiences, not completed workflows.

### 2. Authentication
Register or sign in as the first test member. Explain that the backend uses password hashing and server-side sessions. Show the signed-in state.

### 3. Private writing
Create a THE VOID note and a THE UNSENT letter. Refresh the page and show that saved entries are retrieved from the account API. Explain that private-writing data is encrypted at rest and owner-scoped.

### 4. Ownership boundary
Sign in as the second test member. Attempt to access the first member's private entry through the UI or a controlled test request. Show the denied result. Never expose the first member's actual content in a public demonstration.

### 5. Community submission
Return to the first member. Submit the fictional community story. Explain that a successful submission means PENDING, not public. Refresh the feed and show that the pending item is not visible.

### 6. Moderation
Sign in as the moderator. Open the protected moderation queue through the implemented API or dashboard if one has since been built. Approve or reject the test story. Explain that the decision is recorded in the moderation audit.

### 7. Approved feed and safety
Return to the member account. Refresh the community feed and show that only approved stories appear. Demonstrate report and block controls with a test story and explain the expected effect.

### 8. Close
Summarise the implemented foundations, partial workflows and remaining release gates. Do not claim that the platform is production-ready.

## Questions an evaluator may ask

- **Is it completely anonymous?** No. It is designed to hide real identity from other members; the service still processes account and operational data.
- **How are passwords stored?** Passwords are hashed using BCrypt, not stored as plaintext.
- **How is private writing protected?** The current baseline uses AES-256-GCM encryption at rest and server-side ownership checks.
- **Can pending stories be seen publicly?** They should not be; the feed returns approved content only.
- **Can moderators read private journals?** The moderation endpoints are not designed to grant access to private writing.
- **Is every module complete?** No. The current release foundation is concentrated on authentication, private writing and community safety. Other module cards remain planned or partial.
- **Is it production-ready?** No. Security hardening, moderator operations, account recovery, key lifecycle, backups, deployment and real-device verification remain.

## Evidence to capture after the demo

- Landing/dashboard screen on desktop and mobile.
- Private-writing create/list flow using fictional text.
- Second-account denial result.
- Pending submission state.
- Moderator queue and decision result.
- Approved feed after refresh.
- Report/block confirmation.
- GitHub Actions run URL and exact commit SHA.
