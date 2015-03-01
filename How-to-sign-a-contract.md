#Deprecated
This page has been deprecated, the new API can be found in the build under service.war/WEB-INF/api or http://deployed-server/service/api/

#Example Data
##Geoff
Public Key: `MIIBuDCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoDgYUAAoGBAOP6hDqwidFe8lJp2Oot6hw+yZa7Klff2sHrzcWx8mnecnw08EBEiwfjBi5UTJ/0OHXV5j/MwTDTZiq4kJBfE6Uw9N+MUu/+gIjXW3NhvoJ++0hQettl0Ap3qzzPJ8aojLb0ZKvGC+Y1FVAWdpjkkccAyVfft18xTYJhvQ1CzmjL`

Email: `geoff`

Signed Email: `MC0CFQCQCre4+w+Z5wcaRbfUdzc2mj5NNgIUNcEFGaINtLHFBM/j5Z/NrnbNQvA=`

Private Key: `MIIBSwIBADCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoEFgIULIKGoKKu967lQZ1Hzs7nkEU7/u4=`

POST `{"publicKey":"MIIBuDCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoDgYUAAoGBAOP6hDqwidFe8lJp2Oot6hw+yZa7Klff2sHrzcWx8mnecnw08EBEiwfjBi5UTJ/0OHXV5j/MwTDTZiq4kJBfE6Uw9N+MUu/+gIjXW3NhvoJ++0hQettl0Ap3qzzPJ8aojLb0ZKvGC+Y1FVAWdpjkkccAyVfft18xTYJhvQ1CzmjL","email":"geoff","signedData":"MC0CFQCQCre4+w+Z5wcaRbfUdzc2mj5NNgIUNcEFGaINtLHFBM/j5Z/NrnbNQvA="}` to [http://localhost:8080/service/rest/certificates/](http://localhost:8080/service/rest/certificates/)

##bob

Public Key: `MIIBtzCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoDgYQAAoGAByMmK31Twlr1ojV8fsUQ7q6f7WA/oDS6lTD8DXePqa2eU1hp1y0D5VEqqcFjE16hUhTSOF6vEo8yvodAKHELxXn3WLo9/VlpVG5rJ/zqANYJSYccHj2/WwN1QkGdONtKCvn0ai0OH/94XxyDjC+x//Ng1cpmxGMPfw4Gs4YXWko=`

email: `bob`

Signed Data: `MC0CFB0p9ddn1rHMLBIQMk6HopGParSWAhUAkpLyWfLuHiJxhlHyejdD18mxsck=`

Private Key: `MIIBSwIBADCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoEFgIUdBEkKQpue4Qymp0cTPS/nrqbLRw=`

POST `{"publicKey":"MIIBtzCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoDgYQAAoGAByMmK31Twlr1ojV8fsUQ7q6f7WA/oDS6lTD8DXePqa2eU1hp1y0D5VEqqcFjE16hUhTSOF6vEo8yvodAKHELxXn3WLo9/VlpVG5rJ/zqANYJSYccHj2/WwN1QkGdONtKCvn0ai0OH/94XxyDjC+x//Ng1cpmxGMPfw4Gs4YXWko=","email":"bob","signedData":"MC0CFB0p9ddn1rHMLBIQMk6HopGParSWAhUAkpLyWfLuHiJxhlHyejdD18mxsck="}` to [http://localhost:8080/service/rest/certificates/](http://localhost:8080/service/rest/certificates/)

#Contract

SigA(H(Doc)) `MCwCFGkHb5qySwpPiFf8CYeJH1MCN5NlAhQ697MyIST/ZGyjxSrh6Hh66iSqEw==` 

SigB(SigA(H(Doc))) `MC0CFF2O5M252oAk1QnHqVS7UESayC5QAhUAiWD2GUqCuYco/bwfvznGmho2N0k=`

Doc `Hello, world!`

DocData `SGVsbG8sIHdvcmxkIQ==` <- This is signed to make siga, its doc in base64-utf8

DocName `hello.txt`

#Steps

##1

POST  `{"docData":"SGVsbG8sIHdvcmxkIQ==", "docName":"hello.txt", "email":"geoff", "recipient":"bob", "sig":"MCwCFGkHb5qySwpPiFf8CYeJH1MCN5NlAhQ697MyIST/ZGyjxSrh6Hh66iSqEw=="}` to [http://localhost:8080/service/rest/contracts/1](http://localhost:8080/service/rest/contracts/1)

Should return 201 CREATED

##2

GET [http://localhost:8080/service/rest/contracts/2/bob](http://localhost:8080/service/rest/contracts/2/bob)

##3

POST `{"sig":"MCwCFDXNiNuykcxQbWvZ6qGuAlp5B7ZgAhR5oOGsxD6pjUXscQ5X/gUygy1VvA=="}` to [http://localhost:8080/service/rest/contracts/3/0](http://localhost:8080/service/rest/contracts/3/0)

##4
GET http://localhost:8080/service/rest/contracts/4/0?signedId=MCwCFErBLN4OJuNdUoFGcBggHVEXMx5yAhR1tFjayL730C4IGSjaorOfMgqHfg==

##5
GET http://localhost:8080/service/rest/contracts/5/0?signedId=MC0CFD7dA5AZY5gPGbqOeQdqsJrGCzxkAhUAlfTECsnyDb6KTOFiakY4MGZYUFs=
