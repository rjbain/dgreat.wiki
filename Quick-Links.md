## Testing Quick Links

### Creating a Default Quick Link for a Group

**User Story:** As an admin, I want to be able to create a new Quick Link for a group on campus and have it show up on the top of their Quick Link menus, so I can help our users find and use important services more effectively.

1. Log in as an administrator
2. Navigate to /quick-links/allapps and click on the "Add Quick Link" button.
3. Create a new Quick Link node that has the "Top Quick Link" option selected.
4. Go to the Group management page (/admin/group) and click "Edit" by the "Employee" group.
5. Under "Default Quick Links", add a reference to your new Quick Link. Hit save. Note that saving will update ALL applicable users in the group in a batch process that may take a while to run.
6. Log in as a user who belongs to the "Employee" group.
7. Go to /quick-links. You should see the link you just added in the top of their list.

### Creating a Personal Quick Link

**User Story:** As a regular (non-admin) MyUSF user, I want to create links to my most frequently used services, so I can quickly find and access the USF web services that matter to me most.

1. Log in as a regular user.
2. Navigate to /quick-links/allapps and click on the "Add Quick Link" button.
3. Create a new Quick Link node.
4. When you re-visit /quick-links/allapps and /quick-links, you should see your new link at the bottom of the list.
5. Re-try this process creating new links in different categories and experimenting with the filters on "All Quick Links"