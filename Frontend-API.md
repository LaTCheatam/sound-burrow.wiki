## Auth Routes
* '/api/auth/' -- splash page
* '/api/auth/login' -- login page
* '/api/auth/logout' -- logged out page - redirect to ('/')
* '/api/auth/signup' - signup page - unsuccessful: error message & redirect to ('/signup', methods=['POST']) if successful: redirect to user_routes.route('/<int:id>/dashboard')
* '/unauthorized' -- display 404?

## User Routes
* '/api/users/${userId}/dashboard' - user dashboard - logged in view
* '/api/users/${userId}/playlists' - user playlists - user's playlist view
* '/api/users/${userId}/webs' - user webs - user's webs view
* '/api/users/${userId}/delete' -- delete a user -- successful deletion redirect to auth_routes.route('/') -- splash page
* '/api/users/${userId}/update' -- update update if successful redirect to '/api/users/${userId}/dashboard'

## Webs Routes
* '/api/users/${userId}/webs/${webId}/create' method: "POST" -- create web - on successful save redirect to '/api/webs/${webId}'
* '/api/users/${userId}/webs/${webId}' method: "GET" -- display single webs page
* 'api/users/${userId}/webs' method: "GET" -- get all of a users webs listed on page. 
* 'api/users/${userId}/webs/${webId}/delete' method: "DELETE" -- delete a web
* 'api/users/${userId}/webs/${webId}/update' method: "PATCH"  -- update a web

## Playlist Routes
* '/api/users/${userId}/playlists/${playlistId}/create' method: "POST"  -- create web - on successful save redirect to '/api/users/${userId}/playlists/${playlistId}', method: "GET"
* '/api/users/${userId}/playlists/${playlistId}', method: "GET" -- display single playlists page
* '/api/users/${userId}/playlists', method: "GET" -- get all of a users playlists listed on page. 
* '/api/users/${userId}/playlists/${playlistId}/delete', method: "DELETE" -- delete a playlist
* '/api/users/${userId}/playlists/${playlistId}/update', method: "PATCH  -- update a playlists if successful redirect to '/api/users/${userId}/playlists/${playlistId}', method: "GET"
