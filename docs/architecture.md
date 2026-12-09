# How the system is built

## Purpose

The responsibility of this platform is to automate employee identity provisioning by validating onboarding requests, applying business rules, provisioning identities, and recording provisioning states. The platform is designed to be scalable, maintainable, and resilient while providing auditing and error handling.

#### The platform is not responsible for:

- Managing HR employee records
- Replacing Microsoft Entra ID
- Managing employee lifecycle outside provisioning

---

## System Context

### This application interacts with:

- HR Information System
- Microsoft Entra ID
- Microsoft Graph
- PostgreSQL

---

## High-Level Architecture
![High-level architecture.png](diagrams/High-level%20architecture.png)




### Scope
The model illustrates the interaction between the identity platform and externals.

### Key Interactions
- HR/Caller interacts with the platform's endpoints.
- PostgreSQL stores the platform's internals.
- Microsoft Entra ID issues the platform's access token and stores the provisioned users.
- Microsoft Graph receives the platform's requests.

---

## Provisioning Lifecycle
![Provisioning Lifecycle.png](diagrams/Provisioning%20Lifecycle.png)

### Scope
This diagram illustrates the lifecycle of the platform's onboarding process. 

### Key Interactions
- HR/Caller requests an action or a response from the controller.
- PostgreSQL stores persistent entities and responses.
- The business logic lives within each service's responsibility.
- The graph service creates the user through Microsoft Graph and communicates to the orchestrator.
- The token service acquires an access token from Microsoft Entra ID using client credentials.
- The graph user request service builds the user payload for Microsoft Graph.
- The controller contains employee endpoints and triggers the orchestrator.
- The orchestrator wires the graph service and services together to complete the platform's lifecycle.

---

### Understanding Employee Creation
![create employee.png](diagrams/create%20employee.png)

### Scope
The controller receives a POST request by the caller - here we understand the process of employee creation.

### Key Interactions
- HR/Caller sends a POST create employee request to the controller.
- The Controller calls EmployeeService, IdempotencyRecord, and the Orchestrator to begin employee creation.
- EmployeeService creates a persistent employee using HR/Caller information into postgreSQL database.
- EmployeeService generates a unique email and user principal name by checking the database.
- IdempotencyRecord checks if the request was already completed using an idempotency key.
- The Orchestrator is triggered to start provisioning only if the database does not contain a completed record with a matching idempotency key.
- The idempotency record is marked as completed after the orchestrator returns.
- The Controller sends back an employee response to HR/Caller containing contents on date of creation.

---

### Provisioning Orchestration
![orchestration.png](diagrams/orchestration.png)

### Scope
Here illustrates how the orchestrator coordinates with other services.

### Key Interactions
- The Orchestrator sends a create provisioning request to the service. 
- ProvisioningRequestService creates a persistent request and sets its status as RECEIVED.
- AuditEventService records a persistent event for each new request or state transition - this includes blocked requests, illegal transitions, and concurrent updates.
- ProvisioningPlanResolver returns groups & licenses associated with the employee's department - these are not yet assigned.
- The Graph Service sends a POST /users request to Microsoft Graph and returns the created user.
- EmployeeService stores the Entra object ID on the employee - the provisioning request stores it as well.
- The Orchestrator requests a final state transition of COMPLETED or FAILED to complete the provisioning lifecycle.

---

