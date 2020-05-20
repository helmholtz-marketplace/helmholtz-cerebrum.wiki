openapi: 3.0.0
info:
    title: Helmholtz Marketplace Cerebrum API
    description: The following document describes the API design of the Helmholtz Marketplace Cerebrum API.
    version: 0.0.1
servers:
    - url: 'https://example.com/api/'
        description: Production API
    - url: 'https://test.example.com/api/'
        description: Staging API
    
paths:
    /users/{id}:
        GET:
            summary: get information about the logged in user
            security:
                - bearerAuth: []
            responses:
                '200':
                    description: returns a user object
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/User'

	    error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'403':
		    description: You are not allowed to access this ressources.
		'404':
		    description: User not found.
		'500':
		    description: Internal Server Error. Please contact the administrator.
    /users:
        POST:
	    summary: creating a new user
	    security:
                - bearerAuth: []
	    requestBody:
                required: true
                content:
                    application/json:
                        schema:
                            type: array
                            additionalProperties:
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
                '200':
                    description: returns an array of user objects
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/Users'
	    error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'403':
		    description: You are not allowed to create one or multiple users.
		'500':
		    description: Internal Server Error. Please contact the administrator.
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
	    error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'403':
		    description: You are not allowed to edit a user.
		'500':
		    description: Internal Server Error. Please contact the administrator.
    /users/{id}:
    /users/{email}:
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
	    error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'403':
		    description: You are not allowed to delete a user.
		'500':
		    description: Internal Server Error. Please contact the administrator.

    /services:
        GET:
            summary: get all services
            responses:
                '200':
                    description: returns a list of Services
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/Services'
	     error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'500':
		    description: Internal Server Error. Please contact the administrator.
    /services?{name}:
        GET:
            summary: get a service by name
            responses:
                '200':
                    description: returns a list of services by the name
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/Services'
	     error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'500':
		    description: Internal Server Error. Please contact the administrator.
    /services?{description}:
        GET:
            summary: get a service by description
            responses:
                '200':
                    description: returns a list of services by the description
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/Services'
	     error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'500':
		    description: Internal Server Error. Please contact the administrator.

    /services?{sort=+-name}:
        GET:
            summary: sort a servie by name
            responses:
                '200':
                    description: returns an ordered list of services
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/Services'
	     error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'500':
		    description: Internal Server Error. Please contact the administrator.
                     
    /service/{id}:
            GET:
            summary: get a service by id
            responses:
                '200':
                    description: returns a service
                    content:
                        application/json:
                            schema:
                                $ref: '#/components/schemas/Service'
	     error:
                '401':
                    description: Authorization information is missing or invalid.
		'400':
                    description: Invalid request, please check your request parameters.
		'500':
		    description: Internal Server Error. Please contact the administrator.
    
components:
    securitySchemes:
        bearerAuth:
            type: http
            scheme: bearer
    schemas:
        User:
            type: object
                properties:
                id: # a internal id stored in the database?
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
        Users:
            type: array
            additionalProperties:
                $ref: '#/components/schemas/User'

        Service:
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
		aaiIntegration:
		    type: 
                authentication:
		    type: object
                       properties:
			basic: 
			   type: boolean
			certificate:
			   type: object
			   properties:
				vo:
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
		                type: object #base64 or url
				properties:
				    base64:
					type: string
				    url:
					type: string
			    organization:
				type: object
				$ref: '#/components/schemas/Organization'
			    url:
				type: string
			    serviceList:
				    type: array
				    additionalProperties:
					$ref: '#/components/schemas/Service'
			    contactPerson:
				type: array
				additionalProperties:
					$ref: '#/components/schemas/Users'

		lifecycleStatus:
		   type: string
            	   enum: [REQUESTED, PLANNED, IN_CREATION, TESTING, PRODUCTION, DEPRECATED, UNSUPPORTED, DISCONTINUED]

                img:
                    type: object #base64 or url
			 properties:
			    base64:
				type: string
			    url:
				type: string
        Services:
            type: array
            additionalProperties:
                $ref: '#/components/schemas/Service'

                
        Organization:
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

                
                
                
                
