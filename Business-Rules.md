1. Only `Admin` can create new `Psychologist` accounts.
2. `Psychologists` are not deleted; instead, they are deactivated, preserving their relationships with their sessions.
3. `Clients` are created by `Psychologists` and are also not deleted but deactivated.
4. `Psychologists` can create new Sessions.
5. `Admin` has the authority to activate or deactivate `Psychologist` and `Client` accounts.
6. `Psychologists` are responsible for maintaining the therapy progress notes for each `Session`.
7. `Sessions` can be scheduled, rescheduled, or canceled only by the associated `Psychologist`.
8. `Psychologists` can only view `Sessions` and `Clients` associated with their own accounts, not those of other `Psychologists`.
9. `Admins` have full access to create, retrieve, update, and delete all data and roles, but a log must be maintained for auditing purposes.
10. A `Client` can be associated with multiple `Psychologists` but a `Session` can only be associated with one `Psychologist` and one `Client`.
