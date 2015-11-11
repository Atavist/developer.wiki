On November 7, we deployed Collection Routing, a feature that enables the creation of more than one collection page with unique URLs. The feature is in its early stages, and will likely change over time, so we are doing a controlled, limited rollout. Atavist’s Collection Routing makes it possible to create multiple URLs (e.g. my-organization.atavist.com/my-page, my-organization.atavist.com/another-page), map each to a specific _Collection Template_, and optionally to pass a set of data to it when it is rendered. A route is essentially a map from a URL to a controller. This feature can be used to create category pages that list projects by tag and even secondary pages like About Us and Terms of Service. 

###Requesting Access

To use this feature, you must first request access from Atavist. After access has been granted, go to your Settings->About page (https://atavist.com/cms/settings/about). Here you’ll see an area titled “Collection Routing.”

##Creating Routes: The Basics

In the Collection Routing area, click the blue “+ Add” button to create a new route. There are four fields for every route: _path_, _label_, _template_ and _data_.

_Path_ defines the url of the route, similar to a story slug. If you were to set this field to “my-page” and the handle of our organization is “my-organization”, the full URL for this route would be http://my-organization.atavist.com/my-page. (Note that the domain would be different if you were using a CNAME). Paths should be lowercase and cannot contain forward slashes.

_Label_ is a human readable description of the page. This field is available in an experimental navigation rendering feature, but is also useful as a way to keep track of collection routes.

_Template_ allows you to select which _Collection Template_ will be used for the route. A single template could be used for all routes (including Atavist’s default _Collection Template_), but separate templates can be created as needed. For example, it may make sense to have different templates for the homepage, tag-based category pages, and an About Us page. 

_Data_ allows unique data to be passed to the page at render time, allowing differentiation between multiple routes all using the same _Collection Template_. See below for more details.

##Using The Data Object: Arbitrary Data

The Data object can be used to pass in arbitrary data which is accessible in the _Collection Template_ through Mustache tags. Here is an example in which a single _Collection Template_ is used for multiple routes, each with a different title to display. 

Pick a custom key. Here we will use “custom_title.”
In the template HTML area, reference the key in a Mustache tag: 