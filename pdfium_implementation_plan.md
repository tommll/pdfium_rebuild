# Building PDFium from Scratch: Implementation Guide

## Overview

This guide outlines the order in which you should implement components when building a PDF renderer like PDFium from scratch. The order follows dependency relationships and incremental functionality.

---

## Phase 1: Foundation Layer (Weeks 1-3)

### 1.1 Core Runtime Library (`fxcrt`)
**Why first:** Everything else depends on these basic utilities.

**Build in this order:**

1. **Basic Types and Memory Management**
   - Reference-counted pointers (`RetainPtr`, `UnownedPtr`)
   - Memory allocation utilities
   - Span and buffer classes

2. **String Classes**
   - `ByteString` - For PDF internal strings (ASCII/binary)
   - `WideString` - For Unicode text
   - String views and utilities
   - **Rationale:** PDFs are text-heavy; you'll need robust string handling everywhere

3. **Container Classes**
   - Arrays, vectors, sets, maps
   - Optimized for PDF use cases

4. **Basic Utilities**
   - Byte order handling
   - Binary buffers
   - Bit streams for reading binary data
   - Math utilities (safe numerics)

**Validation:** Write unit tests for all data structures. These will be used everywhere.

---

## Phase 2: PDF File Parsing (Weeks 4-8)

### 2.1 Basic Parser (`fpdfapi/parser`)
**Why now:** You need to read PDF files before you can do anything else.

**Build in this order:**

1. **Syntax Parser**
   - Tokenizer for PDF syntax
   - Read PDF tokens: `<<`, `>>`, `[`, `]`, `true`, `false`, numbers, strings
   - Handle comments (`%`)
   - **Test with:** Simple hand-crafted PDF snippets

2. **Basic Object Types**
   - Boolean (`CPDF_Boolean`)
   - Number (`CPDF_Number`)
   - String (`CPDF_String`)
   - Name (`CPDF_Name`)
   - Array (`CPDF_Array`)
   - Dictionary (`CPDF_Dictionary`)
   - Null (`CPDF_Null`)
   - Stream (`CPDF_Stream`)
   - **Test with:** Parse individual objects from strings

3. **File Structure Parser**
   - Read PDF header (`%PDF-1.x`)
   - Find and parse trailer (`startxref`, `%%EOF`)
   - Parse cross-reference table (`xref`)
   - Parse cross-reference streams (PDF 1.5+)
   - **Test with:** Minimal valid PDF file

4. **Indirect Object Resolution**
   - Object number and generation tracking
   - Indirect object holder
   - Parse indirect objects (`obj N M`)
   - **Test with:** PDF with indirect object references

5. **Document Parser (`CPDF_Parser`)**
   - Integrate all parsing components
   - Load document catalog
   - Handle linearized PDFs (optional, can defer)
   - **Test with:** Real-world simple PDFs

**Validation:** Successfully parse a minimal PDF and extract the document catalog.

---

## Phase 3: Minimal Decryption & Decompression (Weeks 9-10)

### 3.1 Cryptography (`fdrm`)
**Why now:** Many PDFs are encrypted; you need basic decryption to proceed.

**Build in this order:**

1. **Basic Encryption**
   - RC4/ArcFour (most common, simplest)
   - MD5 hashing for password verification
   - **Test with:** Password-protected PDF (RC4)

2. **Security Handler**
   - Standard security handler
   - Permission checking
   - **Defer:** AES encryption (can add later)

### 3.2 Flate Decompression (`fxcodec/flate`)
**Why now:** Most PDFs use Flate compression; you can't read streams without it.

1. **Flate/Deflate Decoder**
   - Integrate zlib or write your own
   - Handle stream filters
   - **Test with:** Compressed content streams

**Validation:** Decrypt and decompress a protected, compressed PDF.

---

## Phase 4: Page Structure (Weeks 11-13)

### 4.1 Page Management (`fpdfapi/page`)
**Why now:** You need to understand page structure before rendering.

**Build in this order:**

1. **Page Tree Navigation**
   - Parse `/Pages` tree
   - Implement page counting
   - Get individual page dictionaries
   - **Test with:** Multi-page PDF

2. **Page Object (`CPDF_Page`)**
   - Extract page dimensions (`/MediaBox`, `/CropBox`)
   - Get page rotation
   - Parse page inheritance (resources, media box, etc.)
   - **Test with:** Pages with various boxes and rotations

3. **Resource Dictionary**
   - Parse `/Resources` dictionary
   - Font resources (`/Font`)
   - XObject resources (`/XObject`)
   - ColorSpace, ExtGState, Pattern resources
   - **Test with:** Page with embedded resources

**Validation:** Extract page count, dimensions, and rotation from real PDFs.

---

## Phase 5: Basic Graphics Rendering (Weeks 14-20)

### 5.1 Graphics Engine Setup (`fxge`)
**Why now:** You need rendering before you can display anything.

**Build in this order:**

1. **Device-Independent Bitmap (DIB)**
   - Bitmap class (`CFX_DIBitmap`)
   - Pixel format handling (RGB, RGBA, grayscale)
   - Bitmap operations

2. **Render Device Interface**
   - Abstract render device (`CFX_RenderDevice`)
   - Choose ONE backend initially:
     - **Recommended:** AGG (simpler, pure C++)
     - **Alternative:** Skia (more modern, more dependencies)

3. **Basic Path Rendering**
   - Line drawing
   - Rectangle filling/stroking
   - Path construction and rendering
   - **Test with:** Simple vector graphics

4. **Color Handling**
   - RGB color space
   - Grayscale color space
   - Color conversion utilities
   - **Defer:** CMYK, Lab, ICC profiles (add later)

### 5.2 Content Stream Processor (`fpdfapi/page`)
**Why now:** Parse page content to render it.

**Build in this order:**

1. **Graphics State**
   - Current transformation matrix (CTM)
   - Color (fill/stroke)
   - Line width, line cap, line join
   - Clipping path

2. **Path Operators**
   - `m` (moveto), `l` (lineto), `c` (curveto)
   - `re` (rectangle)
   - `S` (stroke), `f` (fill), `B` (fill and stroke)
   - `W` (clip)
   - **Test with:** PDF with simple vector shapes

3. **Graphics State Operators**
   - `q` (save state), `Q` (restore state)
   - `cm` (concat matrix)
   - `w` (line width), `J` (line cap), `j` (line join)
   - `RG`/`rg` (RGB color)
   - **Test with:** Graphics with state changes

4. **XObject Handling (Images)**
   - `Do` operator (paint XObject)
   - Load image XObjects
   - **Defer:** Full image rendering (next phase)

**Validation:** Render a PDF with simple vector graphics (lines, rectangles, basic shapes).

---

## Phase 6: Image Support (Weeks 21-24)

### 6.1 Image Codecs (`fxcodec`)
**Why now:** Most PDFs contain images.

**Build in this order:**

1. **JPEG Decoder** (`fxcodec/jpeg`)
   - Integrate libjpeg or libjpeg-turbo
   - Decode basic JPEG images
   - **Test with:** PDF with JPEG images

2. **Flate-compressed Images** (`fxcodec/flate`)
   - Already have Flate decoder from Phase 3
   - Add image-specific handling
   - **Test with:** PNG-like compressed images

3. **Image Rendering** (`fpdfapi/render`)
   - Image scaling and interpolation
   - Image transformation (rotation, skew)
   - Apply image mask
   - **Test with:** PDFs with various image formats

4. **Additional Image Formats** (Priority order)
   - PNG (fxcodec/png) - very common
   - JBIG2 (fxcodec/jbig2) - for scanned documents
   - JPEG2000/JPX (fxcodec/jpx) - less common but important
   - GIF, BMP, TIFF - rare in PDFs, can defer

**Validation:** Render PDFs with embedded images correctly.

---

## Phase 7: Font and Text Rendering (Weeks 25-32)

### 7.1 Font Infrastructure (`fpdfapi/font`)
**Why now:** Text rendering is complex and critical.

**Build in this order:**

1. **Font Integration** (`fxge/freetype`)
   - Integrate FreeType library
   - Load font data
   - Render glyphs to bitmaps

2. **Simple Fonts** (`fpdfapi/font`)
   - Type1 fonts (PostScript)
   - TrueType fonts
   - Parse font dictionaries
   - Character encoding (simple encodings)
   - **Test with:** PDF with embedded Type1/TrueType fonts

3. **Standard 14 Fonts**
   - Times, Helvetica, Courier (and variants)
   - Symbol, ZapfDingbats
   - Font substitution when not embedded
   - **Test with:** PDF using standard fonts

4. **Text Operators** (`fpdfapi/page`)
   - `Tf` (set font), `Tm` (set text matrix)
   - `Td`, `TD`, `T*` (text positioning)
   - `Tj`, `TJ` (show text)
   - Text state (character spacing, word spacing, etc.)
   - **Test with:** PDF with simple text

5. **Text Rendering** (`fpdfapi/render`)
   - Glyph rendering
   - Text positioning and spacing
   - Text transformation
   - **Test with:** Various text layouts

6. **CID Fonts** (`fpdfapi/font`)
   - CIDFont (Type0) for CJK languages
   - CMap parsing
   - Character collection
   - **Test with:** Japanese/Chinese/Korean PDFs

**Validation:** Render PDFs with text in multiple languages correctly.

---

## Phase 8: Advanced Graphics (Weeks 33-36)

### 8.1 Advanced Color Spaces
**Why now:** Professional PDFs use advanced color.

1. **CMYK Color Space**
   - CMYK to RGB conversion
   - **Test with:** Print-oriented PDFs

2. **ICC-based Color**
   - ICC profile parsing (`fxcodec/icc`)
   - Color transformation
   - **Test with:** Color-managed PDFs

3. **Special Color Spaces**
   - Indexed color
   - Separation color
   - DeviceN color
   - **Test with:** Specialty print PDFs

### 8.2 Patterns and Shading

1. **Tiling Patterns**
   - Pattern dictionaries
   - Pattern rendering

2. **Shading Patterns**
   - Gradient fills
   - Axial, radial shading

**Validation:** Render PDFs with gradients and patterns.

---

## Phase 9: Text Extraction (Weeks 37-40)

### 9.1 Text Analysis (`fpdftext`)
**Why now:** Essential for search, copy/paste, accessibility.

**Build in this order:**

1. **Text Page Building**
   - Extract text with positions
   - Build character list with bounding boxes
   - Handle text matrix transformations

2. **Text Ordering**
   - Detect reading order
   - Handle LTR and RTL text
   - Detect columns and text flow

3. **Text Extraction API**
   - Extract text by rectangle
   - Extract entire page text
   - Get character positions

4. **Text Search**
   - Find text on page
   - Case-sensitive/insensitive search
   - Unicode normalization

**Validation:** Extract and search text from complex multi-column PDFs.

---

## Phase 10: Document Features (Weeks 41-48)

### 10.1 Higher-Level Features (`fpdfdoc`)
**Why now:** Makes PDFs interactive and usable.

**Build in this order:**

1. **Outlines/Bookmarks**
   - Parse bookmark tree
   - Navigate bookmarks
   - Resolve destinations

2. **Links and Destinations**
   - Parse link annotations
   - Go-to actions
   - URI actions

3. **Annotations**
   - Basic annotations (text, link)
   - Appearance streams
   - Markup annotations (highlight, underline)
   - **Defer:** Complex annotations (3D, rich media)

4. **Form Fields** (Priority: Read-only first)
   - Parse AcroForm
   - Form field types (text, checkbox, radio)
   - Read form values
   - **Defer:** Form filling and JavaScript

5. **Metadata**
   - Document info dictionary
   - XMP metadata parsing

**Validation:** Navigate bookmarks, click links, view annotations in real PDFs.

---

## Phase 11: Advanced Features (Weeks 49-60+)

### 11.1 Interactive Forms
1. Form rendering
2. Form filling
3. Form validation
4. Form calculation

### 11.2 JavaScript Support
1. JavaScript engine integration (V8)
2. PDF JavaScript API
3. Form scripts

### 11.3 Advanced Rendering
1. Transparency and blend modes
2. Soft masks
3. Optional content (layers)

### 11.4 Optimization
1. Rendering performance optimization
2. Memory optimization
3. Incremental rendering
4. Caching strategies

---

## Testing Strategy Throughout Development

### 1. Unit Tests
- Write tests for every component as you build
- Test edge cases and error handling

### 2. Progressive PDF Test Suite
Build a test suite that grows with your implementation:

**Level 1 PDFs:** Minimal valid PDFs
```
%PDF-1.4
1 0 obj
<< /Type /Catalog /Pages 2 0 R >>
endobj
2 0 obj
<< /Type /Pages /Kids [3 0 R] /Count 1 >>
endobj
3 0 obj
<< /Type /Page /Parent 2 0 R /MediaBox [0 0 612 792] >>
endobj
xref
0 4
0000000000 65535 f
0000000009 00000 n
0000000058 00000 n
0000000115 00000 n
trailer
<< /Size 4 /Root 1 0 R >>
startxref
190
%%EOF
```

**Level 2 PDFs:** Simple graphics
- Lines, rectangles, basic shapes

**Level 3 PDFs:** Images
- JPEG images

**Level 4 PDFs:** Text
- Simple Latin text
- Standard fonts

**Level 5 PDFs:** Complex documents
- Multi-page documents
- Links and bookmarks
- Forms

**Level 6 PDFs:** Real-world documents
- Download PDF corpus (e.g., PDF Association sample files)
- Government documents
- Scientific papers

### 3. Regression Testing
- Keep all test PDFs that expose bugs
- Never delete a test case

### 4. Fuzzing
- Add fuzzing early (after Phase 2)
- Use AFL, libFuzzer, or similar
- Catches security issues and crashes

---

## Key Principles

### 1. **Build Incrementally**
Don't try to implement everything at once. Each phase should produce working, testable functionality.

### 2. **Test Continuously**
Write tests before moving to the next component. You'll catch issues early.

### 3. **Start Simple**
- Implement RGB before CMYK
- Implement Type1 fonts before CID fonts
- Implement basic rendering before transparency

### 4. **Follow Dependencies**
Never implement a feature before its dependencies:
- Strings before parsers
- Parsers before pages
- Pages before rendering
- Basic rendering before text

### 5. **Reference the Spec**
Keep the PDF specification (ISO 32000) open at all times. Implement exactly what the spec says.

### 6. **Study Existing PDFs**
Use `pdfinfo`, `pdftotext`, and examine PDFs in a text editor to understand real-world PDF structure.

---

## Recommended Tools During Development

1. **PDF Inspection:**
   - Adobe Acrobat Pro (or PDF viewers with debugging)
   - `mutool` from MuPDF
   - `qpdf` for PDF manipulation

2. **Libraries to Consider:**
   - **zlib:** For Flate compression (essential)
   - **FreeType:** For font rendering (essential)
   - **libjpeg-turbo:** For JPEG decoding (essential)
   - **libpng:** For PNG support
   - **openjpeg:** For JPEG2000
   - **AGG or Skia:** For rendering backend

3. **Debugging:**
   - PDF validators
   - Hex editors for examining binary data
   - Memory sanitizers (ASan, MSan, UBSan)

---

## Timeline Summary

| Phase | Weeks | Milestone |
|-------|-------|-----------|
| 1. Foundation | 1-3 | Basic data structures working |
| 2. Parsing | 4-8 | Can parse PDF structure |
| 3. Crypto/Compression | 9-10 | Can decrypt and decompress |
| 4. Page Structure | 11-13 | Can navigate pages |
| 5. Basic Graphics | 14-20 | Can render vector graphics |
| 6. Images | 21-24 | Can render images |
| 7. Text | 25-32 | Can render text |
| 8. Advanced Graphics | 33-36 | Professional rendering |
| 9. Text Extraction | 37-40 | Can extract and search text |
| 10. Document Features | 41-48 | Interactive features |
| 11. Advanced Features | 49-60+ | Production-ready |

**Total: ~12-18 months for a fully-featured PDF renderer with a small team**

---

## What Makes This Hard?

1. **Spec Complexity:** PDF spec is 700+ pages with many edge cases
2. **Backward Compatibility:** Must handle PDFs from 1993 to present
3. **Security:** PDFs are a major attack vector - must be secure
4. **Performance:** Large PDFs (1000+ pages) must render smoothly
5. **Font Complexity:** Font handling is surprisingly difficult
6. **Real-world Variance:** PDFs in the wild often violate the spec

---

## Success Criteria

By the end of each phase, you should be able to:

- **Phase 5:** Render a simple vector graphics PDF
- **Phase 6:** Render a PDF with images
- **Phase 7:** Render a text-heavy document
- **Phase 10:** Fully navigate and interact with a business document (reports, forms)
- **Phase 11:** Handle any real-world PDF

Good luck! Building a PDF renderer is challenging but deeply rewarding.
