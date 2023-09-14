### Feature Status
- CSR types to support
  - [ ] S/MIME 
  - [ ] SSL/TLS Server
- [ ] CSRs are 100% compatible with [GÉANT's Trusted Certification Services](https://security.geant.org/trusted-certificate-services/)
  - [Sectigo S/MIME](https://www.sectigo.com/knowledge-base/detail/Certificate-Signing-Request-CSR-generation-for-S-MIME-certificates-enrolled-using-REST-API/kA03l00000117IP)
  - [Sectigo SSL/TLS](https://www.sectigo.com/knowledge-base/detail/CSR-Generation-for-NGINX-OpenSSL/kA01N000000bsPR)
- UI is available in
  - [ ] English
  - [ ] German
- [ ] User data is only processed and stored on client-side
- [ ] Works offline

### Implementation Details
- .NET 8.0
- NuGet Packages
  - [BouncyCastle.Cryptography](https://www.nuget.org/packages/BouncyCastle.Cryptography)