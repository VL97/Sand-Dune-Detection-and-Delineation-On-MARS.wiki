Welcome to the Sand-Dune-Detection-On-MARS wiki!
***
Sand dunes are important Aeolian features both on earth and planet Mars. The dunes are
effectively mobile geographical features as wind erodes the loose sand and causes sand
migration. As they move, albeit slowly, they pose serious threat by obstructing roads and
passages and engulfing man-made structures. The winds can take sand along
with them to far away states hence causing dust suspension contributing to air pollution. On
Mars, these mobile sand dunes have helped scientists determine wind patterns and study erosion
and sedimentation processes on Mars. Thus dune migration is a phenomenon of interest among
geologists and Astro-geologists. Calculating dune migration from satellite imagery requires
correct delineation of dunes which is a tedious task as a single dune field may contain thousands
of dunes of varying shapes and sizes. Dune delineation has been mostly done by use of manual
or semi-automatic techniques till now. 

The present study approaches the problem from both Machine Learning's and Artificial Intelligence's perspective. Both approaches were tested and applied on a Martian dune field image provided from NASA'S HiRISE Mars Reconnaissance Orbiter (MRO). 

In the Machine learning(ML) approach, simple texture detection by Local Binary Patterns was employed to highlight and differentiate dunes on Mars from the rest of the terrain by use of a simple K nearest neighbour classifier. The Artificial Intelligence(AI) approach makes use of a simple Neural Network Classifier to replace the K nearest neighbour classifier which yields approximately same results as the ML approach. As our Final approach under AI, We apply semantic segmentation for predicting dune segments in a dune field by use of a standard U-NET. Segmentation based approach clearly provides better and faster results as compared to the simple Machine classifier but requires more or less homogeneous dune fields and careful training of the Network.
***
To see some results of the approaches used refer under master:
* '[ML based classifier results](https://github.com/ViditLohia/Sand-Dune-Detection-On-MARS/tree/master/Approach%231%20-%20ML%20classifier/SOME%20TEST%20RESULTS)'
* '[U-NET Segmentation results](https://github.com/ViditLohia/Sand-Dune-Detection-On-MARS/tree/master/Approach%233%20-%20U-NET%20Segmentation/SOME%20TEST%20RESULTS)'

***
<table>
  <tr>
    <th>Individual Dune Input</th>
    <th>Output</th>
  </tr>
  <tr>
    <td>
     <img src="https://github.com/ViditLohia/Sand-Dune-Detection-On-MARS/blob/master/Approach%231%20-%20ML%20classifier/SOME%20TEST%20RESULTS/4.png" height="250" width="250">
    </td>
    <td>
     <img src="https://github.com/ViditLohia/Sand-Dune-Detection-On-MARS/blob/master/Approach%231%20-%20ML%20classifier/SOME%20TEST%20RESULTS/4_circle_pd2_100px.png" height="250" width="250">
    </td>
  </tr>
</table>
***
Complete dune field:




