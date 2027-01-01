# PDF to text

[Converter.py](Converter.py) reads a PDF one page at a time and writes the embedded text into a single UTF-8 file. It prints progress as each page is processed.

## Convert a file

The script uses the older `PdfFileReader` and `extractText` methods. From a Python 3 virtual environment, run the following in the repository directory.

```sh
python -m pip install "PyPDF2==1.28.6"
python Converter.py
```

1. Enter an existing PDF path such as `notes.pdf`. If the path does not exist, the script asks again.
2. Press Enter at the second prompt to write `temp/notes.txt`, or enter a destination such as `chapter-1.txt`.
3. Open the output and compare a few lines with the original document.

The default `temp` directory is created under the working directory. An explicit output directory must already exist. Existing output files are replaced. For an uppercase `.PDF` extension, provide an explicit `.txt` name because the automatic replacement is case-sensitive.

## Extraction limits

A scanned page may yield no text. The script does no optical character recognition. It appends each page without adding separators and may lose columns, tables or reading order.

## License

MIT License.
