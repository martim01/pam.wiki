# /x-pam/plugins/test

## GET

Returns a list of the test plugins that PAM currently has loaded

### HTTP Status Code: 200

**Body:** application/json
```yaml
[
    "[plugin1_name]/",
    "[plugin2_name]/",
    ...
    "[pluginN_name]/"
]
```
