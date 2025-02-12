we use CloudFront to make it easy to get cached, distributed files available for download. 

we have two distributions: one for production, and another for development. they in turn are caches that sit in front of sources of files, like S3 buckets. they have URLs. the developer URL is mogul-managedfiles-dev-visible.s3.us-east-1.amazonaws.com, though you could of course point your own DNS to it. 

one thing we want is to support downloadable files, eg, url?download=true, and it would send the file back with a `content-disposition: attachment; filename=blah.ext`. so I added a custom function by logging into CloudFront, choosing Functions, clicking `Create function`, and then entering the following code:

```
function handler(event) {
    var request = event.request;
    var response = event.response;
    if (request.querystring['download'] && request.querystring['download'].value === "true") {
        response.headers['content-disposition'] = {
            value: 'attachment; filename="' + request.uri.split('/').pop() + '"'
        };
    }
    return response;
}
```

I then went to the `publish` tab, and then clicked on `add association`. there are two associations, one for each distribution. 

I chose `viewer response` as the event type. I chose `Cache Behavior`: `Default (*)`.