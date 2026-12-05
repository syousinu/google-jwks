# google-jwks

Google OAuth2 公钥（JWKS）的定时镜像，供无法直连 googleapis.com 的服务器经 CDN 读取。

- 源：https://www.googleapis.com/oauth2/v3/certs
- 读取：https://cdn.jsdelivr.net/gh/syousinu/google-jwks@main/google-jwks.json
- 同步频率：每小时（GitHub Action）

内容仅为谷歌公开的签名公钥，无任何敏感信息。
