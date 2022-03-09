# /x-pam/wav/[wavfile_name]

## GET
Downloads the wav file

### HTTP Status Code: 200
**Body:** audio/wav

### HTTP Status Code: 404
Returned if the file cannot be found

**Body:** application/json
```yaml
{
    "code": 404,
    "success": false,
    "wav": wavfile_name
}
```

## DELETE
Deletes the wav file

### HTTP Status Code: 200
The wav file has been deleted

### HTTP Status Code: 404
Returned if the file cannot be found

**Body:** application/json
```yaml
{
    "code": 404,
    "success": false,
    "wav": wavfile_name
}
```
