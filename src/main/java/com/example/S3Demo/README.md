This project tells how from private buckets of S3 we can fetch and upload the data

⇒ We have a S3 client which helps us to interact with Amazon s3
⇒ To use S3 client we have to add AWS SDK dependency
⇒ We need to make config for S3
    → This class creates and exposes an AWS S3 client as a Spring Bean, so that:
        i) You don’t create S3Client manually everywhere 
        ii) Spring manages its lifecycle 
        iii) You can @Autowired it anywhere.
⇒ we need access key, secret key and the bucket which we will use to upload and download
