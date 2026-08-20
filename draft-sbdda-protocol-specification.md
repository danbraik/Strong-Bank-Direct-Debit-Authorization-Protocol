# SBDDA — Strong Bank Direct Debit Authorization Protocol

Author: Daniel BRAIKEH  
Version: 0.1.0  
Status: Draft  
Date: 2026-08-20

## Protocol Background

The purpose of SBDDA is to create an interbank protocol that prevents the fraudulent use of an IBAN, particularly in cases of identity theft.

Some lenders accept an application based only on a declared identity, such as a first name and surname, and an IBAN. However, an IBAN is an account identifier. It does not prove that the applicant owns the account or has the account holder's permission to use it.

SBDDA is intended to be the equivalent of **3-D Secure for bank direct debits**.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** indicate the strength of each requirement.

## Objectives

SBDDA enables the bank that services the account to confirm:

1. that the authenticated person is an account holder, joint account holder, or authorized representative;
2. that the person was strongly authenticated by their bank;
3. that the person consents to a specific direct debit operation;
4. that the consent applies to a specific creditor, subscriber, and set of terms; and
5. that the account's signing rules have been satisfied.

The protocol may be used for:

- a credit or loan application;
- a one-off SEPA direct debit mandate;
- a recurring direct debit;
- a subscription;
- an insurance contract;
- the amendment or revocation of a mandate; or
- any other financial commitment involving a bank account.

## General Principle

When a creditor or lender needs authorization to debit an account:

1. The creditor creates an authorization request.
2. The request is sent to the bank that services the account.
3. The bank identifies the account holders or representatives whose consent is required.
4. Each required person receives a notification in their banking application or completes the procedure at a branch.
5. The bank displays all relevant information about the operation.
6. Each required person strongly authenticates and approves or rejects the request.
7. When the required quorum is reached, the bank creates a digitally signed attestation.
8. The creditor verifies the attestation before activating the direct debit or disbursing the loan.

```mermaid
sequenceDiagram
    actor S as Subscriber
    participant C as Creditor
    participant N as SBDDA Network
    participant B as Account-Servicing Bank
    actor H as Account Holder(s)

    S->>C: Application or contract
    C->>N: Authorization request
    N->>B: Forward request
    B->>B: Identify required account holders
    B-->>H: Display terms and request consent
    H->>B: Strong authentication and decision
    B->>B: Verify signing rules
    B->>N: Signed attestation or rejection
    N->>C: Authorization result
    C->>C: Verify attestation
```

The creditor MUST NOT receive the customer's bank authentication credentials. It receives only a verifiable cryptographic proof of authorization.

## Actors

The model is comparable to the three domains of 3-D Secure:

- **Creditor or lender**: requests authorization.
- **SBDDA interbank network**: routes and secures the exchanges.
- **Account-servicing bank**: authenticates the account holders and creates the attestation.
- **Subscriber**: enters into the contract with the creditor.
- **Account holder or joint account holder**: has the authority to approve use of the account.

## Information Presented to the Account Holder

Before giving consent, each person MUST see:

- the creditor's legal identity;
- the verified identity of the subscriber;
- the subscriber's role, such as borrower, co-borrower, subscriber, or representative;
- the nature of the operation;
- the exact or maximum amount;
- the frequency;
- the duration or end date;
- a partially masked IBAN;
- the mandate or credit application reference; and
- the revocation terms.

Example:

> Daniel Dupont is applying to Institution X for a EUR 5,000 loan.  
> Monthly instalments of EUR 150 will be debited from your joint account ending in 1234.  
> Do you authorize this commitment?

The subscriber's displayed identity MUST come from the creditor's verified identity process, not from a simple self-declared field. It MUST be cryptographically linked to the authorization request and checked by the bank before being displayed.

## Strong Authentication

Authentication MUST be performed by the account-servicing bank. It may use:

- a banking application;
- secure online banking;
- biometrics;
- possession of a registered device;
- a secret code;
- validation at a branch; or
- a secure account-recovery procedure.

Each sensitive operation MUST create a new challenge that is:

- linked to a specific creditor;
- linked to a specific operation;
- limited in time; and
- non-reusable.

An initial authentication or identity check at a branch MUST NOT be treated as permanent authorization for future operations.

## Individual and Joint Accounts

The protocol MUST respect the account's signing policy:

| Policy | Required consent |
| --- | --- |
| `SINGLE_HOLDER` | The sole account holder |
| `ANY_HOLDER` | Any one joint account holder |
| `ALL_HOLDERS` | All joint account holders |
| `M_OF_N` | At least M account holders out of N |
| `AUTHORIZED_REPRESENTATIVE` | A representative with the required authority |
| `CUSTOM_POLICY` | A rule applied by the bank |

The bank remains solely responsible for applying this policy.

For an “A and B” account, each joint account holder receives a separate challenge. The final attestation MUST NOT be issued until both have consented.

For an “A or B” account, one consent is sufficient. The other joint account holders SHOULD receive a security notification containing:

- the subscriber's identity;
- the identity or role of the person who authorized the operation;
- the direct debit terms; and
- a way to report fraud or suspend the mandate.

The creditor MAY receive the overall status of the request, but MUST NOT receive the identities of joint account holders who have not responded.

## Suspension and Revocation

The banking application SHOULD allow an authorized user to:

- view active authorizations;
- identify the creditors;
- view limits and payment schedules;
- suspend an authorization;
- revoke a mandate;
- report fraud; and
- view evidence of consent.

The revocation policy MAY differ from the creation policy. For example, two joint account holders may be required to create a mandate, while either one may be allowed to suspend it immediately if fraud is suspected.

Revoking a direct debit authorization does not necessarily cancel the underlying contract or debt. This distinction MUST be clearly explained to the user.

## Relationship with Existing Mechanisms

**Verification of Payee** mainly checks whether the name of a beneficiary matches an IBAN before a bank transfer. It does not prove that an account holder authorized a loan application or direct debit.

**ISO 20022** provides a method for standardizing financial messages. It is not, by itself, an authentication or consent protocol.

SBDDA adds:

- strong authentication by the account-servicing bank;
- explicit consent;
- the subscriber's verified identity;
- support for joint accounts;
- a signed proof linked to the direct debit operation; and
- management of the authorization lifecycle.
