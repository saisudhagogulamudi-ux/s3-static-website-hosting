# Portfolio Website — AWS S3 Static Website Hosting

A personal portfolio site built with HTML, CSS, and JavaScript, deployed using AWS S3 static website hosting.

## What this project covers

- Designing and building a responsive portfolio site (HTML/CSS/JS) to showcase cloud engineering projects
- Creating an S3 bucket configured for static website hosting
- Uploading site files (`index.html`, CSS, JS, images) to the bucket
- Setting a bucket policy to allow public read access to the site
- Enabling the "Static website hosting" feature in bucket properties and setting `index.html` as the index document
- Testing the live site using the S3 website endpoint URL

## Tech stack

- HTML, CSS, JavaScript
- AWS S3 (static website hosting)

## Steps to reproduce

1. **Create the bucket**
   - Go to S3 in the AWS Console → Create bucket
   - Give it a globally unique name (e.g. matching your domain or username)
   - Uncheck "Block all public access" (required for a public static site)

2. **Upload site files**
   - Upload `index.html` and any CSS/JS/image assets to the bucket root

3. **Enable static website hosting**
   - Go to the bucket → Properties → Static website hosting → Enable
   - Set index document to `index.html`

4. **Add a bucket policy for public read access**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
       }
     ]
   }
   ```
   Replace `YOUR-BUCKET-NAME` with your actual bucket name.

5. **Access the live site**
   - Go to Properties → Static website hosting → copy the **Bucket website endpoint** URL
   - Open it in a browser to view the live site

## Live demo

`http://YOUR-BUCKET-NAME.s3-website-YOUR-REGION.amazonaws.com`

## Author

Saisudha Gogulamudi
saisudhagogulamudi@gmail.com
