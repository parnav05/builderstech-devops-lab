
---

## 📄 aws/iam/interview.md

```markdown
# Interview Questions

## What is IAM?

IAM is an AWS service used to manage authentication and authorization.

---

## Difference between User and Role?

User:
Permanent identity.

Role:
Temporary identity assumed by users or AWS services.

---

## What is Least Privilege?

Grant only the minimum permissions required.

---

## Explicit Deny vs Implicit Deny

Explicit Deny always overrides Allow.


# AWS IAM Interview Questions & Answers

---

# Q1. What is IAM?

## Answer

IAM (Identity and Access Management) is an AWS service used to securely manage authentication and authorization. It helps control who can access AWS resources and what actions they can perform using Users, Groups, Roles, and Policies.

---

# Q2. Why do we use IAM?

## Answer

IAM is used to:
- Secure AWS Resources
- Control user permissions
- Implement Least Privilege Principle
- Provide temporary access using IAM Roles
- Centralize access management

---

# Q3. What are the core components of IAM?

## Answer

- IAM User
- IAM Group
- IAM Role
- IAM Policy

---

# Q4. What is Authentication?

## Answer

Authentication is the process of verifying the identity of a user.

Examples:
- Username & Password
- Access Keys
- MFA

---

# Q5. What is Authorization?

## Answer

Authorization determines what actions an authenticated user is allowed to perform on AWS resources.

Example:

Authentication → Login Successful

Authorization → Can the user Start EC2?

---

# Q6. Difference between Authentication and Authorization?

## Answer

Authentication verifies identity.

Authorization verifies permissions.

---

# Q7. Why should Root User not be used daily?

## Answer

The Root User has unrestricted access to the AWS account.

It should only be used for:
- Initial Account Setup
- Billing
- MFA Configuration
- Emergency Recovery

Daily operations should always be performed using IAM Users or IAM Roles.

---

# Q8. Difference between IAM User and IAM Role?

## Answer

IAM User

- Permanent Identity
- Long-term Credentials
- Used by Humans

IAM Role

- Temporary Identity
- Temporary Credentials
- Assumed by Users or AWS Services

---

# Q9. Why attach policies to Groups instead of Users?

## Answer

Attaching policies to Groups simplifies permission management.

Instead of assigning permissions to each individual user, users inherit permissions from their group.

This makes administration easier and follows AWS best practices.

---

# Q10. What is Least Privilege Principle?

## Answer

Grant only the minimum permissions required to perform a specific task.

Example:

A Backend Developer should not receive AdministratorAccess if they only need EC2 permissions.

---

# Q11. What is an IAM Policy?

## Answer

An IAM Policy is a JSON document that defines permissions by specifying:

- Effect
- Action
- Resource
- Condition (Optional)

---

# Q12. Difference between Managed Policy and Custom Policy?

## Answer

Managed Policy

- Created by AWS
- Ready to use
- Easy to manage

Custom Policy

- Created by Organization
- Fine-grained permissions
- Used to implement Least Privilege

---

# Q13. What are the components of an IAM Policy?

## Answer

- Version
- Statement
- Effect
- Action
- Resource
- Condition (Optional)

---

# Q14. What is Effect?

## Answer

Effect defines whether the permission is:

- Allow
- Deny

---

# Q15. What is Action?

## Answer

Action specifies what operation can be performed.

Examples:

- ec2:StartInstances
- ec2:StopInstances
- s3:GetObject

---

# Q16. What is Resource?

## Answer

Resource specifies on which AWS resource the action is allowed or denied.

Usually, an ARN is used.

Example:

arn:aws:s3:::builderstech-logs

Using "*" means all matching resources.

---

# Q17. What is Explicit Deny?

## Answer

Explicit Deny always overrides Allow permissions.

If an action is explicitly denied, AWS rejects the request even if another policy allows it.

---

# Q18. What is Implicit Deny?

## Answer

If no policy explicitly allows an action, AWS denies it by default.

This is called Implicit Deny.

---

# Q19. How does IAM Policy Evaluation work?

## Answer

AWS evaluates permissions in the following order:

1. Authentication
2. Explicit Deny
3. Allow
4. Implicit Deny

---

# Q20. What is IAM Condition?

## Answer

IAM Conditions are additional checks that AWS evaluates before granting or denying access.

Conditions can restrict access based on:

- Source IP
- Time
- Region
- MFA
- Tags

---

# Q21. Give an example of IAM Condition.

## Answer

Example:

Only allow EC2 Stop if MFA is enabled.

If MFA is not present,

Access Denied.

---

# Q22. A user has AdministratorAccess but still gets AccessDenied. What will you check?

## Answer

I will verify:

- IAM User
- Group Membership
- Attached Policies
- Policy JSON
- Explicit Deny
- Permission Boundary
- Service Control Policy (SCP)
- CloudTrail Logs

---

# Q23. What is CloudTrail used for during IAM troubleshooting?

## Answer

CloudTrail records AWS API calls.

It helps identify:

- Who made the request
- Which action was performed
- Why access was denied
- Exact error message

---

# Q24. What is an Access Key?

## Answer

Access Keys are long-term credentials used by AWS CLI, SDKs, Terraform, Jenkins, GitHub Actions, and applications for programmatic access.

They are not used for AWS Console login.

---

# Q25. Explain your process for onboarding a new employee.

## Answer

1. Create IAM User
2. Create or identify the appropriate Group
3. Attach required Policies to the Group
4. Add the User to the Group
5. Share temporary credentials
6. User changes password during first login
7. Verify access
8. Enable MFA
