# About GeoPicSorter

GeoPicSorter is a free and open source tool written in Java for desktop systems that assists you with picture organization within folders, based on groups of geolocations generated from the GPS data embedded in pictures, such as streets, cities, etc.

## Dependencies

GeoPicSorter uses the following tools to do the sorting job:
* [Metadata-extractor](https://github.com/drewnoakes/metadata-extractor): required to get the latitude and longitude from the pictures, if they have it.
* [SQLite JDBC](https://github.com/xerial/sqlite-jdbc): GeoPicSorter works with [SQLite](https://sqlite.org/index.html) databases to store user settings and temporary data used during the picture sorting process.
* [Reverse geocoding through Geoapify](https://apidocs.geoapify.com/playground/geocoding/#reverse): as a result of this process being handled by an online API, GeoPicSorter requires an internet connection to translate those coordinates back into a location name.
* [OkHttp](https://square.github.io/okhttp/): required to make HTTP requests to the Geoapify reverse geocoding API and handle responses.
* [org.json](https://mvnrepository.com/artifact/org.json/json): the output Geoapify generates when making a request is a [JSON](https://www.json.org/json-en.html) string, however, it must be treated as JSON and not as any regular string, org.json is used by GeoPicSorter to selectively extract information from that output.
* [Apache Commons IO](https://search.maven.org/artifact/commons-io/commons-io/2.11.0/jar): it's used to handle file operations and ensure their properties are kept, such as modification date.
* [Zip4j](https://github.com/srikanth-lingala/zip4j): it's used when the user wants to package the unsorted pictures into a ZIP file, should they want to undo changes done by GeoPicSorter.

## Usage

For usage, refer to the README in the repository's home.
* [Apache Commons IO](https://search.maven.org/artifact/commons-io/commons-io/2.11.0/jar): it's used to handle file operations and ensure their properties are kept, such as modification date.
* [Zip4j](https://github.com/srikanth-lingala/zip4j): it's used when the user wants to package the unsorted pictures into a ZIP file, should they want to undo changes done by GeoPicSorter.