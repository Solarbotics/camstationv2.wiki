# Outline
Kevin's __main__.py does (in order as read thru the file):
* Sets up each submodule, checking for errors, logging them
* Starts up a webserver
* Prepares USB conns (for scale)
* _resources_dir_ - **No idea**
* _get_cli_arguements_ - Prepares CLI invocation
* _enumerate_images_ - Checks for existing images
* _lookup_sku_ - Polls database for required SKU/Item data
* _handler_hid_ - **No idea**
* _handler_shutdown_ - Handles shutdowns gracefully
* _capture_image_ - Captures images from specified cam to specified destination
* _get_cameras_ - Enumerates the connected cameras
* _get_scale_ - Enumerates the scale as connected
* _tare_scale - self explanitory
* _capture_weight_ - async lookup/display to webpage the active scale load
* _record_ - create json string of sku, metadata, path, cameras, pool (**pool**?)
* _Classes_ for:
    * Broadcast Handler
    * RecordHandler
    * SearchHandler
    * ScaleHandler
    * RestartHandler


***
# By Dave:
camstationv2.py - The first pass to recreate the functionality of __main__.py

## CAMERA - Camdata.py
Successfully connects to and captures using the DSLR

    * ToDo: Streamline the enumeration of cameras
    * ToDo: Add CSI PiCamera interface for under-view

## SCALE - Test series
Working on recreating the __main__.py functionality using the "test" code. We've replaced the USB HID interface with a serial interface to the Sparkfun Openscale load-scale interface. I have testindex reading and reporting back the scale data when "testserver.py" is run
* testindex.html
* testserver.py
* testerialworker.py
* testmain.js

## SCANNER - to do
## LOOKUP - to do

## Next to do
1. Well, if you wanna do a small task, go and integrate Picam into the camera module
1. Bigger task - write/adapt the database lookup 
1. Start figuring out the JSON data assembly and how you wanna record the information.