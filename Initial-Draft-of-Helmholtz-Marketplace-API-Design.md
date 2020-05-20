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