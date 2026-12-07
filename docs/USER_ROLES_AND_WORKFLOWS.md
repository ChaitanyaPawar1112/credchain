# CredChain – User Roles and Workflows

## 1. Introduction

CredChain is a blockchain-based academic credential management and verification project. It aims to provide a reliable process for managing academic credentials and checking their authenticity.

This document describes the user roles and major workflows of the system. The descriptions should be aligned with the functionality actually implemented in the project.

## 2. User Roles

### 2.1 Super Admin

The Super Admin is responsible for platform-level administration.

Responsibilities:
- Review institution registration requests.
- Approve or reject institution applications, if supported.
- Manage platform-level access and administration.
- Monitor institution activities, where supported.

### 2.2 Institution

An institution uses the platform to manage its academic credential activities.

Responsibilities:
- Register or access its institution account.
- Manage relevant student information.
- Issue academic credentials through authorized functionality.
- Maintain credential records.
- Revoke credentials when the system supports revocation.

### 2.3 Student

Students are the recipients of academic credentials.

Responsibilities:
- Access their account.
- View available credentials.
- Share credential details or verification links, where supported.
- Present credentials to authorized verifiers.

### 2.4 Verifier

A verifier checks the authenticity of an academic credential.

Responsibilities:
- Open the credential verification interface.
- Submit a credential ID, QR code, or other supported verification input.
- View the verification result.

## 3. Institution Registration Workflow

1. An institution accesses the registration interface.
2. It submits the required registration information.
3. The application is stored for review, if the approval workflow is implemented.
4. The Super Admin reviews the application.
5. The application is approved or rejected, according to the platform's implemented rules.
6. The institution receives access according to its approval status.

## 4. Credential Issuance Workflow

1. An authorized institution user accesses the credential issuance functionality.
2. The required student and academic information is entered.
3. The credential document is uploaded, if document upload is supported.
4. The system processes the credential according to its implemented validation and storage logic.
5. The credential is registered or recorded.
6. The student can access the credential if the relevant functionality is available.

## 5. Credential Verification Workflow

1. A verifier opens the verification interface.
2. The verifier provides the credential ID, QR code, or other supported input.
3. The system retrieves the relevant credential record.
4. The system performs the verification checks implemented in the application.
5. The result is displayed to the verifier.

## 6. Credential Revocation Workflow

1. An authorized user accesses the revocation functionality.
2. The user selects the credential to be revoked.
3. The system checks the user's authorization.
4. The revocation is recorded if the operation succeeds.
5. Future verification attempts should reflect the updated credential status.

## 7. Security and Access Control

The application should restrict operations according to user roles and permissions. Authentication, authorization, credential integrity checks, and secure handling of data should be documented according to the actual implementation.

## 8. Conclusion

CredChain organizes academic credential management around institution, student, administrator, and verifier activities. This document provides an overview of the intended workflows and should be updated as the implementation evolves.