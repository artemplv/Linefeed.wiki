## HTML

* ```GET /``` - ```StaticPagesController#FrontendIndex```

## API Endpoints

### ```session```

* ```GET /api/session``` - restore session
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

### ```users```

* ```POST /api/users``` - sign up
* ```GET /api/:workspace_id/users``` - returns workspace users

### ```channels```

* ```GET /api/:workspace_id/channels``` - workspace channels
* ```POST /api/channels``` - create a channel
* ```DELETE /api/channels/:id``` - remove a channel