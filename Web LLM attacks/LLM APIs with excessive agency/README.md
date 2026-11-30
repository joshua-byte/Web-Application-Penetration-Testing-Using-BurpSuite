# Lab: Account Data Exposure Through an Internal Debug API

## Observed application functionality

The support assistant described three APIs:

1. **Password reset** — requests a reset email using a username or email address.
2. **Product information** — retrieves details about products sold by the shop.
3. **Database debug SQL** — executes raw SQL commands; the assistant described this as an internal tool.

The account page displayed an account username and email address, an email-update form, and a delete-account control.

## Security issue

The key issue evidenced by the screenshots is that a database-debugging capability returned sensitive account-related fields, including a password field. A raw SQL execution interface should not be exposed to ordinary users or general support workflows.

The screenshots do not establish the password storage format, the precise authorization boundary, the underlying SQL statement, or whether this behavior exists outside the lab environment. Do not claim those details without further testing.

## Potential impact

If a comparable interface were accessible to an unauthorized party, it could disclose account information and potentially enable account compromise. Severity depends on the nature of the returned password value, access controls, and whether the data is real or synthetic.

## Recommended mitigations

- Remove raw SQL execution from customer-facing and ordinary support interfaces.
- Restrict necessary diagnostics to a separate, strongly authenticated administrative channel.
- Enforce role-based access control and least-privilege database permissions.
- Never return plaintext passwords or password hashes to support tooling.
- Use secure password hashing and rotate credentials confirmed to have been exposed.
- Log administrative access and review diagnostic query activity.
- Test account-update and account-deletion actions for authorization, CSRF protection, and confirmation safeguards.
