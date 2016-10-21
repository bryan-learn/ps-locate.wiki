This page gives an overview of ps-locate.

# Introduction
Ps-locate is an IP geolocation tool written in python for registered perfSONAR nodes. The tool queries ESnet's [simple-lookup-service](https://github.com/esnet/simple-lookup-service/) (sLS) to collect information about each registered node. The tool takes in an IP address and returns a list of perfSONAR nodes which are geographically closest to that IP's geolocation.

# Motivation
This tool is intended to make it easier to find appropriate perfSONAR nodes to run network tests against. The focus is having a solution which can find nearby testing nodes on-demand in sub-quadratic computation time.  

# Scope and Requirements
The scope of this tool is limited to the needs of the [Testrig](https://github.com/rapier1/testrig) project.

Requirements:

* Efficiency - The tool must return a list of nearby testing nodes for a given IP address in sub-linear computation time. The tool must be able to build the underlying data structure in sub-quadratic computation time.
* Scalibility - The tool must be able to handle 1,000s to 10,000s of registered perfSONAR nodes.

# Design Overview
The geolocation of each IP address is looked up periodically (daily by default) then stored in a data structure optimized for finding the closest node for any given geolocation.

## Components
[[Geolocation lookup|Geolocation Lookup details]]: Use locally installed [ip2location lite](http://lite.ip2location.com/database/ip-country-region-city) database.

[[Simple-lookup-service client| sLS Client details]]: Use ESnet's [python client](https://github.com/esnet/simple-lookup-service/tree/master/lookup/simple-lookup-service-client-python).

[[Quadtree| Quadtree details]]: Data structure containing all perfSONAR geolocations stored locally on disk.

[[Cli| Cli details]]: User and programmatic interface for interacting with this tool.

## Data Representation
Geolocation points, (Lat,Lon) coordinates, are stored in an quadtree.

## Data Flow
Periodic data structure building:

1. Query sLS for IP address(es) of each registered perfSONAR node.
2. Lookup geolocation for each IP address.
3. Insert each geolocation into a quadtree.
4. Store quadtree as a file for future use (on-demand).

On-demand requests:

1. Take IP address and lookup its geolocation.
2. Search quadtree for the new geolocation, return 1 to k nearby nodes.
3. For each nearby node, lookup & return other node info (available tests, interfaces, etc.) TODO: Define which details we need; Decide if we should query and store those details, or query for them dynamically.

## Time Complexity Analysis
* Insert all points into Quadtree: Worst case - O(N)
* Search Quadtree: Worst case - O(N)

