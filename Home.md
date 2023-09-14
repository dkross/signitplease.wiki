### Feature Status
- CSR types to support
  - [ ] S/MIME 
  - [ ] SSL/TLS Server
- [ ] CSRs are 100% compatible with [GÉANT's Trusted Certification Services](https://security.geant.org/trusted-certificate-services/)
  - [Sectigo S/MIME](https://www.sectigo.com/knowledge-base/detail/Certificate-Signing-Request-CSR-generation-for-S-MIME-certificates-enrolled-using-REST-API/kA03l00000117IP)
  - [Sectigo SSL/TLS](https://www.sectigo.com/knowledge-base/detail/CSR-Generation-for-NGINX-OpenSSL/kA01N000000bsPR)
- UIs
  - [ ] Progressive Web App / Single Page Application
    - [ ] User data is only processed and stored on client-side
    - [ ] Works offline    
- UI is available in
  - [ ] English
  - [ ] German  

### Implementation Details
- Modular Architecture
  - Reusable core library for CSR generation
  - Native UIs for any .NET supported platform possible
- [.NET SDK 8.0.100-rc.1](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- NuGet Packages
  - [BouncyCastle.Cryptography 2.2.1](https://www.nuget.org/packages/BouncyCastle.Cryptography/2.2.1)