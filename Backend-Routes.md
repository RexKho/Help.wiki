# API Endpoints

### HTML
* `GET /` - `StaticPagesController#root`

### session
* **'POST /api/session'** - sign in
* **'DELETE /api/session'** - sign out

### user
* **'GET /api/users' ** - user information
* **'POST /api/users' ** - sign up

### business
* **'GET /api/businesses' ** - business page list
* **'GET /api/business/:business_id' ** - business page
* **'GET /api/business/:business_id/:review_id' ** - single review view

### review
* **'POST /api/review/' ** - create a new review
* **'DELETE /api/review/:review_id' ** - delete a review
* **'PATCH /api/review/:review_id' ** - edit a review
* **'POST /api/review/funny' ** - "funny" a review
* **'POST /api/review/usefull' ** - "usefull" a review
* **'POST /api/review/cool' ** - "cool" a review