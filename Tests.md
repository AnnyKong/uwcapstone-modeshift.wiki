## Map-Tests
[Map Test](https://annykong.github.io/test-map/) |
[Map Test Repo](https://github.com/AnnyKong/test-map)

### Instructions to use your GoogleMap API key
- Get your own key [here (Get Google API Key)](https://developers.google.com/maps/documentation/javascript/get-api-key).
- And then, in `test-map/docs/index.html`, substitute `replacekey` in the code below with the API key you got from the previous step.
  ```
  <script  id="google" async defer
           src="https://maps.googleapis.com/maps/api/js?key=replacekey&callback=initMap"
  async defer></script>
  ```