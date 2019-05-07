**Framework**
* Vue JS version 2.6.8

**Notable Packages**
* bootstrap-vue
* jquery
* vue-color
* vue-context-menu
* vue-multiselect
* vue-router
* vue2-google-maps
* vue-draggable
* vuex


**Setup**

Installation is very simple, You will have to clone the project first. Then

```
npm install
```

To run the server in the development

```
npm run serve
```


Note:

* Make sure the `.env.development` file has the proper local URL.

**Google Map API**

Entire analysis can be created on google map. Some of the features that we used are

* For loading boundary [loadGeoJson](https://developers.google.com/maps/documentation/javascript/datalayer) is used.

* For loading [markers](https://developers.google.com/maps/documentation/javascript/markers) `GmapMarker` component of vue2-google maps is used.

* For loading [polygon](https://developers.google.com/maps/documentation/javascript/examples/polygon-simple) `gmap-polygon` component of vue2-google maps is used.

* For loading [polyline](https://developers.google.com/maps/documentation/javascript/examples/polyline-simple) `gmap-polyline` component of vue2-google maps is used.

* For loading [info window](https://developers.google.com/maps/documentation/javascript/examples/infowindow-simple) `gmap-info-window` component of vue2-google maps is used.

### Deployment Instructions

Now all we need to deploy to Heroku is:

```
git push heroku master
```

Alternatively this can be automated from the heroku dashboard, when ever pushed to staging this deployment triggers.