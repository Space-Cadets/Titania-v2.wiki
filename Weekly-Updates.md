September 26th

 - Created a signin page which allows users to create an account
   - Signup button sends a request containing first name, last name, email, and password
   - Password is hashed on the backend and user account is created
 - Created a login page
   - User inputs email and password into login form
   - On submit, email and password are sent to the backend API
   - Password is hashed and compared to the record retrieved from the database
   - Returns a 200 response with an Auth token (JWT) on success, otherwise a 401 (Unauthorized)
 - Added client-side authentication using JWT (JSON web tokens)
   - Auth token is sent with every HTTP Request
   - If token is not valid (validated on backend) redirects to login page
 - Added form to search for courses and teachers
   - Search query is input into search form
   - On submit, search query is sent to API
   - Searches database with fuzzy search algorithm (Approximate string matching)
   - Returns a list of items, sorted by relevance to search query
