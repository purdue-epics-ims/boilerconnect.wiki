Django Guardian Permissions
===========================

Rationale
---------
Our website needs to be able to check whether users are permitted to view a certain resource, or do some action.  By default, Django comes built with a permission system in the `auth` app, but it is very basic and doesn't have the functionality we need.  Specifically, you can only manage a user's access to specific views or entire models.  We need to be able to control the user's access to instances of models (per-object), like specific organizations or jobs.

Model Changes
----------
Adding the permissions system required a slight modification to our existing models.  Instead of `Users` being part of `Organizations`, `Users` are now part of a `Group` which has a one-to-one relationship to an `Organization`.  The reason for this is that `Group` is actually a model from `auth.models`, so this model is where the permissions are handled and applied by the django-guardian app.
`some_org.members` moved to `some_org.group.user_set`

Access the users in an organization using
    some_organization.group.user_set.all()
Access a user's list of groups
    some_user.groups.all()
Get the organization from a group
    some_group.organization_set

Example Usages
--------------
Check permissions

    from guardian.shortcuts import *
    from dbtest.models import * 
    some_user.has_perm('view_organization',some_organization)
    False

Assign permissions to group of users

    assign('view_category',some_group,some_category)

For more permissions examples, ![see documentation](http://django-guardian.readthedocs.org/en/v1.2/userguide/index.html)

Available Permissions
---------------------
##Built In
- 'edit_*model_instance*'
- 'add_*model_instance*'
- 'delete_*model_instance*'

##Custom
- 'view_*model_instance*'
- 'is_admin' (for Users)
