# ## Open Source documentation
## About us
Lakeer is focused on making Indian cities more equitable through data-driven and inclusive urban governance. At the heart of our work is our open-source tool, CitySight, which is a user-friendly map visualization of quality of life in cities based on data from public and private sources. We open-sourced it for other civil society organizations and academics interested in urban governance policy-making and advocacy; though anyone is welcome to use it.
We built the first version of CitySight for the city of Hyderabad in India with a focus on the indicators shown below. It can be customized to any indicator that has location data.

**[Embed metrics screenshot here - sending separately]**

The key features of CitySight's current build are -
1. Build map overlays to understand complex, interconnected urban issues
2. Carry out basic geospatial analytics operations - buffers, differences, heatmaps

Features/complimentary products that are in pipeline and likely to be released by June 2019 include -
1. A QGIS plug-in to directly upload geospatial data from QGIS to CitySight
2. A publication platform to tell data and map-based stories integrated with CitySight for map-embedds and with (potentially) SuperSet for other types of charts and graphics
CitySight's first build was supported by N/Core & Cisco, as well as personal donations from its founding team (Dipika & Varun). The Government of Telangana is the first user - specifically the Department for Municipal Administration and Urban Development. N/Core & Cisco continue to support it, and the Chintugudiya Foundation's Tech4Dev program is a new supporter for the June 2019 releases. We're grateful to Commutatus and Soft Corner for their technical work on this, and to Amazon's AWS Activate Program which we accessed thanks to their tie-up with our accelerator N/Core.

We're always interested in hearing feature requests/collaboration ideas. Write to dipika@lakeer.org to get in touch.

## The Platform
### Definitions
1. **Metric**
An individual dataset is called a metric. E.g. a list of bus stops, the map of all railway lines and so on.
2. **Boundary**
A border or line that divides different administrative areas of the city. In India, cities are run by multiple government agencies such as the municipality, the water works & sanitation department etc. Each of the agencies has different jurisdictions within the same city, and different ways of dividing-up the city. CitySight helps to analyze Metrics across multiple Boundaries.
Boundaries are useful while running analytical operations such as heatmap and difference.
3. **Buffer Radius**
Let's call this "Buffer" instead and have "buffer radius" be a sub-set of that definition?
Buffer - In CitySight, Buffers are a type of analytical operation that can be carried out on point Metrics. Point Metrics represent nonadjacent features and to represent discrete data points with only one latitude and longitude attitribute. Examples include locations of schools, locations of bus stops etc. The Buffer operation creates a circle around each point of a Metric. "Buffer Radius" helps to specify the radius of the circle which can range from 0.5km to any outer limit. Buffer function can help to understand which parts of a given city are within a specific access/impact radius of a given point Metric.
Example - Buffer function can be used to understand what parts of the city are within walking distance of a public bus stop. Add bus stop Metric and add a Buffer with Buffer Radius 0.5km. The parts of the city within 0.5km will be highlighted on the map dashboard.
4. **Difference layer**
A Difference Layer is the opposite of Buffer analysis on CitySight. It helps to visualize which areas of a given city are outside the Buffer of a given point Metric.
5. **Heatmap**
A Heatmap can be created to count the density of Point Metrics within a given Boundary. This analytical operation counts the number of points within each sub-division of a given boundary. It generates a colored map where the color changes across the boundary based on the number of points within each boundary file. For more technical information on how Heatmaps are generated see the definition of Chloropleth on GIS Wiki and of the "Count Points in Polygon" function in QGIS documentation

### The Dashboard

The following are visible when we land on the dashboard 

1. List of Recommended Analysis - These is the list of Analysis which are recommended by the Admin of the platform
2. List of the Personal Analysis - These are basically the list of Analysis which the user can create. 
3. List of Available metrics - This is the list of metrics that are available on the system that the users can use for their analysis

### Analysis Page

This is the page where the user can create and view the analysis they create. This page consists of the following

1. Map - Powered by Google maps
2. Navigation panel 
3. Legend section
4. Save metric 
5. Share 

## Types of Analysis

- What is an Analysis?

    An Analysis is a group of metrics that viewed together help to understand quality of life issues, and prioritize action areas. Analysis can be created by users by adding multiple metrics, performing different analytics operations, and saving for later viewing.
    Each Analysis can be saved with a title such as "Zero Hunger" and a description such as "Overview of all govt schemes and services being run to provide affordable food to low-income citizens such as Rs.5 meal canteens and fair price shops."

- Different types of analysis on the platform
    - Recommended Analysis

        They are state or city-prioritized analysis that require collaboration across multiple departments. These types of Analysis can be created by any user and appear at the top of every user's dashboard. A analysis can be categorized as "Mission-Mode" by admin from the Heroku boilerplate.

    - Private Analysis

        Personal Analysis are created by individual users based on their own priorities and only appear on that specific user's dashboard. All Analysis when first created are Personal Analysis. Admin can convert a Personal Goal to a Recommended Analysis from the Heroku boilerplate.
