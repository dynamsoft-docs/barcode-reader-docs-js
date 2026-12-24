---
layout: default-layout
title: interface BarcodeResultItem - Dynamsoft Barcode Reader Module JS Edition API Reference
description: This page shows the JS edition of the interface BarcodeResultItem in Dynamsoft DBR Module.
keywords: barcode result, item, JS
needAutoGenerateSidebar: true
noTitleIndex: true
---

# BarcodeResultItem

Interface BarcodeResultItem extends CapturedResultItem, represents a barcode result item decoded by the barcode reader engine.

```typescript
interface BarcodeResultItem extends Core.CapturedResultItem {
    format: DBR.EnumBarcodeFormat;
    formatString: string;
    text: string;
    bytes: Array<number>;
    location: Core.Quadrilateral;
    confidence: number;
    angle: number;
    moduleSize: number;
    details: BarcodeDetails;
    isDPM: boolean;
    isMirrored: boolean;
    isInverted: boolean;
    eciSegments: Array<ECISegment>;
}
```
<!-- 
| Properties                    | Type                    |
| ----------------------------- | ----------------------- |
| [format](#format)             | *DBR.EnumBarcodeFormat* |
| [formatString](#formatstring) | *string*                |
| [text](#text)                 | *string*                |
| [bytes](#bytes)               | *Array\<number>*        |
| [location](#location)         | *Core.Quadrilateral*    |
| [confidence](#confidence)     | *number*                |
| [angle](#angle)               | *number*                |
| [moduleSize](#modulesize)     | *number*                |
| [details](#details)           | *BarcodeDetails*        |
| [isDPM](#isdpm)               | *boolean*               |
| [isMirrored](#ismirrored)     | *boolean*               |
| [isInverted](#isinverted)     | *boolean*               |
| [eciSegments](#ecisegments)   | *Array\<ECISegment>*    | -->

## format

The format of the barcode. It specifies the type of barcode that was recognized.

```typescript
format: DBR.EnumBarcodeFormat;
```

**See also**

* [EnumBarcodeFormat]({{ site.js_api }}enum-barcode-format.html?lang=js)

## formatString

A string that describes the format of the barcode in human-readable form. It provides a textual representation of the barcode format.

```typescript
formatString: string;
```

## text

The textual data decoded from the barcode. It represents the content of the barcode.

```typescript
text: string;
```

## bytes

Stores the raw binary data of the barcode as an array of numbers.

```typescript
bytes: Array<number>;
```

**Code snippet**

```javascript
// Decode the bytes as UTF-8 text.
const text = new TextDecoder("utf-8").decode(new Uint8Array(barcodeResultItem.bytes));
```

**Remarks**

At run time, the value is an array of numbers, although the type declarations of the npm package give the type `Uint8Array`. Methods that need binary data, such as `TextDecoder.decode()`, throw a `TypeError` if you pass the array directly. Convert it first with `new Uint8Array(barcodeResultItem.bytes)`.

## location

The location of the barcode in the form of a quadrilateral (a set of coordinates defining the four corners of the detected barcode). It describes where the barcode was found within an image.

```typescript
location: Core.Quadrilateral;
```

**See also**

* [Quadrilateral]({{ site.dcvb_js_api }}core/basic-structures/quadrilateral.html)

## confidence

The confidence score or reliability of the barcode detection.

```typescript
confidence: number;
```

## angle

The angle or orientation of the barcode, indicating if the barcode was detected at an angle or rotated.

```typescript
angle: number;
```

## moduleSize

The size of the individual modules or elements within the barcode.

```typescript
moduleSize: number;
```

## details

Represents additional details specific to the barcode, which could vary depending on the barcode format.

```typescript
details: BarcodeDetails;
```

## isDPM

Indicates whether the barcode is a Direct Part Marking (DPM) barcode.

```typescript
isDPM: boolean;
```

## isMirrored

Whether the barcode is mirrored or reversed from its normal orientation.

```typescript
isMirrored: boolean;
```

## isInverted

Indicates whether the barcode image is inverted (light bars on a dark background).

```typescript
isInverted: boolean;
```

**Remarks**

Added in CaptureVisionBundle version 3.6.6000 & BarcodeReaderBundle version 11.6.6000.

## eciSegments

An array of ECI (Extended Channel Interpretation) segments present in the barcode, if any. Each segment is represented by an `ECISegment` object.

```typescript
eciSegments: Array<ECISegment>;
```

**See also**

* [ECISegment]({{ site.js_api }}interfaces/eci-segment.html)

**Remarks**

Added in CaptureVisionBundle version 3.4.2000 & BarcodeReaderBundle version 11.4.2000.
