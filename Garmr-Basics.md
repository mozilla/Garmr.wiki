Garmr is a tool to facilitate repeatable testing of web-based applications.

It currently supports a very limited number of checks (defined in corechecks.py), and a sample module.

There are two types of Checks implemented:

Active Tests are tests which initiate one or more HTTP Requests.  These checks will be responsible for initiating the request, and processing the response.  This type of check will typically be used to inspect the behavior of a web application.

Passive Tests are tests which rely on analyzing the response from a web application.  These checks are passed a copy of the response object.  A passive test is typically used to check for application wide consistency, for example the StsHeaderPresent test.  This will check to make sure that the Strict Transport Security header is set for all HTTPS requests issued from an application server.

Garmr modules are implemented by extending either ActiveCheck or PassiveCheck from scanner.py

When a module is implemented it should expose a configure_scanner function that will be called by Garmr to allow the module to configure the scanning engine (i.e. register tests, etc).