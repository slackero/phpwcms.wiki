# How to adjust the appearance of the CKEditor in the backend of phpwcms without editing the CKEditor core files.
### 1. Remove unwanted buttons
Edit _template/config/ckeditor/ckeditor.config.js_ and insert the names of all unwanted buttons here:
`config.removeButtons = 'TextColor,BGColor,Styles,Copy,Iframe,Flash,Smiley,PageBreak,Font,FontSize,Save,Print,NewPage,Preview,Templates,PasteFromWord,PasteText';`

### 2. Definition of allowed format tags (in the following example, only p, h5 and h6 allowed)
Edit _template/config/ckeditor/ckeditor.config.js_ and insert the following configuration definition:
`config.format_tags = 'h5;h6;p';`

### 3. Linking the CKEditor to the phpwcms frontend.css (to have the same appearance of the styles same as the front end)
Edit _template/config/ckeditor/ckeditor.config.js_ and insert the following configuration definition:
`config.contentsCss = 'template/inc_css/frontend.css';`

### 4. Avoid HTML entities
Edit _template/config/ckeditor/ckeditor.config.js_ and insert the following configuration definition:
`config.entities = 'false';`

### 5. Activate configuration
To activate the new configuration, empty browser cache and force browser to refresh.