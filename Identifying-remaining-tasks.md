# remaining tasks

Let’s start at the beginning.

An institution decides to implement this platform to host preference based project allocation.

- Someone is assigned the role of `super-admin`
- the `super-admin` creates all of the `allocation groups`
- the `super-admin` can delete an `allocation group` they created by accident
- the `super-admin` assigns `group admins` to the `allocation groups`
- the `super-admin` can remove a `group admin` from an `allocation group`

At this point there are only `super-admins` and `group admins` on the platform.

- the `super-admin` or `group admins` can create `allocation sub groups`
- the `super-admin` or `group admins` can delete an `allocation sub group` they created by accident
- the `super-admin` or `group admins` assign `sub group admins` to the `allocation sub groups`
- the `super-admin` or `group admins` can remove a `sub group admin` from an `allocation sub group`

At this point there are only `super-admins`, `group admins` and `sub group admins` on the platform. I will collectively refer to them as `admins` as beyond this point they all share permissions.

- the `admins` can create `allocation instances`
- the `admins` can delete an `allocation instance` they created by accident
- all `admins` have full power to modify details in an `allocation instance`
- the `admins` can create `allocation instances`

Creating an `allocation instance` involves providing more details than just the name of the `allocation instance`. Some of the details that must be provided are:

- preference capacities
- available flags
- some amount of project tags
- deadlines (displayed not enforced)

Once an `allocation instance` is configured, an `admin` should be able to edit any of the details they entered in the instance creation form. 

The form should not allow an `admin` to enter contradicting information.

Once an `allocation instance` is created, an `admin` can enter its admin panel. There they can control the stage of the instance as well as all other admin related operations.