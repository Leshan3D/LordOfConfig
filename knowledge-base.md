# Knowledge Base: Microsoft Entra ID & M365

## Microsoft Entra ID
- **Users & Groups**: Core identity objects. Users represent accounts, groups simplify access assignment.
- **Roles**: Define permissions (e.g., Global Admin, Security Reader).
- **Conditional Access**: Policies that enforce MFA, block risky sign-ins, or restrict access by location/device.

## Microsoft 365 Audit Log Operations
- **Send** → Logged when a user sends an email.
- **SendAs / SendOnBehalf** → Logged when sending as another user.
- **MailItemsAccessed** → Logged when a user opens or previews an email (Advanced Audit).
- **MessageAccessed / MessageBind** → Other access events for reading mail.
- **SoftDelete / HardDelete / MoveToDeletedItems** → Logged when items are deleted or moved.
- **New-InboxRule / Set-InboxRule** → Logged when mailbox rules are created or modified.
- **MailboxLogin** → Logged when a user signs into their mailbox.

## Splunk Notes
- `_raw` contains the full JSON event.
- Parsed fields (`Item.Subject`, `ParentFolderPath`) may be empty.
- Use `rex` to extract hidden values.

