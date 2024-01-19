### `/profile`  Endpoint
#### Authentication Requirement:
All endpoints, except for login and register, require the Bearer Auth Token to be included in the Authorization header of the request.

The profile endpoint includes the following sub-endpoints and methods:

- `POST /profile/register` - Register new account
  - Request Body:
    ```json
    {
      "first_name": "String",
      "last_name": "String",
      "email": "String",
      "password": "String",
      "profession": "String (Optional)"
    }
    ```
  - Responses:
    - If the email already exists, the response will be:
      ```
      Email already exists
      ```
    - If the registration is successful, the response will be:
      ```
      Registration successful. You can now proceed.
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `POST /profile/login` - User login
  - Request Body:
    ```json
    {
      "email": "String",
      "password": "String"
    }
    ```
  - Responses:
    - If the email or password is incorrect, the response will be:
      ```
      Incorrect email or password
      ```
    - If the user doesn't exist, the response will be:
      ```
      User doesn't exist
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
    - Successful response containing a bearer authentication token:
      ```
      Bearer Authentication Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
      ```

- `PATCH /profile/update` - Update profile
  - Request Body:
    ```json
    {
      "new_first_name": "String (Optional)",
      "new_last_name": "String (Optional)",
      "new_profession": "String (Optional)",
      "new_concerns": ["String (Optional)"] 
    }
    ```
    - At least one field must be present in the request body.
  - Responses:
    - If the update is successful, the response will be:
      ```
      Profile and concerns updated successfully
      ```
    - If the user is not found, the response will be:
      ```
      User not found
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```


- `PATCH /profile/update_password` - Update password
  - Request Body:
    ```json
    {
      "current_password": "currentPassword",
      "new_password": "newPassword"
    }
    ```
  - Responses:
    - If the password update is successful, the response will be:
      ```
      Password updated successfully
      ```
    - If the current password is incorrect, the response will be:
      ```
      Current password is incorrect
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```


- `POST /profile/add_concern/:concern` - Add concern
  - Responses:
    - If the concern does not exist in the database, the response will be:
      ```
      Concern does not exist in the database. Please add the concern to the database first or check if it exists under another name.
      ```
    - If the concern already exists for the user, the response will be:
      ```
      Concern already exists for the user
      ```
    - If the concern is added successfully, the response will be:
      ```
      Concern added successfully
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `DELETE /profile/delete` - Delete user profile
  - Responses:
    - If the user profile is deleted successfully, the response will be:
      ```
      User profile deleted successfully
      ```
    - If the user is not found, the response will be:
      ```
      User not found
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `GET /scoreboard` - Get useres with the highest points scoreboard
  - Responses:
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
    - If successful, it will return a response similar to this:
      ```
      [
        {
          "FirstName": "Sohaib",
          "LastName": "Arafat",
          "Email": "sohaib.arafat@outlook.com",
          "Profession": "Student",
          "Score": 48,
          "Concerns": ["forest fire"]
        }
      ]
      ```


- `GET /profile/:email` - Get user profile by email
  - Responses:
    - If the user profile is found, the response will be similar to this:
      ```
      {
        "FirstName": "Sohaib",
        "LastName": "Arafat",
        "Email": "sohaib.arafat@outlook.com",
        "Profession": "Student",
        "Concerns": ["forest fire"]
      }
      ```
    - If the user is not found, the response will be:
      ```
      User not found
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

- `GET /profile/concern/:concern` - Get profiles by concern
  - Responses:
    - If profiles with the concern are found, the response will be similar to this:
      ```
      [
        {
          "FirstName": "Sohaib",
          "LastName": "Arafat",
          "Email": "sohaib.arafat@outlook.com",
          "Profession": "Student",
          "Concerns": ["forest fire"]
        }
      ]
      ```
    - If no profiles with the concern are found, the response will be:
      ```
      No profiles found with the specified concern
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

### `/concerns`  Endpoint
#### Authentication Requirement:
All endpoints require the Bearer Auth Token to be included in the Authorization header of the request.

The concerns endpoint includes the following sub-endpoints and methods:
- `POST /concerns/add/:concern` - Add a new concern
  - Responses:
    - If the concern is added successfully, the response will be:
      ```
      Concern added successfully
      ```
    - If the concern already exists, the response will be:
      ```
      Concern already exists the name "example"
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
- `GET /concerns` - Get all concerns
  - Responses:
    - If the concerns are retrieved successfully, the response will be similar to this:
      ```
      [
        {
          "Concern": "forest fires"
        }
      ]
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```

### `/alerts` Endpoint
#### Authentication Requirement:
All endpoints require the Bearer Auth Token to be included in the Authorization header of the request.

The alerts endpoint includes the following sub-endpoints and methods:
-`POST /alerts/set - Set a new alert`
   - Request Body:
     - Example for type "data":
       ```json
       {
         "type": "data",
         "trigger": "numeric",
         "value": 50,
         "operation": ">",
         "identifier": "CO2 sensor",
         "name": "forest fire"
       }
       ```
     - Example for type "report":
       ```json
       {
         "type": "report",
         "trigger": "text",
         "value": "emergency",
         "name": "emergency alert"
       }
       ```
   - Responses:
     - If the alert is set successfully, the response will be:
       ```
       Alert set successfully
       ```
     - If there is an internal server error, the response will be:
       ```
       Internal Server Error
       ```
-`DELETE /alerts/:name - Delete an alert by its name`
  - Responses:
    - If the input parameter is null , the response will be :
      ```
      Invalid Data 
      ``` 
    - If no alert has the parameter name input , the response will be :
      ```
      No such alert or you have not set this alert
      ```
    - If the operation passed successfully, the response will be: 
      ```
      Removed alert "alertName" 
      ```  
-`GET /alerts/get- Get all the alerts`
   - Responses:
       
       - If the operation passed successfully, the response will be similar to this:
         ```json
         [
          {
           "name": "String",
           "type": "String",
           "value": "String",
           "trigger": "String",
           "operation": "String"
         }
         ]
         ```
-`GET /alerts/get/:name - Get specific the alert by its name`
   - Responses:
       
       - If no such results, the response will be:
         ```
         No Such Alert
         ```    
       - If the operation passed successfully, the response will be similar to this:
         ```json
         {
           "name": "String",
           "type": "String",
           "value": "String",
           "trigger": "String",
           "operation": "String"
         }
         ```  
### `/uploads` Endpoint
#### Authentication Requirement:
All endpoints, except for login and register, require the Bearer Auth Token to be included in the Authorization header of the request.

The upload endpoint includes the following sub-endpoints and methods:
- `POST /data` - uploading new data
  - Request Body:
     ```json
        {
           "value": "String",
           "type": "String",
           "notes": "String",
           "collection_date": "String"
        }
     ```
  - Responses:
    - If any data input is null, the response will be:
      ```
      Invalid Data
      ```
    - If the upload process is successfully completed, the response will be as follows:
      ```
      Data uploaded under concern "concern". 
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
- `GET /data/:id` - get a specific data by it's id
  - Responses:
      - If data with the id (for example id = 3) are found, the response will be similar to this:
       ```
        {
          "id": "3",
          "value": "50",
          "type": "Tree count",
          "notes": "WILDFIRE",
          "collection_date": "17112002",
          "concern": "forest fires",
          "source": "sohaib.arafat@outlook.com"
        }

       ```
     - If no matching results , the response will be:
       ```
       No such data or you don't own this data
       ```
     - If there is an internal server error, the response will be:
       ```
       Internal Server Error
       ```
- `DELETE /data/:id` - delete a specific data by it's id
  - Responses:
     
      - If the input parameter is null , the response will be:
       ```
       Invalid data
       ```
      - If the id are'nt found (for example id = 98), the response will be:
       ```
       No such data or you don't own this data
       ``` 
      - If data with the id (for example id = 3) are found, the response will be:
       ```
       Removed data: 3 
       ```
- `GET /data/concern/:concern` - get a specific data by it's concern
  - Responses:
      
       - If data with the concern (for example concern = forest fires) are found, the response will be similar to this:
       ```
        {
          "id": "3",
          "value": "50",
          "type": "Tree count",
          "notes": "WILDFIRE",
          "collection_date": "17112002",
          "concern": "forest fires",
          "source": "sohaib.arafat@outlook.com"
        }
       ```
       - If the concern aren't found (for example concern = forest water), the response will be:
       ```
       No data found for the specified concern
       ```
       - If the input parameter is null , the response will be:
       ```
       Invalid data
       ```
       - If there is an internal server error, the response will be:
       ```
       Internal Server Error
       ```
- `POST /reports` - uploading new report
  - Request Body:
     ```json
        {
           "location": "String",
           "title": "String",
           "text": "String",
           "issue_date": "String",
        }
     ```
  - Responses:
    - If any report input is null, the response will be:
      ```
      Invalid Data
      ```
    - If the report title was exist , the response will be :
      ```
      Report with the same title already exists
      ``` 
    - If the upload process is successfully completed, the response will be as follows:
      ```
      Report uploaded under owner Osama. 
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
- `DELETE /reports/:title` - delete a specific report by it's concern
  - Responses:
     
      - If the input parameter is null , the response will be:
        ```
        Invalid data
        ```
      - If the title aren't found (for example title = forest fire2 report), the response will be:
        ```
        No such report or you don't own this report
        ``` 
      - If data with the title (for example title = forest fire) are found, the response will be:
        ```
        Removed report: forest fire 
        ```
      - If there is an internal server error, the response will be:
        ```
        Internal Server Error
        ```
- `PATCH /reports` - update a specific report by it's title
  - Request Body:
     ```json
        {
           "old_title": "String",
           "new_title": "String",
           "new_text": "String",
        }
     ```

  - Responses:
     
      - If the old title parameter is null or all of new title , new text and data are null, the response will be:
        ```
        Invalid Data. Please provide both old_title and at least one of new_title, new_text, or data to update.
        ```
      - If the old title aren't found (for example old title = forest fire2 report), the response will be:
        ```
        Report not found or you are not authorized to update this report
        ``` 
      - If updated report with the new title (for example title = forest fire) are found, the response will be:
        ```
        Title already exists for another user. Choose a different title. 
        ```
      - If updated report with the new title (for example new title = Hurricanes) passed successfully, the response will be:
        ```
        Report updated successfully
        ```
      - If there is an internal server error, the response will be:
        ```
        Internal Server Error
        ```
- `GET  /reports` - get all reports
  - Responses:
 
     - If the process passed success fly , the response will be similar to this format:
     ```json
        {
           "title": "String",
           "text": "String",
           "author": "String",
           "location": "String",
           "issue_date": "String",
           "concern": "String" 
        }
     ```
     - If there is an internal server error, the response will be:
       ```
       Internal Server Error
       ```
- `GET /reports/:title` - get a specific report by it's title
  - Responses:
     
     - If the process passed successfully (for example title = forest fire report), the response will be similar to this format:
      ```json
          {
            "title": "1",
            "text": "report feature",
            "author": "osama@gmail.com",
            "location": "balata",
            "issue_date": "2023-12-27T19:16:43",
            "concern": "forest fire" 
         }
     ```
    
     - If there is an internal server error, the response will be:
       ```
       Error fetching specific report
       ```
- `GET /reports/concern/:concern` - get all reports related to concern
  - Responses:
     - If the input parameter is null , the response will be:
        ```
        Invalid data
        ```
     - If no report match with the concern , the response will be:
        ```
        No reports found for the specified concern
        ```
     - If the process passed success fly (for example concern= forest fire ), the response will be similar to this format:
      ```json
       [ 
         {
            "title": "1",
            "text": "report feature",
            "author": "osama@gmail",
            "location": "balata",
            "issue_date": "2023-12-27T19:16:43",
            "concern": "forest fire" 
         }
       ]
     ```
         
     - If there is an internal server error, the response will be:
       ```
       Internal server error
       ```


- `POST /resources` - uploading new resource
  - Request Body:
     ```json
        {
           "name": "String",
           "url": "String"
        }
     ```
  - Responses:
   
    - If the URL was exist , the response will be :
      ```
      URL already exists
      ``` 
    - If the upload process is successfully completed, the response will be as follows:
      ```
      Uploaded resource forest fire in nablus by mohammed kittanih successfully
      ```
    - If there is an internal server error, the response will be:
      ```
      Internal Server Error
      ```
- `DELETE /resources/:name` - delete a specific resource by it's name
  - Responses:
     
      - If the input parameter is null , the response will be:
        ```
        Invalid data
        ```
      - If the name is'nt found (for example name = forest fire in jericho), the response will be:
        ```
        No such resource or you don't own this resource
        ``` 
      - If data with the name(for example title = forest fire in nablus) are found, the response will be:
        ```
        Removed resource: forest fire in nablus
        ```
      - If there is an internal server error, the response will be:
        ```
        Internal Server Error
        ```
- `PATCH /resources` - update a specific report by it's concern
  - Request Body:
     ```json
        {
           "currentUrl": "String",
           "newName": "String",
           "newUrl": "String"
        }
     ```

  - Responses:
     
      - If the current URL parameter is null or all of new Name and URL are null, the response will be:
        ```
        Invalid Data.
        ```
      - If the old title are'nt found (for example old name= forest fire in jericho), the response will be:
        ```
        No such resource or you don't own this resource.
        ``` 
      - If updated report with the new name(for example name= forest fire in nablus) are found, the response will be:
        ```
        Resource with the new name already exists!
        ```
      - If updated report with the new URL(for example url= http://forest_fire_in_nablus.php) are found, the response will be:
        ```
        Resource with the new URL already exists!
        ```
      - If updated report with the new URL (for example new URL=http://forest_fire_in_jenin.php) passed successfully, the response will be:
        ```
        Updated resource with URL 
        ```
      - If there is an internal server error, the response will be:
        ```
        Internal Server Error
        ```
- `GET /resources` - get all resources
  - Responses:
 
     - If the process passed successfully , the response will be similar to this format:
     ```json
        {
           "name": "forest fire in Nablus by Mohammed",
           "url": "http://http://forest_fire_in_nablus.php",
           "source": "sohaib@gmail.com",
           "concern": "forest fire"
        } 
     ```
     - If there is an internal server error, the response will be:
       ```
       Internal Server Error
       ```
- `GET /resources/:name` - get a specific report by it's name
  - Responses:
     
     - If the process passed successfly (for example name = forest fire in nablus by mohammed kittanih), the response will be similar to this format:
      ```json
          [
           {
            "name": "forest fire in Nablus by Mohammed",
            "url": "http://http://forest_fire_in_nablus.php",
            "source": "osama",
            "concern": "forest fire"  
           }
          ]
     ```
    
     - If there is an internal server error, the response will be:
       ```
       Internal Server Error
       ```
###### The text and location search is only applicable to data and reports

-  `GET /search/reports?text=text&location=location` - get all reports related to search text or location
  - Responses:
     - If the query parameters are null , the response will be:
        ```
        Invalid data
        ```
     - If no report match with the query, the response will be:
        ```
        No reports found for the query
        ```
     - If the process passed success fly (for example text= forest fire & location= balata), the response will be similar to this format:
      ```json
       [ 
         {
            "title": "1",
            "text": "report text",
            "author": "osama@gmail",
            "location": "balata",
            "issue_date": "2023-12-27T19:16:43",
            "concern": "forest fire" 
         }
       ]
     ```
         
     - If there is an internal server error, the response will be:
       ```
       Internal server error
       ```
-  `GET /search/data?text=text&location=location` - get all data related to search text or location
  - Responses:
     - If the query parameters are null , the response will be:
        ```
        Invalid data
        ```
     - If no data match with the query, the response will be:
        ```
        No data found for the query
        ```
     - If the process passed success fly (for example text= tree loss & location= Balata), the response will be similar to this format:
      ```json
       [ 
         {
            "type": "Deforestation index",
            "value": "0.32 trees/hour",
            "source": "osama@gmail",
            "location": "balata",
            "collection_date": "2023-12-27T19:16:43",
            "notes":"3 days index",
            "concern": "Deforestation" 
         }
       ]
     ```
         
     - If there is an internal server error, the response will be:
       ```
       Internal server error
       ```
