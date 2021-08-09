# Learning notes for Music Data Dashboard

## objective: 

The purpose of this project is for me to learn the data pipeline in creating a data dashboard that displays data from an open source API with the requirements that at least one graph is plotted in the front end and can be interacted with by the user and the back end is build using python.

I have chosen to use LastFM as my open source API as it is well documented on their website in what information is available and which methods to use to retrieve it. All I needed to do was to create an account with them to receive an API key which is hard coded and there isn't a need to use encryption.  

The lay out of the dashboard is very simple and contains a search field for the user to interact with and, when data has been returned, it will display the artist, with image, a summarised biography and a handful of similar artist names as a music recommendation. Underneath that it will display two bar charts of top listened to albums and tracks for the artist searched with an option for the user to sort these graphs.  

The following documentation is mostly for my own reference and will describe sequence of events from when a user initiates a search by typing in an atrist's name and using the "get info" button. I will use example of code blocks to follow an example of data being retrieved and displayed.  

## Sequence of events

The application will run on your local server with port 5000. Open a brower to the server and run the app.py locally on your machine to spin up the server and display the search field on the application.

### Initiate a search for an artist details

The front end of the application is provided by the index.html, app.css and app.js. The index.html displays a search box with a button labelled "get info" and the app.css provides style details for the search bar.

```html
  <div class="search__bar">
    <form onsubmit="return false;">
      <label for="Artist name"></label>
      <input id="artist" type="text" name="artist">
      <button onclick="getArtistInfo()">Get info</button>
    </form>
  </div>
```

_**User enters the name of an artist and clicks the 'get info' button**_

The artist name is collected and turned into a value that can be used in the various requests to the LastFM API. The app.js script forms the request with the artist name as the parameter and forms a series of fetch requests to hold the call back responses for Artist info; Album info and Track info.

```javascript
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

```python
# example using Artist biography
@app.route('/artist/bio', methods=['GET'])
@cross_origin() 
def getArtistBio():
  return state.artist_bio
```

### The python back end - Sending the request and wrangling the response

The back end of the application is built using python and contains app.py, lastfm.py and state.py. As said, app.py sets the routes, lastfm.py contains the API credentials and request headers for the lastFM API. Using these details it defines its requests to the API for artist info, top album info and top track info and expects the responses in json format. Each request to the API requires a method and set of parameters, which are described by lastFM.

```python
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

```python
def set_artist_info(response):
  global artist_name, artist_bio, recommend_similar_1, recommend_similar_2, recommend_similar_3
  artist_name = response['artist']['name']
  artist_bio = response['artist']['bio']['summary']
  recommend_similar_1 = response['artist']['similar']['artist'][0]['name']
  recommend_similar_2 = response['artist']['similar']['artist'][1]['name']
  recommend_similar_3 = response['artist']['similar']['artist'][2]['name']
```
The data is extracted using the header chain down the JSON response and for the similar artist recommendations just picks out the first three names. 

### Displaying the response

Now that we have all the responses saved in global variables the front end javascript will populate the objects that the index.html is looking for, with the app.css setting their styles and parameters i.e font sizes, margins maximum heights or widths for images etc.

```javascript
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

```javascript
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

```javascript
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

**User selects Playcount descending!**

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

_Below is a sequence diagram demonstrating the flow of data through the stack_

![](https://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTXVzaWMgRGF0YSBEYXNoIFN0YWNrCgoKYWN0b3IgVXNlcgpOb3RlIG92ZQAJBjogSSB3YW50IGRhdGEgb24gYW4gYXJ0aXN0ClVzZXIgLT4gV2ViOiBTZWFyY2ggZm9yABcIV2ViIC0-IFB5dGhvbiBBUEk6IGdldEEANwVJbmZvAF4LABgMQ3JlYXRlIHJlcXVlc3QgdG8gTGFzdEZNIEFQSSAKAEQKIC0-AA8LAFcFXwCBEwZfaQBQDgAaDFJldHJpZXZlAIE9ByBkZXRhaWxzCgBZCwCBJQ9KU09OIHJlc3BvbnNlAIEfFQogICAgUG9wdWxhdGUgc3RhdGUgd2l0aABcCACBCgUgICAgRXh0cmFjdCBuYW1lLCBiaW8gYW5kIG1iaWQKZW5kIG5vdGUAgVIPAIMqBUJyYWluejogR2V0AIEuCWF0YQCDHgsAGg0AgVkKbHRlcm5hdGUgaW1hZ2Ugc291cmNlcwoASgsAgU8eAIJfDldpa2lEYXRhAIEDBlAxOAB2EAAXCgoAgl4JVVJMIG9mACUJIAoAhBcKAEwFIHBhZ2UAgXQKAFwIAIQpEEltYWdlVVJMAIEDEGViAIMHGgCFEgVSZW5kZXIAgXoHYW5kAIMHDQCFDBdUb3BBbGJ1bXM7AAcHVHJhY2tzAIRiTmcAg0MKAGgFLwBgBQCEJgYAhScUAIJNBgCFLwoAgR0FAIRWBSAodG9wIDUwKQATEABICgAZCgCEXwkAhUonAIdMBQCCCAYAgRwGAIFxFgoAhWsUAIEdBm5hbQCCdAZwbGF5Y291bnQ7CmFuZACBFwcADBIAhXMYAINLIQpkMyBjAIg4BXMgYSBmb3JtAIkJBXNvcnRpbmcAhi0GZDMgcgCEDQVzIHN2ZyBncmFwaACGGAZzAIZ5CgCJSRBsZWN0AEIFIG9wdGlvbgCEVBBkMwBgBXMAih0GYW5kIHJlAF4IAFcLCg&s=magazine)