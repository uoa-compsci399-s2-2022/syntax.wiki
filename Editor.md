# TipTap

# Images
Image hosting is handled through an S3 bucket and controlled via the aws-sdk

- Bucket Configuration
    - Block *all* public access is FALSE
    - Bucket policy: Allow everyone to getObject (anyone see all objects)
    - CORS: Allowed to PUT, POST, GET all objects
    - Lifecycle rules: All objects with the tag {key: USED, value: False} will expire after 30 days
- Requires aws-sdk packages
    - aws-sdk requires IAM (Identity and Access Management)
        - Policy: Policy rules set to S3 and allows GetObject, PutObjectTagging, PutObject, DeleteObjects for all objects. Also for specified S3 bucket created prior.
        - User: Created user with the permission policy directly above and provides us Access key and Secret key for aws-sdk
    - API made from aws-sdk and crypto
        - uses S3 class which requires bucket name, region, access key id and secret access key from .env file
        - To upload images: POST method that uses createPresignedPost function which allows size limiting through conditions (set to 5MB currently). It returns url and content to POST to that url. You must send a multiform as the body for the POST request within the frontend.
            - cypto is used to generate a random hexadecimal string that is used as the image names to prevent filenames from clashing from one another
        - To tag images: PUT method which changes the tag all within the backend. Sets only one tag as we only need USED key for lifecycle rule
        - Drawings are also added via png and when edited, their old version will be deleted by DeleteObject and the edited drawing is uploaded via the POST method

Image Tiptap Node

- Prosemirror plugin with onPaste and onDrop to allow pasting and dropping image within the editor
- Added attributes of size and float so that users can adjust size and image property of images
# Tldraw

[tldraw/tldraw package
](https://github.com/tldraw/tldraw) 
- The canvas size EventListener for Tldraw has a bug that causes the mouse cursor to not be consistent with the cursor. Adjusting the canvas size after the component is loaded helps with this issue. The model loads with a width of 1% then extends to 100% to deal with this, however, it is not a very good fix. Tldraw developers are currently working on this bug and am unsure how to fix this.
- When saving we unselect everything  then get the image to make sure we get the entire drawing
- Image is then uploaded to S3 with the closeHandler and set in the editor
- When editing images, if the content is different from the previous image then the previous drawing will be deleted and replaced with the new image made.
# Codemirror
## tio.run API

# Exporting notes
- Common exporting formats for variability - (html, markdown, pdf)
- Formatting is done within the backend at api/note/export/[format]
- In the backend, we grab note content via the note controller. Using Tiptap’s generateHTML() function and all the extensions used we create the html for it and edit the content further
- With html formatting we send the html from this template
- For markdown we convert the html into markdown using Turndown library
- For PDF, we convert the html into markdown formatting using Turndown library then convert it to PDF using md-to-pdf library. This allows consistency within the presentation of the three formats### 

