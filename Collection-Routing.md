On November 7, we deployed **Collection Routing**, a feature that enables the creation of more than one collection page with unique URLs. The feature is in its early stages, and will likely change over time, so we are doing a controlled, limited rollout. Atavist’s Collection Routing makes it possible to create multiple URLs (e.g. my-organization.atavist.com/my-page, my-organization.atavist.com/another-page), map each to a specific _Collection Template_, and optionally to pass a set of data to it when it is rendered. A route is essentially a map from a URL to a controller. This feature can be used to create category pages that list projects by tag and even secondary pages like About Us and Terms of Service. 

###Requesting Access

To use this feature, you must first [request access from Atavist Support](mailto:support@atavist.com). After access has been granted, go to your [Settings > About page](https://atavist.com/cms/settings/about). Here you’ll see an area titled **Collection Routing**.

![](https://github.com/Atavist/developer/blob/master/images/cr_01.jpg)

###Creating Routes: The Basics

In the Collection Routing area, click the blue **+ Add** button to create a new route. There are four fields for every route: **_path_**, **_label_**, **_template_** and **_data_**.

**_Path_** defines the url of the route, similar to a story slug. If you were to set this field to “my-page” and the handle of our organization is “my-organization”, the full URL for this route would be http://my-organization.atavist.com/my-page. (Note that the domain would be different if you were using a CNAME). Paths should be lowercase and cannot contain forward slashes.

**_Label_** is a human readable description of the page. This field is available in an experimental navigation rendering feature, but is also useful as a way to keep track of collection routes.

**_Template_** allows you to select which _Collection Template_ will be used for the route. A single template could be used for all routes (including Atavist’s default _Collection Template_), but separate templates can be created as needed. For example, it may make sense to have different templates for the homepage, tag-based category pages, and an About Us page. 

**_Data_** allows unique data to be passed to the page at render time, allowing differentiation between multiple routes all using the same _Collection Template_. See below for more details.

###Using The Data Object: Arbitrary Data

The Data object can be used to pass in arbitrary data which is accessible in the _Collection Template_ through Mustache tags. Here is an example in which a single _Collection Template_ is used for multiple routes, each with a different title to display. 

1. Pick a custom key. Here we will use “custom_title.”
2. In the template HTML area, reference the key in a Mustache tag: ![](https://github.com/Atavist/developer/blob/master/images/cr_02.jpg)
3. On Settings->About, create a new route and define the custom key in the data object: ![](https://github.com/Atavist/developer/blob/master/images/cr_03.jpg)
4. Repeat step three for any routes needed, and each one will display a the value of custom_title when rendered.

###Using The Data Object: Request Parameters

The Data object can be used to allow Request variables to be passed through to the _Collection Template_. Add an array to your Data object named **request_params**. This should be an array of parameter names. For example:

```
{
  "request_params": ["search"]
}
```

This will allow URL query string parameters to be accessed and used in the template. In this example, if the URL were `https://myorg.atavist.com/my-search-route?search=My+Search+Term`, you could display it in the template with this:

```
<h1>{{search}}</h1>
```

And, display a loop of matching projects with this:

```
<ul>
{{#library search="{{= search =}}"}}
  <li><a href="{{url}}">{{{title}}}</a></li>
{{/library}}
</ul>
```

###Using The Data Object: Library Parameters

If you aren’t familiar with the basics of Collection Templates, including the library loop, please read this document first: http://help.atavist.com/developers:collections.

The Data object can also be used to pass in parameters to a _Collection Template’s_ library loops. This presents a problem, since library Mustache tags contain these parameters, and nested Mustache tagging in this case will fail. To get around this, library parameters should be added to a special object in the Data object named **library_params**. In the template, these parameters are referenced using {{= =}} syntax, instead of the usual {{ }} Mustache syntax. Here is an example in which a single _Collection Template_ is used by multiple routes, each of which displays only projects that have a particular tag assigned to them. 

1. In the template HTML area, define a library loop. Note the syntax of the tag variable: ![](https://github.com/Atavist/developer/blob/master/images/cr_04.jpg)
2. In the Data object for a route, define library_params, and add the tag parameter to it: ![](https://github.com/Atavist/developer/blob/master/images/cr_05.jpg)

The loop in this collection page should now display only projects with the “sports” tag assigned. 

###Collection Routes And Story Slugs

Every URL must be unique, so it stands to reason that collection routes can’t ever be the same as existing project URLs. Project URLs are settable on the main _Publish_ page. If a project had the URL “my-project” assigned, you would not be able to create a collection route with a route of “my-project,” and vice versa. 

###Special Case: The Root

A collection route can be created for your root collection: https://your-domain.atavist.com. To do this, create a normal route using this PATH: `{root}`. Note that if a root route exists, the template specified takes precedence over the `COLLECTION TEMPLATE` field defined outside of Collection Routing.

###Navigation Object

A navigation array is made available to collections containing all defined collection routes, including the home. This can be used to render navigation. Here is an example of an implementation of this feature:
![](https://github.com/Atavist/developer/blob/master/images/cr_06.jpg)