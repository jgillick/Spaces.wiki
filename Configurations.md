Customize Spaces with the following configurations in the `settings.py` file.

**Defaults:**
```
SPACES_SITE_NAME = 'Spaces'
SPACES_AUTH_GUEST_CAN_VIEW = True
SPACES_AUTH_ANY_USER_CAN_EDIT = True
```

## SPACES_SITE_NAME

This is the name of your site that will be displayed in the header.

**default:** `Spaces`

## SPACES_AUTH_GUEST_CAN_VIEW

Can unauthenticated users view the site and documents.

If set to `False`, users will need to have the `view_document` permissions to browse the site. You can also add users to the `Spaces Viewer`, which effectively does the same thing.

**default:** `True`

## SPACES_AUTH_ANY_USER_CAN_EDIT

Any authenticated user can create, edit and delete documents.

If set to `False`, users need to have the correct permissions to do anything. You can then add users to the `Spaces Editor` group, which gives them create/edit/delete permissions, or set the permissions manually.

**default:** `True`
