# Gherkin

## Examples

```bash
  Example: Successful login with valid credentials
    Given the user open the application
    Then the user is redirected to the lib login page
    And the user enter the username as "username"
    And the user enter the password as "password"
    And the user clicks on the "Login" button
    Then the user is redirected back to the application
    And the user should see "Bienvenue sur l'espace intranet Elsie Santé"
```