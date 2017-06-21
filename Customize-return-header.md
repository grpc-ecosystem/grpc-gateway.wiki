You can not change the header to GRPCxxxx by following:

```
 ~  28 ▸   mux := runtime.NewServeMux(runtime.WithProtoErrorHandler(HTTPError), runtime.WithOutgoingHeaderMatcher(outHeader),¬
| +  29 ▸   ▸   runtime.WithIncomingHeaderMatcher(DefaultHeaderMatcher))¬
```


```
 --113 func DefaultHeaderMatcher(key string) (string, bool) {¬
| + 114 ▸   return key, true¬
| + 115 ▸   // key = textproto.CanonicalMIMEHeaderKey(key)¬
| + 116 ▸   // if isPermanentHTTPHeader(key) {¬
| + 117 ▸   // ▸return MetadataPrefix + key, true¬
| + 118 ▸   // } else if strings.HasPrefix(key, MetadataHeaderPrefix) {¬
| + 119 ▸   // ▸return key[len(MetadataHeaderPrefix):], true¬
| + 120 ▸   // } // return "", false¬
| + 121 }¬
```


```
+  48 func outHeader(key string) (string, bool) {¬
| +  49 ▸   // return fmt.Sprintf("%s%s", "hi", key), true¬
| +  50 ▸   return key, true¬
| +  51 }¬
```
