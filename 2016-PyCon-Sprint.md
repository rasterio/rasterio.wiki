## Sprint Location: Outside Portland Ballroom 255

Round table by the windows in the hallway.

Mapbox is bringing mapping to the PyCon community sprints, June 2-4 in Portland, OR.

It's free! No conference pass is required to participate. Newcomers are welcome. Familiarity with Python and/or GIS and mapping concepts will be helpful. If you're attending the conference or are in Portland and interested in working on Python GIS and mapping projects, come spend an afternoon or three and help us build the nice GIS tools our community deserves.

The Rasterio project (see below) is our main focus, but we may also work on its dependencies and complementary  projects.

Home page for the community sprints: https://us.pycon.org/2016/community/sprints/.

We have an issue to track attendance and topics for the sprint at https://github.com/mapbox/rasterio/issues/659.

We're going to use a Slack channel to coordinate: https://pycon-geo-sprint.slack.com
Send an email to perry@mapbox.com and we'll get you an invite.

If you have any questions, don't hesitate to inquire there or email me directly: sean.gillies@gmail.com.

Between now and June 2 I'm reading https://us.pycon.org/2016/community/sprints/sprintprep/ and planning to make this a fun and productive sprint.

There will be lunch, snacks, Mapbox swag for participants (while supplies last), and dinner and sight-seeing (I hope!) after hours.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/fb/Lena_River_Delta_-_Landsat_2000.jpg/768px-Lena_River_Delta_-_Landsat_2000.jpg)

# Rasterio

Rasterio reads and writes geospatial raster datasets. It's designed to integrate with SciPy projects using ndarrays and with other open source GIS projects using formats like GeoJSON and GeoTIFF.

Resolving the issues that stand between us and a Rasterio 1.0 release is our main objective.

Notes on how to get started with Rasterio are here: https://github.com/mapbox/rasterio/blob/master/CONTRIBUTING.rst. 

## NOTE WELL: Rasterio is an extension module

Rasterio has extension modules written in C (and Cython). You will need a C compiler and some experience in building extension modules to make code contributions to Rasterio.

Attendees of the sprint have experience building Rasterio on Linux and OS X and will share that with newcomers that have not yet built Rasterio from source.  We have limited support to help onboard Windows users during the sprint (contact Brendan Ward: bcward@consbio.org for assistance - but not with *conda).

## Open Issues

https://github.com/mapbox/rasterio/issues

We're trying to gauge the level of effort for issues that we might try to close at the sprint.

- Beginner: https://github.com/mapbox/rasterio/issues?q=is%3Aopen+is%3Aissue+label%3Abeginner
- Intermediate: https://github.com/mapbox/rasterio/issues?q=is%3Aopen+is%3Aissue+label%3Aintermediate
- Advanced: https://github.com/mapbox/rasterio/issues?q=is%3Aopen+is%3Aissue+label%3Aadvanced

### Documentation

Rasterio's documentation source lives in `docs/` and is published at https://mapbox.github.io/rasterio/.
Improving the documentation will be a major task for the sprint.

See https://github.com/mapbox/rasterio/issues/592 for the publication process. Briefly:

```bash
(venv)$ pip install -e .[docs,s3,test]
(venv)$ cd docs
(venv)$ make html
(venv)$ python -m SimpleHTTPServer  # to test
(venv)$ ghp-import _build/html -m "New docs"
(venv)$ git push origin gh-pages
```