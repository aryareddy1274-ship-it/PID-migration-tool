# P&ID Migration Tool

A Python desktop application for converting reviewed P&ID drawing data into Proteus 4.0.1 XML for testing in AVEVA Unified Engineering.

The tool is designed to reduce manual migration work. It does **not** automatically turn every DWG or PDF into a fully intelligent P&ID: users review symbol classifications, tags, piping, and ownership before export.

## Current workflow

1. Place all required files in the application folder (see Requirements below).

2. Select the drawing, symbol mapping workbook, tag registry, and attribute definitions workbook in the application.

3. Scan the drawing and review detected items.

4. Approve equipment, nozzles, instruments, pipe linework, and piping components.

5. Generate Proteus XML from the approved decisions.

6. Validate the XML against the bundled Proteus 4.0.1 XSD.

7. Import the result into AVEVA Unified Engineering and check its appearance and engineering objects against the source drawing.

Review decisions are saved in CSV files so they can be inspected and reused within the conversion workflow. If the source DXF is updated after a review (for example, after converting loose geometry to blocks in AutoCAD), use the Rescan and Merge function to reconcile existing decisions with the new file without losing approved work.

## Current status

The exporter has been tested with reviewed equipment, nozzles, instrument bubbles, piping networks, and piping components.

Attribute definitions are driven by `PID Attributes.xlsx` and have been partially tested. Verify that attribute set names and source field names in the workbook match your tag registry column headers before export.

Not yet complete:

- Signal-line export and confirmed signal endpoints

- Reuse of one ShapeCatalogue definition across identical placed symbols

- General conversion of arbitrary DWG/PDF files without preprocessing or review

## Requirements

- Python 3

- `ezdxf`

- `lxml`

- `openpyxl`

- Tkinter support for the desktop interface

Install the Python dependencies:

```powershell
python -m pip install ezdxf lxml openpyxl
