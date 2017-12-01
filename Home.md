# DISCLAIMER

_**This is an free copy of the depreciated product, offered several years ago at PTV Visum MarketPlace. 
This is not a standalone code, it is a PTV Visum Add-In.
The product is not mainained anymore. You can freely use it, or copy the code snippets to make your solutions. Though, there is no guarantee anymore.**_

***

# Map Formers Add-In

This add-in allows you to geolocate your network in case it was created without any geographic reference. Result is WGS-84 geolocated network with appropriate georeference.

## Method

This add-in will ask You for reference nodes. The more nodes You will reference the better results you will get. For each of them You need to point it exact location on the map. The more precisely You will specify node locations the better results you will get.

This add-in will ask You for reference nodes. The more nodes You will reference the better results you will get. For each of them You need to point it exact location on the map. The more precisely You will specify node locations the better results you will get.

First select node number and it will be shown with specified zoom. Then find locate this node on one of several layers available on the right. When you are sure you have clicked the exact position click "Save reference" button. Repeat procedure for as many nodes as possible.

If node references are collected press Next button. You can choose one of three available options. First one is appropriate for networks where scale for x axis and scale for y axis are equal. This case is unlikely in most cases. But it provides the most straightforward solution. Second option is appropriate for most cases. By means of linear regression it chooses the most coherent subset from referenced nodes and adjusts the network. You can specify the confidence factor for references (default 0.8). Third option is appropriate for adjusting acitve part of network. It doesnt adjust the scale, it only moves the network based on reference node, which number is to be specifed with box on the righ
