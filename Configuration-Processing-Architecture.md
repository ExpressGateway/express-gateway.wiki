

{	
	 "example-api": {
	   "publicEndpoints":[
	     {
	       "host": "*.example.io",
	       "bindPort":443,
	       "tls": {
	         "key": "keys/example.io.key.pem",  "cert": "keys/example.io.cert.pem"
	       }
	     },
	     {
	       "host": "*.example.io",
	       "bindPort":80
	     }
	   ],
	   "pipeline":"example-pipeline"
	 }
	}



{
	  "privateEndpoints": {
	    "backend": {
	      "url": "http://localhost:3000"
	    }
	  },
	  "pipelines": [
	    {
	      "name": "example-pipeline",
	      "policies": [
	       {
	          "condition": "always",
	          "action": "oauth2-basic", // this will try to resolve user and set req.user against local strategy 
			// internally will call passport.login(‘local’)
			// and local strategy will be preconfigured for entire EG passport.use(‘local’, new BasicStrategy( function to find user in db based on domain from params and credentials))	
	          "params": {
	          	          }
	        }

 	 {
	          "condition": "always",
	          "action": "oauth2-bearer", // this will try to resolve user and set req.user
	// internally will call passport.login(‘bearer’)
				// and Bearer strategy will be preconfigured for entire EG
// passport.use(‘bearer, new BearerStrategy( function to find user in db based on clientid\secret and token))
	          "params": {
	        		clientId, clientSecret,
	          }
	        }


/// AND similar policies  for all supported strategies see    file express-gateway-oauth2-plugin/src/auth/auth.js
	   {
	          "condition": "always",
	          "action": "ensure-login", // this will fail if no users defined 
	          "params": {
	            "domain": "example.io"
	          }
	        }

	        {
	          "condition": "always",   // if not failed then proxy; add header X-EG-UserId=req.user.id 
	          "action": "proxy",
	          "params": {
	            "privateEndpoint": "backend"
	          }
	        }
	      ]
	    }
	  ]
	}


