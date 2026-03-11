# EXPLANATION

The bug was in `Client.request()` when `oauth2_token` was a dictionary instead of an `OAuth2Token` instance.

It happened because the code only refreshed tokens when they were missing or when they were expired `OAuth2Token` objects. A dict token was treated as present, so refresh was skipped. The code also only added the Authorization header for `OAuth2Token` instances, so requests using a dict token were sent without auth.

The fix treats dict tokens as invalid request tokens and refreshes them before preparing the request. After refresh, the token becomes an `OAuth2Token`, so the Authorization header is added correctly. This is the smallest change that matches the existing test expectation and keeps the code reviewable.

One realistic edge case not covered is when a dict token contains valid token data that could be converted into an `OAuth2Token` instead of being refreshed.