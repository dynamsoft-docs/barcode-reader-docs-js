---
layout: default-layout
title: interface ScaledBarcodeImageUnit - Dynamsoft Barcode Reader Module JS Edition API Reference
description: This page shows the JS edition of the interface ScaledBarcodeImageUnit in Dynamsoft Barcode Reader Module.
keywords: scaled, Image unit, JS
needAutoGenerateSidebar: true
noTitleIndex: true
---

# ScaledBarcodeImageUnit

A unit of data that contains a scaled barcode image. It extends the `IntermediateResultUnit` interface.

```typescript
interface ScaledBarcodeImageUnit extends Core.IntermediateResultUnit {
    imageData: Core.DSImageData;
}
```
<!-- 
| Properties              | Type               |
| ----------------------- | ------------------ |
| [imageData](#imagedata) | *Core.DSImageData* | -->

## imageData

The image data of the scaled barcode.

```typescript
imageData: Core.DSImageData;   
```

**See also**

* [DSImageData]({{ site.dcvb_js_api }}core/basic-structures/ds-image-data.html)