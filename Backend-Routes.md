# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints

### **`users`**
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* GET /api/users/:id - returns user info for profile page
* POST /api/users - sign up

### **`session`**
* POST /api/session - log in
* DELETE /api/session - log out

### **`spots`**
* GET /api/spots/:id - return a spot
* PATCH /api/spots/:id - edit a spot

### **`cities`**

* GET /api/cities - returns cities
* GET /api/cities/:id - returns a city
* POST /api/cities - creates a city
* PATCH /api/cities/:id - edit a city

### **`direct_requests`**

* GET /api/direct_requests - returns all direct requests (filtered by params)
* GET /api/direct_requests/:id - returns a direct request
* POST /api/direct_requests - creates a direct request
* PATCH /api/direct_requests/:id - update a direct request (change status)
* DELETE /api/direct_requests/:id - delete a direct request

### **`indirect_requests`**

* GET /api/indirect_requests - returns all indirect requests (filtered by params)
* GET /api/indirect_requests/:id - returns an indirect request
* POST /api/indirect_requests - creates an indirect request
* PATCH /api/indirect_requests/:id - edit an indirect request
* DELETE /api/indirect_requests/:id - delete an indirect request

### **`references`**

* GET /api/references - returns all references (filtered by params)
* GET /api/references/:id - returns a reference
* POST /api/references - creates a reference

