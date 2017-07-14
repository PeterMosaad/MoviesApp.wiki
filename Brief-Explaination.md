Carthage is the Dependency Management tool, so in order to compile the project will need to run:
`carthage update --platform iOS --cache-builds`

# Below is brief explanation about the project:

## - External Libraries used:
* _Siesta:_ for REST API client.
* _Alamofire:_ for HTTP client.
* _Unbox:_ for JSON parsing
* _MBProgressHUD:_ for showing loading view.
* AlamofireImage:_ for images lazy loading

# - Application main architectural pattern:
I choose to design the app using **MVP** pattern 
Dependency injection is mainly applied, and a simplified Dependency injection container is used (DependeciesProvider)

# - Testability:
Application source is 100% testable and code is designed for testability support.
I've also wrote tests for the app with full test coverage (No test for view controllers, only Presenters and Providers)

# - Application layers:
## - API:
* `APIClient`: Is basically a Siesta service.
* `SearchMoviesAPIClient`: Resouce to provide search API REST calls.
## - Providers:
* `CachingProvider`: For saving successful queries.
* `MoviesProvider`: Responsible of Search Movies business logic flows.
* `MoviesViewModelBuilder`: Responsible of movie's poster URL generation and contains ViewModel.
* `DependeciesProvider`: Is basically Dependency injection container
## - Presneters:
* `SearchMoviesPresenter`
* `MoviesListPresenter`
## - ViewControllers:
* `SearchMoviesViewController`
* `MoviesListViewController`

# - Application flows:
## - Search for movies:
From  SearchMoviesViewController on search button clicked, a signal sent to SearchMoviesPresenter then presenter is contacting MoviesProvider which is using SearchMoviesAPIClient to retrieve results from backend API, also using CachingProvider to cache valid search queries. then presenter signals back view controller to open MoviesListViewController.
## - List movies:
After  MoviesListViewController initialization update Movie List is triggered, then a signal passed to  MoviesListPresenter and its building a list of MoviesViewModel  to be passed back to view controller to draw movies list.