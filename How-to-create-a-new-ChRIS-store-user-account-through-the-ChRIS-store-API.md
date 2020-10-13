# Create a new ChRIS store user account

### Just make an unauthenticated POST request to the `/api/v1/users/` ChRIS store API end-point with the required `username`, `password` and `email` descriptors
For instance, using the [httpie client](https://github.com/jakubroztocil/httpie) and assuming that the ChRIS store service is running at `localhost:8010`:

```bash
http POST http://localhost:8010/api/v1/users/     \
     Content-Type:application/vnd.collection+json \
     Accept:application/vnd.collection+json       \
     template:='
{
    "data": [
       {"name":"email","value":"developer@babymri.org"}, 
       {"name":"password","value":"newstoreuser1234"}, 
       {"name":"username","value":"newstoreuser"}
         ]
}
'
```