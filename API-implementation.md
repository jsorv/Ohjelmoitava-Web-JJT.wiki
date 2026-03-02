# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url       | Resource description  | Supported Methods  | Implemented |
|:------------------:|:--------------------:|:---------------------:|:------------------:|:-----------:|
|Locations           |api/locations/ |Collection of locations|     GET, POST      |     Yes      |
|LocationItem        |api/locations/location|Location information   |  GET, PUT, DELETE  |     Yes      |
|WeatherForecasts    |api/locations/location/forecasts/|Collection of forecasts|     GET, POST      |     Yes      |
|WeatherForecastItem |api/locations/location/forecasts/forecast|Forecast information   |  GET, PUT, DELETE  |     Yes      |
|WeatherReport       |api/locations/location/reports/|Collection of reports  |     GET, POST      |     Yes      |
|WeatherReportItem   |api/locations/location/reports/report|Report information     |    GET, DELETE     |     Yes      |
---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
Writing tests helped to spot errors. With location, errors consisted mostly of wrongly implemented imports / circular imports.

With forecasts there was a struggle with the datetime formats that was detected with the functional testing. At first the location parameter was missing from all the WeatherForecastItem methods.

The test coverage:

<img width="883" height="512" alt="image" src="https://github.com/user-attachments/assets/1a860ae0-1b22-411c-b48b-daedcd3d50e9" />

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

Addressability: Each resource has a clearly defined URI. For example,

/api/locations/<location_id>/reports/<report_id>/ 

represents an individual weather report.

Uniform interface: The API uses uniform HTTP methods to perform CRUD operations. Collections (such as WeatherForecasts) use GET and POST, items (such as WeatherForecastItem) use GET, PUT and DELETE. 

Statelessness: The API does not use sessions, does not store client-specific state, and does not depend on previous requests. Every request contains all necessary data in the URL and JSON body.

Connectedness: The API demonstrates connectedness through structured resource relationships and navigable URIs. Resources are hierarchically organized; for example, forecasts are nested under locations.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---
The API uses three converters.

The implementations are in utils.py.

The URL parameters are:
* /locations/<location:location>
* /forecasts/<forecast:forecast>
* /reports/<report:report>

Converters are used because they simplify the code in handlers, and as such, improve readability and correctness.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

Two JSON schemas are implemented.
The implementation is in models.py.

Location schema:

    def json_schema():
        """Returns the JSON schema for the Location model."""
        schema = {
            "type": "object",
            "required": [
                "country",
                "city",
                "latitude",
                "longitude",
            ],
        }
        props = schema["properties"] = {}
        props["country"] = {
            "description": "Name of location (country)",
            "type": "string",
        }
        props["city"] = {"description": "Name of location (city)", "type": "string"}
        props["latitude"] = {
            "description": "Geographic latitude",
            "type": "number",
            "minimum": -90,
            "maximum": 90,
        }
        props["longitude"] = {
            "description": "Geographic longitude",
            "type": "number",
            "minimum": -180,
            "maximum": 180,
        }

 The WeatherReport schema handles both reports and forecasts, and as such, forecast_time is not a required property:

    def json_schema():
        """Returns the JSON schema for the WeatherReport model."""
        schema = {
            "type": "object",
            "required": [
                "report_time",
                "temperature",
                "humidity",
                "wind_speed",
                "cloud_cover",
                "rain",
                "fog",
            ],
        }
        props = schema["properties"] = {}
        props["report_time"] = {
            "description": "The time the report was made",
            "type": "string",
            "format": "date-time",
        }
        props["forecast_time"] = {
            "description": "The time the forecast is for (only for forecasts)",
            "type": "string",
            "format": "date-time",
        }
        props["temperature"] = {
            "description": "Temperature in Celsius",
            "type": "number",
        }
        props["humidity"] = {
            "description": "Humidity percentage",
            "type": "integer",
            "minimum": 0,
            "maximum": 100,
        }
        props["wind_speed"] = {
            "description": "Wind speed in m/s",
            "type": "number",
            "minimum": 0,
        }
        props["cloud_cover"] = {
            "description": "Cloud cover percentage",
            "type": "integer",
            "minimum": 0,
            "maximum": 100,
        }
        props["rain"] = {"description": "Whether it is raining", "type": "boolean"}
        props["fog"] = {"description": "Whether it is foggy", "type": "boolean"}

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

# Use of AI

---

Jenna: I used ChatGPT. I had problems with date formats and AI provided a solution. (AI code marked in the code)

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|Making basic API structure|Teemu|4h| 
|Location resource implementation and tests|Teemu|10h|
|Editing wiki|Teemu|2h|
|Making table of resources|Jaakko|2h| 
|Project architecture modification|Jaakko|3h|
|Forecast resourece implementation and tests|Jaakko|8h|
|Init script fixes|Jaakko|1h|
|Writing documentation|Jaakko|1h| 
|report.py and model.py start |Jenna|3h|
|finishing report.py and model.py + test + writing|Jenna|5h|
||||



