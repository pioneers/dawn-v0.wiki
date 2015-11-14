# Editor API Endpoints

This is the server-side API for editor download, upload, and list-files functionality.
Note: The IP address of the server is `localhost:3000` in development and some static IP in production.

###Uploading

    Endpoint: '/api/editor/upload'
    Method: POST
    Params: See file uploading via POST. Will need file and filename

### Downloading


    Endpoint: '/api/editor/download'
    Method: GET
    Params: filename

### File list

    Endpoint: '/api/editor/list'
    Method: GET
    Params: none required
    
    