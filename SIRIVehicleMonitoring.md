The SIRI VehicleMonitoring ("SIRI VM") call allows the developer to request information about one, some, or all vehicles monitored by the OneBusAway system.  As much as possible, the values used both in the VM request and the VM response correspond to the values in the GTFS data.

## SIRI VehicleMonitoring Requests

It is accessible at the following URLs:

* [http://tampa.onebusaway.org/api/siri/vehicle-monitoring.xml]
* [http://tampa.onebusaway.org/api/siri/vehicle-monitoring.json]

Please note that the calls made without either a VehicleRef or LineRef produces quite a load on the system, so use them sparingly. Any developers found to be making repeated calls (e.g. at less than  30 second intervals) for all vehicles in the system may find their key revoked.