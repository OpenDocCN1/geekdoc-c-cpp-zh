| Function Name | Description |
| :--- | :--- |
| LsaDeregisterLogonProcess | Deletes a logon application context. Call this function after the application runs and doesn't require access to system resources. |
| LsaConnectUntrusted | Creates an untrusted connection to the LSA server. The untrusted connection has limited rights on the LSA server. |

# Understanding the Windows Security API

The Windows security API is vast and performs many functions within the operating system and the applications it supports. We're going to talk about two essential topics in this portion of the chapter.

The first section is an overview of the security API from a programmer's perspective. While users may be faintly aware that there's a security API, they're unlikely to use it or even care that it exists. As a programmer, you need to be very aware of this part of Windows 2000 and know how to use the various API calls to make your applications secure.

The computer industry is constantly creating new APIs. A new security API relies on biometrics, the use of human body elements such as the iris and fingerprints, for identification purposes. The Biometrics API (BAPI) allows programmers to embed biometric technology into applications. A consortium of vendors including IBM, Compaq, IO Software, Microsoft, Sony, Toshiba, and Novell originated BAPI. Learn more about BAPI at the IO Software Web Site (http://www.iosoftware.com/). You can download an overview, general information, technical information, and the BAPI Software Development Kit (SDK). Just think that all of these APIs are vendor-specific, you can also find a biometrics standards Web site at the Biometrics Consortium Web site (http://www.biometrics.org/).

The second section highlights the cryptography API. This API allows you to encrypt and decrypt messages under Windows 2000. It provides the built-in cryptography support used by many applications. Of course, you can also buy third party alternatives.

# Windows 2000 Security API Overview

The Windows security API is large and cumbersome in some respects. Let's begin with the user end of the picture. It's important to understand that the user's access is limited to the combination of groups and individual rights that the administrator assigns. However, most of the configuration options available to the administrator affect Windows as a whole, not your particular application. If you want the administrator to set user level access for your application in particular, then you need to provide the ability to set individual user access for each object or task your application provides.

User level access depends on a security ID (SID). When the user first logs into the system, Windows assigns an access token to the user and places the user's SID (stored on the domain controller or other security database) within it. The user object carries both the access token and the SID around for the duration of the session. An access token also