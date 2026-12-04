# owasp-top-10-2025-dotnet
A junior developer’s guide to the OWASP Top 10:2025, with practical C# and ASP.NET Core examples, line-by-line explanations, and ideas for preventing and detecting security issues.

# OWASP Top 10:2025 in Practice with C# and ASP.NET Core

As a junior developer, I find security easier to understand when I can connect a risk to a feature I might actually build. For this project, I used a fictional expense management system with users, branch offices, and an approval workflow.

Each section starts with something that could go wrong, walks through a short code example, and explains what I would check in my own project. The snippets focus on one decision at a time and assume the surrounding application is already in place.

## What changed between 2021 and 2025?

One change that stood out to me was the scope of dependency security. In 2021, I might have asked, “Does my project use an outdated NuGet package?” In 2025, the question also covers the build and release process: “Who can change the pipeline that publishes my API?”

| 2025 category | What changed since 2021? |
|---|---|
| A01 — Broken Access Control | Stayed first and now includes Server-Side Request Forgery (SSRF), previously A10. |
| A02 — Security Misconfiguration | Moved from fifth to second. Configuration problems appeared more often in the data collected for this edition. |
| A03 — Software Supply Chain Failures | Expanded the former A06 category, Vulnerable and Outdated Components, to cover dependencies, build systems, and distribution. |
| A04 — Cryptographic Failures | Moved from second to fourth. |
| A05 — Injection | Moved from third to fifth. |
| A06 — Insecure Design | Moved from fourth to sixth. |
| A07 — Authentication Failures | Stayed seventh. Its previous name was Identification and Authentication Failures. |
| A08 — Software or Data Integrity Failures | Stayed eighth and continues to cover how applications verify the integrity of software and data. |
| A09 — Security Logging and Alerting Failures | Stayed ninth. The updated name emphasizes alerting so someone can act on the events being logged. |
| A10 — Mishandling of Exceptional Conditions | A new category covering what happens when an application encounters errors or unexpected conditions. |

[OWASP’s explanation of the changes](https://top10.owasp.org/2025/0x00_2025-Introduction/)

## A01 — Broken Access Control

**The case**

A manager in Campinas can view expenses for their branch. They request expense 150, which belongs to another office. What stops the API from sending it back?

```csharp
var branchId = currentUser.BranchId;
var expense = await db.Expenses
    .SingleOrDefaultAsync(e => e.Id == id && e.BranchId == branchId);
if (expense is null) return NotFound();
return Ok(expense);
```

**Line by line**

1. Gets the manager’s branch from the authenticated user information held by the server.
2. Starts a query against the expenses table.
3. Looks for the requested ID and checks the branch at the same time. The `&&` operator means both conditions must be true.
4. Returns HTTP 404 if there is no match. The response also avoids revealing whether that expense exists at another branch.
5. Sends the matching expense to the manager.

**What I would do**

I’d create a test account for each of two branches. With the Campinas account, I’d try to open an expense from the other office, then open one from Campinas. That gives me two things to check: the private record stays private, and the manager can still do their job.

## A02 — Security Misconfiguration

**The case**

A database query fails in production. The person using the application sees a detailed error page with class names and internal file paths. The page I use to debug locally has ended up in front of users.

```csharp
if (app.Environment.IsDevelopment())
    app.UseDeveloperExceptionPage();
else
    app.UseExceptionHandler("/error");
```

**Line by line**

1. Checks which environment the server is configured to use.
2. Enables the detailed exception page in development.
3. Selects the other branch for environments such as production.
4. Sends exceptions to the application’s `/error` route, where the team provides a generic response.

**What I would do**

Before a release, I’d run a test instance with production settings and trigger a controlled error. I’d look at what appears in the browser, then find the same event in the logs. That checks both sides of the problem: what the user sees and what I can use to investigate.

## A03 — Software Supply Chain Failures

**The case**

The finance team uses a NuGet package to generate PDF reports. When I update it, code written outside my project becomes part of the next release. How do I know which version actually shipped?

```bash
dotnet restore --use-lock-file
dotnet restore --locked-mode
dotnet build --no-restore
```

**Line by line**

1. During a dependency update, creates or updates `packages.lock.json`. I’d review and commit this file alongside the project changes.
2. In the build pipeline, restores the recorded dependencies. The command fails if completing the restore would require changing the lock file.
3. Builds the application using the dependencies restored in the previous step.

The first command belongs to the update process. The next two belong to the automated build, after the lock file has been reviewed.

**What I would do**

I’d check who publishes the package, read the release notes, and look for security advisories before accepting an update. Then I’d generate a sample PDF. If an advisory came out three weeks later, the lock file would help me answer a practical question: “Did our release use the affected version?”

## A04 — Cryptographic Failures

**The case**

Suppose someone gains access to a database backup. Could they read the users’ passwords directly? That depends on what the registration code saved.

```csharp
var hasher = new PasswordHasher<User>();
user.PasswordHash = hasher.HashPassword(user, submittedPassword);
await db.SaveChangesAsync();
```

**Line by line**

1. Creates the password hashing component provided by ASP.NET Core Identity.
2. Hashes the submitted password using a random salt. Two accounts using the same password can have different stored hashes. Identity can later verify a sign-in attempt against the stored value.
3. Saves the updated user record, which Entity Framework is already tracking in this example.

**What I would do**

I’d register a test account and inspect its database record. Then I’d check the registration logs for the test password. It’s easy to focus on the database and overlook a request logger that recorded the original password.

## A05 — Injection

**The case**

A supplier is called `D'Ávila`. The apostrophe belongs to the name, but it also has a meaning in SQL. How does the application make sure the database treats it as part of the search value?

```csharp
const string sql = "SELECT id, name FROM suppliers WHERE name = @Name";
var parameters = new { Name = searchText };
var suppliers = await connection.QueryAsync<Supplier>(sql, parameters);
```

**Line by line**

1. Defines the SQL statement. `@Name` marks the place where the database will use a parameter.
2. Assigns the search text to that parameter. The complete name, including its apostrophe, stays together as one value.
3. Uses Dapper to execute the parameterized query and map the returned rows to `Supplier` objects.

**What I would do**

I’d use parameters from the first version of the search. Then I’d add a supplier called `D'Ávila` and search for the full name. I like this example because it shows why separating SQL from user input matters even during ordinary use.

## A06 — Insecure Design

**The case**

A manager can submit expenses and approve reimbursements. Everyone agrees that managers can approve requests, but nobody has asked who approves the manager’s own request.

```csharp
if (request.SubmittedById == currentUser.Id)
    return Forbid();
request.ApprovedById = currentUser.Id;
await db.SaveChangesAsync();
```

**Line by line**

1. Compares the person who submitted the request with the person trying to approve it. At this point, the API has already checked that the user has approval rights.
2. Refuses the operation if both IDs belong to the same person.
3. Records the approver’s ID when someone else submitted the request.
4. Saves the approval record.

**What I would do**

I’d start by asking finance, “When a manager submits a reimbursement, who reviews it?” If the answer is “another manager,” I have a rule I can test. I’d use two manager accounts and check both outcomes: self-approval is blocked, and the second manager can review the request.

## A07 — Authentication Failures

**The case**

Someone knows a manager’s email address and requests a password reset. The email identifies the account. How does the application check that the person can actually recover it?

```csharp
var token = await userManager.GeneratePasswordResetTokenAsync(user);
await SendRecoveryLinkAsync(user, token);
```

**Line by line**

1. ASP.NET Core Identity generates a reset token tied to the user account. The token’s lifetime depends on the provider configuration.
2. An application method builds an HTTPS recovery link and sends it to the address already registered for that account. When a new password is submitted, the reset endpoint uses `ResetPasswordAsync` to validate the token and apply the change.

**What I would do**

I’d complete the recovery process with my own test account. After setting a new password, I’d reopen the original link and try using it again. That second reset should fail. I’d also check that the public response looks the same whether the submitted email is registered or unknown.

## A08 — Software or Data Integrity Failures

**The case**

An application downloads an update. The filename looks right, but how can the installer tell whether the contents match what the publisher signed?

```csharp
bool valid = trustedPublicKey.VerifyData(
    fileBytes, signature, HashAlgorithmName.SHA256, RSASignaturePadding.Pss);
if (!valid) throw new InvalidDataException("Invalid signature.");
InstallUpdate(fileBytes);
```

**Line by line**

1. Starts signature verification using a public key that the application already trusts for this publisher.
2. Checks the signature against the downloaded bytes using RSA-PSS with SHA-256, the signing scheme used in this example.
3. Stops the process before installation if verification fails.
4. Passes the same verified bytes to the installer.

**What I would do**

I’d test with the signed update and a copy with one byte changed. Only the original should pass. I’d also check where `trustedPublicKey` comes from. If the download itself gets to supply any key it wants, a successful check tells me very little about who published it.

## A09 — Security Logging and Alerting Failures

**The case**

The API rejects several sign-in attempts for the same account. Each person looking at the login screen sees one failure at a time. How would the team notice the pattern?

```csharp
if (!passwordIsValid)
{
    logger.LogWarning("Failed sign-in for account {AccountId}", user.Id);
    return Unauthorized();
}
```

**Line by line**

1. Checks whether password verification failed for this known account.
2. Opens the block that runs when verification fails.
3. Writes a warning with `AccountId` as a structured field. This lets the team group failures for the same account without recording the password.
4. Ends the sign-in attempt with HTTP 401.
5. Closes the conditional block.

**What I would do**

I’d start with three events I’d want during an investigation: failed sign-ins, denied access to another branch, and expense approvals. Since I’ve worked with Wazuh, I’d use a test account to follow a failed sign-in from the API log through to an alert. That would show me whether anyone would actually hear about it.

## A10 — Mishandling of Exceptional Conditions

**The case**

The API asks a permission service whether a manager can approve an expense. The service takes too long to answer. Does the expense stay pending, or does the application approve it anyway?

```csharp
bool allowed;
try { allowed = await permissions.CanApproveAsync(currentUser.Id, expense.Id); }
catch (TimeoutException) { return StatusCode(503); }
if (!allowed) return Forbid();
expense.Approve(currentUser.Id);
await db.SaveChangesAsync();
```

**Line by line**

1. Declares a variable for the permission decision.
2. Asks whether this user can approve this expense. In this example, the component throws `TimeoutException` when its time limit expires.
3. Returns HTTP 503 if the service times out. The early return leaves the expense pending.
4. Refuses the operation if the service answered and explicitly denied permission.
5. Marks the expense as approved and records who approved it.
6. Saves the change to the database.

**What I would do**

I’d simulate the timeout, then reopen the expense and check its status. Seeing an error in the browser tells me the request ran into trouble. Reading the saved record tells me whether the expense actually stayed pending. I’d make the same check if a required receipt failed to upload during an approval.

## References

- [OWASP Top 10:2025](https://top10.owasp.org/2025/)
- [OWASP Top 10:2025 introduction and changes since 2021](https://top10.owasp.org/2025/0x00_2025-Introduction/)
- [OWASP Top 10:2021](https://owasp.org/Top10/2021/)
