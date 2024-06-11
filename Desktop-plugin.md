1. _[Installing](#installing)_
2. _[Adding web service data source](#adding-web-service-data-source)_
3. _[Adding file data source](#adding-file-data-source)_
4. _[Browsing data source](#browsing-data-source)_
5. _[Configuring](#configuring)_
6. _[Troubleshooting](#troubleshooting)_

# Installing

This plugin requires [JDemetra+ 2.2.4 or later](https://github.com/jdemetra/jdemetra-app/releases).  

To install, download the [latest version of the plugin](https://github.com/nbbrd/jdemetra-dotstat/releases/latest), 
launch JDemetra+, go to `Tools>Plugins>Downloaded>Add Plugins...` and complete the wizard.

# Adding web service data source

To add a new data source from a [web service](https://github.com/nbbrd/sdmx-dl/wiki/supported-web-services), right-click on the `SDMX Web Service` provider and select `Open`. This creates a dialog where you can to configure the following parameters:
1. `Provider`: the identifier of the service that provides data (e.g. `ECB` for the European Central Bank).
2. `Dataflow`: the identifier of a specific dataflow (e.g. `EXR` for Exchange Rates).

![Adding web service](./assets/open_web_service.gif)

It is possible to directly type the right identifiers but the plugin simplifies this operation with auto-completion. This works by either typing the name or the description of an identifier.  
_Note that auto-completion of dataflow identifiers triggers a web request and may take some time to fulfill._

# Adding file data source

To add a new data source from a [file](https://github.com/nbbrd/sdmx-dl/wiki/supported-file-formats), right-click on the `SDMX Files` provider and select `Open`. This creates a dialog where you can to configure the following parameters:
1. `Data file`: the path to the SDMX data file.
2. [optional] `Structure file`: the path to the SDMX structure file.

![Adding file](./assets/open_file.gif)

# Browsing data source

Browsing an SDMX data source is done the same way as other data sources.  
The only difference is that web queries may add latencies and errors from the network.

![Browsing web service](./assets/browse_web_service.gif)

# Configuring

# Troubleshooting
