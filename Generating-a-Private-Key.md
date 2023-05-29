From [OpenSSL's wiki](https://wiki.openssl.org/index.php/Command_Line_Elliptic_Curve_Operations#Generating_EC_Keys_and_Parameters) and [this gist](https://gist.github.com/wes4m/f7de98949ab68be569b12240710b011e#141-generating-a-compliance-certificate)

```sh
openssl ecparam -name secp256k1 -genkey -noout -out ec-secp256k1-priv-key.pem
```