### Feature Status
- CSR types to support
  - [ ] S/MIME 
  - [ ] SSL/TLS Server
- [ ] CSRs are 100% compatible with [GÉANT's Trusted Certification Services](https://security.geant.org/trusted-certificate-services/)
  - [ ] Sectigo S/MIME
  - [ ] Sectigo SSL/TLS
- UIs
  - [ ] Progressive Web App / Single Page Application
    - [ ] User privacy first
    - [ ] User data is only processed and stored on client-side
    - [ ] Connects only to the host that serves the app
    - [ ] No statistics / metrics / cookies
    - [ ] Works offline after initial page load
    - [ ] Deployable to every HTTP server   
- UI is available in
  - [ ] English
  - [ ] German  

### Implementation Details
#### Required Framework
- [.NET SDK 7.0.401 - September 12 2023](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)

#### Required Tools
- [unbom - Mass remove UTF-8 BOM markers from text files](https://github.com/ssg/unbom)
  - Removes the annoying BOMs from scaffolded dotnet projects/files
  - Installation: ```dotnet tool install --global unbom```
  - Usage (executed in this repo's base directory): ```unbom ./ --recurse --nobackup``` 

#### Core Library - The Reusable Parts
- Based on dotnet's "Class Library" template
  - ```dotnet new classlib --framework net7.0 --name DKrOSS.SignItPlease --output src/Core```
- NuGet Packages
  - [BouncyCastle.Cryptography 2.2.1 - April 21 2023](https://www.nuget.org/packages/BouncyCastle.Cryptography/2.2.1)

#### Web App
- Based on dotnet's "Blazor WebAssembly App" template
  - ```dotnet new blazorwasm --framework net7.0 --pwa --use-program-main --name DKrOSS.SignItPlease.WebApp --output src/WebApp```
- Preferences are stored in browser's LocalStorage
- NuGet Packages
  - [Blazored.LocalStorage 4.4.0 - August 14 2023](https://www.nuget.org/packages/Blazored.LocalStorage/4.4.0)

### References / External Documentation
- CSRs
  - [Microsoft CSR Example](https://learn.microsoft.com/en-us/universal-print/hardware/universal-print-oem-certificate-signing-request)
  - [Sectigo S/MIME CSR](https://www.sectigo.com/knowledge-base/detail/Certificate-Signing-Request-CSR-generation-for-S-MIME-certificates-enrolled-using-REST-API/kA03l00000117IP)
  - [Sectigo SSL/TLS CSR](https://www.sectigo.com/knowledge-base/detail/CSR-Generation-for-NGINX-OpenSSL/kA01N000000bsPR)
- Miscellaneous
  - [Blazored - A collection of components and libraries for Blazor](https://github.com/Blazored)
  - Tailwind CSS
    - [Homepage](https://tailwindcss.com)
    - [Repository](https://github.com/tailwindlabs/tailwindcss)
  - Blazor with Tailwind CSS by [@chrissainty](https://github.com/chrissainty)
    - [Video](https://www.youtube.com/watch?v=hhsYomkjC8E)
    - [Blog post](https://chrissainty.com/adding-tailwind-css-v3-to-a-blazor-app/)
    - [Repository](https://github.com/chrissainty/BlazorTailwindNDCOslo2021)