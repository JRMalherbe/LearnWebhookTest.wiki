Add a webhook for the Gollum Event
1. The Gollum event is the name of the event in GitHub that is fired whenever a page in the repo's wiki is created or updated.
2. Select Home to return to the home page for your repository.
3. Select the Settings tab.
4. Select Webhooks in the navigation panel to the left of the page.
5. Select Add webhook on the top-right.
6. Set the payload to the URL for your function app's function from the previous exercise. Remember that it looks similar to this:
7. In the section Which events would you like to trigger this webhook?, select the radio button labeled Let me select individual events.
8. Select the Wiki checkbox. Make sure no other check boxes are selected.
9. At the bottom of the page, ensure Active is checked, and select Add webhook.
10. Verify that your new webhook appears when the Webhooks page appears.
