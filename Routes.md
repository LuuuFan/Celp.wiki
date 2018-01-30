## HTML

* GET / StaticPagesController#index

## API Endpoints

### Users

* `GET /api/users/:id` - user information
* `POST /api/users` - sign up

### Reviews

* `GET /api/biz/:biz/reviews/` - list of business reviews
* `GET /api/users/:user_id/reviews/` - list of user reviews
* `POST /api/biz/:biz_id/reviews` - create review
* `PATCH/UPDATE api/biz/:biz_id/reviews/:reviews_id` - edit review
* `DELETE api/biz/:biz_id/reviews/:reviews_id` - delete review

### Business

* `GET /api/biz/:biz_id(:biz_name)` - business show page
* `POST /api/biz` - create business (bonus)

### Search

* `GET /api/search` - search results show page

### Frontend Routes

* `/login` - login page
* `/signup` - signup page
* `/:username` - user detail page
* `/:username/reviews` - user detail - reviews page
* `/biz/:biz_name` or `/biz/:biz_id` - biz show page
* `/write_review/:biz_name` or `/biz/:biz_id` - write review for biz page
* `/:location` - show nearby biz page (maybe combine with search page?)
* `/:search` - show search result page