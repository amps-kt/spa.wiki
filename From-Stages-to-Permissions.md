## Moving away form Stages to Permissions

Instead of having stages we switch over to having a bunch of toggle-able permissions. 
Let's see what some of our existing stages look like taking a "permissions" view of things:

### Setup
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
# and so on
```

Stage 1 - Setup is not the most interesting. Let's take a look at Stage 2 next:

### Project Submission
```yml
access_platform:
    # either a user has one of these roles
    roles:
        - admin
        - supervisor

delete_users:
    roles:
        - admin

create_normal_project:
    roles:
        - admin
        - supervisor

create_student_defined_project:
    roles:
        - admin
        - supervisor
# and so on
```

For every kind of permission you can specify the roles, and also any additionally included users by ID (maybe we could do the whole AND / OR thing here, but I don't think you're the biggest fan of that).

### Preference Submission
```yml
access_platform:
    # either a user has one of these roles
    roles:
        - admin
        - supervisor
        - student

delete_users:
    roles:
        - admin

create_normal_project:
    roles:
        - admin
        - supervisor

create_student_defined_project:
    roles:
        - admin
# and so on
```

We would then have to do an `ac` check for each action a user takes and compare it against this config (which will be user definable). We could also have the accessibility of pages defined like this:

### Allocation Publication
```yml
my_proposed_projects: true
my_supervisions: true
new_project: false
all_available_projects: false
my_marking: false
my_reading_preferences: false
```

Well, it might be cool but it's a bit trickier with pages because there's almost like a dependency between certain pages. Like could you have supervisions without first having proposed projects via the "new project" page? Probably not, there's probably a bit more to think about here. 

I guess on the one hand, provided we don't have any pages that blow up if some data is missing (which seems like a reasonable requirement) we could just let admins shoot themselves in the foot and have non-sensical configurations of pages (full customisability). On the other hand maybe it's better to have a more opinionated system that says "we think _this_ is the right way to manage projects"





## Stages are just collections of permissions

We could allow admins to define custom configurations of permissions and name them (and order them) and then when they are switching between stages, really they are just switching between these configurations.

