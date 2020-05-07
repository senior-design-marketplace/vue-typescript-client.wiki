# Basics
We use [axios](https://github.com/axios/axios) to make all of our HTTP requests. All of the methods to make requests to the backend are in [/src/apiCall.ts](../blob/master/src/apiCall.ts). Within this are methods for GET, POST, DELETE, PATCH, PUT, and media uploads. Each method automatically pulls the token from state and contains appropriate error handling should a request fail. 
# Making a request
Each method has arguments that may contain path, queryParams, body, savePath.
* **path**: Path of the HTTP request as a string
* **queryParams**: Query string parameters that need to be passed along with the path
  * Takes in a string with the form `"&foo=bar&baz=bish&bash=bosh"`
  * You do not need to include the id token of the user, since this is done for you
* **body**: Body of the HTTP request as a string
* **savePath**: The frontend route to redirect to if the user needs to go through authentication after token expires

Below is an example PATCH request that updates the title of a project. This method assumes that there is a `newTitle` variable and that the route that it is current on has an `id` parameter. 
```javascript
import apiCall from '@/apiCall';
async updateTitle() {
  await apiCall.methods.patch(
    `/projects/${this.$route.params.id}`,
    '',
    {
      title: this.newTitle,
    },
    this.$route.fullPath,
  );
},
```
# Media uploads
Although we created a [MediaUpload](../blob/master/src/components/MediaUpload.vue) component that does all of the heavy lifting for media uploads, it is still worth explaining the flow of media uploads. For the `mediaUpload` method in `apiCall.ts`, you need to provide the backend path, the capitalized file type (Ex: PNG), the file itself as a File object, and the savePath. Once these are provided, the method makes a call to the backend and receives a pre-signed url that can be used to upload the file. In addition to the url, various fields are provided that must be passed along as form data in the request. All of this is taken care of automatically in the `S3Upload` method, which is called when a pre-signed url is received from the `mediaUpload` method. This media upload is only complete after both the methods' promises are resolved.