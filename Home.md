# rescuetime

The rescuetime gem provides a Ruby interface to the RescueTime Analytic Data API.

RescueTime data is detailed and complicated. The Analytic Data API is targeted at bringing developers the prepared and pre-organized data structures already familiar through the reporting views of www.rescuetime.com.

For more information about the development of rescuetime, please see our [development page](https://github.com/leesharma/rescuetime/wiki/Development). For information on how to contribute, please see our [contributing page](https://github.com/leesharma/rescuetime/wiki/Contributing).

* [Getting Started](#getting-started)
* [Specs](#specs)

## Getting Started

In order to use access your RescueTime data, you will need an API key. If you do not already have a key, , visit the [API key management page](https://www.rescuetime.com/anapi/manage).

Using the rescuetime gem is simple. Here is some example code using the rescuetime gem:

```ruby
require 'rescuetime'

@client = Rescuetime::Client.new(api_key: <YOUR_API_KEY>)

@client.activities          # Returns a list of activities, ordered by "rank"

@client.activities.class    # => Array
@client.activities.count    # => 41

@client.activities[0].class # => Hash
@client.activities[0]       
# => {   
#       :rank=>1, 
#       :time_spent_seconds=>5307, 
#       :number_of_people=>1, 
#       :activity=>"github.com", 
#       :category=>"General Software Development", 
#       :productivity=>2
#    }
```

## Specs

(To see specs locally, download the gem and run `rake` or `rspec spec`.)

* Rescuetime has a version number
* `Rescuetime::Client` exists
* `Rescuetime::Client#api_key?` returns existence of api key
* `Rescuetime::Client#api_key=` overwrites api key
* `Rescuetime::Client#activities` returns list of activities
  * `restrict_kind: 'overview'` restricts activity detail to overview
  * `restrict_kind: 'category'` restricts activity detail to category
  * `restrict_kind: 'activity'` restricts activity detail to activity
  * `restrict_kind: 'productivity'` returns productivity report
  * `restrict_kind: 'efficiency'` returns efficiency report (only valid with by: 'time')
