## About
The hexagon grid library is an abstraction tool over your logic code to operate and manipulate individual hexagons or grid. Core features includes:
* Java 17+ compatible code base
* MIT licensed
* Zero dependency
* Performance and minimal memory footprint in mind (TBD)
* Well tested and documented
* Support for **regular** hexagon with flat and pointy orientations
* Support for different grid shapes (TBD)
* Support for cube, doubled and offset coordinates
* Support for creating custom user objects tied with specific hexagon
* Hexagon operations: (TBD)
* Grid operations: (TBD)

## Getting started
Add dependency to your project.

Gradle:

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}

dependencies {
    implementation 'com.github.DigitalSmile:hexagon:0.1.2'
}
```
Maven:
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
...
<dependency>
    <groupId>com.github.DigitalSmile</groupId>
    <artifactId>hexagon</artifactId>
    <version>0.1.2</version>
</dependency>
```
Use a `HexagonGridBuilder` to create a grid or use `Hexagon` and `Operations` classes directly:
```
var hexagonGrid = new HexagonGrid.HexagonGridBuilder()
                        .shape(new HexagonalShape(5), Orientation.FLAT) // hexagonal shape with radius of 5 hexagons and flat orientation
                        .hexagonWidth(150)                              // width of hexagon in physical units
                        .build();
hexagonGrid.generateHexagons();
var hexagonList = hexagonGrid.getHexagons(); // returns all generated hexagons
var lineHexagonList = HexagonOperations.hexagonLinePath(new Hexagon(0,0,0), new Hexagon(0, -3, 3)); // returns hexagons, that are in line between two hexagons
```