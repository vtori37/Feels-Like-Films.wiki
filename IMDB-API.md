## IMDB API Documentation
https://imdb-api.com/api/#Search-header

## API URL
IMDB API used for the project is called with the following URL:  
"https://imdb-api.com/API/AdvancedSearch/[APIKEY]?title_type=feature&genres=[genres]&count=4"

AdvancedSearch endpoint is utilized over other endpoints in the API from IMDB because it allows additional filter content, like genre.

[APIKEY] is where the API Key, provided with an IMDB account is attached so that requests can be completed.

## Query Parameters  
**title_type=feature**:  
filters results from IMDB to only display feature movies (otherwise things like TV shows will appear).

**genres=[genres]**:  
filters results based on the desired genres. This is where the genre input is added for the project to generate the main movie listings.

**count=4**:  
count limits the number of returned results to 4.

## Genres
(list of all available genres; bold genres indicate the ones used to match the 9 weather conditions)
* **-Action-**
* Adventure
* Animation
* Biography
* **-Comedy-**
* **-Crime-**
* Documentary
* **-Drama-**
* Family
* Fantasy
* Film-Noir
* Game-Show
* History
* **-Horror-**
* Music
* Musical
* **-Mystery-**
* News
* Reality-TV
* **-Romance-**
* **-Sci-Fi-**
* Sport
* Talk-Show
* **-Thriller-**
* War
* Western

The genres selected were based on the top popular genres from IMDB.

## API Data Output  
The API returns an object which nests a few items, specifically we're interested in the results array.  
If "data" is set as the return variable, the object can be called with the following:  
"data.results[i]" where "i" indicates which result you want to pull.

For the specific parameters used in the project, it uses the following:  
"data.results[i].image"  = movie poster  
"data.results[i].title"  = movie title  
"data.results[i].genres"  = all genres attached to the movie  
"data.results[i].plot"  = movie description/plot
