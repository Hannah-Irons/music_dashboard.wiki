# Learning notes for Music Data Dashboard

objective: learning a pipe line, requesting data from an api, displaying it in a dashboard - interactive plots in the front end.

### Sequence of events

_Web_: index.html displays a search box with a button labelled "get info" and the app.css provides style details for the search bar.
```html
  <div class="search__bar">
    <form onsubmit="return false;">
      <label for="Artist name"></label>
      <input id="artist" type="text" name="artist">
      <button onclick="getArtistInfo()">Get info</button>
    </form>
  </div>
```

**User enters the name of an artist and clicks the 'get info' button**

The artist name is collected and turned into a value that can be used in the various requests to the LastFM API. The app.js script forms the request with the artist name as the parameter and forms a series of fetch requests to hold the call back responses for Artist info; Album info and Track info.

```js
function getArtistInfo() {
  cleanUI();
  var artist = document.querySelector('#artist').value;
  artist = artist.replace(' ', '+');
  var req = new Request(
    `${server}/artist/info?artist=${artist}`,
    {
      method: 'GET',
    }
  );
  
  // the response is a call back from the fetch request
  fetch(req).then(response => {
    populateArtistInfo();
    getTopAlbumsInfo();
    getTopTracksInfo();
    document.querySelector('.spinner').style.display = 'none';
    document.querySelector('.artist__info').style.display = 'flex';
    return response.json();
  });
}
```
The following routes for populateArtistInfo(), getTopAlbumsInfo() and getTopTracksInfo() are defined in app.py, these are the API end points, each method is given as a GET because each route is retrieving information and returning it as a response. 

```py
# example using Artist biography
@app.route('/artist/bio', methods=['GET'])
@cross_origin() 
def getArtistBio():
  return state.artist_bio
```
The back end of the application is built using python and contains app.py, lastfm.py and state.py. As said, app.py sets the routes, lastfm.py contains the API credentials and request headers for the lastFM API. Using these details it defines its requests to the API for artist info, top album info and top track info and expects the responses in json format. Each request to the API requires a method and set of parameters, which are described by lastFM.

```py
# get_artist_info
def get_artist_info(artist):
  params['method'] = 'artist.getinfo'
  params['artist'] = artist
  response = requests.get(url, headers=headers, params=params).json()
  mbid = response['artist']['mbid']
  state.artist_image_url = getImageUrl(mbid)
  state.set_artist_info(response)
  return response
``` 
The state.py script wrangles the response data by initialising the variables to populate the responses and making them global. For the album and track data the data needs to be extracted as key value pairs and the actual plotting is down in the front end. For information like artist_bio or recommend_similar, which are pure strings the function is as follows;

```py
def set_artist_info(response):
  global artist_name, artist_bio, recommend_similar_1, recommend_similar_2, recommend_similar_3
  artist_name = response['artist']['name']
  artist_bio = response['artist']['bio']['summary']
  recommend_similar_1 = response['artist']['similar']['artist'][0]['name']
  recommend_similar_2 = response['artist']['similar']['artist'][1]['name']
  recommend_similar_3 = response['artist']['similar']['artist'][2]['name']
```
The data is extracted using the header chain down the JSON response and for the similar artist recommendations just picks out the first three names. 
Now that we have all the responses saved in global variables the front end javascript will populate the objects that the index.html is looking for, with the app.css setting their styles and parameters i.e font sizes, margins maximum heights or widths for images etc.

```js
// example using the artist name
function populateArtistInfo() {
  // Get artist name
  fetch(`${server}/artist/name`)
    .then(response => {
      return response.text();
    })
    .then(data => {
      document.querySelector('#artist-name').innerHTML = data;
    });
``` 
and ('.' for individual items, and # for whole classes) 
```css
.artist__name {
  font-size: 38px;
  margin-bottom: 10px;
}
```
The app.js also handles the plotting of the Top listened to albums and Top listened to tracks and for this dashboard d3 package was used. 
