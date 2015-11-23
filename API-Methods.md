This document will list currently implemented API endpoints. Given the current state of development, not all of them may have made their way to the master branch yet.

# How to Use
All API endpoints are accessible from `FIREFLY_SERVER/api/METHOD`.

If you aren't running your own server, `FIREFLY_SERVER` will be http://onfirefly.ws  
If you are running your own server, see [Running Firefly on Your Own](https://github.com/OsvaldoRosado/Firefly/wiki/Running-Firefly-on-Your-Own).

All endpoints make responses in the form `{success:boolean, data:any}`  
For successful responses, the data object typically follows a data type defined in [/shared/data-types.ts](https://github.com/OsvaldoRosado/Firefly/blob/master/shared/data-types.ts)

# Presentation Endpoints
###getPresentationFromID (GET)
    /api/getPresentationFromID/:id
This GET endpoint provides presentation info for a given presentation ID. 

The data payload is defined by the data type **FFPresentation**.

###uploadPresentation (POST) - AUTH REQUIRED
    /api/uploadPresentation
This POST endpoint generates a Firefly presentation from a presentation file (e.g. pptx).

This endpoint expects arguments name and presentation, where name is the name of the presentation to upload, and presentation is the actual file of the presentation.

This endpoint expects this data to be multipart/form-data encoded. On success, the generated presentation object will be returned. 

The data payload is defined by the data type **FFPresentation**.

# Login Endpoints
###login(GET)
    /api/login?redirect=URL
This GET endpoint will send the user's browser through the authentication process and then continue to the url given in the redirect parameter on success. The user account is retained in the user's browser through a session cookie. If login fails, the browser is redirected to the homepage.

###logout(GET)
    /api/logout
This GET endpoint will end any user sessions stored on the user's session cookie. This will also trigger a redirect to the homepage.

###getCurrentUserInfo(GET) - AUTH REQUIRED
    /api/getCurrentUserInfo
This GET endpoint will return information about the currently logged in user. If the user's browser is not authenticated, success will be false. This endpoint should be used for determining if the user is currently logged in.

The data payload is defined by the type **FFUser**.

#Presentation Instance Endpoints
###generatePresentationInstance(GET) - AUTH REQUIRED
    /api/generatePresentationInstance/:presid
This GET endpoint will generate a new instance or "showing" of a given presentation, for live synchronization with viewers.

The user must own the presentation given in order to generate an instance of it.

The data payload is defined by the type **FFPresentationInstance**.

###postCurrentState(GET) - AUTH REQUIRED
    /api/postCurrentState/:instanceid/:curslide/:curcontentid?
This GET endpoint will update the state of a given presentation instance. The content id parameter is optional but indicates some user-submitted content is currently on screen.

The user must own the presentation for the supplied instance given in order to use this endpoint.

There is no data payload for this method, the success variable will be true/false as necessary.

###getCurrentState(GET)
    /api/getCurrentState/:instanceid
This GET endpoint will retrieve the state of a given presentation instance. Live presentation viewers should poll this frequently.

There data payload is defined by the type **FFPresentationInstance**.

###generateShortInstanceURL(GET)
    /api/generateShortInstanceURL/:instanceid
This GET endpoint will generate a shortlink for viewers to preview a given presentation instance

There data payload is a URL on success.