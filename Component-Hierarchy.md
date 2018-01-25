## Functional Component Hierarchy

* Root
  * App
    * Navbar
    * MainPage
    * Footer

<font color="red">This is some text!</font>

#### Session
* SessionFormContainer + SessionForm
  * Route: /login & /signup
  * State: error

#### Business
* BusinessShowContainer + BusinessShow
  * Route: /business/:id
* BusineesFormContainer + BusinessForm
  * Route: /business

#### Reviews
* ReviewIndexContainer + ReviewIndex
  * Route: /business/:id/reviews
  * Components
    * ReviewIndexItem
* ReviewShowContainer + ReviewShow
  * Route: /reviews/:id
* ReviewFormContainer + ReviewForm
  * Roue: /reviews/:id/new

#### Search
* BusinessSearchIndexContainer + BusinessSearchIndex
  * Route: /business
  * Components
    * BusinessSearchIndexItem

#### Map
* MapSearchIndexContainer + MapSearchIndex
  * Components
    * BusinessSearchIndexItem

#### NavBar
* BusinessSearchIndexContainer + BusinessSearchIndex
* SessionButtonsContainer + SessionButtons