# PoGoGPXService REST Web Service Interface

The PoGoGPXService API allows you to generate GPX files for Pokemon Go Quests in NYC on the fly. These files can then be updated into any GPX reader of your choice in order to map out whichever Pokestops you need while you're in The Big Apple.

Since the API is based on REST principles, it's very easy to maneuver. You can use your browser to access URLs, and you can use pretty much any HTTP client in any programming language to interact with the API.

## Base URL
All the URLs referenced in the documentation have the following base:

>https://pogo-gpx-service.herokuapp.com/

## Supported Calls

# 1. Coordindates in a GPX file.

>https://pogo-gpx-service.herokuapp.com/gpx/quests/{pokedexNumber}/

_pokedexNumber_ will need to be replaced with a valid PokemonGo Pokedex entry number.

>https://pogo-gpx-service.herokuapp.com/gpx/quests/147/

The above API call will generate a GPX file of locations with Pokestops that gives quests that reward a Dratini (Pokedex #147).

# 2. Coordinates as a plain text list.

>https://pogo-gpx-service.herokuapp.com/txt/quests/{pokedexNumber}/

Example of a return.

>40.575147,-73.965147<br>
40.743076,-73.913848<br>
40.832665,-73.935788<br>
40.728849,-73.876379


