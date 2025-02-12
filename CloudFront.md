we use CloudFront to make it easy to get cached, distributed files available for download. 

we have two distributions: one for production, and another for development. they in turn are caches that sit in front of sources of files, like S3 buckets. they have URLs. the developer URL is mogul-managedfiles-dev-visible.s3.us-east-1.amazonaws.com, though you could of course point your own DNS to it. 

 