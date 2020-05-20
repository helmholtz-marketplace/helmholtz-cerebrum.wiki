**description**:<br/>
    The following document describes the API design of the Helmholtz Marketplace Cerebrum API.
<br/>
**version**:<br/>
    0.0.1
<br/>
**API path**:<br/>
    '/api/v0/'
<br/>

Entities Definition:     
1. Organisation (`self-ref: #/components/schemas/organisation`)::
```yml
organisation:
  type: object
    properties:
      id:
        type: string
      name:
        type: string
      acronym:
        type: string
      img:
        type: object
          properties:
            base64:
              type: string
            url:
              type: string
      url:
        type: string
```
2. Service (`self-ref: #/components/schemas/service`):
```yml
service:
  type: object
    properties:
      id:
        type: integer
      name:
        type: string
      description:
        type: string
      url:
        type: string
      created:
        type: date
      lastModified:
        type: date
      lifecycleStatus:
        type: string
          enum:
            - REQUESTED
            - PLANNED
            - IN_CREATION
            - TESTING
            - PRODUCTION
            - DEPRECATED
            - UNSUPPORTED
            - DISCONTINUED
      authentication:
        type: object
          properties:
            basic: 
              type: boolean
            certificate:
              type: object
                properties:
                  issuerName:
                    type: string
                  version:
                    type: string
            oauth2:
              type: object
                properties:
                  provider:
                    type: string
            shibboleth:
              type: object
                properties:
                  provider:
                    type: string
```

3. User (`self-ref: #/components/schemas/user`):
```yml
user:
  type: object
    properties:
      id: # a unique auto generated value stored in the database
        type: integer
      username:
        type: string
      firstName:
        type: string
      lastName:
        type: string
      displayName:
        type: string
      email:
        type: string
      sub:
        type: string
```
4. Service Provider (`self-ref: #/components/schemas/serviceProvider`):
```yml
serviceProvider:
  type: object
    properties:
      id:
        type: string
      name:
        type: string
      acronym:
        type: string
      img:
        type: string
        description: Can be either a url or base64
      organisation:
        type: object
          $ref: '#/components/schemas/organisation'
      url:
        type: string
      serviceList:
        type: array
          items:
            $ref: '#/components/schemas/service'
      contactPerson:
        type: array
          items:
            $ref: '#/components/schemas/user'
```

# API Definitions
***

## User API

### HTTP method GET

- A
```yml
paths:
  /users:
    GET:
      summary: Returns a list of users.
      description: If the user is doesn't have admin, return only the user object
      security:
        - bearerAuth: [admin, any-authenticated-user]
      responses:
        '200':
          description: returns a JSON array User object
            content:
              application/json:
                schema:
                  type: array
                  items:
                    $ref: '#/components/schemas/User'
        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request. Please check your request parameters.
        '403':
          description: You are not allowed to access this resources.
        '404':
          description: User not found.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

- B
```yml
paths:
  /users/{id}:
    GET:
      summary: Returns a by ID.
      description: Restricted to _self_. Role Admin can trigger this without restriction
      parameters:
        - name: id
        in: path
        required: true
        description: a unique auto generated value stored in the database
        schema:
          type: integer
          minimum: 1
      security:
        - bearerAuth: [admin, any-authenticated-user]
      responses:
        '200':
          description: returns User object
            content:
              application/json:
                schema:
                  $ref: '#/components/schemas/User'
        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request. Please check your request parameters.
        '403':
          description: You are not allowed to access this resources.
        '404':
          description: User not found.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

- C
```yml
paths:
  /whoami:
    GET:
      summary: return requester user details.
      security:
        - bearerAuth: []
      responses:
        '200':
          description: returns User object
            content:
              application/json:
                schema:
                  '#/components/schemas/User'
        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request. Please check your request parameters.
        '404':
          description: User not found.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

### HTTP method POST -  create new user/s

```yml
paths:
  /users:
    POST:
      summary: creating a new user
      security:
        - bearerAuth: [admin]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                users:
                  type: array
                  items:
                    type: object
                    properties:
                      username:
                        type: string
                      firstName:
                        type: string
                      lastName:
                        type: string
                      displayName:
                        type: string
                      email:
                        type: string
                      sub:
                        type: string
      responses:
        '201':
          description: returns an array of user objects
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                  createdUsersList:
                    type: array
                    items:
                      $ref: '#/components/schemas/user'
                  failedUsersList:
                    type: array
                    items:
                      $ref: '#/components/schemas/user'
        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request, please check your request parameters.
        '403':
          description: You are not allowed to create one or multiple users.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

### HTTP method PUT - update some part of user details data

```yml
path:
  /users/{id}:
    PUT:
      summary: editing a user
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                username:
                  type: string
                firstName:
                  type: string
                lastName:
                  type: string
                displayName:
                  type: string
                email:
                  type: string
      responses:
        '200':
          description: returns a user object
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request, please check your request parameters.
        '403':
          description: You are not allowed to edit a user.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

### HTTP method DELETE - remove a user from database

```yml
path:
  - /users/{id}:
  - /users/{email}:
    DELETE:
      summary: deleting a user
      security:
        - bearerAuth: []
      responses:
        '200':
          description: returns a boolean
          content:
            application/json:
              schema:
                type: object
                  properties:
                    success:
                      type: boolean

        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request, please check your request parameters.
        '403':
          description: You are not allowed to delete a user.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

## Service API

### HTTP method GET

- A. Get a list of all services
```yml
path:
  /services:
    GET:
      summary: get all services
      responses:
        '200':
          description: returns a list of services
          content:
            application/json:
              schema:
                type: object
                properties:
                  timestamp:
                    type: string
                  services:
                    type: array
                    items:
                      $ref: '#/components/schemas/service'
        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request, please check your request parameters.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

- B. find service by name or id
```yml
path:
  /services/{id}:
  /service/{name}:
    GET:
      summary: get a service by `id` or `name`
      parameters:
        - in: query
          name: id
          description: unique service id 
          schema:
            type: integer
            minimum: 1
        - in: query
          name: name
          description: service name 
          schema:
            type: string
      responses:
        '200':
          description: returns a service
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/service'
        '400':
          description: Invalid request, please check your request parameters.
        '401':
          description: Authorization information is missing or invalid.
        '404':
          description: Invalid request. Service not found.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

- C. get list of services by service name or/and description
```yml
path:
  /services?{query}:
    GET:
      summary: get a service by name or description
      parameters:
        - in: query
          name: name
          schema:
            type: string
        - in: query
          name: description
          schema:
            type: string
      responses:
        '200':
          description: returns a list of services by the name or description
          content:
            application/json:
              schema:
                type: object
                properties:
                  timestamp:
                    type: string
                  services:
                    type: array
                    items:
                      $ref: '#/components/schemas/service'
        '401':
          description: Authorization information is either missing or invalid.
        '400':
          description: Invalid request, please check your request parameters.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

- D. sorting
```yml
path:
  /services?{sort=+-name}:
    GET:
      summary: sort a servie by name
      parameters:
        - in: query
      responses:
        '200':
          description: returns an ordered list of services
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Services'
        '401':
          description: Authorization information is missing or invalid.
        '400':
          description: Invalid request, please check your request parameters.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

- E. pagination


### HTTP method POST - create a new service

```yml
path:
  /services:
    POST:
      summary: creating a new service
      security:
        - bearerAuth: [admin]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                service:
                  $ref: '#/components/schemas/service'
      responses:
        '201':
          description: returns the created service with id
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/service'
        '400':
          description: Invalid request, please check your request parameters.
        '401':
          description: Authorization information is either missing or invalid.
        '403':
          description: You are not allowed to create one or multiple users.
        '500':
          description: Internal Server Error. Please contact the administrator.
```

### HTTP method PUT - update a new service

```yml

```