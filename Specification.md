# The CoverageJSON Format Specification

WORK-IN-PROGRESS

<!-- Document Info -->
<table>
  <tr>
    <th>Authors</th>
    <td>
      Maik Riechert (<a href="http://www.reading.ac.uk">University of Reading</a>),
      Jon Blower (<a href="http://www.reading.ac.uk">University of Reading</a>),
      Joan Masó (<a href="http://www.creaf.cat">CREAF, Universitat Autònoma de Barcelona</a>)
    </td>
  </tr>
  <tr>
    <th>Revision</th>
    <td>0.1</td>
  </tr>
  <tr>
    <th>Date</th>
    <td>xx xxxx 2015</td>
  </tr>
  <tr>
    <th>Abstract</th>
    <td>
      CoverageJSON is a geospatial coverage interchange format based on JavaScript
      Object Notation (JSON) and Concise Binary Object Representation (CBOR).
    </td>
  </tr>
  <tr>
    <th>Copyright</th>
    <td>
      Copyright &copy; 2015 by ... . This work is licensed under a
      <a href="http://creativecommons.org/licenses/by/4.0/">
        Creative Commons Attribution 4.0 International License</a>.
    </td>
  </tr>
</table>

## 1. Introduction

CoverageJSON is a format for encoding a variety of coverage-type features like grids, time series, and vertical profiles, distinguished by the geometry of their spatiotemporal domain. A CoverageJSON object may represent a feature or a collection of features. CoverageJSON currently supports the following domain types: Grid, Profile, Trajectory, PointSeries, and Polygon. Features in CoverageJSON contain a coverage object and additional metadata, and a feature collection represents a list of features.

A complete CoverageJSON data structure is always an object (in JSON terms). In CoverageJSON, an object consists of a collection of name/value pairs -- also called members. For each member, the name is always a string. Member values are either a string, number, object, array or one of the literals: true, false, and null. An array consists of elements where each element is a value as described above.

A CoverageJSON object may be serialized as either JSON or CBOR.

### 1.1. Examples

A CoverageJSON feature collection:

```js
TODO
```

### 1.1. Definitions

- JavaScript Object Notation (JSON), and the terms object, name, value, array, and number, are defined in [IETF RFC 4627](http://www.ietf.org/rfc/rfc4627.txt).
- JSON-LD is defined in [http://www.w3.org/TR/json-ld/](http://www.w3.org/TR/json-ld/).
- Concise Binary Object Representation (CBOR) is defined in [IETF RFC 7049](http://tools.ietf.org/rfc/rfc7049.txt).
- The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [IETF RFC 2119](http://www.ietf.org/rfc/rfc2119.txt).

## 2. CoverageJSON Objects

### 2.1. Feature Objects

### 2.2. Feature Collection Objects

## 3. Media Type, File Extensions, and Encodings

The CoverageJSON media type shall be `application/vnd.coverage+json` with the optional parameter `encoding`.

A CoverageJSON object may be serialized in JSON or in CBOR. The media type for JSON shall be `application/vnd.coverage+json`, and for CBOR `application/vnd.coverage+json;encoding=cbor`. The file extension for JSON shall be `covjson`, and for CBOR `covjsonb`.

A future serialization format shall use the `encoding` parameter for defining the format, and introduce a new file extension.

## Appendix A. Feature Examples