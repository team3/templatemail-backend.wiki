* GET -H 'Authorization:userToken' /api/user/:userId/templates. Getting all templates assigned to specific user.
* GET /api/templates/:id. Get an information about specific template
* POST -H 'Authorization:userToken' /api/user/:userId/templates. Creates a new template for specific user.
* PATCH -H 'Authorization:userToken' /api/templates/:templateId. Overrides a specific template.
* DELETE -H 'Authorization:userToken' /api/templates/:templateId. Deletes a specific template.