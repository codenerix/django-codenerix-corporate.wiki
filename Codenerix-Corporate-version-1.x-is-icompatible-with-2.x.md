Version 2.x from this package are not compatible with version 1.x, make sure you setup your requrements.txt with django-codenerix-corporate<2 so it won't upgrade to version 2 without you doing the right migration.

Version 2.x is incompatible with version 1.x since:
* Address information has been moved to GeoAddress inside Codenerix Geodata, if you upgrade to this version you will loose any Address information inside your corporate details.