## Choose needed models from repositories

[Fast](https://github.com/tesseract-ocr/tessdata_fast) tessdata

[Standard](https://github.com/tesseract-ocr/tessdata) tessdata

[Best](https://github.com/tesseract-ocr/tessdata_best) tessdata

or download any other %.traineddata for tesseract and rename it according pattern `{language_code}.traineddata`, examples can be found in repos above

## Create Zip archive to import

Structure should be following

- root _(zip archive)_
  - standard _(package)_
    - tessdata _(package)_
      - {...}.traineddata _(your models, any count)_
  - best _(package)_
    - tessdata _(package)_
      - {...}.traineddata _(your models, any count)_
  - fast _(package)_
    - tessdata _(package)_
      - {...}.traineddata _(your models, any count)_

archive must contain at least one of (standard, best, fast) packages with models

## Import created ZIP archive

this can be done in language selector in OCR tool

<img src="https://github.com/user-attachments/assets/a6dfe5bf-a1d3-49b5-9997-3c1ee3b91f3e" width="30%"/>

## Done! You can start recognition