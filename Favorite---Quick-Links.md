## Features of Both Quick + Favorite Links

Since both types of links are built into the same content type (Favorite Links) and operate off of similar interfaces, they have some shared functionality.

### Flagging/Unflagging Links

**User Story**: As a MyUSF user, I want to be able to flag the Links that are important to me and have them show up in a custom list of "My Favorite Apps" so I can more efficiently access USF web services.

1. Log in as a normal user.
2. Navigate to /favorite-links/allapps OR /quick-links/allapps
3. Click on the "Flag this item" link in the left hand column next to an item.
4. Navigate to /favorite-links OR /quick-links. You should see that item at the bottom of the list.
5. Try clicking "unflag this item" and hitting "Save". The item should no longer show up.

### Weighting Links

**User Story:** As a normal user I want to be able to re-order Links so I can see my most important links first.

1. Log in as a normal user.
2. Navigate to /favorite-links OR /quick-links
3. Drag a link to a new position in the window by clicking and holding the left-hand grabber icon.
4. Click "Save" at the bottom of the menu.
5. After the page loads, refresh the page. The ordering should remain the same.

Good exercise is to re-order multiple links.


### Filtering Links

**User Story:** As a MyUSF user, I want to be able to filter the global list of Favorite Links by categories of interests so I can find links that pertain to me.

1. Log in as a normal user.
2. Navigate to either /favorite-links/allapps OR /quick-links/allapps
3. Try filtering by a category you know has existing links (for example, I tested with Favorite Links and created one in the Alumni category, then filtered by that). You should see those links show up.

## Quick Links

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

## Favorite Links

Favorite links are not customized by the users, so the basic process is...

1) Admin creates a link and as

### Creating a Default Favorite Link for a Group

**User Story:** As an admin, I want to be able to create a new Favorite Link for a group on campus and have it show up on the top of their Favorite Link menus, so I can help our users find and use important services more effectively.

1. Log in as an administrator
2. Navigate to /favorite-links/allapps and click on the "Add Favorite Link" button.
3. Create a new Favorite Link node that has the "Top Favorite Link" option selected.
4. Go to the Group management page (/admin/group) and click "Edit" by the "Employee" group.
5. Under "Default Favorite Links", add a reference to your new Favorite Link. Hit save. Note that saving will update ALL applicable users in the group in a batch process that may take a while to run.
6. Log in as a user who belongs to the "Employee" group.
7. Go to /favorite-links. You should see the link you just added in the top of their list.



