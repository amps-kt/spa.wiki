## Moving away form Stages to Permissions

Instead of having stages we switch over to having a bunch of toggle-able permissions. 
Let's see what some of our existing stages look like taking a "permissions" view of things:

## Setup
```yml
access_platform:
    # either a user has one of these roles
    roles:
        - admin
    # or their ID appears in this list
    users:
        - ab123

delete_users:
    roles:
        - admin

create_normal_project:
    roles:
        - admin

create_student_defined_project:
    roles:
        - admin
```