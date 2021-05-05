## Auth Routes
* '/api/auth/' -- splash page
* '/api/auth/login' -- login page
* '/api/auth/logout' -- logged out page - redirect to ('/')
* '/api/auth/signup' - signup page - unsuccessful: error message & redirect to ('/signup', methods=['POST']) if successful: redirect to user_routes.route('/<int:id>/dashboard')
* '/unauthorized' -- display 404?

## User Routes
* `/api/users/${userId}/dashboard` - user dashboard - logged in view
* `/api/users/${userId}/playlists` - user playlists - user's playlist view
* `/api/users/${userId}/webs` - user webs - user's webs view
* user_routes.route('/<int:id>/delete', methods=['DELETE']) -- delete a user -- successful deletion redirect to auth_routes.route('/') -- splash page
* user_routes.route('/<int:id>/update', methods=['PUT'])  -- update update if successful redirect to user_routes.route('/<int:id>/dashboard', methods=['GET'])

## Webs Routes
* webs_routes.route('/webs/create', methods=['POST']) -- create web - on successful save redirect to webs_routes.route('/webs/<int:id>', methods=['GET'])
* webs_routes.route('/webs/<int:id>', methods=['GET']) -- display single webs page
* webs_routes.route('/users/<int:id>/webs', methods=['GET']) -- get all of a users webs listed on page. 
* webs_routes.route('/webs/<int:id>/delete', methods=['DELETE']) -- delete a web
* webs_routes.route('/webs/<int:id>/update', methods=['PUT'])  -- update a web

## Playlist Routes
* playlists_routes.route('/playlist/create', methods=['POST']) -- create web - on successful save redirect to playlists_routes.route('/playlist/<int:id>', methods=['GET'])
* playlists_routes.route('/playlist/<int:id>', methods=['GET']) -- display single playlists page
* playlists_routes.route('/users/<int:id>/playlists', methods=['GET']) -- get all of a users playlists listed on page. 
* playlists_routes.route('/playlists/<int:id>/delete', methods=['DELETE']) -- delete a playlist
* playlists_routes.route('/playlists/<int:id>/update', methods=['PUT'])  -- update a playlists if successful redirect to playlists_routes.route('/playlist/<int:id>', methods=['GET'])


Logged out - Landing/Splash
* '/' or '/splash' 

Signup
* '/api/auth/signup'

Login
* '/api/auth/login'

Logged in - Profile/Home
* '/api/users/${userId}'

Create Web
* '/api/users/${userId}/web/create'

Web - single
* '/api/users/${userId}/web/${webId}'

Create Playlist
* '/api/users/${userId}/playlist/create'

Playlist - single
* '/api/users/${userId}/playlist/${playlistId}'