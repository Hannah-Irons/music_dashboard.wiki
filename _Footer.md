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

### Plotting a sortable bar chart with d3

The graph(s) will load with the x-axis data - album or track name, alphabetically with bars representing the playcount per album or track. Each graph has a form available to the user as a drop down menu in which they can activate a sorting event. The options for sorting are going to be defined by data in the key value pairs.

```js
const options = [{
     label: 'Alphabetical',
     value: (a, b) => d3.ascending(a.album, b.album)
   },
  {
     label: 'Playcount, ascending',
     value: (a, b) => a.playcount - b.playcount
   },
  {
     label: 'Playcount, descending',
     value: (a, b) => b.playcount - a.playcount
   }
 ];
``` 
We can then use html inside the javascript to create the sorting form and map the above labels to it.

```js
  var template = document.createElement('template');
  var html = `
  <form>
    <select name=i>
      ${options.map(o => `
        <option value="${o.label}">
          ${o.label}
        </option>
      `)}
    </select>
  </form>`;
      html = html.trim();
  template.innerHTML = html;

  var form = document.querySelector('.charts__album__options').appendChild(template.content.firstChild);

``` 
where '.charts__album__options' is the placement for the form in the index.html.

Populating variable chartData from the dictionary
```js
  albums = Object.keys(data);
  chartData = [];
  albums.forEach(n => {
    var albumData = {
      'album': n,
      'playcount': data[n]
    };
    chartData.push(albumData);
  });
```
d3 creates a svg image first by setting its attributes like width and height etc, the margin variables are defined as constants in the code.
```js
  var svg = d3.select('.charts__albums')
    .attr('width', width + margin.left + margin.right)
    .attr('height', height + margin.top + margin.bottom)
    .append('g').attr('transform', `translate(${margin.left}, ${margin.top})`);
```  
The axis and axis scales then needs to be defined, the x axis being the names of the albums or tracks uses d3.scaleBand() and the text needs to be translated and rotated for readability. The y axis which represents the playcount is a linear scale and uses d3.scaleLinear and it searches for the highest playcount to scale the maximum height of the bars.

```js
  // define x axis scale/ticks
  var x = d3.scaleBand()
    .domain(chartData.map(d => d.album))
    .range([0, width])
    .padding(0.1);

  // store reference to x axis in a variable
  var xAxis = svg.append('g')
    .attr('transform', `translate(0, ${height})`)
    .call(d3.axisBottom(x));

  // break method chaining so we don't store a selection of text elements
  xAxis
    .selectAll('text')
    .attr('transform', 'translate(-10,0) rotate(-45)')
    .style('text-anchor', 'end');

  var y = d3.scaleLinear()
    .domain([0, d3.max(chartData, d => {
      return d.playcount;
    })])
    .range([height, 0]);

  svg.append('g')
    .attr('class', '.yaxis')
    .call(d3.axisLeft(y));
```
The next step is to cycle through the data and assign a rectangle, style, name and associated height and width to each pair of data in chartData.
```js
svg.selectAll('rect')
  .data(chartData)
  .enter() // enters a loop over the data
  .append('rect')
  .style('fill', 'orange')
  .attr('x', d => x(d.album))
  .attr('y', d => y(d.playcount))
  .attr('height', d => {return height - y(d.playcount);})
  .attr('width', x.bandwidth);
```

This is the construction for the svg image as it is displayed when the page first loads with an artist's data. It's ordered to alphabetical to album or track name and LastFM returned the top 50 of each category. The user then has an option to select a different order from the drop down form for each graph. This activates a sorting event and in the code there is an event listener on the form. 

**User selects Playcount descending **

The event listener 'onchange' in app.js takes the descending option from 'form.i.selectedIndex' and its definition from above to resort the data. 'call' replots it, and the x axis labels for album title need to be moved to the new order as well. Transition shows the animation of the data rectangles and titles being moved and the whole set of instructions are placed in a short setTimeout() to allow half a second for the data to be sorted. 

```js
     form.onchange = () => {
        setTimeout(() => {
          svg.selectAll('rect')
            .sort(options[form.i.selectedIndex].value)
            .call(rects =>
              x.domain(rects.data().map(d => d.album))
            )
            .transition()
            .duration(500)
            .attr('x', d => x(d.album));

          // transition the x axis to reflect the new data:
          xAxis.transition().call(d3.axisBottom(x));
        }, 500);
```
The user will observe the visual animation of the graph reordering to their request. 