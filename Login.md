The Login page will:

- Detect if the user has a session cookie
    - If so, attempt to validate it via portcullis
        - If valid, re-direct to the App Page.
- Allow the user to log in
    - Credentials are entered in a form
    - Form data is sent to portcullis
        - Valid response, re-direct to App
        - Otherwise, print an error message
- Allow a user to Register via similar methods to login
