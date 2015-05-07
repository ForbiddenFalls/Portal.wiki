The Portal API is the main service point that the application should use in order to interact with the shared resource. Most of the common case when to use the API will be written in the document below. Skipping any of the steps might result into an unexpected behavior.

1. **Logging in the user**    
1.1. *8Contact the login service**    
1.1.1.* *Use case 1:** User exists in the Portal and in the Application     
1.1.1.1. All user data except password is returned. Data is saved in session and db for later use    
1.1.2. **Use case 2:** User exists in the Portal, but not in the Application    
1.1.2.1. All user data except password is returned. The Application saves the user initial in the local DB. If there's a page for successful registration, it's shown to the user. All data is saved/redistributed in DB/Sessions.    
1.1.3. **Use case 3:** User does not exist in the Portal   
1.1.3.1. Detailed error is returned. A prompt for registration is shown. 

2. **Registering the user**    
2.1. **Contact the register service**    
2.1.1. **Use case 1:** User exists in the Portal; does not exists in the Application   
2.1.1.1. Detailed error is returned regarding this user exists in the Portal, but not in the application, asking the user if it's the original owner; if one is prompt it to login with the credentials from another project.    
2.2. **Both services return an access token**

3. **Spending money**    
3.1. **Contact the merchant service**     
Each time a money entry should be updated it MUST NOT be done locally, but contacting the merchant service for either subtracting or adding value. The service should accept the action, the value and the access token as a header. All data validations will be done on API level rather than locally. The Application will work with the API responses.

