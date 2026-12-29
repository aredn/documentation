================
Network Modeling
================

As you design your AREDN® network it is often helpful to estimate ahead of time whether a node or link might accomplish your goals for the network. One way to get this information is to use computer modeling programs that predict the performance of RF devices. There are many types of computerized tools that you can use, ranging from relatively expensive commercial software to freely available open source programs. You should select and become familiar with the tool that best fits your aptitude, experience, and budget.

In this section some free tools will be used to illustrate how to determine your network's available paths and overall coverage. Keep in mind that a computer modeling tool only provides a prediction and does not guarantee that two sites will be able to communicate when actually deployed.

Path Profiles and Coverage
--------------------------

**Path profiles** are very helpful for determining whether a link between two nodes will have clear line of sight and acceptable signal levels. In order to create a path profile you will need to have the following information for both of your node endpoints:

- Latitude and Longitude
- Antenna :abbr:`AGL (height Above Ground Level)`
- Frequency
- Transmit Power
- Line Loss
- Antenna Gain
- Receiver Sensitivity

Most computer modeling software will be able to estimate the link characteristics given this information.

VE2DBE's Radio Mobile
+++++++++++++++++++++

You can create detailed path profiles and coverage predictions using VE2DBE's *Radio Mobile* software. This program is available here: http://www.ve2dbe.com/rmonline.html

With *Radio Mobile* you must first create a *Site* for each of your endpoints. Then you can select the endpoints from your *Site* dropdown to generate a path profile between any of the listed locations. Once you enter the radio and antenna information in the link display, *Radio Mobile* will create your path profile.

.. image:: _images/radioMobile-path.png
   :alt: Radio Mobile Path Profile
   :align: center

Waveshed
++++++++

This web-based tool predicts the coverage of a node and draws path profiles over real terrain using the ITM-Model and GPU acceleration. Waveshed is available here: https://waveshed.io/simulate. You find the corresponding QGIS-Plugin for even more flexibility here: https://plugins.qgis.org/plugins/waveshed/

Click the map to place your node and select *RF Propagation*. After you enter the frequency, power, and antenna heights, *Run Simulation* draws the predicted signal level on the map using the Longley-Rice model. The *Elevation profile* tool shows the terrain, the line of sight, and the Fresnel Zone between two points.

.. image:: _images/waveshed.png
   :alt: Waveshed Tool
   :align: center

HeyWhatsThat Path Profiler
++++++++++++++++++++++++++

Another web-based tool will generate a path profile from points selected on a map. HeyWhatsThat Path Profiler is available here: http://heywhatsthat.com/profiler.html

Simply click on the map at the bottom of the webpage to add an endpoint for each side of your link. Once an endpoint has been added, it can be moved by clicking and holding the endpoint while dragging it to the new location on the map. After adding your endpoints you will see the path profile displayed at the top of the webpage. You can click the *Parameters* link under the path display to specify additional items for the path calculation. If you specify the frequency then the Fresnel zone for the path will be added to the display.

.. image:: _images/heywhatsthatprofiler.png
  :alt: HeyWhatThat Path Profiler
  :align: center

Ubiquiti AirLink
++++++++++++++++

If you are using Ubiquiti radios there is a free modeling tool available on the Ubiquiti website (https://ispdesign.ui.com). This tool will ask you to locate your node endpoints by clicking on a map display. It allows you to select the radio frequency and model from a dropdown list, as well as having you specify the antenna heights, antenna gain, and transmit power. With this information it will calculate and display the coverage area and the link quality.

The path profile is color coded to indicate whether the link quality is adequate. It displays the link distance, line of sight, as well as the Fresnel Zone and 60% clearance area. It also estimates the signal levels at each endpoint and the predicted throughput for the link. An example *AirLink* path profile is shown below.

.. image:: _images/airlink-path.png
  :alt: Ubiquiti AirLink Modeling
  :align: center

Radio Fresnel
+++++++++++++

This web-based tool will generate a KML file which can be viewed as a 3D path profile using *Google Earth* software. Radio Fresnel is available here: http://www.radiofresnel.com

Simply enter the required site information into the online form and click the *Get KML* button at the bottom of the webpage. There is a sample KML file as well as a video tutorial for how to use the tool.

.. image:: _images/radiofresnel.png
   :alt: Radio Fresnel Tool
   :align: center

Determining Network Coverage
----------------------------

In many cases it would be helpful to know ahead of time what area could potentially be covered by a particular node. Creating a coverage plot will show the predicted coverage on any of several types of base map.

Both *Radio Mobile* and *Waveshed* provide coverage plots. After entering the site, radio, and antenna characteristics the software produces a color coded map that predicts the areas of best, marginal, or no signal. It is possible create composite coverage plots so you can see the extent of coverage provided by multiple nodes in your network. Coverage maps such as these can show you the areas of adequate signal, as well as the "holes" which you may need to fill if you require more comprehensive coverage.

.. image:: _images/radioMobile-coverage.png
   :alt: Radio Mobile Coverage Plot
   :align: center

|
