# Typekey

Typekey makes a printable checksum worksheet for copying long machine codes and license files by hand.

Open [index.html](index.html) directly in a modern browser, or publish it as a static page over HTTPS. The file includes all styles, icons, and JavaScript. It uses the browser’s built-in SHA-256 implementation and makes no network requests. No installation or build is needed.

## Copy a key between machines

1. On the source machine, upload the original file or replace the sample with your text. File upload preserves exact bytes. The clipboard can change line endings.
2. Choose a **Group size** from 4 to 64 in steps of 4. The default is 16 characters per row. Print the worksheet and keep it private because it contains the entire key.
3. Open Typekey on the destination machine and select the same group size. Type the groups of four, skipping the gaps between them. Boxed labels represent actual characters. For example, `SP` is one space, and `CR` followed by `LF` is one Windows line break.
4. Match the encoding, **Line endings** and **Final newline** to the printed sheet. Compare the whole checksum. If it differs, work down from the largest differing range to a single row. Click that row’s characters to select them in the source.
5. Verify the full SHA-256 hash, then choose **Save file** to download the exact bytes you checked.

## Reading the worksheet

The **Offset** column shows the zero-based index of each row’s first character or byte. At group size 12, offsets are 0, 12, 24, and so on. Range labels elsewhere count from 1 and include both endpoints.

Each checksum uses the original bytes in its range. The groups double in size from the selected row size. The last group at each level can be shorter. Click a shortened checksum to see all 64 hex digits.

## Encoding and line endings

ASCII is the default. Choose UTF-8, UTF-16LE or UTF-16BE in the source box for Unicode text. The selection controls the exact bytes used for checksums and downloads. Typekey flags characters outside ASCII when ASCII is selected.

Uploads preserve a byte order mark (BOM) as a visible character. For UTF-16 files without a BOM, choose the correct byte order before uploading. Files that cannot be decoded appear as read-only hexadecimal bytes.

Text groups count Unicode code points. LF counts as one character and CRLF counts as two. Selecting LF or CRLF converts all line breaks. Switching off the final newline removes all trailing line breaks. The worksheet accepts up to 64 KiB of encoded data.

