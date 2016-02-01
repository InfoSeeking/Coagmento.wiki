## Future Features ##
- Pagination
- Style guide
- Design documents
- Analytics
- Security
	+ Better way to authenticate API endpoints
	+ Serve over HTTPS (and can just use basic auth)
- Back-End
	+ Endpoints for follow/unfollowing a project
	+ Replace HTTPService with Guzzle
	+ Pagination
- Workspace
	+ Escape html entities on all output (from realtime and from blade templates)
	+ Organize Javascript and CSS

## Minor Updates to do ##
- Rename creator_id columns to user_id.
- Delete thumbnails if no bookmarks or pages are referencing them.
- Rename API endpoint internal functions from 'index' to 'getMultiple' for consistency.
- Make docs read-only for public projects.
- Ensure endpoints and pages which claim to support public viewing:
	1. Do not rely on user being logged in.
	2. Only show the user functionality which they can interact with.