## Auth Routes
* auth_routes.route('/') -- splash page
* auth_routes.route('/login', methods=['POST']) -- login page
* auth_routes.route('/logout') -- logged out page - redirect to ('/')
* auth_routes.route('/signup', methods=['POST']) - signup page - unsuccessful: error message & redirect to ('/signup', methods=['POST']) if successful: redirect to user_routes.route('/<int:id>/dashboard')
* auth_routes.routes('/unauthorized')

## User Routes
* user_routes.route('/<int:id>/dashboard', methods=['GET']) - user dashboard - logged in view
* user_routes.route('/<int:id/playlists>') - user playlists - user's playlist view
* user_routes.route('/<int:id>/webs', methods['GET']) - user webs - user's webs view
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


