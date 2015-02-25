#Example Data
Public Key: `MIIBuDCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoDgYUAAoGBAOP6hDqwidFe8lJp2Oot6hw+yZa7Klff2sHrzcWx8mnecnw08EBEiwfjBi5UTJ/0OHXV5j/MwTDTZiq4kJBfE6Uw9N+MUu/+gIjXW3NhvoJ++0hQettl0Ap3qzzPJ8aojLb0ZKvGC+Y1FVAWdpjkkccAyVfft18xTYJhvQ1CzmjL`

Username: `geoff`

Signed Username: `MC0CFQCQCre4+w+Z5wcaRbfUdzc2mj5NNgIUNcEFGaINtLHFBM/j5Z/NrnbNQvA=`

Private Key: `MIIBSwIBADCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoEFgIULIKGoKKu967lQZ1Hzs7nkEU7/u4=`

POST `{"publicKey":"MIIBuDCCASwGByqGSM44BAEwggEfAoGBAP1/U4EddRIpUt9KnC7s5Of2EbdSPO9EAMMeP4C2USZpRV1AIlH7WT2NWPq/xfW6MPbLm1Vs14E7gB00b/JmYLdrmVClpJ+f6AR7ECLCT7up1/63xhv4O1fnxqimFQ8E+4P208UewwI1VBNaFpEy9nXzrith1yrv8iIDGZ3RSAHHAhUAl2BQjxUjC8yykrmCouuEC/BYHPUCgYEA9+GghdabPd7LvKtcNrhXuXmUr7v6OuqC+VdMCz0HgmdRWVeOutRZT+ZxBxCBgLRJFnEj6EwoFhO3zwkyjMim4TwWeotUfI0o4KOuHiuzpnWRbqN/C/ohNWLx+2J6ASQ7zKTxvqhRkImog9/hWuWfBpKLZl6Ae1UlZAFMO/7PSSoDgYUAAoGBAOP6hDqwidFe8lJp2Oot6hw+yZa7Klff2sHrzcWx8mnecnw08EBEiwfjBi5UTJ/0OHXV5j/MwTDTZiq4kJBfE6Uw9N+MUu/+gIjXW3NhvoJ++0hQettl0Ap3qzzPJ8aojLb0ZKvGC+Y1FVAWdpjkkccAyVfft18xTYJhvQ1CzmjL","username":"geoff","signedData":"MC0CFQCQCre4+w+Z5wcaRbfUdzc2mj5NNgIUNcEFGaINtLHFBM/j5Z/NrnbNQvA="}` to (http://localhost:8080/service/rest/certificates/)[http://localhost:8080/service/rest/certificates/]

#Contract

SigA(H(Doc)) `MCwCFEMaVzFEPA3L7HFGhxYk+8N5h21GAhQDi2UPlAF1YkYyoP0t4m39j7Jhpg==`

Doc `Hello, world!`

#Steps

##1

POST  `{"doc":"Hello, world!","username":"geoff","recipient":"bob","sig":"MCwCFEMaVzFEPA3L7HFGhxYk+8N5h21GAhQDi2UPlAF1YkYyoP0t4m39j7Jhpg=="}` to to (http://localhost:8080/service/rest/contracts/1)[http://localhost:8080/service/rest/contracts/1]