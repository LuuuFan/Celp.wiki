## Functional Component Hierarchy

* `Root`
  * `App`
    * `Navbar`
    * `MainPage`
    * `Footer`

#### Session
* SessionFormContainer + SessionForm
  * Route: /login & /signup
  * State: session: currentUser, errors

#### User
* UserContainer + User
  * Route: /:username, /:username/reviews 
  * State: entities: users

#### Business
* BusinessShowContainer + BusinessShow
  * Route: /business/:id
  * State: entities: bussiness, entities: img

* BusinessFormContainer + BusinessForm
  * Route: /business
  * State: entities: businesses, entities: img


#### Reviews
* ReviewIndexContainer + ReviewIndex
  * Route: /business/:id/reviews
    * ReviewIndexItem
    * State: entities: reviews
* ReviewShowContainer + ReviewShow
  * Route: /reviews/:id
* ReviewFormContainer + ReviewForm
  * Roue: /reviews/:id/new

#### Search
* BusinessSearchIndexContainer + BusinessSearchIndex
  * Route: /business
  * State: entities: business
  * Components
    * BusinessSearchIndexItem

#### Map
* MapSearchIndexContainer + MapSearchIndex
  * Components
    * BusinessSearchIndexItem
  * State: entities: business