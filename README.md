# API-10
API 10: Post to verify login with invalid details 
I tested the verifyLogin endpoint using the POST method in Postman with unregistered email and password values to check how the API handles invalid login credentials.

Endpoint: https://automationexercise.com/api/verifyLogin
Method: POST
Parameters: email, password (invalid values)
Expected Result: Response code 404 with the message "User not found!"

As shown in my Postman screenshot, the server returned the expected 404 response code and error message in the JSON body, confirming that the endpoint properly rejects invalid user details.
