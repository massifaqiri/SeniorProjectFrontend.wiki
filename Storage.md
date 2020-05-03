## Our Storage Scheme
Besides the database serving CampusShare's data, other files like, images, icons, users' listings are stored in AWS S3. CampusShare's AWS S3 has several buckets which store various types of files for the application. For instance, one bucket stores all of the listings of the users and the images of the application, while another bucket stores all deployment versions of the application. 
![CampusShare Storage on AWS S3](https://braze-marketing-assets.s3.amazonaws.com/images/partner_logos/amazon-s3.png)

## AWS S3 API
Accessing and storing to the CampusShare's S3 buckets are facilitated by React-S3 API. Using the API and the specifications of the S3 bucket, both accessing and storage are conducted swiftly. 

Read more about the API at: https://www.npmjs.com/package/react-s3