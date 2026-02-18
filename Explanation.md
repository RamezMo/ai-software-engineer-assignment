# Bug Explanation

### 1. What was the bug?
There were actually two linked issues in `http_client.py`:
A) The logic failed to refresh the token if `oauth2_token` was assigned a `dict` (causing `test_api_request_refreshes_when_token_is_dict` to fail).
B) The `request` method mutated the `headers` argument directly. If a caller passed their own headers dictionary, the method permanently injected the `"Authorization"` key into it.

### 2. Why did it happen?
A) The condition `not self.oauth2_token` evaluates to `False` for populated dictionaries. Since it also wasn't an instance of `OAuth2Token`, it completely bypassed the refresh logic.
B) In Python, dictionaries are passed by reference. Assigning `headers["Authorization"] = ...` directly altered the caller's mutable object (Side Effect).

### 3. Why does your fix actually solve it?
A) I simplified the condition to `if not isinstance(self.oauth2_token, OAuth2Token) or self.oauth2_token.expired:`. This gracefully handles `None`, `dict`, or any other invalid type by forcing a refresh.
B) I added `headers = headers.copy()` which creates a shallow copy of the passed dictionary, isolating the caller's original data from the internal header injection.

### 4. What's one realistic case / edge case your tests still don't cover?
The tests do not cover the edge case where `self.oauth2_token` is a dictionary that actually contains a *valid and unexpired* token. Currently, the code just wipes it and triggers a refresh instead of parsing it into an `OAuth2Token` object.