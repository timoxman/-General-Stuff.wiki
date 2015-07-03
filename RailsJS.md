Many ways to get interaction between JS and Rails

1. 
Javascript - `app/assets/javascripts/<entity>s.js`
```js
var url = '/locations/api'
  $.getJSON(url, function (data) {
    allMarkers = data
  })
```
Rails - `app/controllers/<entity>s_controller.rb
```ruby
  def api
    @locations = Location.all
    render json: @locations.to_json
  end
```