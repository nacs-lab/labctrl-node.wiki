There are a few aspects of the UI that I'm not sure how to test automatically.
Because of this, some tests needs to be done manually by checking the UI in a browser.

## Test setup

> TODO: more setup will be needed for backend testing.

* Create test accounts

    The `tests/recreate_testuser.js` scripts can create the initial accounts
    that are useful for testing. The `make recreate-testuser` target can run this script
    using the correct setting so that the result can be directly loaded by the test server.

    The script creates two account, both with the password `abcdef123456`
    and both will be approved and verified.
    One account will use the dummy email address `admin@nigrp.org`
    and will be an administrator account.
    The second is a normal account using the email address `admin@nigrp.org`.
    The database entry for the two users will be printed by the script.

* Start the server

    Run `make test-server` which should start the test server.
    The front page is accessible at http://localhost:8000 .

## Tests

* Sidebar test

    1. The left sidebar should be shown by default without overlap with the main content
       on a wide screen. On a narrow screen it should be hiden by default and when expanded
       it should be over the main content with a overlay about the normal content.
       Clicking the overlay should hide the sidebar.

    2. Navigate to a page, e.g. register or forgot password (when not logged in).
       When the left sidebar is shown in the narrow screen mode with the overlay,
       clicking the icon at the top of the sidebar should bring back the front page.
       The overlay about the main content should still exist
       and clicking it should hide the sidebar.

* Login/register/reset password pages

    1. Without logging in, the front page should show the login screen.
       `Remember me` should be selected by default.

    2. Clicking the lost password link should switch to the password reset page.
       Control-click, middle click or other ways to open the link in a new tab/page
       should also work.
       For a simple click, if the email field is not empty,
       it's content should be forwarded to the password reset page.
       `Cancel` on the password reset page should go back to the login page
       (path should be changed to `/login`)
       and the email address that was on the password reset page
       should be forwarded back to the login page.

    3. Clicking the register link should switch to the password reset page.
       Control-click, middle click or other ways to open the link in a new tab/page
       should also work.
       For a simple click, if the email or the password field is not empty,
       their contents should be forwarded to the password reset page
       in the email and the choose password fields, the repeat password field should be empty.
       `Cancel` on the register page should go back to the login page
       (path should be changed to `/login`)
       and the email address and choose password fields
       should be forwarded back to the login page,
       the content of the reset password field should be discarded.
