# Roles and Access Levels in NuVision

NuVision governs access through a two-tier permission structure: Global Roles (Administrator and User) combined with Module Memberships and granular Resource Access Levels. This ensures all users receive the exact level of visibility and control required for their responsibilities while maintaining strict security over enterprise data.

## Global Roles

Every account in NuVision is assigned one of two primary roles:

### Administrator (Admin)

Holds unrestricted access across the entire NuVision application, including system administration. Administrators also retain the authority to grant, modify, or restrict user permissions (such as Add, Edit, Delete, and Subscription management) across the platform.

### User

For users, permissions within each module are defined by one of three membership levels: Guest, Member, or Leader.

#### Guest

The Guest membership tier provides the lowest level of visibility within a module. It is designed to allow users to discover what assets exist in the portfolio without exposing sensitive technical, financial, or operational details.

- **Permitted Actions:** Guests can browse the high-level directory or catalog of resources within their assigned module.
- **Restricted Actions:** Guests cannot open individual resource records or perform any modification actions.

#### Member

Members receive either default read-only view access to all resources within the module, or no default detail access until granted.

#### Leader

Leaders have full module-level control. Leaders can view all resources within their assigned module and perform Add, Edit, Delete, and Subscription Management actions—mirroring Administrator capabilities within that specific module's scope.

## Explicit Access Grant for Members

If explicit access to read-only is granted for a module, all Members are exclusively granted the privilege to only view all resource records and their complete associated details across that module. If Members require elevated privileges (such as editing, deleting, or managing subscriptions), they must submit a separate access request.

If explicit access to read-only is not granted for respective models, Members do not receive automatic access and must individually request access to specific resources as needed.

## Granular Subscription Level for Member

When a Member requests access to a specific resource (or elevated privileges beyond default view access), permissions are granted using one of four standardized access levels:

- **VIEW (Read Only):** Allows the user to view resource details without making any modifications.
- **CONTRIBUTOR (Add/Edit):** Allows the user to view, create, and update resource records, but not delete them or manage subscriptions.
- **CONTENT MANAGER (Add/Edit/Delete):** Grants full content lifecycle control—view, create, edit, and delete—excluding subscription management.
- **MANAGER (Add/Edit/Delete/Subscriptions):** Provides complete resource-level control, including creating, editing, deleting, and managing subscriptions.

**Note:** Upon submission of an access request by a Member, authorized approvers—specifically an Administrator, Module Leader, Resource Owner, or a Member holding Manager privileges—retain the authority to either accept the request and provision the corresponding subscription, or reject it by deleting the request from the queue.
