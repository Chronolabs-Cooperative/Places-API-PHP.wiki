Welcome to the GeoSpatial + Locational Places Services API in PHP wiki!

Welcomes to Places API wikipage, this is to outline a couple of constraints, places an api which also utilises other api's like social networks as well as Google places for more places and definitions.

# Places API Key Constraints

The api key is a varchar(64) database field at maximum capacity of the key constraints, it in version 3.x.x is yyy:zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzz which:

    y = country code
    z = place, address, location key

It has an extended in larger database like angle, room, floor, item, but always allow for a alphabet with a colon character field length of 64 bytes, that 64 characters in length