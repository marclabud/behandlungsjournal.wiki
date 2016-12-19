#  Performance Optimization
[Performance Optimization](https://github.com/marclabud/behandlungsjournal/wiki/Design) by performance design

# Offline mode
[Offline mode](https://github.com/marclabud/behandlungsjournal/wiki/Design) by offline design

# Web Content Accessibility Guidelines
We implemented all Forms aligning to the Web Content Accessibility Guidelines  (WCAG) 2.0
* [Example: bhjournal-detail](https://github.com/marclabud/behandlungsjournal/blob/master/src/app/bhjournal/bhjournal-detail/bhjournal-detail.component.html)

# SEO
* We analyzed our app with https://www.google.com/webmasters/tools/home
* We added keywords in Meta tag of index.html

# User Experience (UX)
* Fluides and responsive Design by Flex and bootstrap
* Providing a [*Get Started*](http://behandlungsjournal.sloppy.zone/getstarted) site

# Documented Usability Test
* [Useability Test](https://github.com/marclabud/behandlungsjournal/wiki/UX-Test) with 3 Testpersons

# Distributed Webpage by Docker
[Distributed webpage](http://behandlungsjournal.sloppy.zone) by Docker on http://behandlungsjournal.sloppy.zone

# Swagger API
* [REST API](https://github.com/marclabud/behandlungsjournal/wiki/REST-API) for service layer
* [Swagger Ui](https://github.com/marclabud/behandlungsjournal/wiki/Swagger-Ui) for online documentation
* [Backend Mock](https://github.com/marclabud/behandlungsjournal/wiki/Mock-Backend:-Swagger-server) with swagger-server

# Special APIs
* [Date](https://github.com/marclabud/behandlungsjournal/wiki/Dates) for date handling client and server side
* [RBAC](https://www.npmjs.com/package/rbac-a) for Role Based Access Control

# Test data loader
* We implemented a [generic test data loader](https://github.com/marclabud/behandlungsjournal/blob/master/server/test/testdata.loader.ts) to reload test data from cratch

# Testing with different browsers and devices
Our app has been tested also with different browsers and devices:
* **Browser**: Chrome, Firefox, Safari and IE (always latest version). With IE Edge we had sometimes problems on localhost (assumption: CORS) but on http://behandlungsjournal.sloppy.zone it runs just fine.
* **Virtual devices**: tablet and smart phone
* **Real devices** tested on http://behandlungsjournal.sloppy.zone: Samung Galaxy S7 (Android 6.0.1), Ipad, Sony Xperia (Android 6.x)

