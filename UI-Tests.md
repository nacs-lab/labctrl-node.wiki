There are a few aspects of the UI that I'm not sure how to test automatically.
Because of this, some tests needs to be done manually by checking the UI in a browser.

## Test setup

> TODO: more setup will be needed for user account testing and backend testing.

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
