# TipTap
TipTap is a headless editor framework for JavaScript/TypeScript. It is open-source and customisable, which allows us to create a specialised editor. Y.js is a CRDT implementation that supports TipTap.js making it quicker to implement collaboration and awareness.

Our editor uses the following default extensions:
- StarterKit
- BulletList
- UnderLine
- Superscript
- YouTube
- Link
- Placeholder
- Bubble Menu
- Collaboration
- CollaborationCursor

Extensions we've made or customised:
- CodeBlock 
    - Created with CodeMirror with a customised UI
    - Able to execute code with tio.run
- Image (Extends from default TipTap Image extension)
    - Enabled handling paste and dropping images changing image size
- Drawing (Extends from default TipTap Image extension)
    - Enables user to edit drawings
    - Drawings are made using the tldraw app
- ExportCodeBlock
    - Used for formatting code blocks for exporting
    - Only used within the /api/note/[noteId]/export

# Images
Image hosting is handled through an S3 bucket and controlled via the aws-sdk

- Bucket Configuration
    - Block *all* public access is FALSE
    - Bucket policy: Allow everyone to getObject (anyone see all objects)
    - CORS: Allowed to PUT, POST, GET all objects
    - Lifecycle rules: All objects with the tag {key: USED, value: False} will expire after 30 days
- Requires aws-sdk packages
    - aws-sdk requires IAM (Identity and Access Management)
        - Policy: Policy rules set to S3 and allows GetObject, PutObjectTagging, PutObject, DeleteObjects for all objects. Also, for the specified S3 bucket created prior.
        - User: Created user with the permission policy directly above and provided us Access key and Secret key for aws-sdk
    - API made from aws-sdk and crypto
        - uses S3 class which requires bucket name, region, access key id and secret access key from .env file
        - To upload images: POST method that uses the createPresignedPost function, which allows size limiting through conditions (set to 5MB currently). It returns URL and content to POST to that URL. You must send a multiform as the body for the POST request within the front end.
            - crypto is used to generate a random hexadecimal string that is used as the image names to prevent filenames from clashing with one another
        - To tag images: PUT method changes the tag all within the backend. Sets only one tag, as we only need USED key for the lifecycle rule
        - Drawings are also added via png, and when edited, their old version will be deleted by DeleteObject, and the edited drawing is uploaded via the POST method

Image Tiptap Node

- Prosemirror plugin with paste and onDrop to allow pasting and dropping images within the editor
- Added attributes of size and float so that users can adjust size and image property of images

# Tldraw

[tldraw/tldraw package
](https://github.com/tldraw/tldraw) 
- The canvas size EventListener for Tldraw has a bug that causes the mouse cursor not to be consistent with the cursor. Adjusting the canvas size after the component is loaded helps with this issue. The model loads with a width of 1% and then extends to 100% to deal with this; however, it is not a very good fix. Tldraw developers are currently working on this bug and are unsure how to fix this.
- When saving, we unselect everything and then get the image to make sure we get the entire drawing
- Image is then uploaded to the S3 bucket with the closeHandler and set in the editor
- When editing images, if the content differs from the previous image, the last drawing will be deleted and replaced with the new image.

# CodeMirror
CodeMirror is a text editor component specialised for code and is the base of our customised Code Block Node. It provides integration with multiple programming languages. Languages we decided to support are C, C++ (clang compilers), Java (Oracle JDK), JavaScript (javascript-node), and Python3. 

The UI is made with NextUI and uses the One Dark and Tomorrow theme.

## tio.run API

tio.run is a collection of online interpreters for multiple programming languages. It is executed in a sandboxed environment then the results are sent back to the user.

- URL to the tio.run API is found at `https://tio.run/cgi-bin/static/[runURL]/[randomly generated hexadecimal string]`
- The programming language, input and code is sent within the POST request body then the response returns the output and system output information

# Exporting Notes
We implemented three ways to export files for variability (HTML, markdown, PDF)
- Formatting is done within the backend at `api/note/[noteId]/export/[format]`
- We grab note content via the note controller and use Tiptap’s `generateHTML()` function to create the HTML for note content and edit the content further
- With HTML formatting, we send the HTML from this template
- For markdown, we convert the HTML into markdown using the [Turndown](https://github.com/mixmark-io/turndown) library
- For PDF, we export via `window.print()` through the [react-to-print](https://github.com/gregnb/react-to-print) library

