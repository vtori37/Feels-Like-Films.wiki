IMDB API used for the project is called with the following URL:
     "https://imdb-api.com/API/AdvancedSearch/[APIKEY]?title_type=feature&genres=[genres]&count=4"

AdvancedSearch endpoint is utilized over other endpoints in the API from IMDB because it allows additional filter content, like genre.

[APIKEY] is where the API Key, provided with an IMDB account is attached so that requests can be completed.

Query Parameters
title_type=feature: filters results from IMDB to only display feature movies (otherwise things like TV shows will appear).
genres=[genres]: filters results based on the desired genres. This is where the genre input is added for the project to generate the main movie listings.
count=4: count limits the number of returned results to 4

Genres: (list of all available genres)
* Action     * Adventure     * Animation     * Biography