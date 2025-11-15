This file, MDATA6.MDR, appears to be a sequential file structure used to manage the inventory stock of a general store within a game. The data is organized into a header followed by a sequence of uniform records.File Structure Overview The file starts with three header records, followed by a variable number of stock item records, as determined by the third header record. Each item record is
<!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
Section | Size (Bytes) | Data Type | Description
-- | -- | -- | --
Header 1 | Variable | vbString | Game Version: Stored as a Visual Basic string (2 bytes for length + string content, e.g., "1.1").
Header 2 | Unknown | Unknown | Placeholder/Control Value: Purpose is currently unknown.
Header 3 | 2 | short (16-bit integer) | Number of Records: Specifies the total count of subsequent stock item records.
Item Records | 16×N | Sequential | Stock Data: N is the value from Header 3. Each record details a single stock item.

MDATA6.MDR - General store stock

Each record is 16 bytes long

First header record - version of the game ("1.1") as a vbString (2 bytes describing the length of the string, followed by the string)
Seconds header record - ?
Third header record - short - numberOfRecords

Following this there numberOfRecords where each record is
short: not sure, maybe position in store?
short: item id (See MDATA3)
short: quantity of unaligned items
short: quantity of good items
short: quantity of neutral items
short: quantity of evil items 