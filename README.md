# webservices-bench-client
 Project to test and compare different webservices - the client side
 
 Special thanks for [JSON generator](https://www.json-generator.com/) for generating test data (see generate.json file for generate new data).

## Synopsis
This is the client side of the [webservices-bench project](https://github.com/vlachenal/webservices-bench)

I tried to make calls in the same way for the different APIs (REST and Thrift for now). If you have optimization, please contact me or make a pull request.

## Usage
To compile project:
 * Run 'bootJar' Gradle task
 * To launch one run:
     * Go to build/libs directory
     * Run java -jar webservices-bench-client-\<version\>.jar \<protocol\> \<number of threads\>
 * To launch test suites:
     * java executable will be found according to:
         * JAVA_HOME
         * JDK_HOME
         * java from PATH
     * Run launch.sh -p \<JAR path\> \<options\>
         * -h or --help to print help and exit
         * -n or --nb-calls \<calls\> to define maximum number of simultaneous calls (default to 1). It will execute from 1 to \<calls\> test suite
         * -z or --compression to set HTTP compression
         * -c or --comment to set test suites comment
         * -P or --protocols \<protocols\> to choose the tested protocols, comma separated (rest, thrift, soap, protobuf, webflux ; default to rest,thrift,soap,protobuf). For example, `-P rest,thrift,protobuf` for a server without SOAP

## Results

The comparison with the C++ implementation ([webservices-bench-cpp](https://github.com/vlachenal/webservices-bench-cpp)
and [webservices-bench-client-cpp](https://github.com/vlachenal/webservices-bench-client-cpp)) on PostgreSQL is
published in webservices-bench: [results-java-vs-cpp.md](https://github.com/vlachenal/webservices-bench/blob/master/results-java-vs-cpp.md).

On the desktop (AMD Ryzen 7 7800X3D), from 1 to 64 simultaneous calls
([details](https://github.com/vlachenal/webservices-bench/blob/master/results-java-vs-cpp-desktop-full.md)), this
client uses 436 to 1 476 ms of CPU per 1000 calls (86 to 250 ms for the C++ client) and 344 to 564 MB of memory (up
to 48 MB). With the Java server, the stack handles 6 900 to 7 100 calls/s in REST, 8 600 to 9 600 in Thrift and
7 400 to 7 800 in Protocol Buffers from 16 simultaneous calls; the C++ stack is ×1.8 to ×2.6 faster.

## TODO
By priority order:
 - ~~Add script to run every tests in one command~~
 - ~~Manage test suite comment~~
 - ~~Manage HTTP compression~~
 - ~~Find a way (if it is possible) to specify HTTP client pool underlying Spring-Boot RESTTemplate~~
