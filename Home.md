# rescuetime

The rescuetime gem provides a Ruby interface to the RescueTime Analytic Data API.

RescueTime data is detailed and complicated. The Analytic Data API is targeted at bringing developers the prepared and pre-organized data structures already familiar through the reporting views of www.rescuetime.com.

## Specs

(To see specs locally, download the gem and run `rake` or `rspec spec`.)

* **Rescuetime** has a version number

* **Rescuetime::Activities***#activities* returns list of activities

* **Rescuetime::Client** exists
* **Rescuetime::Client***#api_key?* returns true if the api key is present
* **Rescuetime::Client***#api_key?* returns false if the api key is not present
* **Rescuetime::Client***#api_key=* overwrites api key