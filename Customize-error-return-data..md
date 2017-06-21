```
 -- 53 func HTTPError(ctx context.Context, mux *runtime.ServeMux, marshaler runtime.Marshaler, w http.ResponseWriter, _ *http.Reques
| +  54 ▸   const fallback = `{"error": "failed to marshal error message"}`¬
| +  55 ¬
| +  56 ▸   w.Header().Del("Trailer")¬
| +  57 ▸   w.Header().Set("Content-Type", marshaler.ContentType())¬
| +  58 ¬
| +  59 ▸   s, ok := status.FromError(err)¬
- +  60 ▸   if !ok {¬
2 +  61 ▸   ▸   s = status.New(codes.Unknown, err.Error())¬
2 +  62 ▸   }¬
| +  63 ¬
| +  64 ▸   // type errorBody struct {¬
| +  65 ▸   // ▸Error string `protobuf:"bytes,1,name=error" json:"error"`¬
| +  66 ▸   // ▸Code  int32  `protobuf:"varint,2,name=code" json:"code"`¬
| +  67 ▸   // }¬
- +  68 ▸   type errorBody struct {¬
2 +  69 ▸   ▸   Data struct {¬
2 +  70 ▸   ▸   ▸   RetMsg  string `protobuf:"bytes,1,name=error" `¬
2 +  71 ▸   ▸   ▸   RetCode int32  `protobuf:"varint,2,name=code" `¬
2 +  72 ▸   ▸   }¬
2 +  73 ▸   }¬
| +  74 ¬
| +  75 ▸   body := &errorBody{}¬
| +  76 ▸   // Data struct{¬
| +  77 ▸   // Error: s.Message(),¬
| +  78 ▸   // Code:  int32(s.Code()),¬
| +  79 ▸   // }¬
| +  80 ▸   // }¬
| +  81 ¬
| +  82 ▸   body.Data.RetMsg = s.Message()¬
| +  83 ▸   body.Data.RetCode = int32(s.Code())¬
| +  84 ¬
| +  85 ▸   //TODO: convent grpc code to ksyun errmsg¬
| +  86 ¬
| +  87 ▸   buf, merr := marshaler.Marshal(body)¬
- +  88 ▸   if merr != nil {¬
2 +  89 ▸   ▸   grpclog.Printf("Failed to marshal error message %q: %v", body, merr)¬
2 +  90 ▸   ▸   w.WriteHeader(http.StatusInternalServerError)¬
2 +  91 ▸   ▸   if _, err := io.WriteString(w, fallback); err != nil {¬
2 +  92 ▸   ▸   ▸   grpclog.Printf("Failed to write response: %v", err)¬
2 +  93 ▸   ▸   }¬
2 +  94 ▸   ▸   return¬
2 +  95 ▸   }¬
| +  96 ¬
| +  97 ▸   md, ok := runtime.ServerMetadataFromContext(ctx)¬
- +  98 ▸   if !ok {¬
2 +  99 ▸   ▸   grpclog.Printf("Failed to extract ServerMetadata from context")¬
2 + 100 ▸   }¬
| + 101 ¬
| + 102 ▸   runtime.HandleForwardResponseServerMetadata(w, mux, md)¬
| + 103 ▸   runtime.HandleForwardResponseTrailerHeader(w, md)¬
| + 104 ▸   st := runtime.HTTPStatusFromCode(codes.OK)¬
| + 105 ▸   w.WriteHeader(st)¬
- + 106 ▸   if _, err := w.Write(buf); err != nil {¬
2 + 107 ▸   ▸   grpclog.Printf("Failed to write response: %v", err)¬
2 + 108 ▸   }¬
| + 109 ¬
| + 110 ▸   runtime.HandleForwardResponseTrailer(w, md)¬
| + 111 }¬
```