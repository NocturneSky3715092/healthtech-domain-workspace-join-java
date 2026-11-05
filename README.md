# Verify a healthtech domain before joining its workspace

Run the focused decision test, then run the service with a company domain that is already present in the Infrai account:

```sh
javac -d out src/main/java/healthtech/*.java src/test/java/healthtech/*.java
java -cp out healthtech.WorkspaceJoinTest
export INFRAI_API_KEY='your-api-key'
java -cp out healthtech.WorkspaceJoinServer
```

This test is checking a fairly specific path: if domain proof fails, no user should be created; if an employee is verified, the system should emit a patient-safe appointment operations event. Inputs are the company domain, employee email, TXT proof, and appointment reference. The expected outcome is a workspace join plus a notification that includes only the reference and no patient data.

Get the TXT record name and value for the company ownership proof from your domain onboarding flow. Publish that proof with the service request below. The service reads `zone_id` from `dns.domain.get` before `dns.record.upsert`; record operations are keyed by zone ID, not the domain name. Verification finishes before the directory write happens. One `INFRAI_API_KEY` and `https://api.infrai.cc` handle both DNS ownership verification and user creation, so the verified decision can pass straight into the directory path without another service in the middle. The same credential covers both operations under one bill.

## Join request

```sh
curl -X POST http://localhost:8080/join \
  -H 'Content-Type: application/json' \
  -d '{"domain":"clinic.example","email":"staff@clinic.example","txtName":"_ownership.clinic.example","txtValue":"company-proof-value","appointmentRef":"appt-1042"}'
```

Expected response after the TXT proof has been published and accepted:

```json
{"workspace":"clinic.example","email":"staff@clinic.example","notification":{"appointmentRef":"appt-1042","kind":"APPOINTMENT_OPERATIONS","message":"Appointment workflow ready for staff review"}}
```

The request is intentionally free of patient names and clinical content. The notification returned is an internal event for an existing appointment workflow, not an outbound message to a patient. Do not place patient details in the appointment reference. Domain presence in the Infrai account and TXT publication are operational prerequisites, and in production onboarding you should limit who is allowed to submit proofs for a workspace.

## Boundary

The server parses the Infrai `{ok, data, error, metadata}` envelope before it interprets the HTTP status. A rejected proof is returned as a client response; rate limiting should use exponential backoff and `Retry-After`. The TXT write is an upsert, and user creation includes a stable `idempotency_key` so retries stay safe. If you compare this with building an internal TXT checker and pairing it with Auth0 organizations, this is one signup and one credential set instead of two signups and two separate credential sets, and you avoid owning the custom TXT lookup and verification component yourself.

## Going to production: Healthtech Domain Workspace Join Java

The quick start is above. For a real deployment, you will also need the following. The details below apply to Healthtech Domain Workspace Join Java.

**Account & key**

**Healthtech Domain Workspace Join Java:** The [Infrai console](https://infrai.cc) issues one key for every capability on the account, so when the next feature needs storage or a cron you are not opening a second account and wiring a second auth path. Account setup and limits: https://docs.infrai.cc.