# ServiceNow Automated Ticket Routing System

A workflow automation solution built on ServiceNow that automatically routes operations-related tickets to the correct support group (Certificates or Platform) based on the issue type. This ensures faster resolution, reduces manual steps, and improves support efficiency.

---

## 📋 Table of Contents

1. [Overview](#overview)  
2. [Features](#features)  
3. [Architecture & Workflow](#architecture--workflow)  
4. [Setup & Configuration](#setup--configuration)  
5. [Steps Implemented](#steps-implemented)  
6. [Usage / Demo Videos](#usage--demo-videos)  
7. [Contributing](#contributing)  
8. [License](#license)  

---

## Overview

This project demonstrates how to leverage ServiceNow’s platform (Flows, ACLs, Roles, Groups, ACLs) to automate ticket routing so that operations tickets with specific issue types get assigned to the appropriate support team without human intervention. The flows trigger on record creation/updates and route to either **Certificates** or **Platform** support groups.

---

## Features

- **Automatic routing** of tickets based on issue field  
- Role-based security via ACLs and table permissions  
- Separate flows for certificate-related and platform-related issues  
- Auditable, maintainable configuration on ServiceNow  
- Modular approach for extending to new issue types or groups  

---

## Architecture & Workflow

1. Users, Groups, Roles, and ACLs are created and configured.  
2. Roles are assigned to groups and tables (read/write) to ensure security access.  
3. Access Control Lists (ACLs) are created to guard table/field-level operations.  
4. Two ServiceNow Flows:
   - **Regarding Certificate** flow triggers when a ticket’s `issue = “Regarding Certificates”` and assigns group = **Certificates**.
   - **Regarding Platform** flow triggers when a ticket’s issue matches one of several platform issue values (e.g. “Unable to login to platform”, “404 Error”, “Regarding User expired”) and assigns group = **Platform**.  
5. Tickets are automatically assigned based on these flows, requiring no manual routing.

---

## Setup & Configuration

Below is a summary of the steps performed (from user & role creation through flows). You may need to adapt some table / field names depending on your ServiceNow instance.

1. **Create Users**  
   - Create users (e.g. Katherine Pierce, Manne Niranjan)

2. **Create Groups**  
   - Certificates  
   - Platform

3. **Create Roles**  
   - Certification_role  
   - Platform_role

4. **Assign Roles & Users to Groups**  
   - Assign Katherine Pierce → Certificates group + Certification_role  
   - Assign Manne Niranjan → Platform group + Platform_role

5. **Assign Role to Table (Operations Related Table)**  
   - On `u_operations_related` table, for read & write operations: require roles `Platform_role` and `Certificate_role`

6. **Create ACLs**  
   - Create ACLs for required fields / tables and restrict via admin role

7. **Create Flows**  
   - Flow “Regarding Certificate” (trigger when `issue = "Regarding Certificates"`) → set `assigned_to_group = Certificates`  
   - Flow “Regarding Platform” (trigger on multiple issue values) → set `assigned_to_group = Platform`

8. **Activate & Test**

---

## Steps Implemented

Below is the high-level summary of all steps from Step 1 to Conclusion (already documented in the project):

- Step 1: Create Users  
- Step 2: Create Groups  
- Step 3: Create Roles  
- Step 4: Assign Roles & Users to Groups  
- Step 5: Assign Role to Table (Read / Write)  
- Step 6: Create ACLs  
- Step 7: Create Flows for Auto Assignment  
- **Conclusion**: The automated ticket routing system improves efficiency, reduces manual overhead, and ensures timely issue resolution.

---

## Usage / Demo Videos

Here are demo and walkthrough videos demonstrating various parts of this solution:

- https://www.loom.com/share/55e0650c36734f95b74de9ef750ba42b?sid=b03dfbb8-b22e-42ab-abe2-e097c4bc4911  
- https://www.loom.com/share/1471a693c62c47a69ac003e221310df9?sid=94cd443b-4d08-4d8b-b381-1002534d8e05  
- https://www.loom.com/share/79a039e681b149d698efda39d328bb69?sid=d2845b6e-cab2-4fc7-82d1-13f3c4e0f851  
- https://www.loom.com/share/e4aea8725fdd44dcba0c87e17dfd874d?sid=031a8bc7-806c-43ba-a738-de60ef9ecd9d  
- https://www.loom.com/share/391f2d4274324a098d556afe7949feba?sid=409cf278-f6ff-40d6-be9a-7e0dd4e9af3e  
- https://www.loom.com/share/287547553391464a98b93f1ccded4681?sid=34a620de-e631-4c56-aa13-53331e8fbea0  
- https://www.loom.com/share/49a0cbd274c7439395d1a10081a52ebf?sid=b785e591-2a85-4b0b-8dd9-d12449fc0675

---

## Contributing

If you’d like to contribute:

1. Fork this repo  
2. Create a feature branch (`git checkout -b feature/xyz`)  
3. Make your changes / additions  
4. Submit a Pull Request  
5. For major changes, open an issue first to discuss  

---

## License

*(Choose a license, e.g. MIT, Apache, etc.)*

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

