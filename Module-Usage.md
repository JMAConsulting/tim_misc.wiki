This module was built for the following purposes.

1. Change casing for TiM TORAH in navigation menu.
* Pretty straightforward CSS change in the preprocess_page hook.

2. Changed output of podcast view to append destination parameter.
* This is done in the preprocess_views_view_field hook. It is called for the podcast_view implementation for all displays and is only triggered if the podcast field or the podcast download field has the access-to-free-content link present, adding the destination parameter to be used in the Access Block below in point 4.

3. Login Block
* This block replaces all 4 blocks on the top menu in the User login Section (blocks were top menu front, top menu front logged in, top menu else and top menu else logged in) switching the link to either login or logout depending on the user's session. It also switches the CSS class appropriately and maintains consistency with displaying the Contact Us link (some pages said Contact rather than Contact Us). It also adds the appropriate destination parameter depending on the page the user was on prior to logging in. 

4. Access Block
* This block was intended to be used on the /access-to-free-content page, replacing the current content of the node. The block fetches the destination arg from the URL, and appends it to the login link. For some reason however, loading the page in a modal popup failed to display the block, so I was in the process of using something like [this](http://befused.com/drupal/modal-module) to show the block in a modal dialog instead of the /access-to-free-content page. I will however leave that to your discretion.

