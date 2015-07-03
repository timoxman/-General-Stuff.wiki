Many ways to get interaction between JS and Rails

####Option 1 - pass data from Rails -> JS
Rails - `app/controllers/<entity>s_controller.rb`
```ruby
  def api
    @locations = Location.all
    render json: @locations.to_json
  end
```
Javascript - `app/assets/javascripts/<entity>s.js`
```js
var url = '/locations/api'
  $.getJSON(url, function (data) {
    allMarkers = data
  })
```

####Option 2. - Use URL parameters, pass data from JS --> Rails
  * only allows you to pass to the new page and not the create page

Javascript - `app/assets/javascripts/<entity>s.js`
```js
window.open("/locations/new?posa=" + marker.position.A + "&posf=" + marker.position.F + "&address=" + result + "&film=" + film, "_self")
```
Ruby
```ruby
def new
    @location = Location.find(params[:location_id])
    @scene = Scene.find(params[:scene_id])
    @current_visits = Visit.where("scene_id = ?", params[:scene_id]).all
    @visit = Visit.new
    @movie = @scene.movie.name
    # raise params[:scene_id]
    if params[:scene_id] == 0
      raise "go off and create a movie, location and scene"
    end
  end
```