Many ways to get interaction between JS and Rails

####Option 1. - pass data from Rails --> JS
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
  * only allows you to pass to the `new` page and not the create page

Javascript - `app/assets/javascripts/<entity>s.js`
```js
window.open("/locations/new?posa=" + marker.position.A + "&posf=" + marker.position.F + "&address=" + result + "&film=" + film, "_self")
```
Ruby
```ruby
 def new
    #variables collected from the params
    lat = params[:posa]
    lng = params[:posf]
    address = params[:address]
    location = Location.create(latitude: lat, longitude: lng, address: address, user_id: current_user.id)
    film = params[:film]
end
```